# GKE Helm install

Operational guide for installing NoETL on Google Kubernetes Engine
(GKE) via the
[`automation/gcp_gke/noetl_gke_fresh_stack.yaml`](https://github.com/noetl/ops/blob/main/automation/gcp_gke/noetl_gke_fresh_stack.yaml)
playbook and the
[`automation/helm/noetl/`](https://github.com/noetl/ops/tree/main/automation/helm/noetl)
chart.

This is the GKE deploy path the project supports. The kind-cluster
path uses
[`automation/development/noetl.yaml`](https://github.com/noetl/ops/blob/main/automation/development/noetl.yaml)
with the in-cluster `deployment/postgres` and ops manifests — see
[manifests-keda](manifests-keda) and
[manifests-nats-supercluster](manifests-nats-supercluster) for the
kind-side artifacts.

For the design rationale (why Helm + Cloud SQL on GKE and not the
ops-manifest topology), see the
[GKE Postgres topology decision](https://github.com/noetl/ai-meta/blob/main/docs/decisions/2026-05-24-gke-postgres-topology.md)
in `noetl/ai-meta`.

## Topology

| Layer | Component | Provisioning |
|---|---|---|
| Database | Cloud SQL Postgres (private IP) | Terraform + gcloud, driven by the playbook |
| Connection pool | PgBouncer (in-cluster Deployment) | Helm sub-chart applied by the playbook |
| Message bus | NATS JetStream (chart `nats-headless`) | Helm chart |
| API | `noetl-server` Deployment | Helm chart |
| Worker | `noetl-worker` Deployment | Helm chart |
| Projector | `noetl-projector` StatefulSet | Helm chart (off by default) |
| Outbox publisher | `noetl-outbox-publisher` Deployment | Helm chart (off by default) |
| Worker autoscaler | KEDA `ScaledObject` (NATS JetStream trigger) | Helm chart template, see [manifests-keda](manifests-keda) for the kind variant |
| Object store | RustFS / SeaweedFS | Helm chart (off by default) |

Workers scale on NATS JetStream consumer lag, not CPU. The chart's
built-in CPU `HorizontalPodAutoscaler` is mutually exclusive with
the KEDA `ScaledObject` (the two chart templates guard on
`worker.autoscaling.enabled` × `worker.autoscaling.keda.enabled`),
so only one autoscaler ever owns the worker Deployment.

## Prerequisites

### Tools

- `gcloud` authenticated with project owner / Kubernetes Engine
  Admin / Cloud SQL Admin / Compute Network Admin roles.
- `kubectl` and `helm` (Helm 3.x).
- `gh` if you intend to track changes via PRs.
- `noetl` CLI for running the provision playbook.

### GCP setup

- A GCP project with the GKE, Cloud SQL Admin, Service Networking,
  and Artifact Registry APIs enabled.
- A VPC with a private-services-access range reserved for Cloud SQL
  (the playbook can create one if missing — see
  `cloud_sql_private_service_range_name` /
  `cloud_sql_private_service_range_prefix_length` in the playbook
  workload defaults).
- A GKE Autopilot cluster, or a GKE Standard cluster with at least
  one node pool sized for your worker concurrency target.
- Artifact Registry repository for the NoETL image
  (`us-central1-docker.pkg.dev/<project>/noetl/noetl:<tag>`).

### One-time cluster installs

KEDA operator (the chart `ScaledObject` requires it):

```bash
helm repo add kedacore https://kedacore.github.io/charts
helm repo update
helm install keda kedacore/keda \
  --namespace keda \
  --create-namespace \
  --version 2.15.0

kubectl rollout status deployment/keda-operator -n keda
```

cert-manager (if you plan to use the chart's `ingress` template):

```bash
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true
```

## Install

The playbook orchestrates everything from a single entry point.
Inspect the workload defaults under `workload:` before running —
the most-edited fields are listed below.

### Frequently-edited workload variables

| Variable | Default | What it controls |
|---|---|---|
| `project_id` | (none) | GCP project to install into. Required. |
| `region` | `us-central1` | GKE region. |
| `cluster_name` | `noetl-cluster` | GKE cluster name. |
| `namespace` | `noetl` | Helm release namespace. |
| `image_repository` | (derived from project) | Artifact Registry repo URL. |
| `image_tag` | `latest` | Container tag. Pin to a release tag in production. |
| `use_cloud_sql` | `true` | Use Cloud SQL + PgBouncer (true) vs in-cluster Postgres (false). On GKE keep `true`. |
| `cloud_sql_instance_name` | `noetl-shared-pg` | Cloud SQL instance ID. |
| `cloud_sql_tier` | `db-g1-small` | Cloud SQL machine type. Resize for production. |
| `cloud_sql_availability_type` | `ZONAL` | `ZONAL` or `REGIONAL` (HA). |
| `pgbouncer_enabled` | `true` | Run PgBouncer between the workload pods and Cloud SQL. Keep on. |
| `noetl_worker_autoscaling_enabled` | `true` | Enables the autoscaling umbrella in the chart. |
| `noetl_worker_autoscaling_keda_enabled` | `true` | Selects KEDA NATS-JetStream over the chart CPU HPA. |
| `noetl_worker_autoscaling_min_replicas` | `1` | Minimum worker pods. |
| `noetl_worker_autoscaling_max_replicas` | `20` | Cap. Respect downstream limits (PgBouncer pool, NATS throughput). |

### Run the playbook

```bash
cd repos/ops
noetl run automation/gcp_gke/noetl_gke_fresh_stack.yaml \
  --set action=provision-deploy \
  --set workload.project_id=<your-project> \
  --set workload.image_tag=v2.100.5
```

The playbook supports these `action=` modes:

| `action` | What runs |
|---|---|
| `help` | Print the workload-variable reference and exit. |
| `provision` | Provision GCP infra only (Cloud SQL, networking, GKE prep). Does not deploy NoETL. |
| `deploy` | `helm upgrade --install` only, against an existing cluster. |
| `provision-deploy` | Both phases end-to-end. |
| `reset` | Destroy GKE workloads + Cloud SQL (gated; respects `delete_cloud_sql_on_destroy`). |

`provision-deploy` is the typical fresh-install path. `deploy` is
the day-to-day mode once infra is up. See the next section for
ongoing upgrades.

## Upgrade

Pin a new image tag and re-deploy via Helm directly:

```bash
helm upgrade --install noetl ./automation/helm/noetl \
  --namespace noetl \
  --reuse-values \
  --set image.tag=v2.100.6
```

This bumps the rollout without touching infra.

### `--reuse-values` and new chart defaults

`helm upgrade --reuse-values` reuses the values the live release
was rendered with — it does **not** merge in new defaults that the
chart adds in later versions. If a chart upgrade introduces a new
key the templates dereference, the upgrade fails with:

```
Error: UPGRADE FAILED: ...: nil pointer evaluating interface {}.<new_key>
```

When this happens, pass the new keys explicitly on the upgrade
command, or use `helm upgrade --reset-values --values <merged.yaml>`
with a values file you constructed from `helm get values noetl`
plus the new defaults.

### Roll back

```bash
helm history noetl -n noetl
helm rollback noetl <REVISION> -n noetl
```

Helm restores the previous chart + values atomically. Verify with
`helm status noetl -n noetl`.

## Verify

After install or upgrade:

```bash
# Release state
helm status noetl -n noetl
helm get values noetl -n noetl | head -60

# Workload health
kubectl get deploy,statefulset,pod -n noetl
kubectl rollout status deployment/noetl-server -n noetl --timeout=180s
kubectl rollout status deployment/noetl-worker -n noetl --timeout=180s

# Autoscaler: expect exactly one ScaledObject + one HPA on noetl-worker
kubectl get scaledobject,hpa -n noetl
# scaledobject.keda.sh/noetl-worker   apps/v1.Deployment   noetl-worker   1   20   nats-jetstream   Ready=True
# horizontalpodautoscaler.autoscaling/keda-hpa-noetl-worker   Deployment/noetl-worker   ...   1   20

# NATS durable consumer (created lazily by the worker on startup;
# self-heals if deleted — see noetl/noetl#600).
kubectl exec -n nats nats-0 -- nats consumer ls NOETL_COMMANDS

# Cloud SQL connectivity from a server pod through PgBouncer
kubectl exec -n noetl deploy/noetl-server -- \
  psql "host=pgbouncer.postgres.svc.cluster.local port=5432 dbname=noetl user=noetl" \
  -c "select current_database(), current_user;"
```

### Smoke run

```bash
# Port-forward the API
kubectl port-forward -n noetl deploy/noetl-server 8082:8082 &

# Execute the standard smoke playbook
curl -s -X POST http://localhost:8082/api/v2/execute \
  -H 'content-type: application/json' \
  -d '{"playbook": "test/simple_python"}'
# Expect: completed=true, failed=false within a few seconds.
```

## Tuning

### Worker autoscaling

The chart templates KEDA against NATS JetStream consumer lag. The
defaults in [`values.yaml`](https://github.com/noetl/ops/blob/main/automation/helm/noetl/values.yaml)
sit under `worker.autoscaling.keda`:

```yaml
worker:
  autoscaling:
    minReplicas: 1
    maxReplicas: 20
    keda:
      enabled: true
      pollingInterval: 10        # seconds; lower = more responsive
      cooldownPeriod: 30         # seconds before scaling down
      nats:
        account: "$G"
        monitoringEndpoint: nats-headless.nats.svc.cluster.local:8222
        stream: NOETL_COMMANDS
        consumer: noetl_worker_pool
        lagThreshold: "10"
        activationLagThreshold: "1"
```

`account: $G` is the Helm NATS chart's default JetStream account.
This differs from the kind topology (which uses
[manifests-keda](manifests-keda) with `account: NOETL`). The two
profiles are separate by design.

Tuning guidance is identical to the kind profile — see the
[KEDA Scaler — Tuning](manifests-keda#tuning) table.

### PgBouncer connection budget

PgBouncer multiplexes many client connections into a small pool of
Cloud SQL connections. The default `pgbouncer_pool_size: 25` per
PgBouncer pod × `pgbouncer_replicas: 1` ≈ 25 backends. Each
`noetl-server`, `noetl-worker`, `noetl-projector`, and
`noetl-outbox-publisher` pod opens its own pool of client
connections against PgBouncer, governed by `transaction` pool mode
by default.

When sizing:

- `max_replicas` × per-pod `db_inflight` should stay under the
  Cloud SQL `max_connections` limit. The default Cloud SQL
  `db-g1-small` tier caps at ~50 connections.
- Bump `pgbouncer_replicas` before bumping Cloud SQL tier — the
  marginal cost of an extra PgBouncer pod is much lower.

### Cloud SQL HA

Default `cloud_sql_availability_type: ZONAL` is acceptable for
demo / staging clusters. For production set `REGIONAL` for HA
across two zones — at roughly 2× the Cloud SQL bill.

## Common pitfalls

### Two autoscalers fighting

If a prior install set `worker.autoscaling.enabled=true` while an
external KEDA `ScaledObject` was also applied manually, you can
end up with two HPAs on the same `noetl-worker` Deployment, each
fighting the other on replica count. Symptoms: replicas oscillate,
many pending pods during scale-up bursts.

Fix:

```bash
# Drop the externally-applied scaler (kind-profile manifest does
# not belong on GKE)
kubectl delete scaledobject noetl-worker-scaler-worker-cpu-01 -n noetl

# Re-apply the chart so the chart-rendered ScaledObject takes over
helm upgrade --install noetl ./automation/helm/noetl \
  --namespace noetl \
  --reuse-values \
  --set worker.autoscaling.enabled=true \
  --set worker.autoscaling.keda.enabled=true
```

KEDA's admission webhook refuses to create a second `ScaledObject`
targeting a Deployment that already has one — delete the old one
first.

### Live-patching the autoscaler

Pre-2026-05-24 installs applied `ci/manifests/keda/scaledobject-worker-cpu-01.yaml`
to GKE and then `kubectl edit`-ed it to swap `account: NOETL` for
`account: $G` and the monitoring endpoint for `nats-headless`.
Those live patches do not survive a re-apply. The chart-templated
`ScaledObject` in current chart versions carries the correct
GKE-shaped defaults in [`values.yaml`](https://github.com/noetl/ops/blob/main/automation/helm/noetl/values.yaml).
Do not `kubectl apply` the kind-profile manifest on GKE.

### Worker missing the durable consumer

If the worker reports it cannot subscribe to `NOETL_COMMANDS`,
check that the durable consumer `noetl_worker_pool` exists:

```bash
kubectl exec -n nats nats-0 -- nats consumer info NOETL_COMMANDS noetl_worker_pool
```

The worker creates this on startup and self-heals every 30s if
the consumer goes missing (see
[noetl/noetl#600](https://github.com/noetl/noetl/pull/600)). No
manual `nats consumer add` is needed.

### Stale `Pending` PVCs

Older deploys left orphan PVCs in the `noetl` and `postgres`
namespaces from static-PV attempts that never bound. They do not
affect the running stack but show up in `kubectl get pvc`. Safe
to delete once verified unbound:

```bash
kubectl get pvc -n noetl --field-selector=status.phase=Pending
kubectl delete pvc -n noetl <name>
```

## Related

- [manifests-keda](manifests-keda) — KEDA scaler for the kind
  profile.
- [manifests-nats-supercluster](manifests-nats-supercluster) —
  multi-cluster JetStream topology.
- [GKE Postgres topology decision](https://github.com/noetl/ai-meta/blob/main/docs/decisions/2026-05-24-gke-postgres-topology.md)
  — why this stack uses Helm + Cloud SQL + PgBouncer.
- [Chart values reference](https://github.com/noetl/ops/blob/main/automation/helm/noetl/values.yaml)
  — every knob the chart exposes.
- [GKE fresh-stack playbook](https://github.com/noetl/ops/blob/main/automation/gcp_gke/noetl_gke_fresh_stack.yaml)
  — provision + deploy orchestration.
