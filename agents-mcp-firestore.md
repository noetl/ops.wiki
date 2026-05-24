# Agent: Firestore MCP

The Firestore MCP playbook lives at
[`automation/agents/mcp/firestore.yaml`](https://github.com/noetl/ops/blob/main/automation/agents/mcp/firestore.yaml).
It provides Firestore document, event-log, and replay helpers to
domain playbooks through the NoETL `tool: agent` interface.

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

The travel itinerary planner uses `batch_set_docs` and
`batch_append_events` to group adjacent Firestore writes around turn
extraction and widget rendering. See the
[travel wiki playbook page](https://github.com/noetl/travel/wiki/playbook-itinerary-planner)
for the measured GKE validation.

