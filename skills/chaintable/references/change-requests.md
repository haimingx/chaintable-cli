# Change requests

A change request bundles reviewable edits to resources inside a single space and applies them together after review.

## Lifecycle and permissions

- States: a new change request starts as `pending`, then moves to a terminal state, `applied` or `discarded`.
- `change-request list --space <space>` filters by `--status-group` (`pending`, the default, or `closed`),
  `--keyword` (title or id) and `--creator-id` (user id), and returns `pending_count`, `closed_count` and `creators`.
- Reading (`change-request list`, `change-request get`) follows space visibility and works without login on public
  spaces. `change-request get --id <id1>,<id2>` fetches several change requests in one call.
- Creating, updating, applying and discarding require login with space `member` or higher.
- Only `pending` change requests can be updated (`change-request update`), applied (`change-request apply --yes`) or
  discarded (`change-request discard --yes`).

## Items and resource payloads

Each entry in `items` has `content_type`, `content_id` (must belong to `--space`) and `after`. Four resource types are
supported:

| `content_type` | `after` shape | Notes |
|---|---|---|
| `function` | `{"code", "language", "return_type", "parameters"}` | Updates function code, language, return type and parameters |
| `notebook` | `{"code", "language", "parameters"}` | Updates notebook code, language and parameters |
| `query` | `{"code", "parameters"}` | Query language cannot be changed |
| `table` | `{"rows": [{"id", "data"}]}` | Normal tables only; `before` and `after` share this shape (`data` object upserts columns; `data: null` deletes the row) |

- Every `(content_type, content_id)` target in a change request must be unique.
- For `table` items, row `id` values must be unique within the item. Omitted columns are allowed, unknown columns are
  ignored, and if `data` includes `id`, it must match the row `id`.

## Limits

- At most 10 items per change request, and at most 1000 rows per `table` item.
- At most 64 KB per code item (`function`, `notebook`, `query`), and at most 4 MB for the entire create payload.
- At most 100 `pending` change requests per space; exceeding the limit fails with exit 6 (code `41867`). Apply or
  discard existing pending change requests before creating a new one.

## Snapshots and conflicts

- `change-request get` returns each item with 6 core fields (`id`, `content_type`, `content_id`, `content_name`, `before`,
  `after`); `content_name` is `string | null` (`null` if the target resource was deleted).
- While `pending`, `before` is resolved from live state on each read so reviewers see current diffs.
- On `apply` or `discard`, `before` is frozen as the snapshot captured when the change request closed.
- Concurrent state changes, schema drift or deleting any target before `apply` fail with exit 6 (HTTP 409) without writing.

## Commands

Pass `--body @cr.json` (or `--body -`) when creating change requests with structured items:

```sh
chaintable change-request list --space <space> --status-group pending --limit 20
chaintable change-request get --id <cr-id>
chaintable change-request create --body @cr.json
chaintable change-request update --id <cr-id> --title "Refine query filter"
chaintable change-request apply --id <cr-id> --yes
chaintable change-request discard --id <cr-id> --yes
```

`change-request apply` mutates all target resources and `change-request discard` permanently closes the request. Both
cannot be undone and require `--yes` (confirm with the user first).
