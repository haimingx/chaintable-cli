# Notebooks

A notebook is a saved Python driver script with parameter definitions. Running it starts an instance: an isolated
container with the CPU and memory chosen at start, the Chaintable SDKs preinstalled, and the code and arguments of
that moment. Use notebooks for backfills, continuous updates and batch work; the script prepares inputs, submits
computation to BlockX and writes results through BlockDB.

## Instances

- Arguments are strings: the script reads them with `from chaintable import arguments; arguments.get_arguments()`.
  Pass them as `--arguments '[{"name":"raw_amount","value":"1500000"}]'`.
- Resources are one of the pairs in `chaintable notebook instance specs`: `--max-cpu` in hundredths of a core (`100`
  is one core) and `--max-memory` in bytes. A running instance holds the account's notebook quota.
- Always run with `--follow` (or `--background`). A foreground instance stops when nothing keeps it alive for 150
  seconds, which a CLI cannot do.
- Editing a notebook does not change a running instance; start a new one. Status: `running`, then `succeeded`,
  `failed` or `canceled`. Logs remain after the instance ends.
- Stopping an instance does not stop compute tasks it submitted or roll back their writes. A rerun starts the script
  from the top: keep progress in tables, not memory.

```sh
chaintable notebook create --space <space> --name daily_job --language python --code @job.py
chaintable notebook instance specs
chaintable notebook run --id <notebook-id> --max-cpu 100 --max-memory 4294967296 --arguments '[{"name":"raw_amount","value":"1500000"}]' --follow
chaintable notebook instance list --notebook-id <notebook-id> --limit 5
chaintable notebook instance logs --id <instance-id>
chaintable notebook instance cancel --id <instance-id>
```

`--follow` streams logs until the instance ends; it exits 1 when the script fails and 9 at `--timeout`, leaving the
instance running. Logs can reach the log store minutes after they are written: when `--follow` ends with a
`no log lines … yet` warning, the run itself finished; read the logs later with `notebook instance logs`.

## Variables

Keep API keys and other settings in account variables, never in code, arguments or tables: anyone who can
read a notebook's space can read its executions, code and logs included, and an execution of code passed with
`--code` alone can be read by anyone. Create them on
chaintable.com (account menu, Variables) in the account that owns the notebook; the CLI cannot set them. Read them in
the script with `from chaintable import variables; variables.get('NAME', default)`, which returns a string, or the
default when the name is missing.

## Pipelines

Before writing one, read a working pipeline in `references/examples.md`. A pipeline, built in a notebook with the BlockX SDK, turns source-table records into function calls and writes the
returned records to a target table, keeping its block coverage:

- `sources`: source table ids, each with the function id, an argument template (`ROW` is the source record) and an
  optional filter. `target`: the table receiving the records. `requires`: tables the function reads, so blocks are
  computed only once their data is ready.
- `backfill(start, end, mode=...)` fills a block range, skipping blocks already covered; for block targets, `mode`
  accepts `'direct'` (default), `'if_changed'` (rewrites only mismatched bundles) or `'verify_only'` (compares without
  writing and reports `is_matched` and `mismatched_ranges`; comparison requires `block_timestamp`). `update()` follows
  new blocks and belongs in a perpetual schedule (`references/schedules.md`).
- To call up to 10 saved functions in parallel from a notebook, use `blockx.function.call_many(calls, timeout=5, raise_on_error=True)`.
- Returned records must match the target table's columns; `None` writes nothing for that input.

Docs: https://docs.chaintable.com/guides/notebooks/how-it-works.md, https://docs.chaintable.com/guides/notebooks/manage-runs.md,
https://docs.chaintable.com/guides/notebooks/build-pipeline.md, https://docs.chaintable.com/reference/sdk/introduction.md,
https://docs.chaintable.com/reference/sdk/blockx-py.md
