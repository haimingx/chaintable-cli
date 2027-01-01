# Accounts, spaces and usage

## Accounts

An account owns resources, usage and API keys: the user's personal account, or an organization they joined. A
personal access token stands for the user: reads include public data and the private data of the user's accounts,
and a change needs the user's role in the account that owns the resource.

- Most commands take the account from the resource they work on. Only `space create` and `notebook run` (the account
  the execution and its notebook quota count against) need one: the selected account, or `--account-id <id>` for one
  command. `notebook instance list --account-id <id>` lists the executions of any account named, and `space list
  --account-id <id>` its spaces; both show only what the caller may read.
- `chaintable auth status` shows the selected account and every account the user belongs to; `account list` lists
  them; `account use <name or id>` switches.
- Organization roles: `owner`, `admin` (manages members and settings), `member` (creates spaces and edits resources).
  A request outside the role exits 4.
- The user picks the account. Never switch it to make a command pass; ask.
- Without login, reads cover public data, including schedules and notebook executions in public spaces; commands
  that change resources, and `account list`, exit 3.

## Spaces

A space groups an account's tables, collections, functions, notebooks, queries and dashboards; its id is the first part
of every resource id (`token.token_transfer.eth`, `demo.usdc_amount`).

- Visibility is `public` or `private`. Everything in a `public` space can be read by everyone, without login; a
  `private` space only by members of the account that owns it. Confirm with the user before putting anything
  sensitive in a public space (`chaintable space get --id <space>` shows `visibility`).
- Lists without `--space` include public resources of other accounts. For the user's own resources, list their spaces
  with `chaintable space list --account-id <account_id>`, then pass `--space` to each list.
- Resources in another account's public space can be read, not changed.
- New space: `chaintable space check-id --id <id>` (3–64 lowercase letters, digits and underscores, starting with a
  letter), then `chaintable space create --id <id>` in the selected account. Spaces can only be created as, and changed
  to, `public` for now. The id cannot change later. `space update` changes the description and `space delete --yes`
  deletes the space; both need the space admin role. `space stats --id <space>` counts its resources, including
  `change_request` (the number of pending change requests).

## Usage and limits

- Plans cover indexing (tables and notebooks), Open API calls and analytics. Community is free and open to everyone,
  with three resource tiers (`Tier1`, `Tier2`, `Tier3`) setting table count and storage, notebook CPU and memory, Open
  API compute units and request rates.
- CLI calls are not billed in compute units; free per-minute rate limits are shared per user for PAT/session auth (or
  per IP when anonymous, plus per-endpoint global caps for anonymous traffic), and SQL executions submitted without an
  API key share a platform-wide concurrency limit. API keys, for services, are billed to their account.
- Notebook runs use the account's CPU and memory quota.
- Exit 4 with a quota message, or exit 7 when rate limited after the CLI's retries, are limits: report them to the
  user instead of retrying in a loop.

Docs: https://docs.chaintable.com/guides/accounts/management.md, https://docs.chaintable.com/guides/accounts/plans-and-usage.md,
https://docs.chaintable.com/guides/openapi/calling.md
