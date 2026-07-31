# KEDA Scaler

KEDA-driven autoscaling for NoETL worker pools. Operational guide for the
manifests committed at
[`ci/manifests/keda/`](https://github.com/noetl/ops/tree/main/ci/manifests/keda).

> **Two trigger families now.** The original scalers key off **NATS JetStream
> consumer lag**. Since the EHDB command-bus cutover
> ([noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194)) the
> production user pool also has an **EHDB command-bus lag** trigger — see
> [EHDB command-bus lag scaler](#ehdb-command-bus-lag-scaler-production-user-pool)
> below. Most of this page describes the NATS family; read the EHDB section
> before touching `noetl-worker-rust` on prod.

> **Profile note.** Two KEDA artifacts exist with different NATS
> values:
>
> - This page covers `ci/manifests/keda/scaledobject-worker-cpu-01.yaml` —
>   the **kind-cluster** artifact (`account: NOETL`,
>   `nats.nats.svc.cluster.local:8222`). Applied via the
>   `automation/development/noetl.yaml` playbook. Pinned by a
>   drift-guard test against the
>   [`noetl.core.runtime.keda`](https://github.com/noetl/noetl/wiki/keda)
>   generator.
> - The **GKE-cluster** artifact is rendered by the Helm chart at
>   [`automation/helm/noetl/templates/worker-keda-scaledobject.yaml`](https://github.com/noetl/ops/blob/main/automation/helm/noetl/templates/worker-keda-scaledobject.yaml)
>   with `account: $G` and `nats-headless.nats.svc.cluster.local:8222`.
>   See [GKE Helm install](automation-gcp-gke) for that path.
>
> The two profiles are separate by design — kind runs a single-account
> NATS, GKE runs the Helm NATS chart's default-jetstream account.

For the underlying Python generator (`ScaledObjectSpec` /
`build_worker_scaledobject` / `dump_scaledobject_yaml` in
`noetl/core/runtime/keda.py`), see the
[KEDA Scaler page](https://github.com/noetl/noetl/wiki/keda) on
the noetl/noetl wiki.

## What's in `ci/manifests/keda/`

| File | Purpose |
|---|---|
| [`scaledobject-worker-cpu-01.yaml`](https://github.com/noetl/ops/blob/main/ci/manifests/keda/scaledobject-worker-cpu-01.yaml) | `ScaledObject` for the existing single-pool `noetl-worker` Deployment. Generated verbatim by the snippet documented in the file's header comment. |
| [`README.md`](https://github.com/noetl/ops/blob/main/ci/manifests/keda/README.md) | Quick-start: install KEDA + apply this manifest + verify. |

## Architecture

Each worker pool consumes a NATS JetStream subject. When pending
messages grow faster than workers can drain them, KEDA scales the
target `Deployment` up. When the backlog clears, KEDA scales back
down to `minReplicaCount`.

KEDA reads consumer lag from the NATS monitoring API at
`nats.nats.svc.cluster.local:8222/jsz` and exposes it as an
external metric that drives a regular `HorizontalPodAutoscaler`
underneath the `ScaledObject` wrapper.

## Sample manifest

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: noetl-worker-scaler-worker-cpu-01
  namespace: noetl
  labels:
    app: noetl-worker
    worker-pool: worker-cpu-01
    managed-by: noetl
spec:
  scaleTargetRef:
    name: noetl-worker
  minReplicaCount: 1
  maxReplicaCount: 20
  pollingInterval: 10
  cooldownPeriod: 30
  triggers:
  - type: nats-jetstream
    metadata:
      natsServerMonitoringEndpoint: nats.nats.svc.cluster.local:8222
      account: NOETL
      stream: NOETL_COMMANDS
      consumer: noetl_worker_pool
      lagThreshold: '10'
      activationLagThreshold: '1'
      useHttps: 'false'
```

**Critical:** `account: NOETL` matches the account where the
`noetl` user lives (see
[`ci/manifests/nats/nats.yaml`](https://github.com/noetl/noetl/blob/main/ci/manifests/nats/nats.yaml)
on the noetl/noetl repo). KEDA's `nats-jetstream` scaler filters
the monitoring API by account; pointing at the wrong account
(e.g. the global `$G`) returns `num_pending: 0` silently and
breaks scaling. The Python generator default is locked at
`NOETL` and pinned by a unit-test assertion.

## Install + verify

KEDA install is a **manual one-off cluster setup**. It is
deliberately not bundled into `noetl k8s deploy` so the diff
stays small + reviewable.

### One-time KEDA install

```bash
helm repo add kedacore https://kedacore.github.io/charts
helm repo update
helm install keda kedacore/keda \
  --namespace keda \
  --create-namespace \
  --version 2.15.0

kubectl rollout status deployment/keda-operator -n keda
```

### Apply the worker-pool scaler

```bash
# From the noetl/ops repo root
kubectl apply -f ci/manifests/keda/scaledobject-worker-cpu-01.yaml
```

### Verify

```bash
kubectl get scaledobject -n noetl noetl-worker-scaler-worker-cpu-01
kubectl get hpa -n noetl
kubectl describe scaledobject noetl-worker-scaler-worker-cpu-01 -n noetl
```

KEDA creates a regular `HorizontalPodAutoscaler` behind the
scenes — that's the actual driver. The `ScaledObject` is the
KEDA-flavored wrapper that lets you trigger off arbitrary
external metrics (NATS lag in our case).

### Drive a smoke test

To watch a real scale-up loop:

> Credentials elided. The NATS user/password lives in the cluster, not in this
> wiki — see [noetl/ai-meta#188](https://github.com/noetl/ai-meta/issues/188),
> which tracks moving it out of plaintext Deployment env into a Secret/keychain
> and rotating it. It retires with NATS at T5.

```bash
# Pause the consumer so messages accumulate as lag instead of draining
nats --server nats://<user>:<password>@<nats>:4222 consumer pause -f \
  NOETL_COMMANDS noetl_worker_pool "$(date -u -v+1H +'%Y-%m-%d %H:%M:%S')"

# Publish a burst — pick a count > lagThreshold * maxReplicas to
# saturate scale-up
for i in $(seq 1 200); do
  nats --server nats://<user>:<password>@<nats>:4222 pub noetl.commands "smoke-$i"
done

# Watch the HPA TARGETS climb past 10/replica and replicas scale up
kubectl get hpa -n noetl -w

# Resume the consumer; workers drain, lag goes to 0
nats --server nats://<user>:<password>@<nats>:4222 consumer resume -f \
  NOETL_COMMANDS noetl_worker_pool

# After cooldownPeriod + HPA stabilization window (~5 min default),
# replicas scale back to minReplicaCount.
```

Validation in the local kind cluster showed: 200-message burst →
HPA TARGETS jumped from `0/10` to `200/10 (avg)` → replicas
scaled 1 → 4 → 8 → 16 → 20 (capped) → drain → back to 1 in
~5 min total.

## Tuning

| Knob | Default | Rule of thumb |
|---|---|---|
| `lagThreshold` | `10` | Set roughly equal to one worker's steady-state in-flight count. Higher → fewer scale-ups; lower → more aggressive. |
| `activationLagThreshold` | `1` | Leave at `1` unless using `minReplicaCount: 0`, in which case set high enough to filter noise (e.g. `5`). |
| `pollingInterval` | `10s` | Lower → faster reaction, higher KEDA + NATS monitoring load. |
| `cooldownPeriod` | `30s` | Higher → fewer scale-down churns. Tune against work burstiness. |
| `minReplicaCount` | `1` | Set to `0` for true scale-to-zero; combine with a higher `activationLagThreshold`. |
| `maxReplicaCount` | `20` | Cap. Should respect cluster resource budget and downstream-dep limits (Postgres conns, NATS message rate). |

## EHDB command-bus lag scaler (production user pool)

Since the 2026-07-27 L1 T4 cutover the production command bus is **EHDB, not
NATS** — so `noetl-worker-rust`'s `nats-jetstream` trigger watches a consumer
whose backlog is permanently `0`, and that signal disappears outright when NATS
is deleted (T5). The replacement keys off the EHDB writer's own lag gauge.

Manifest: [`ci/manifests/keda/scaledobject-worker-rust-prod.yaml`](https://github.com/noetl/ops/blob/main/ci/manifests/keda/scaledobject-worker-rust-prod.yaml)
([ops#242](https://github.com/noetl/ops/pull/242)).

### ⚠️ Current prod state — the pool is NOT autoscaling

The ScaledObject is applied to prod with `autoscaling.keda.sh/paused=true`, and
**the user pool has had no autoscaling of any kind since 2026-07-26**. Tracked
as [noetl/ai-meta#210](https://github.com/noetl/ai-meta/issues/210).

**A paused ScaledObject is not a configured-but-idle ScaledObject.** KEDA 2.15
does not merely withhold scaling decisions — it **deletes the HPA and stops
running the scaler loop entirely**, and `.status.externalMetricNames` never
refreshes, so the object still advertises whatever metric it had when it was
paused. The object looks configured while nothing is watching:

```bash
kubectl get hpa -n noetl
# No resources found in noetl namespace.

kubectl get --raw /apis/external.metrics.k8s.io/v1beta1/namespaces/noetl
# NotFound
```

Two consequences worth internalising: **a paused ScaledObject cannot be
validated on the cluster it is applied to** (there is no scaler loop to
observe), and `.status` on a paused object is not evidence of anything.

### Why `metrics-api`, not `prometheus`

The trigger scrapes the writer's `:9102` **directly in-cluster**, over the same
ClusterIP the workers already claim through.

Prod monitoring is **Google Managed Prometheus, not VictoriaMetrics** — the
`vmservicescrape` CRD is not installed and there is no `vmstack` namespace — so
there is **no in-cluster PromQL endpoint** for a `prometheus` trigger to query.
GMP samples are reachable only over the Cloud Monitoring HTTP API; fronting
them (`gmp-public/frontend`) would require a GSA with
`roles/monitoring.viewer` plus a Workload Identity binding on a project that
currently has **no `monitoring.*` binding at all**. `gcp-stackdriver` has the
same IAM problem.

Beyond the IAM cost, routing autoscaling through the monitoring pipeline makes
the pool's ability to scale depend on that pipeline's health. Scraping the
writer directly is the right coupling for something that has to keep working
when observability does not. The
[GMP scrape](monitoring-gmp) stays as the observability path.

### The trigger

```yaml
triggers:
- type: metrics-api                    # EHDB command-bus lag
  metadata:
    url: "http://noetl-cmdbus-writer.noetl.svc.cluster.local:9102/metrics"
    format: prometheus
    valueLocation: "ehdb_feed_total_lag"
    targetValue: "2"                   # AverageValue -> desired = ceil(lag / 2)
- type: nats-jetstream                 # kept until T5 deletes NATS
    ...
```

**The EHDB trigger is added alongside the NATS one, not substituted.** KEDA
takes the `MAX` desired-replica count across triggers, so nothing regresses
while NATS is still installed — and removing the NATS trigger becomes a T5
*teardown* step rather than a prerequisite for it.

### Sizing rationale

| Knob | Value | Why |
| :-- | :-- | :-- |
| `targetValue` | `2` | AverageValue → `desired = ceil(lag / 2)`. The pool reaches its 8-slot capacity (2 replicas × `WORKER_MAX_CONCURRENT` 4) in replicas at a backlog of 8, with headroom already on the way up. **`4` is too late:** [ai-meta#205](https://github.com/noetl/ai-meta/issues/205) measured dispatch p50 spiking to ~2 s purely from queueing once the slots saturate, so waiting for backlog to exceed capacity parks the pool in exactly that regime while replicas spin up. |
| `maxReplicaCount` | `20` | 20 × 4 = 80 slots, reached at a backlog of 40. |
| `fallback` | `2` | Covers an unreachable writer — the pool holds at min rather than erroring. |

### Known limitation — the exposed lag is whole-shard, not per-pool

`SubjectConsumerGroup::lag` counts every subject past **one** committed cursor.
Prod runs a single command shard (`NOETL_COMMAND_SHARD_COUNT=1`) carrying both
`commands.shared.shard.0` (user pool) and `commands.system.shard.0`, so
`ehdb_feed_total_lag` over-reports the user pool's own queue by the system
pool's backlog.

Over-reporting is safe in the scale-**up** direction — the user pool's backlog
is a subset. The hazard is the other end: **a stuck system-pool command pins
the global committed cursor, which pins whole-shard lag high forever and would
hold the user pool at `maxReplicaCount` indefinitely.**

The fix is the writer-side metric add
[noetl/ehdb#303](https://github.com/noetl/ehdb/pull/303):
`ehdb_feed_subject_lag{subject="commands.shared.shard.0"}`, with subject-set
seeding so a drained pool reports `0` rather than the series vanishing — **a
vanished series is a KEDA *scaler error*, not a scale-to-min.** Once #303 and
its worker adoption are deployed, swap `valueLocation` to that series; nothing
else about the trigger changes.

### Rollout sequence (the T5 prerequisite)

```
1. merge noetl/ehdb#303  (ehdb_feed_subject_lag{subject})
2. land the worker adoption + deploy
3. merge ops#242         (this ScaledObject + the noetl-cmdbus-writer PodMonitoring)
4. swap valueLocation -> ehdb_feed_subject_lag{subject="commands.shared.shard.0"}
5. unpause               (human-gated: changes live user-pool behaviour)
6. soak
7. --- only then --- T5: delete NATS
```

Step 5 is a one-liner and is a strict improvement over today's posture
regardless of whether T5 ever happens:

```bash
kubectl -n noetl annotate scaledobject noetl-worker-rust autoscaling.keda.sh/paused-
```

### Validation (kind, KEDA 2.15.0)

Because a paused ScaledObject cannot be proven on prod, the identical trigger
shape was proven in kind against the real bus (`NOETL_COMMAND_BUS=ehdb`
end-to-end, writer on a fresh log dir, 200 real executions). Lag sampled
straight off the writer's `:9102`; HPA columns are `target | current |
desired`:

```
t(s)   ehdb_feed_total_lag   hpa target|current|desired   replicas
   0        1                  2 |   334m |  3              3/3
  26      228                  2 | 74334m |  6              6/6     <- scale up
  31      253                  2 | 41167m | 12             12/12
  47      236                  2 | 19834m | 20             20/20    <- maxReplicaCount
 185        0                  2 |   600m | 20             20/20    <- drained
 463        0                  2 |      0 |  6              6/6      <- scale down
 478        0                  2 |      0 |  2              2/2      <- back to min
```

Every rescale attributed to the EHDB metric by name:

```
SuccessfulRescale  keda-hpa-noetl-worker-rust-ehdb  New size: 6; reason: external metric
  s0-metric-api-ehdb_feed_total_lag{scaledobject.keda.sh/name: noetl-worker-rust-ehdb} above target
```

Two things to expect in prod as well:

- **The ~4.7 min gap between the metric hitting 0 and the first scale-down** is
  the HPA's default 5-minute downscale-stabilization window, not the scaler. It
  is a deliberate anti-flap guard.
- **`s0-metric-api-ehdb_feed_total_lag`** is the external metric name KEDA
  derives from `valueLocation`. Swapping to the per-subject series renames it
  accordingly, visible in `.status.externalMetricNames`.

### Rollback

```bash
# Re-pause (instant; the Deployment keeps its current replica count).
kubectl -n noetl annotate scaledobject noetl-worker-rust \
  autoscaling.keda.sh/paused=true --overwrite

# Or revert to the NATS-only scaler (valid only while NATS still exists).
kubectl -n noetl apply -f \
  https://raw.githubusercontent.com/noetl/ops/f921fba/ci/manifests/keda/scaledobject-worker-rust-prod.yaml

# Or remove autoscaling entirely and pin the pool.
kubectl -n noetl delete scaledobject noetl-worker-rust
kubectl -n noetl scale deploy noetl-worker-rust --replicas=2
```


## Multi-cluster + per-tenant accounts

`account: NOETL` is the current default (matches the deployment
in [`ci/manifests/nats/`](https://github.com/noetl/noetl/blob/main/ci/manifests/nats/)).
A future out-of-phase round will derive per-tenant accounts from
the URN tenant segment, paired with the
[NATS Supercluster](manifests-nats-supercluster) topology so
each tenant gets its own account on each cluster. The
account-aware scaler extension is catalog-era work.

## Related

- [GKE Helm install](automation-gcp-gke) — the GKE-profile KEDA
  artifact (chart-rendered, Helm-NATS-shaped values) and its
  install flow.
- [NATS Supercluster](manifests-nats-supercluster) — multi-cluster
  topology this scaler will eventually be account-aware against.
- [KEDA Scaler (noetl/noetl wiki)](https://github.com/noetl/noetl/wiki/keda)
  — Python generator API reference for `ScaledObjectSpec` /
  `build_worker_scaledobject`.
- [Resource Locator (noetl/noetl wiki)](https://github.com/noetl/noetl/wiki/resource_locator)
  — URN → NATS subject / consumer-name derivation rules.
- [Production monitoring — GMP](monitoring-gmp) — the
  `noetl-cmdbus-writer` PodMonitoring, and why GMP is the observability
  path but not the autoscaler's data path.
- [noetl/ai-meta#210](https://github.com/noetl/ai-meta/issues/210) — the user
  pool has had no autoscaling since 2026-07-26; landing the EHDB-lag scaler.
- [noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194) — the EHDB
  takeover of NATS; this scaler is the last T5 prerequisite.
- [ehdb wiki — Runbook: L1 Command-Bus Cutover](https://github.com/noetl/ehdb/wiki/Runbook-L1-Command-Bus-Cutover)
  — the prod cutover execution log.
- KEDA upstream: <https://keda.sh/docs/2.15/scalers/nats-jetstream/>
  and <https://keda.sh/docs/2.15/scalers/metrics-api/>
