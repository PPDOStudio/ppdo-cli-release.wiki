# Dataverse: data

Read and change rows, call functions and actions, send batches, and see who changed a record. `dv api` sends any Web API request when no other command fits. `dv data` keeps the configuration data of a solution in source control as YAML files.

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
| [`dv data convert`](#dv-data-convert) | R | Convert a Configuration Migration Tool data.xml (and its schema) to a reference-data folder |
| [`dv data delete`](#dv-data-delete) | W | Delete the records and remove the links that the delete modes of the schema give (asks for confirmation) |
| [`dv data export`](#dv-data-export) | R | Write the data files of a reference-data folder from the source environment |
| [`dv data import`](#dv-data-import) | W | Make the target environment equal to a reference-data folder (writes only the differences) |
| [`dv data init`](#dv-data-init) | R | Add schema files for tables, from the metadata of the environment |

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

## dv data

Configuration data (reference data) as YAML files: export, import, delete, convert, init. See [Configuration data in source control](Configuration-Data-in-Source-Control) for the folder, the file formats, overlays and deletes.

`<folder>` is the root folder, for example `MySolution/reference-data`. Each command runs against one environment: `--group` and `--env` with several names are refused.

### dv data convert

Convert a Configuration Migration Tool data.xml (and its schema) to a reference-data folder.

**Class:** R (Read)

```text
ppdo-cli dv data convert [options] <source> <folder>
```

convert a Configuration Migration Tool data.xml (and its schema) to a reference-data folder

`<source>` is a data.xml file, a folder with data.xml or Extracted/data.xml (a ReferenceData folder), or a .zip from pac data export. The CMT schema is `--cmt-schema`, else data_schema.xml next to data.xml, else schema.xml in the source folder. Writes one schema file for each table (with nullValues: ignore, as the CMT import never removes a value) and the data files. Reads the metadata of the environment (`--env`; reads only, so a read-only group works): it writes the schema names of many-to-many relationships, from and to in the order of the metadata, and leaves out, with a warning, a column that cannot be written and a relationship to a table that is not in the CMT schema. Exit 4 if the environment does not have a table, column or relationship of the CMT schema. Exit 6 if `<folder>` has files, unless `--force`.

See [Moving from the Configuration Migration Tool](Configuration-Data-in-Source-Control#moving-from-the-configuration-migration-tool).

| Argument | Description |
|---|---|
| `source` | Data.xml, a folder, or a .zip |
| `folder` | The root folder to write, e.g. MySolution/reference-data |

| Option | Description |
|---|---|
| `--cmt-schema <file>` | The CMT schema file (schema.xml or data_schema.xml) |
| `--force` | Replace the files that are in `<folder>` |

### dv data delete

Delete the records and remove the links that the delete modes of the schema give (asks for confirmation).

**Class:** W (Write); a record delete or a link removal needs mode `full`

```text
ppdo-cli dv data delete [options] <folder>
```

delete the records and remove the links that the delete modes of the schema give (asks for confirmation)

Makes the plan of the import, but only for deletes: with the delete mode manifest or mirror, each record of the deletion log (data/.deleted) in the target scope; with mirror, also each record in the scope that is not in the data file; and the links of a relationship with a delete mode. delete.action deactivate sets statecode instead. Tables and relationships with the mode off are never changed. It lists the deletes on stderr and asks a person to type delete; `--yes` gives the confirmation (for a pipeline). With no person at a terminal and no `--yes`: exit 7. `--check` lists each delete and writes nothing: exit 6 if a delete is necessary. A record delete or link removal needs mode full. A delete that Dataverse refuses does not stop the others (it is in failures, exit 1). Run it after the import.

See [Deletes](Configuration-Data-in-Source-Control#deletes).

| Argument | Description |
|---|---|
| `folder` | The root folder, e.g. MySolution/reference-data |

| Option | Description |
|---|---|
| `--only <name>[,<name>...]` | Delete only in these tables and relationships |
| `--check` | List each delete, write nothing; exit 6 if a delete is necessary |
| `--yes` | Delete with no confirmation (for a pipeline; review `--check` first) |
| `--environment-name <name>` | Use the `<table>`.`<name>`.yaml file of each table with perEnvironment (as the import does) |
| `--batch-size <n>` | Records in one deactivate request, 1 to 1000 (default 100) |
| `--parallel <n>` | Requests at the same time, 1 to 16 (default 8) |
| `--log-file <file>` | Write the progress, each failure and retry, the result and the error to this file |
| `--delete-log-file <file>` | Write each record that was deleted or deactivated, and each link that was removed, to this file (JSON; not with `--check`) |
| `--bypass-plugins <sync\|async\|all>` | Skip custom synchronous and/or asynchronous logic (plugins, classic workflows; not cloud flows); needs a full-mode group |
| `--bypass-step <step-id>[,...]` | Skip only these plugin steps |

### dv data export

Write the data files of a reference-data folder from the source environment.

**Class:** R (Read)

```text
ppdo-cli dv data export [options] <folder>
```

write the data files of a reference-data folder from the source environment

`<folder>` is the root folder, for example `<Solution>`/reference-data. The schema files in `<folder>`/schema give the tables, columns and options; the export writes `<folder>`/data: one YAML file for each table (or for each record, with layout: record), one for each many-to-many relationship, and the bytes of file and image columns in data/files. Only files whose bytes change are written. `--check` writes nothing: exit 6 if a file is out of date. A record is identified by its GUID, and a lookup is the GUID of its target. In a table with the delete mode manifest or mirror, a record deleted in the source environment goes to the deletion log in data/.deleted, which the export never shortens. One environment only. `--verbose` shows the progress on stderr; `--log-file` keeps it in a file, with the result.

See [Export](Configuration-Data-in-Source-Control#export).

| Argument | Description |
|---|---|
| `folder` | The root folder, e.g. MySolution/reference-data |

| Option | Description |
|---|---|
| `--only <name>[,<name>...]` | Export only these tables and relationships |
| `--check` | Write nothing; exit 6 if one or more files are out of date |
| `--parallel <n>` | File downloads at the same time, 1 to 16 (default 8) |
| `--log-file <file>` | Write the progress, each retry, the result and the error to this file |

### dv data import

Make the target environment equal to a reference-data folder (writes only the differences).

**Class:** W (Write); `--check` sends reads only, so it works in a `read-only` group

```text
ppdo-cli dv data import [options] <folder>
```

make the target environment equal to a reference-data folder (writes only the differences)

Makes a plan first: it reads the scope of each table, compares each record, and stops before the first write if a lookup has no target or a header does not agree with the schema. Then creates (CreateMultiple, with the GUID of the file), updates (UpdateMultiple), files and links. An import with no differences sends no write; a stopped import can run again. `--check` shows the plan and writes nothing: exit 6 if changes are necessary. The import never deletes a record or removes a link: dv data delete does that, and the plan warns when the delete modes give work. If the folder has overlays, give `--overlay <name>` or `--no-overlay`, or `--environment-name <name>`, which also selects data/tables/`<table>`.`<name>`.yaml for each table with perEnvironment. One environment only. A table with write: create (a seed table) only creates missing records; a record that exists and is different is listed as kept and not changed. `--write-upsert` also updates those records. `--verbose` shows the progress on stderr (each wave, request and failure); `--log-file` keeps it in a file, with the result, for a pipeline artifact.

See [Import](Configuration-Data-in-Source-Control#import).

| Argument | Description |
|---|---|
| `folder` | The root folder, e.g. MySolution/reference-data |

| Option | Description |
|---|---|
| `--only <name>[,<name>...]` | Import only these tables and relationships |
| `--check` | Show the plan, write nothing; exit 6 if changes are necessary |
| `--overlay <name>` | Put the values of data/overlays/`<name>` on top of the base |
| `--no-overlay` | Use the base only (needed when the folder has overlays and no `--overlay`) |
| `--environment-name <name>` | The data of this environment: its overlay (if any) and the `<table>`.`<name>`.yaml file of each table with perEnvironment; not with `--overlay` |
| `--continue-on-error` | After a record fails, continue with the records that do not depend on it |
| `--write-upsert` | Import each table with write: create (a seed table) as write: upsert: also update the records that exist |
| `--batch-size <n>` | Records in one bulk request, 1 to 1000 (default 100) |
| `--parallel <n>` | Requests at the same time, 1 to 16 (default 8) |
| `--log-file <file>` | Write the progress, each failure and retry, the result and the error to this file |
| `--bypass-plugins <sync\|async\|all>` | Skip custom synchronous and/or asynchronous logic (plugins, classic workflows; not cloud flows); needs a full-mode group |
| `--bypass-step <step-id>[,...]` | Skip only these plugin steps |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

For this command, `--limit` and `--all` set the number of entries in each `changes` list of the output. The counts are always complete.

### dv data init

Add schema files for tables, from the metadata of the environment.

**Class:** R (Read)

```text
ppdo-cli dv data init [options] <folder>
```

add schema files for tables, from the metadata of the environment

Writes `<folder>`/schema/`<table>`.yaml for each table that has no schema file: the columns of the first active alternate key, the primary name, each custom column that can be written, transactioncurrencyid with a money column, statecode and statuscode, and no delete mode. A record is identified by its GUID. A schema file that exists is not changed.

See [Start a folder](Configuration-Data-in-Source-Control#start-a-folder).

| Argument | Description |
|---|---|
| `folder` | The root folder, e.g. MySolution/reference-data |

| Option | Description |
|---|---|
| `--table <name>[,<name>...]` | The logical names of the tables (required) |

<!-- Generated from `ppdo-cli --help` (version 1.0.0-beta.0). Regenerate instead of editing the command sections by hand. -->
