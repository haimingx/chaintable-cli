# Functions

A function is a short BlockX computation with defined inputs and outputs, saved in a space and called by id
`space.name`: parse an event, convert an amount, read an object's state at a block and derive a price. Callers are
`function invoke` (the API), other functions, notebooks and pipelines; each passes positional arguments and gets the
return value. Before writing one, read a similar working function in `references/examples.md`.

## Execution model

- One call handles one input. BlockX runs many calls in parallel and in no guaranteed order, may combine calls with
  identical code and arguments, and may retry failed ones. Compute only from the arguments: no module globals across
  calls, no dependence on the current time or call counts.
- Each call has an execution budget; nested calls share the caller's deadline. Long loops over history belong in a
  notebook that submits many bounded calls, not in one function.
- Functions run in a restricted Python runtime with no direct OS, file, thread or external network access, and cannot
  write to BlockDB (return records for a pipeline or caller to store).
- Return JSON-serializable values; `print()` output is for debugging only.

## Code, parameters and arguments

- Python entry point `_`; its positional parameters follow `--parameters`, each `{"name", "type"}` with a data type
  such as `UINT256`, `ADDRESS` or `STRING` (`references/tables.md` lists the types). Languages: `python`, `go`,
  `javascript`, `sql`.
- Argument shapes differ: `function debug` takes `{name, value}` objects matching `--parameters`;
  `function invoke` and `function testcase create` take the plain values in parameter order (`[]` when there are none).
- For writing Function Python code (SDK read/sub-call interfaces, allowed imports, return conventions and runtime
  restrictions), read the official SDK skill
  (`https://raw.githubusercontent.com/Chaintable/blockx-py/main/skills/chaintable-sdk/SKILL.md`) and
  `https://docs.chaintable.com/reference/sdk/blockx-py.md` (or follow `Live calibration` in `SKILL.md`).

## Flow

```sh
chaintable function debug --code @fn.py --func-name _ --parameters '[{"name":"raw_amount","type":"UINT256"}]' --arguments '[{"name":"raw_amount","value":"1500000"}]'
chaintable function create --space <space> --name usdc_amount --language python --code @fn.py --parameters '[{"name":"raw_amount","type":"UINT256"}]'
chaintable function testcase create --function-id <space>.usdc_amount --arguments '["1500000"]'
chaintable function invoke --id <space>.usdc_amount --arguments '["1500000"]'
```

- Test inline Python code first with `function debug` (runs on the debug engine without login, writing data or saving an
  execution record; `--code` accepts inline code, `@file` or `@-`). It returns `status` (`succeeded`,
  `failed`, `timeout`), `return_value` and `output`, exits 1 when `status` is not `succeeded`, and requires `--parameters`
  whenever `--arguments` is passed.
- A Python error returns `status: failed` (or `"success": false` from invoke, exit 1) with the message; fix the code.
- For about 2 minutes after a function is created or updated, `function invoke` may exit 8 with code 50202 while it
  propagates: run the same invoke again every 30 seconds, up to 5 times; never recreate the function.
- Calls across spaces use the full id and need access to that space.

Docs: https://docs.chaintable.com/guides/functions/model.md, https://docs.chaintable.com/guides/functions/create.md,
https://docs.chaintable.com/guides/functions/data-access.md, https://docs.chaintable.com/reference/sdk/blockx-py.md
