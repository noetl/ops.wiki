# Log analytics on kind, provisioned by NoETL (IaC)

`automation/iap/kind/log_analytics.yaml` provisions a **business-data** log-analytics stack on
local kind: ClickHouse community edition, Vector and the ClickHouse MCP server. It does this with
NoETL playbooks alone, in place of Terraform or Crossplane. The full design, including the
Terraform/Crossplane mapping, is in the spec
[`docs/specs/noetl-iac-log-analytics.md`](https://github.com/noetl/ops/blob/main/docs/specs/noetl-iac-log-analytics.md).
The decisions are recorded in [`docs/decisions/`](https://github.com/noetl/ops/tree/main/docs/decisions).

> **Boundary ([ADR-0004](https://github.com/noetl/ops/blob/main/docs/decisions/ADR-0004-clickhouse-business-data-only.md), [ADR-0005](https://github.com/noetl/ops/blob/main/docs/decisions/ADR-0005-business-logs-vs-core-state.md)).**
> ClickHouse holds business and network logs (qnetmon first). It is **not** a NoETL core
> component: core never depends on it, and core's own events and state stay in EHDB. Vector
> captures only namespaces labelled `noetl.io/log-analytics=capture`. The core bootstrap
> deploys ClickHouse only with `deploy_clickhouse=true`.

## IaC state, in two phases ([ADR-0002](https://github.com/noetl/ops/blob/main/docs/decisions/ADR-0002-two-phase-iac-state.md), [ADR-0007](https://github.com/noetl/ops/blob/main/docs/decisions/ADR-0007-phase0-feather-state.md))

State reuses NoETL's existing **`provider_fact`** model: noetl-tools `provider_state`, the
same fact schema and `fold_facts` semantics that `kind: provider` and `noetl provider` use.

- **Phase 0, bootstrap** (implemented, [ADR-0007](https://github.com/noetl/ops/blob/main/docs/decisions/ADR-0007-phase0-feather-state.md)).
  Before EHDB exists, state lives in the CLI's **Arrow Feather event buffer** (blueprint
  § H.11 / R-1.4, noetl CLI ≥ 5.5.0).
  - Each apply and each destroy is one closed execution at
    `~/.noetl/local/<execution_id>/events.feather`.
  - The facts are stored as `provider.fact` events, with the fact under
    `result.data.provider_fact`.
  - Every execution is copied to `state_backup=gs://…|s3://…` and restored from there if
    local state is lost.
  - Inspect it with `noetl buffer list|cat --stack log-analytics`.
  - Feather replaced the interim `facts.jsonl`. Only the encoding changed; the facts and the
    fold are the same.
- **Phase 1, steady state** (designed). Once the core is up, the facts live on the EHDB event
  log, folded through `/api/ehdb/tiers/eventlog`. EHDB KV holds a fenced current-state view,
  projections are rebuildable, and ehgraph holds the topology.
  - **`noetl push --all --stack <stack>`** is the bridge. It POSTs each Feather buffer to
    `/api/events/batch` (`application/vnd.apache.arrow.file`).
  - The server appends the buffers to the EHDB event-log tier only, with no orchestration.
  - The server side is off unless `NOETL_EVENTS_ARROW_INGEST=enabled` (noetl/server#559).
- The state is the log: append-only, audited and replayable. There is no lock file and no
  external backend.
- `action=state` lists what it owns. `drift` compares declared, state and live (unapplied,
  missing, fields/conflict, untracked, orphan). `destroy` deletes exactly what the state owns.

## What it creates (namespace `log-analytics`)

| Component | Image | Reach it at |
|---|---|---|
| ClickHouse (StatefulSet + 2Gi PVC) | `clickhouse/clickhouse-server:26.8.36.3` | `http://127.0.0.1:30123` (users `ingest`, `mcp_reader`, `admin`) |
| Vector (DaemonSet): pod logs → `logs.events` | `timberio/vector:0.60.0-debian` | — |
| ClickHouse MCP (streamable HTTP, bearer auth, read-only) | `ghcr.io/clickhouse/mcp-clickhouse:0.7.0` | `http://127.0.0.1:30124/mcp`, or a port-forward on clusters created before 30124 was mapped |

## Lifecycle

```bash
# ops repo root, noetl CLI >= 5.5.0 (noetl buffer)
noetl run automation/iap/kind/log_analytics.yaml -r local --set action=plan    --json | jq -r .final_result
noetl run automation/iap/kind/log_analytics.yaml -r local --set action=apply   --json | jq -r .final_result
noetl run automation/iap/kind/log_analytics.yaml -r local --set action=verify  --json | jq -r .final_result
noetl run automation/iap/kind/log_analytics.yaml -r local --set action=drift   --json | jq -r .final_result
noetl run automation/iap/kind/log_analytics.yaml -r local --set action=destroy --set confirm=log-analytics --json | jq -r .final_result
```

| action | Terraform | Crossplane |
|---|---|---|
| plan (SSA dry-run diff) | `terraform plan` | (none) |
| apply (SSA in DAG order, hard readiness gates, schema converge, outputs → credential store) | `terraform apply` | claim → managed resources Ready |
| drift (declared vs state vs live; exit 10) | `plan -detailed-exitcode` | reconcile loop (`Synced`) |
| state (the folded `provider_fact` log) | `terraform state list` | `kubectl get managed` |
| destroy (confirm-gated, deletes what the state owns, records delete facts) | `terraform destroy` | delete claim |

Ownership labels and SSA managedFields (`noetl-iac`) are a cross-check, not the state. The
guard rails are:
- only `kind-*` contexts are allowed
- plan, apply and verify refuse to run above host load 6
- apply refuses when another namespace holds NodePort 30123/30124

CLI 5.4.0 shows shell output only in `--json` and nothing for a failing step, so read
`.noetl/log-analytics/latest.log` when a run fails.

## Logs it captures and rotates

- **Business pod logs** (opted-in namespaces only): kubelet rotation (`containerLogMaxSize 10Mi` × 5, declared in `ci/kind/config.yaml`), tailed by Vector, kept 7 days in `logs.events` (`source='k8s'`).
- **qnetmon edge daemon:** `var/runs/events.jsonl` and the launchd logs are rotated and shipped by [qnetmon `housekeeping/logs.yaml`](https://github.com/shastaranch/qnetmon/tree/main/specs/003-edge-logs) (`source='qnetmon'`).
- **ClickHouse itself:** logs only to stdout. `query_log` and `part_log` keep 3 days, and the profiling logs are off.

Query by SQL or MCP (`list_databases`, `list_tables`, `run_query`). To use it from Claude Code:

```bash
TOKEN=$(kubectl --context kind-noetl -n log-analytics get secret log-analytics-credentials -o json | jq -r '.data["mcp-token"]' | base64 -d)
claude mcp add --transport http clickhouse-logs http://127.0.0.1:30124/mcp --header "Authorization: Bearer $TOKEN"
```
