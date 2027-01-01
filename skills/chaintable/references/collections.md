# Collections

A collection is an OpenSearch full-text search index belonging to a space, addressed by full id `space.name`
(at most 64 characters; `name` uses lowercase letters, digits and underscores, starting with a letter).

## Access and lifecycle

- Reading (`collection list`, `collection preview`, `collection schema`) follows the space's visibility; collections in
  public spaces can be read without login.
- Creating and deleting collections is currently in beta and enabled only for selected organizations. On an enabled
  space, `collection create` requires space member+, `collection delete --yes` requires space admin+, and
  `space stats --id <space>` includes a `collection` count. Disabled accounts fail with exit 4.
- `collection delete` permanently removes the collection and its documents: confirm with the user before passing `--yes`.

## Schema, writing and searching

- Field types are inferred on the first write; `collection schema --id <id>` returns `{mapping}` (empty before the
  first document is written).
- `collection preview --id <id>` returns up to 5 sample documents.
- Documents are written and deleted from notebooks and searched read-only from notebooks or synchronously invoked
  functions via the `chaintable-py` OpenSearch SDK (functions running inside BlockX tasks cannot access collections).
  For Python SDK write/search APIs and restrictions, see the official SDK skill
  (`https://raw.githubusercontent.com/Chaintable/blockx-py/main/skills/chaintable-sdk/SKILL.md`) and
  `https://docs.chaintable.com/reference/sdk/chaintable-py.md`.

```sh
chaintable collection list --space <space>
chaintable collection create --space <space> --name token_search --description "Token search index"
chaintable collection preview --id <space>.token_search
chaintable collection schema --id <space>.token_search
chaintable collection delete --id <space>.token_search --yes
```

Docs: https://docs.chaintable.com/guides/opensearch/create-and-manage.md, https://docs.chaintable.com/guides/opensearch/write-and-search.md,
https://docs.chaintable.com/reference/sdk/chaintable-py.md
