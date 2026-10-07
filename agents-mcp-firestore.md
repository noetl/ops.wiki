# Agent: Firestore MCP

The Firestore MCP playbook lives at
[`automation/agents/mcp/firestore.yaml`](https://github.com/noetl/ops/blob/main/automation/agents/mcp/firestore.yaml).
It provides Firestore document, event-log, and replay helpers to
domain playbooks as an **ordinary child playbook**.

⚠⚠ **Not `tool: agent`.** This page said that, and it is wrong in a way that
cannot run: the server's `ToolKind` enum has **25** variants and `agent` is not
one of them — it sits in the explicit reject list beside `mcp`, `provider` and
`result_fetch` (`orchestrate-core/src/playbook.rs`). A playbook declaring
`kind: agent` fails validation. `noetl/travel`'s `playbooks/catalog/calendar/list`
shipped with that mistake and was fixed in
[noetl/travel#135](https://github.com/noetl/travel/pull/135).

The shape that works, which `itinerary-planner.yaml`'s `persist_all_atomically`
step already uses:

```yaml
tool:
  kind: playbook
  path: automation/agents/mcp/firestore
  payload:
    method: tools/call
    tool: get_doc
    arguments: { path: "catalog/items/itm_123" }
```

## Deployment facts

| | |
| :-- | :-- |
| registered | **version 11** in the prod catalog, 904 lines |
| project | `shastaratech-noetl-prod`, database `(default)`, `us-central1` |
| auth | **Workload Identity / ADC.** The worker's default service-account token is minted from the GKE metadata server (`metadata.google.internal`). No key, no secret, nothing in the keychain — this is the "already-in-place trust" case in `execution-model.md`. |
| transport | Firestore **REST v1**, with hand-rolled JSON value encoding so the worker image needs no `google-cloud-firestore` dependency |

⚠ **This file is the project authority for every Firestore read and write the
travel playbooks make**, because callers do not pass `gcp_project`. It had drifted
in git to `noetl-demo-19700101` — a project whose Firestore has been frozen since
**2026-08-09** while live traffic uses `shastaratech-noetl-prod` (newest document
**2026-09-30**). Both projects hold a `(default)` database and a `chat_threads`
collection, so the wrong project returns an **empty collection, not an error**.
Fixed by [noetl/ops#324](https://github.com/noetl/ops/pull/324).

## Tools

| Tool | Purpose |
|---|---|
| `set_doc` | Create or update one Firestore document. Optional `merge` updates top-level fields. |
| `get_doc` | Fetch one document. Missing documents return `found=false` without failing the tool call. |
| `query_collection` | Run a simple structured query with optional filters, order, and limit. |
| `delete_doc` | Delete one document. Subcollections are intentionally not recursively deleted. |
| `append_event` | Transactionally append one event to `{thread_path}/events` with the next `seq`. |
| `replay_events` | Read events from a thread in `seq` order, with optional range and type filters. |
| `batch_set_docs` | Create or update multiple documents in one MCP invocation. |
| `batch_get_docs` | Fetch multiple documents in one MCP invocation. |
| `batch_append_events` | Append multiple events in one MCP invocation while preserving `append_event` redaction and sequence semantics. |
| `batch_write` | **Set documents and append events in ONE dispatch.** Takes `set_docs` + `set_docs_extra` and `append_events` + `append_events_extra`, each concatenated in list order. Either kind may be empty. |

Ten tools, not nine — `batch_write` was missing from this table.

## Batch Methods

The batch methods are intentionally thin internal fan-out wrappers over
the existing single-document helpers. They reduce parent workflow step
count while keeping the existing record shapes and error envelopes.

### `batch_set_docs`

Input:

```json
{
  "items": [
    {
      "path": "chat_threads/thread-1/slot_state/current",
      "doc": { "region_label": "Miami" },
      "merge": false
    }
  ]
}
```

Aliases: `docs` may be used instead of `items`; each item may use
`data` instead of `doc`.

### `batch_get_docs`

Input:

```json
{
  "items": [
    "chat_threads/thread-1/slot_state/current",
    { "path": "chat_threads/thread-1/api_calls/call_1" }
  ]
}
```

Alias: `paths` may be used instead of `items`.

### `batch_append_events`

Input:

```json
{
  "items": [
    {
      "thread_path": "chat_threads/thread-1",
      "event": {
        "type": "agent_widget_emit",
        "payload": {
          "envelope": {
            "schema_version": 1,
            "widget_type": "bot_text",
            "variant": "default",
            "payload": { "text": "Ready", "markdown": true }
          }
        }
      }
    }
  ]
}
```

Alias: `events` may be used instead of `items`.

## Error Shape

Each batch response includes:

```json
{
  "count": 3,
  "succeeded": 3,
  "failed": 0,
  "results": [],
  "errors": []
}
```

If any item fails, the tool returns the existing MCP error shape with
`status_code=207` and per-item entries in `errors`. Callers should treat
that as a partial-failure signal and inspect the item indexes.

## Event Semantics

`batch_append_events` calls the same transaction-backed append helper
used by `append_event`, one item at a time inside a single MCP
invocation. That keeps:

- sequential `seq` allocation per thread,
- sensitive payload redaction,
- the `{thread_path}/events/<uuid>` document path pattern,
- existing event payload shapes.

It is not a native Firestore batch write. The goal is to remove NoETL
parent-step overhead without changing replay behavior.

## Current Use

### `batch_write` and the `_extra` keys

⚠ `set_docs_extra` / `append_events_extra` exist so a caller can concatenate a
**second** list per kind without minijinja sequence concatenation. The travel
planner depends on it: turn docs go in `set_docs`, render docs in
`set_docs_extra`, concatenated in order so render's final `slot_state` document is
the last writer.

A revision of this playbook that does not read the `_extra` keys **ignores them
silently** rather than rejecting them — so every planner turn would lose its
render docs and render events with no error anywhere. That is exactly what the
stale git copy did before [noetl/ops#324](https://github.com/noetl/ops/pull/324).

### Two response shapes, and they differ

A real source of silent bugs in consumers:

- `query_collection` → `{collection_path, count, documents: [...]}`
- `batch_get_docs` → `{count, succeeded, failed, results: [...], by_path: {...}, errors: []}`

Reading `documents` off a `batch_get_docs` reply yields an **empty join**, which
looks exactly like "nothing was found".

### Query limits

`where` is AND-only over `=` `<` `<=` `>` `>=` `array-contains` — no `in`, no
`array-contains-any`, no `!=`, no `OR`. The structured query is built **without**
`allDescendants`, so there are **no collection-group queries**. `limit` caps at
**500** with no cursor, and the reply carries no `has_more`. `delete_doc` does not
recurse, so there is no cascade. Tracked as
[noetl/ai-meta#451](https://github.com/noetl/ai-meta/issues/451).

### Who consumes this

The travel **business catalog** is built on this connector — see
[Business catalog (Firestore)](https://github.com/noetl/travel/wiki/business-catalog).
The business catalog holds domain data and is deliberately **not** in EHDB; the
NoETL internal catalog holds NoETL's own objects and is EHDB-only. The internal
catalog holds the playbook that reads the business data, never the business data.

The travel itinerary planner uses `batch_set_docs` and
`batch_append_events` to group adjacent Firestore writes around turn
extraction and widget rendering. See the
[travel wiki playbook page](https://github.com/noetl/travel/wiki/playbook-itinerary-planner)
for the measured GKE validation.

