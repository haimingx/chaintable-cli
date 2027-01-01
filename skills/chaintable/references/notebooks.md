# Notebooks

A notebook is a saved Python driver script with parameter definitions. Running it starts an instance: an isolated
container with the CPU and memory chosen at start, the Chaintable SDKs preinstalled, and the code and arguments of
that moment. Use notebooks for backfills, continuous updates and batch work; the script prepares inputs, submits
computation to BlockX and writes results through BlockDB.

## Instances

- Arguments are strings passed as `--arguments '[{"name":"raw_amount","value":"1500000"}]'` and read inside the script
  through the `chaintable-py` SDK (`https://docs.chaintable.com/reference/sdk/chaintable-py.md`).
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
chaintable notebook instance logs --id <instance-id> --limit 100
chaintable notebook instance cancel --id <instance-id>
```

`notebook instance logs` returns `{logs, count}` with `--limit` from `1` to `1000` (default `20`). `--follow` polls
with `limit=1000` until the instance ends; it exits 1 when the script fails and 9 at `--timeout`, leaving the
instance running. Logs can reach the log store minutes after they are written: when `--follow` ends with a
`no log lines … yet` warning, the run itself finished; read the logs later with `notebook instance logs`.

## Variables

Keep API keys and other settings in account variables, never in code, arguments or tables: anyone who can
read a notebook's space can read its executions, code and logs included, and an execution of code passed with
`--code` alone can be read by anyone. Create them on chaintable.com (account menu, Variables) in the account that
owns the notebook; the CLI cannot set them. Read them in the script via the `chaintable-py` SDK
(`https://docs.chaintable.com/reference/sdk/chaintable-py.md`).

## Pipelines and SDK code

Before writing a notebook script or pipeline, read a working example in `references/examples.md`. A pipeline turns
source-table records into function calls and writes returned records to a target table while maintaining block
coverage; continuous updates belong in a perpetual schedule (`references/schedules.md`).

For Python SDK APIs (pipelines, backfills vs continuous updates, custom tasks, block subscriptions, batch function
calls, table writes and arguments/variables), read the official SDK skill
(`https://raw.githubusercontent.com/Chaintable/blockx-py/main/skills/chaintable-sdk/SKILL.md`) and the SDK references
(`https://docs.chaintable.com/reference/sdk/blockx-py.md`, `https://docs.chaintable.com/reference/sdk/blockdb-py.md`,
`https://docs.chaintable.com/reference/sdk/chaintable-py.md`), or follow `Live calibration` in `SKILL.md`.

Docs: https://docs.chaintable.com/guides/notebooks/how-it-works.md, https://docs.chaintable.com/guides/notebooks/manage-runs.md,
https://docs.chaintable.com/guides/notebooks/build-pipeline.md, https://docs.chaintable.com/guides/notebooks/advanced.md,
https://docs.chaintable.com/reference/sdk/introduction.md, https://docs.chaintable.com/reference/sdk/blockx-py.md
