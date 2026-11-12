# Dataverse: data

Read and change rows, call functions and actions, send batches, and see who changed a record. `dv api` sends any Web API request when no other command fits.

Every command also takes the [global options](Command-Reference#global-options). The **class** says what a command may do: see [Command reference](Command-Reference#command-classes).

| Command | Class | What it does |
|---|---|---|
| [`dv api`](#dv-api) | M | Any Web API request (auth, retries, paging and errors handled) |
| [`dv query`](#dv-query) | R | Query rows with OData options or FetchXML |
| [`dv get`](#dv-get) | R | Get one row by ID or alternate key |
| [`dv create`](#dv-create) | W | Create a row |
| [`dv update`](#dv-update) | W | Update a row (fails if it doesn't exist, unless `--upsert`) |
| [`dv delete`](#dv-delete) | D | Delete a row |
| [`dv upsert`](#dv-upsert) | W | Create or update many rows, by alternate key or id, with a result per row |
| [`dv batch`](#dv-batch) | M | Send many requests as `$batch` (chunks of up to 1000) |
| [`dv associate`](#dv-associate) | W | Link two records |
| [`dv disassociate`](#dv-disassociate) | D | Unlink two records |
| [`dv fn`](#dv-fn) | R | Call a function (GET); parameters are escaped by type |
| [`dv action`](#dv-action) | W | Call an action (POST) |
| [`dv history`](#dv-history) | R | Audit history of a record (or one column): who changed what, when |

## dv api

Any Web API request (auth, retries, paging and errors handled).

**Class:** M (Depends on the method)

```text
ppdo-cli dv api [options] <method> <path>
```

| Argument | Description |
|---|---|
| `method` | GET \| POST \| PATCH \| PUT \| DELETE |
| `path` |  |

| Option | Description |
|---|---|
| `--body <@file\|-\|json>` | Request body: `@file`, - for stdin, or inline JSON |
| `--header <k:v>` | Extra header (repeatable) |
| `--param <k=v>` | Query parameter (repeatable) |
| `--annotations` | Prefer: odata.include-annotations="`*`" |
| `--paginate` | Follow `@odata.nextLink`; items are the output |
| `--limit <n>` | Stop after n items (with `--paginate`) |
| `--save <file>` | Write the response body to a file |

## dv query

Query rows with OData options or FetchXML.

**Class:** R (Read)

```text
ppdo-cli dv query [options] <entityset>
```

OData options are flags; ppdo-cli builds the $-parameters, so shells never see a '$'.

**Examples**

```text
ppdo-cli dv query accounts --select name,accountnumber --filter "statecode eq 0" --top 10
ppdo-cli dv query contacts --filter "lastname eq 'O''Brien'" --formatted
ppdo-cli dv query accounts --fetchxml @query.xml --all -o ndjson
```

| Argument | Description |
|---|---|
| `entityset` | Entity set name (plural), e.g. accounts |

| Option | Description |
|---|---|
| `--select <a,b>` | Columns |
| `--filter <expr>` | OData `$filter` expression |
| `--expand <expr>` | OData `$expand` expression |
| `--orderby <expr>` | OData `$orderby` expression |
| `--top <n>` | Server-side `$top` |
| `--apply <expr>` | OData `$apply` (aggregation) |
| `--count` | Include the total count (`$count`=true) |
| `--fetchxml <@file\|->` | FetchXML query instead of OData options |
| `--formatted` | Include formatted values (labels, currency) |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

## dv get

Get one row by ID or alternate key.

**Class:** R (Read)

```text
ppdo-cli dv get [options] <entityset> <key>
```

Key: a GUID, or name=value[,name2=value2] for alternate keys (text is quoted for you; use name:=123 for a number).

| Option | Description |
|---|---|
| `--select <a,b>` |  |
| `--expand <expr>` |  |
| `--formatted` |  |

## dv create

Create a row.

**Class:** W (Write)

```text
ppdo-cli dv create [options] <entityset>
```

| Option | Description |
|---|---|
| `--body <@file\|-\|json>` | Request body: `@file.json`, - for stdin, or inline JSON |
| `--return` | Return the created row |
| `--select <a,b>` | Columns to return with `--return` |
| `--bypass-plugins <sync\|async\|all>` | Skip custom synchronous and/or asynchronous logic (plugins, classic workflows; not cloud flows); needs a full-mode group |
| `--bypass-step <step-id>[,...]` | Skip only these plugin steps |

## dv update

Update a row (fails if it doesn't exist, unless `--upsert`).

**Class:** W (Write)

```text
ppdo-cli dv update [options] <entityset> <key>
```

| Option | Description |
|---|---|
| `--body <@file\|-\|json>` | Request body: `@file.json`, - for stdin, or inline JSON |
| `--if-match <etag>` | Only update if the row's ETag matches |
| `--upsert` | Create the row if it doesn't exist |
| `--return` | Return the updated row |
| `--bypass-plugins <sync\|async\|all>` | Skip custom synchronous and/or asynchronous logic (plugins, classic workflows; not cloud flows); needs a full-mode group |
| `--bypass-step <step-id>[,...]` | Skip only these plugin steps |

## dv delete

Delete a row.

**Class:** D (Delete)

```text
ppdo-cli dv delete [options] <entityset> <key>
```

| Option | Description |
|---|---|
| `--if-match <etag>` | Only delete if the row's ETag matches |
| `--bypass-plugins <sync\|async\|all>` | Skip custom synchronous and/or asynchronous logic (plugins, classic workflows; not cloud flows); needs a full-mode group |
| `--bypass-step <step-id>[,...]` | Skip only these plugin steps |

## dv upsert

Create or update many rows, by alternate key or id, with a result per row.

**Class:** W (Write)

```text
ppdo-cli dv upsert [options] <entityset>
```

create or update many rows, by alternate key or id, with a result per row

`--body` is one JSON object per line (or a JSON array). With `--key` the rows are matched on those columns (an alternate key on the table); without it each row needs the table's id column. Rows go in `$batch` requests of up to 1000. Exits 1 if any row failed.

| Option | Description |
|---|---|
| `--body <@rows.ndjson\|->` |  |
| `--key <a,b>` | Alternate key columns |
| `--continue-on-error` | Keep going after a failed row |
| `--bypass-plugins <sync\|async\|all>` | Skip custom synchronous and/or asynchronous logic (plugins, classic workflows; not cloud flows); needs a full-mode group |
| `--bypass-step <step-id>[,...]` | Skip only these plugin steps |

## dv batch

Send many requests as `$batch` (chunks of up to 1000).

**Class:** M (Depends on the method)

```text
ppdo-cli dv batch [options]
```

Input: one JSON request per line (NDJSON), from `--file` or stdin:

```text
{"method": "POST", "path": "accounts", "body": {"name": "A"}}
{"method": "GET", "path": "accounts?$select=name&$top=1"}
```

Output: one result per request, in order. Exit 1 if any request failed. `--changeset` makes consecutive writes atomic (all succeed or none do).

| Option | Description |
|---|---|
| `--file <file.ndjson\|->` |  |
| `--changeset` | Group consecutive writes into atomic changesets |
| `--continue-on-error` | Keep going after a failed request |
| `--bypass-plugins <sync\|async\|all>` | Skip custom synchronous and/or asynchronous logic (plugins, classic workflows; not cloud flows); needs a full-mode group |
| `--bypass-step <step-id>[,...]` | Skip only these plugin steps |

## dv associate

Link two records.

**Class:** W (Write)

```text
ppdo-cli dv associate [options] <entityset> <id> <navigation> <target>
```

link two records

`<navigation>` is the navigation property on `<entityset>` (a lookup's or a relationship's); `<target>` is a record reference such as contacts(`<id>`) or contacts(key=value).

| Argument | Description |
|---|---|
| `entityset` |  |
| `id` | Id or alternate key (name=value) |
| `navigation` |  |
| `target` | E.g. contacts(`<id>`) |

## dv disassociate

Unlink two records.

**Class:** D (Delete)

```text
ppdo-cli dv disassociate [options] <entityset> <id> <navigation> [target]
```

unlink two records

For a lookup, leave out `<target>`; for a collection, name the record to unlink.

| Argument | Description |
|---|---|
| `entityset` |  |
| `id` | Id or alternate key (name=value) |
| `navigation` |  |
| `target` | E.g. contacts(`<id>`); not needed for a lookup |

## dv fn

Call a function (GET); parameters are escaped by type.

**Class:** R (Read)

```text
ppdo-cli dv fn [options] <name>
```

Values are typed for you: GUIDs, numbers, true/false and JSON stay bare; text is quoted. Use `--string` NAME to force a value to be text.

**Examples**

```text
ppdo-cli dv fn RetrieveTotalRecordCount --param 'EntityNames=["account"]'
ppdo-cli dv fn RetrieveMissingDependencies --param SolutionUniqueName=MySolution
ppdo-cli dv fn RetrievePrincipalAccess --bound systemusers/<id> --param 'Target={"@odata.id":"accounts(<id>)"}'
```

| Argument | Description |
|---|---|
| `name` | Function name, e.g. WhoAmI or RetrieveVersion |

| Option | Description |
|---|---|
| `--bound <<entityset>/<key>>` | Call bound to a row |
| `--param <k=v>` | Parameter (repeatable) |
| `--string <NAME>` | Treat this parameter as text |

## dv action

Call an action (POST).

**Class:** W (Write)

```text
ppdo-cli dv action [options] <name>
```

**Examples**

```text
ppdo-cli dv action PublishAllXml
ppdo-cli dv action AddToQueue --bound queues/<id> --body @target.json
```

| Option | Description |
|---|---|
| `--bound <<entityset>/<key>>` |  |
| `--body <@file\|-\|json>` | Request body: `@file.json`, - for stdin, or inline JSON |

## dv history

Audit history of a record (or one column): who changed what, when.

**Class:** R (Read)

```text
ppdo-cli dv history [options] <entityset> <id>
```

Newest first. Each change lists the columns with old and new values; choices and lookups show their label, with the raw value in `old_value`/`new_value.` Needs auditing on for the organization, the table and the column; an empty result says which is off.

| Argument | Description |
|---|---|
| `entityset` | Entity set name, e.g. accounts |
| `id` | Row id (GUID) |

| Option | Description |
|---|---|
| `--column <logical name>` | Only changes to this column |
| `--since <when>` | 30m, 12h, 7d, 2w or a date |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

<!-- Generated from `ppdo-cli --help` (version 1.0.0-beta.0). Regenerate instead of editing the command sections by hand. -->
