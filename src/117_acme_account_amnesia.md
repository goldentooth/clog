# Account Does Not Exist: How a Test Certificate Froze Every Deploy

I pushed a change to an app and it didn't deploy. That's the whole symptom. No crash, no red anything, no alert on my phone. Flux just sat there with the serene expression of a system that has decided not to.

Thirteen hours earlier, it turned out, a certificate that secures nothing, for a hostname that serves nothing, issued by a part of my CA that nothing uses, had expired. And because of how I'd wired things together, that was enough to stop the entire `apps` layer of the cluster from reconciling.

This is the story of a canary that died and took the mine with it.

## The Symptom

I was adding a paid model to the SRE-agent gym (a thing where small local LLMs try to debug broken Kubernetes namespaces and mostly don't; a story for another entry). That needed a SOPS-encrypted Secret, so I pushed it and poked Flux:

```
$ flux reconcile kustomization apps
✗ context deadline exceeded
```

Hm. And then:

```
$ flux get kustomizations
NAME            READY    MESSAGE
apps            False    dependency 'flux-system/infrastructure' is not ready
gym             False    Secret/gym/gym-anthropic is SOPS encrypted, configuring decryption is required
infrastructure  Unknown  Reconciliation in progress
pki-tests       Unknown  Reconciliation in progress
```

The `gym` error is a red herring, and a fun one. I *had* configured decryption, in `apps/gym.yaml`. But `apps/gym.yaml` is applied by `apps`, and `apps` wasn't applying anything. So Flux was running the old version of the Kustomization against the new version of the directory. The fix for the error was stuck behind the error.

The real problem is two lines down. `infrastructure` is "in progress", which is Flux for "I'm waiting on something and I'll let you know in five minutes":

```
infrastructure  False  health check failed after 5m0.178827176s: timeout waiting for:
                       [Kustomization/flux-system/pki-tests status: 'InProgress']
```

And `apps` had been not-ready since `2026-12-08T00:34:46Z`. It was now a bit after 13:00. So nothing I or anything else had pushed under `apps/` had been applied for half a day, and I'd only noticed because I happened to push something.

## Following the Chain Down

`pki-tests` is a little Kustomization that creates three test certificates in the `cert-test` namespace. One of them was unhappy:

```
$ kubectl get certificate -A
cert-test   canary-certificate       True    ...
cert-test   dns01-test-certificate   False   dns01-test-tls-secret   266d
cert-test   test-certificate         True    ...
```

```
Ready    False  2026-12-08T00:26:57Z  Certificate expired on Mon, 07 Dec 2026 17:26:55 UTC
Issuing  False  2026-12-08T00:26:57Z  The certificate request has failed to complete and will be
                retried: Failed to wait for order resource "dns01-test-certificate-385-976267469"
                to become ready: order is in "errored" state: Failed to create Order:
                400 urn:ietf:params:acme:error:accountDoesNotExis...
```

`accountDoesNotExist`. From my own CA. About an account that cert-manager was, at that very moment, describing like this:

```
step-ca-acme  Ready  True  2026-03-16T15:16:45Z  The ACME account was registered with the ACME server
```

Ready. Registered. Since March. One of these two systems was wrong about whether the account existed, and step-ca is the one that would know.

## Where ACME Accounts Go to Die

An ACME account lives on the server. The client holds a private key and a URL; the server holds the actual account record. So where does step-ca keep its records?

The volumes on `step-ca-step-ca-step-certificates-0`:

```
certs      (configMap)
config     (configMap)
secrets    (secret)
database   (emptyDir)     <-- oh
```

And in the HelmRelease, in my own handwriting:

```yaml
      # Database configuration - use emptyDir for learning cluster
      db:
        enabled: true
        persistent: false
```

Past me, you absolute menace.

The pod had started at `2026-12-07T04:23:27Z`, which lines up with me adding a new JWK provisioner for my Mac. Provisioners live in `ca.json`, `ca.json` lives in a ConfigMap, changing it rolls the pod, and a new pod gets a new, empty `emptyDir`. Every ACME account the CA had ever known about: gone. The CA itself was fine. The root and intermediate are injected from config, and the JWK provisioner that `step-issuer` uses for every real internal certificate needs no database state at all. Only ACME remembers things, so only ACME forgot.

Then the clock ran out, on a schedule you can read straight off the certificate:

| When (UTC) | What |
|---|---|
| Dec 7, 04:23 | step-ca pod replaced; ACME accounts wiped |
| Dec 7, 09:26 | `dns01-test-certificate` due for renewal (24h cert, `renewBefore: 8h`); order fails |
| Dec 7, 17:26 | certificate expires |
| Dec 8, 00:26 | cert-manager marks it `Ready: False` |
| Dec 8, 00:34 | `apps` goes not-ready |
| Dec 8, ~13:00 | I push something and wonder why it isn't there |

## Why cert-manager Didn't Just Re-register

Because it's optimized not to. On each sync of the issuer it logs:

```
"skipping re-verifying ACME account as cached registration details look sufficient"
```

It stores a hash of the account key in the ClusterIssuer's status, and if the key hasn't changed, it assumes the registration it did in March is still good. That's a perfectly reasonable optimization against a real ACME server, which does not typically suffer total amnesia on restart. Against mine, it means the "Ready" condition is a fond memory and not a health check.

The way out is to change the key. Delete the Secret holding it, cert-manager generates a new one, the hash no longer matches, and it registers from scratch:

```
$ kubectl -n cert-manager delete secret step-ca-acme-account-key
secret "step-ca-acme-account-key" deleted

# fifteen seconds later
uri= https://step-ca.step-ca.svc.cluster.local/acme/acme/account/PLdUrvwQDdT6wP6NiUxktZav0l3gF0Ep
```

New account URL. Then kick the certificate (I deleted it and let Flux recreate it, since it's a test cert and that's what it's for):

```
$ kubectl -n cert-test delete certificate dns01-test-certificate
$ flux reconcile kustomization pki-tests
$ kubectl -n cert-test wait certificate/dns01-test-certificate --for=condition=Ready
certificate.cert-manager.io/dns01-test-certificate condition met
```

`infrastructure` went green, `apps` went green, 15 of 15. Total time to fix once understood: about two minutes. Total time it had been broken: thirty-three hours for the account, thirteen for the deploys.

## Why a Test Certificate Could Do This

Here's the bit that's actually my fault as a matter of design and not just as a matter of a comment that says "learning cluster".

```yaml
# infrastructure/pki/02-tests/flux-kustomization.yaml
  prune: true
  wait: true
  healthChecks:
    - apiVersion: cert-manager.io/v1
      kind: Certificate
      name: test-certificate
      namespace: cert-test
```

I'd written a `healthChecks` list naming exactly one certificate, the one that exercises the path real workloads use. Sensible! And then right above it, `wait: true`, which means "also health-check everything this Kustomization manages", which includes the other two. So the careful list did nothing.

And then the dependency chain does the rest: `infrastructure` has `wait: true` and contains `pki-tests`, and `apps` has `dependsOn: infrastructure`. One unready object at the bottom, and everything above it politely declines to proceed. It needed four things to line up (ephemeral database, a restart, a cached registration, a gate on a canary), and they did.

## The Part Where I Had an Alert For This

I did, though. I have a Theatre probe called `flux-stuck`. Here is its description, which I wrote a while back:

> Watches Flux Kustomizations for any that have been non-Ready for more than an hour. Catches the kind of slow rot that masks itself: a single upstream kustomization (e.g. pki-tests) stuck because of a downstream issuer crash silently freezes every dependent app rollout.

It names the Kustomization. It describes the incident. It is, as prophecy goes, pretty tight. And it worked:

```
2026-12-08T01:30:07Z  probe fired and posted  probe=cert-stuck
2026-12-08T02:00:06Z  probe fired and posted  probe=flux-stuck
```

"Posted" meaning one of my bot characters put it on Bluesky. At 1:30 in the morning. Once. And then the probe went `silenced` for 84 hours so as not to be annoying. Meanwhile the channel I'd actually look at, ntfy, received the following during the outage:

```
🔥 FIRING: Watchdog
🔥 FIRING: Watchdog
🔥 FIRING: Watchdog
```

Eleven of those over the two days, one every four hours, and nothing else. Because Prometheus had no cert-manager metrics (`servicemonitor: enabled: false`, comment: "disabled for now", thanks again past me) and no Flux metrics of any kind. As far as Alertmanager knew, there were no certificates and there was no Flux. Everything was fine. A bot told the internet, and the internet did not call me.

## Making It Not Happen Again

Three changes, each cutting the chain in a different place.

**1. The canary doesn't get to hold the door.** `wait: false` on `pki-tests`, so the `healthChecks` list finally means what it says. `test-certificate` still gates, because if *that* fails then real certificates are failing too and I'd like to know before deploying things.

**2. The alerts go where I'll see them.** cert-manager's ServiceMonitor is on, with two rules. My first attempt at the second one was "fire if a certificate has under four hours left", which I was quite pleased with for about ninety seconds:

```
ALERTS{alertname="CertificateExpiringSoon", name="canary-certificate", alertstate="pending"}
```

The canary certificate has a two-hour lifetime. It *always* has under four hours left. I'd written an alert that would page me forever about a certificate working perfectly. The version that survived compares against each certificate's own renewal time:

```yaml
- alert: CertificateRenewalOverdue
  expr: (time() - certmanager_certificate_renewal_timestamp_seconds) > 30 * 60
  for: 10m
```

cert-manager renews within seconds of the renewal time, so thirty minutes overdue means it's failing, whether the cert lives two hours or ninety days.

For Flux there are no metrics to alert on, but Flux's notification-controller can post straight to Alertmanager:

```yaml
kind: Provider
spec:
  type: alertmanager
  address: http://monitoring-kube-prometheus-alertmanager.monitoring.svc:9093/api/v2/alerts/
---
kind: Alert
spec:
  providerRef: { name: alertmanager }
  eventSeverity: error
  eventSources:
    - { kind: Kustomization, name: "*" }
    - { kind: HelmRelease, name: "*" }
```

Those alerts carry a `message` annotation and no `summary`, so the ntfy template (a URL-encoded Go template living inside a webhook URL, a format I can only describe as hostile) needed teaching. I tested that against a scratch topic first, because a bad template makes ntfy return 400 and drop the alert silently, and "broke all alerting while fixing alerting" is not the entry I wanted to write. Then a deliberately broken Kustomization to prove the whole path:

```
🔥 FIRING: FluxKustomizationArtifactfailed
Kustomization/alert-path-test:  [error/flux-system]
kustomization path not found: stat /tmp/kustomization-2862541589/this-path-does-not-exist: no such file or directory
```

**3. The amnesia cures itself.** The obvious fix is a persistent database, and I don't want it. The only storage here that isn't tied to a node is SeaweedFS over FUSE, and Badger is an mmap database; see [the last entry](./116_prometheus_sigbus_fuse_mmap.md) for how that goes. A node-local volume would pin the CA to one Pi, and with 24-hour certificates, a CA that can't reschedule is a much worse day than a forgotten test account.

I also want to keep the ACME provisioner around. Nothing uses it today. I like having it.

So: automate the Secret deletion. And the trigger doesn't need to parse any errors, because there's a cleaner fact available. *An account registered with a key older than the running step-ca pod was registered in a database that no longer exists.* Compare two timestamps:

```python
starts = [p["status"]["startTime"] for p in api("GET", PODS)["items"] if p["status"].get("startTime")]
created = api("GET", SECRET)["metadata"]["creationTimestamp"]
# Both are RFC 3339 UTC to the second, so they order correctly as plain strings.
if max(starts) > created:
    api("DELETE", SECRET)
```

A CronJob runs that every ten minutes, with RBAC for exactly one Secret. It uses the *pod's* start time and not the container's, because an `emptyDir` survives a container restart inside the same pod and so do the accounts. After it fires, the new Secret is younger than the pod and it goes back to doing nothing.

## The Fix: Break It Again On Purpose

A self-healing mechanism you haven't watched heal anything is a comment with a schedule. So:

```
$ kubectl -n step-ca delete pod step-ca-step-ca-step-certificates-0
pod "step-ca-step-ca-step-certificates-0" deleted

$ kubectl -n cert-manager create job --from=cronjob/acme-account-reset reset-check-2
step-ca started 2026-12-08T14:42:12Z, after the account key was created (2026-12-08T14:05:09Z):
deleted the key so cert-manager registers a new ACME account
```

Account URL before: `...PLdUrvwQ...`. After: `...eWY7wVx5...`. Certificate reissued, `condition met`. And run it once more to make sure it knows when to stop:

```
account key (2026-12-08T14:43:02Z) is newer than step-ca (2026-12-08T14:42:12Z): nothing to do
```

Fifty seconds apart. Good enough.

## What I Took From This

- "Ready" on an ACME issuer means "I registered once". It is a diary entry.
- `wait: true` and a `healthChecks` list are not a refinement of each other. The first one eats the second.
- I had built a detector specific enough to name the failing object in its own description, and pointed it at a social network. Detection is not delivery.
- Two comments of mine, "use emptyDir for learning cluster" and "disabled for now", were both load-bearing in this incident.

The certificate is valid again. It still secures nothing.
