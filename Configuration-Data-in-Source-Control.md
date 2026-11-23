# Configuration data in source control

Configuration data (reference data) is the records that a solution needs in each environment: categories, codes, settings, templates. `dv data` keeps these records as YAML files in git and makes a target environment equal to the files. It replaces `pac data export`, `pac data import` and the Configuration Migration Tool (CMT) files. It needs no pac and no Windows.

> Available from 1.0.0-beta.2.

| Command | Does | Talks to Dataverse? |
|---|---|---|
| `dv data init` | Adds a first schema file for each table | Yes (read) |
| `dv data export` | Writes the data files from the source environment | Yes (read) |
| `dv data import` | Makes a target environment equal to the files. It never deletes. | Yes (write) |
| `dv data delete` | Deletes the records and removes the links that the delete modes give, after a confirmation | Yes (write; record deletes need mode `full`) |
| `dv data convert` | Converts a CMT `data.xml` and its schema to the new format | Yes (read) |

## The main rules

- **The export reads one source environment**, usually development, and writes the files. It writes only the files whose bytes change, so one changed value is one changed line in a pull request.
- **The import makes a plan first.** It reads the target, compares each record, and then sends only the differences. An import with nothing different sends no write. An import that stopped can run again: there is no state file.
- **The import never deletes.** Deletes are a separate command, `dv data delete`, with a confirmation.
- **A record is its GUID.** Each record has the same GUID in each environment: the import creates a record with the GUID of the file. A lookup is the GUID of its target. A GUID that is different in one environment (a currency, a team) goes in an [overlay](#values-for-one-environment-overlays). The root business unit is an [expression](#the-root-business-unit-an-expression), and a security role is its [root role](#roles-of-teams-and-users), so these need no overlay.
- **Three patterns.** Use one data file for a table that is the same in each environment. Add an [overlay](#values-for-one-environment-overlays) when some values differ in an environment. Use a [file for each environment](#records-for-one-environment-perenvironment) when the records differ.

Each command runs against one environment. `--group` and `--env` with several names are refused.

## The folder

The commands take one root folder, usually `<Solution>/reference-data`. The schema is always in `<folder>/schema` and the data always in `<folder>/data`.

```
MySolution/
  reference-data/
    schema/                          you write these (init and convert make the first version)
      contoso_category.yaml          one file for each table, named <logical name>.yaml
      contoso_item.yaml
      contoso_tag.yaml
      contoso_template.yaml
    data/                            the export writes tables, relationships and files
      tables/
        contoso_category.yaml        one data file for each table
        contoso_item.yaml
        contoso_tag.yaml
        contoso_template.yaml        layout record: the header only
        contoso_template/
          0d3f2c1e-5b7a-4c1d-9e2f-3a4b5c6d7e8f.yaml    layout record: one file for each record
        queue.yaml                   perEnvironment: the default file
        queue.Contoso_Prod.yaml      perEnvironment: the records of one environment (you write these)
      relationships/
        contoso_item_tag.yaml        one file for each many-to-many relationship
      files/
        contoso_template/            the bytes of file and image columns
          0d3f2c1e-5b7a-4c1d-9e2f-3a4b5c6d7e8f.contoso_logo.png
      overlays/                      you write these; the export never changes them
        production/
          tables/
            contoso_item.yaml        only the values that differ in that environment
      .deleted/                      the deletion log: the export adds entries
        tables/
          contoso_item.yaml
        relationships/
          contoso_item_tag.yaml
```

- To add a table, add a schema file and export. To remove a table, delete its schema file: the next export removes its data files and reports it.
- The export removes each file in `data/tables`, `data/relationships` and `data/files` that the schema does not name, and reports it. It never writes in `schema` or `data/overlays`.
- All YAML is UTF-8 with LF line ends. Add this to the `.gitattributes` of the repo:

```
**/reference-data/**/*.yaml text eol=lf
**/reference-data/data/files/** binary
```

## Start a folder

Run these against the development environment:

```
ppdo-cli dv data init MySolution/reference-data --table contoso_category,contoso_item,contoso_tag --env dev
ppdo-cli dv data export MySolution/reference-data --env dev
```

`init` writes `schema/<table>.yaml` for each table that has no schema file. The file has the columns of the first active alternate key, the primary name, each custom column that can be written, `transactioncurrencyid` when the table has a money column, `statecode` and `statuscode`. It has no delete mode. `init` does not change a schema file that exists.

Then edit the schema files: remove the columns that are not configuration, and add filters, layouts, relationships and delete modes. Export again, and commit `schema` and `data` together.

The output of `init` lists, in `lookups`, each lookup whose target table has no schema file. If such a target has a different GUID in a target environment, give that GUID in an overlay.

## The schema file

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/PPDOStudio/ppdo-cli-release/main/schema/reference-data.schema.json
version: 1
table: contoso_item
columns:
  - contoso_code
  - contoso_name
  - contoso_categoryid
  - name: contoso_supplierid
    missingLookup: skip
  - contoso_price
  - transactioncurrencyid
  - name: contoso_notes
    write: create
  - statecode
  - statuscode
filter: contoso_type ne 471100003
delete:
  mode: manifest
relationships:
  - name: contoso_item_tag
    delete:
      mode: mirror
```

The smallest schema file has `version`, `table` and `columns`.

| Property | Meaning | Default |
|---|---|---|
| `version` | Always `1` | required |
| `table` | The logical name. It must be the same as the file name. | required |
| `columns` | The columns to export and import, in the order of the data file. An entry is a logical name, or `name:` with column options. Do not list the primary key: each record has it. | required |
| `match` | The match key. Only the primary key is supported: leave it out. | the primary key |
| `layout` | `table` (one data file for the table) or `record` (one data file for each record) | `table` |
| `filter` | An OData `$filter` expression. The records that it selects are the scope of the table. | all records |
| `fetchXmlFilter` | FetchXML `<filter>` and `<link-entity>` elements, or a full CMT `<fetch>` document. Not together with `filter`. | |
| `write` | `upsert`, or `create`: a seed table. See [Seed tables](#seed-tables). | `upsert` |
| `nullValues` | `clear`: a `null` in the file removes the value in the target. `ignore`: a `null` changes nothing. | `clear` |
| `missingLookup` | `error`: stop the plan when a lookup target is not found. `skip`: leave that column out of the write, with a warning. | `error` |
| `delete.mode` | `off`, `manifest` or `mirror`. See [Deletes](#deletes). | `off` |
| `delete.action` | `delete`, or `deactivate` (only for a table with `statecode`) | `delete` |
| `bypass.plugins` | `none`, `sync`, `async` or `all`: skip custom plug-in logic for the writes of this table | `none` |
| `bypass.steps` | Plug-in step IDs to skip | |
| `bypass.flows` | `true`: do not start cloud flows for the writes of this table | `false` |
| `batchSize` | Records in one bulk request, 1 to 1000 | `--batch-size` (100) |
| `perEnvironment` | `true`: the table can have a data file for each environment. See [Records for one environment](#records-for-one-environment-perenvironment). Not with `layout: record`. | `false` |
| `files.name` | The file name pattern of the files in `data/files/<table>`. See [File and image columns](#file-and-image-columns). | `{$id}.{$column}.{$ext}` |
| `relationships[].name` | The schema name of a many-to-many relationship. Write it in the schema file of one of its two tables only. The other table must also have a schema file, except `role` for a [role link](#roles-of-teams-and-users). | |
| `relationships[].delete.mode` | `off` (only add links), `manifest` or `mirror` | `off` |

Column options, in a `- name: <column>` entry:

| Option | Meaning |
|---|---|
| `write: create` | Write the column only when the import creates the record. Use it for a start value that each environment can change. |
| `nullValues` | `clear` or `ignore` for this column, in place of the value of the table |
| `missingLookup` | `error` or `skip` for this lookup column, in place of the value of the table |
| `file` | The file name pattern of this file or image column, in place of `files.name` |

A table that uses a `bypass` setting needs mode `full` for its writes (see [Safety modes](Safety-Modes)).

Each schema file gives all the rules for its table. No setting is for all tables, and no command option turns on deletes.

The first line of the example gives an editor the JSON schema of the format, so the editor checks the file and completes its properties. `init` and `convert` write that line. The schema also ships with the package, as `schema/reference-data.schema.json`.

After each schema change, export again before the next import. The import stops with `schema_mismatch` when a data file does not agree with its schema file.

## The data files

### One file for each table

`data/tables/<table>.yaml` has a header and the records:

```yaml
table: contoso_item
match:
  - contoso_itemid
columns:
  - contoso_code
  - contoso_name
  - contoso_categoryid
  - contoso_type
  - contoso_price
  - contoso_validfrom
  - contoso_notes
  - statecode
  - statuscode
records:
  - contoso_itemid: 0d3f2c1e-5b7a-4c1d-9e2f-3a4b5c6d7e8f
    contoso_code: ITEM-00042
    contoso_name: Compact Valve 00042
    contoso_categoryid: 4a1b7c2d-8e9f-4a0b-9c1d-2e3f4a5b6c7d # Fasteners
    contoso_type: 471100001 # Premium
    contoso_price: 1845.08
    contoso_validfrom: "2025-05-20"
    contoso_notes: |-
      Line one for item 42.
      Line two: handle with care.
    statecode: 0 # Active
    statuscode: 1 # Active
```

- The header is the schema after its defaults. The import compares it with the schema file.
- Records are sorted by GUID, so a record does not move when a value changes.
- Each column has a line. A column with no value is `null`.
- A choice is its number, and a lookup is the GUID of its target. The label or the name is a comment, which the import ignores.
- A lookup with more than one target table (owner, customer, regarding) is a map: `ownerid: { $table: team, teamid: 0b8e5c5e-3c56-4f0e-9d3a-6a8f4f1d2b11 } # Records Team`.
- A date-only column is `"2025-05-20"`. A date-only column with the behavior UserLocal is a date and time in UTC, for example `"2025-06-30T14:00:00Z"` (1 July in New Zealand). Export such tables again if you exported them with a version before 1.0.0-beta.4.

You can edit a data file by hand. The import reads any valid YAML, and the next export writes the standard form again.

### One file for each record

With `layout: record` in the schema, `data/tables/<table>.yaml` holds only the header, and each record is `data/tables/<table>/<GUID>.yaml`:

```yaml
contoso_templateid: 0d3f2c1e-5b7a-4c1d-9e2f-3a4b5c6d7e8f
contoso_code: WELCOME
contoso_name: Welcome message
contoso_body: |-
  Hello,

  Your account is ready.
contoso_logo: { $file: 0d3f2c1e-5b7a-4c1d-9e2f-3a4b5c6d7e8f.contoso_logo.png }
```

Use `record` for few large records, such as templates and long texts: each changed record is its own file in a pull request. Use `table` for many small records: some thousand files make git slow.

### Many-to-many relationships

`data/relationships/<name>.yaml` lists the links of each record:

```yaml
relationship: contoso_item_tag
from: contoso_item
to: contoso_tag
links:
  - from: 0d3f2c1e-5b7a-4c1d-9e2f-3a4b5c6d7e8f # Compact Valve 00042
    to:
      - 1cb74a92-6a9a-48ba-a9b1-98577681c593 # Fragile
      - 9cef176a-f0bb-464b-a3aa-3fc7d60e688c # Outdoor
```

The import only adds links, unless the relationship has a delete mode.

### The root business unit: an expression

> Available from 1.0.0-beta.6.

Each environment makes its own root business unit, so its GUID is different in each environment. A lookup to it can be the expression `{ $expr: businessunit.root }` in place of a GUID:

```yaml
records:
  - businessunitid: 7f1d2c3b-4a59-4687-9a0b-1c2d3e4f5a6b
    name: Contoso Sales
    parentbusinessunitid: { $expr: businessunit.root }
```

- The import finds the business unit with no parent in the target environment, one time in a run, and uses its GUID.
- You can use it in a data file or an overlay, on a lookup that can point to `businessunit`. An unknown name, other keys, or a lookup to a different table is `data_invalid` (`overlay_invalid` in an overlay).
- The environment must have exactly one business unit with no parent, else `unresolved_lookup`.
- The export never writes an expression: it writes the GUID. Write the expression by hand, and do not export into a folder that has it.

### Roles of teams and users

> Available from 1.0.0-beta.6.

Dataverse makes a copy of each security role in each business unit, and the copy has a different GUID in each environment. The links of `teamroles_association` and `systemuserroles_association` thus keep the **root role**: the role of the root business unit, which has the same GUID in each environment because it comes from the solution.

```yaml
relationship: teamroles_association
from: team
to: role
links:
  - from: 0b8e5c5e-3c56-4f0e-9d3a-6a8f4f1d2b11 # Records Team
    to:
      - 5e8a1f3c-7b2d-4e9a-8c61-0f4d2b7a9e13 # Basic User
```

- The export writes the root role of each link.
- The import links the copy of that root role in the business unit of the team or user. When the run creates the team, its business unit, or moves the team, the import finds the copy after the creates.
- No schema file for `role` is necessary. The import never writes a role.
- A role that the environment does not have, or a business unit with no copy of the role, is `unresolved_lookup`.
- A delete mode compares the copies, so `mirror` and the deletion log work as for other links.
- A file that has the GUID of a copy also works: the import uses its root role. If you exported role links with a version before 1.0.0-beta.6, export them again.

### File and image columns

List a file or image column in `columns` like each other column. The export saves the bytes in `data/files/<table>/`, by default as `<GUID>.<column>.<ext>`, and the record names the file:

```yaml
contoso_attachment: { $file: 0d3f2c1e-5b7a-4c1d-9e2f-3a4b5c6d7e8f.contoso_attachment.pdf, name: Getting started.pdf }
```

- To change a file, replace the bytes in `data/files/<table>` under the same name. The next import uploads it.
- The attachment of a note or an email (`annotation.documentbody`, `activitymimeattachment.body`) is also a file in `data/files`, not base64 text in the YAML.
- A file can have at most 40 MB. The export warns above 10 MB, because git keeps each version.

A file name pattern sets the path of each file: `files.name` for the table, or `file` for one column.

```yaml
files:
  name: "{objectid.name}/{$filename}"
```

| Token | Value |
|---|---|
| `{$id}` | The GUID of the record |
| `{$column}` | The logical name of the column |
| `{$filename}` | The file name in Dataverse. An image has none. |
| `{$stem}`, `{$ext}` | That file name without its extension, and the extension |
| `{<column>}` | The value of a column of the schema |
| `{<lookup column>.name}` | The name of the target of a lookup column of the schema |

A `/` makes a folder. The paths must be unique in the table, or the export stops with `file_name_conflict`: include `{$id}` to be safe. Only the export uses the pattern. The import reads the path that the record gives.

## Export

```
ppdo-cli dv data export MySolution/reference-data --env dev
```

Change the records in the development environment, export, review `git diff`, and commit.

- `--only contoso_item,contoso_item_tag` exports only those tables and relationships. The other files stay as they are.
- `--check` writes nothing. It exits with code 6 when a file is out of date. Use it in a pipeline to find changes that were made in the environment and not committed.
- Export only from the source environment. An export from a target environment replaces the values of the source with the values of that target. Use overlays for differences.

The output has, for each table, the counts `records`, `added`, `changed`, `removed` and `logged`, and `written`, which is `true` when a file of the table changed.

## Import

Look at the plan first, then apply it:

```
ppdo-cli dv data import MySolution/reference-data --env test --check
ppdo-cli dv data import MySolution/reference-data --env test
```

`--check` shows the plan and writes nothing, so it works in a `read-only` group. It exits with code 6 when the plan has a create, an update or a link. The output has a `summary`, and for each table the counts and a `changes` list:

```json
{
  "folder": "MySolution/reference-data",
  "overlay": null,
  "checked_only": true,
  "summary": { "create": 1, "update": 1, "link": 0, "kept": 0, "unchanged": 4998, "unmanaged": 2, "skipped": 0, "failed": 0 },
  "tables": [
    {
      "table": "contoso_item", "create": 1, "update": 1, "kept": 0, "unchanged": 4998, "unmanaged": 2, "skipped": 0, "failed": 0,
      "changes": [
        { "action": "create", "key": { "contoso_itemid": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d" }, "name": "Alpine Module 05001" },
        { "action": "update", "key": { "contoso_itemid": "0d3f2c1e-5b7a-4c1d-9e2f-3a4b5c6d7e8f" }, "name": "Compact Valve 00042",
          "id": "0d3f2c1e-5b7a-4c1d-9e2f-3a4b5c6d7e8f", "columns": { "contoso_price": { "from": 1845.08, "to": 199.5 } } }
      ]
    }
  ],
  "relationships": [],
  "failures": [],
  "warnings": []
}
```

- `unmanaged` records are in the scope in the environment and not in the data file. They are not an error. Only `dv data delete` with the mode `mirror` deletes them.
- Each `changes` list shows 100 entries by default. `--limit <n>` or `--all` changes that. The counts are always complete.
- The import creates records first, in the order that their lookups need, then updates, then files, then links.
- Only changed records get a request. Unchanged records keep their `modifiedon`, and run no plug-ins or flows.
- The import needs mode `read-write`. It needs `full` when it uses a bypass (`bypass` in a schema file, `--bypass-plugins` or `--bypass-step`).
- Run the import after the solution import, so that the tables and columns exist. A new or changed table can need some minutes before it accepts bulk requests: the import waits and tries again.
- Do not run two imports into one environment at the same time.

With `--environment-name <name>`, the output also has `environment`: the name, the overlay that the import used (or `null`), and the data files of the [environment](#records-for-one-environment-perenvironment).

### Seed tables

A table with `write: create` is a seed table: the import creates each missing record, and never changes a record that exists. Use it for start values that each environment then changes.

- A record that exists and is different from the file is in `changes` as `kept`, with its differences in `columns`, and in the count `kept`. The import does not write it, and `--check` does not exit with code 6 for it.
- `--write-upsert` imports each seed table as `write: upsert` for one run, so the import also updates those records. With `--only`, only the tables of the list. A column with `write: create` stays create-only.
- Do not give a seed table the delete mode `mirror`: the import warns.

### A value of `null`

| Case | `nullValues: clear` (default) | `nullValues: ignore` |
|---|---|---|
| The file has `null`, the target has a value | The import removes the value | Nothing. The table entry counts it in `nulls_ignored`. |
| A new record, the file has `null` | The record gets no value | Dataverse gives its default value |

To keep a value that an environment sets itself, use `nullValues: ignore`, `write: create` for the column, or an overlay value, or leave the column out of the schema.

### When records fail

A record that Dataverse refuses goes to `failures`, with its status, code and message. Records that depend on a failed record are not sent. The import then stops and exits with code 1 (`rows_failed`). With `--continue-on-error` it goes on with each record that does not depend on a failed record, and also exits with code 1.

Correct the data and run the same import again. It sends only what remains.

## Values for one environment: overlays

`data/overlays/<name>/tables/<table>.yaml` holds only the values that differ in one environment. `<name>` starts with a letter or a digit, then has letters, digits, `_` and `-`, so it can be the name of a pipeline environment, for example `Contoso_Test`. Give it with the same case. Two names that differ only in case are refused. It has no tie to the ppdo-cli environment names, and one overlay can serve several environments.

```yaml
table: contoso_item
overlay: production
records:
  - contoso_itemid: 0d3f2c1e-5b7a-4c1d-9e2f-3a4b5c6d7e8f # Compact Valve 00042
    transactioncurrencyid: 5a4b3c2d-1e0f-4a9b-8c7d-6e5f4a3b2c1d # NZD in production
    contoso_price: 1999
```

```
ppdo-cli dv data import MySolution/reference-data --env prod --overlay production --check
```

- An overlay names a record by its GUID and replaces the listed columns of that record. Then the import makes its plan from the result.
- When the folder has an overlay, each import needs `--overlay <name>`, `--no-overlay` or `--environment-name <name>`. Without one, it stops with `overlay_required`. This prevents a production import that writes development values because an option was missing.
- `--environment-name <name>` uses the overlay `<name>` when it exists, and the base when it does not. It is the option for a pipeline that runs the same step in each environment (see [Records for one environment](#records-for-one-environment-perenvironment)).
- An overlay cannot add or delete records, and it has no relationship files and no file values. For records that are different in an environment, use `perEnvironment`.
- Overlays are in source control: do not put secrets in them.
- The export always writes the base and never changes an overlay.

## Records for one environment: perEnvironment

> Available from 1.0.0-beta.6.

Some tables have different records in each environment, for example queues, with more queues in production. Give such a table `perEnvironment: true` in its schema file. Then it can have a data file for each environment beside its default file:

```
data/tables/
  queue.yaml                  the default file: the export writes it, and it must exist
  queue.Contoso_Test.yaml     all the records of Contoso_Test
  queue.Contoso_Prod.yaml     all the records of Contoso_Prod
```

```
ppdo-cli dv data import MySolution/reference-data --env prod --environment-name Contoso_Prod --check
```

- `--environment-name <name>` on `import` and `delete` selects `data/tables/<table>.<name>.yaml` for each table with `perEnvironment`, and the default file when that file does not exist. The import never reads the files of other environments.
- On `import`, the same name also selects the overlay `<name>` when it exists, and it applies on top of the selected file. A name with no overlay and no file is not an error: the import uses the base.
- `--environment-name` cannot be used with `--overlay` or `--no-overlay`: it selects the overlay itself.
- An environment file has the same format as the default file and holds all the records of that environment. One GUID can be in several files.
- The export writes only the default file, and keeps each environment file as it is. You write the environment files.
- The relationship files are for all environments. A link whose record is not in the selected file is skipped.
- The delete modes use the selected file: with `mirror`, a record in the scope that is not in the file of the environment is deleted. The deletion log is one for each table.
- A file `<table>.<name>.yaml` of a table without `perEnvironment` gives a warning. A table with `perEnvironment` and no default file is `data_invalid`.
- Use one name for the overlays, the environment files and the pipeline environments, for example `--environment-name $(Environment.Name)` in a deployment job of Azure Pipelines.

## Deletes

The import never deletes a record and never removes a link. When the delete modes give such work, the plan of the import has a warning that tells you to run `dv data delete`.

Each table, and each relationship, has a delete mode in its schema file:

| `delete.mode` | The export | `dv data delete` deletes |
|---|---|---|
| `off` (default) | Removes a deleted record from the data file | Nothing |
| `manifest` | Also adds the record to the deletion log | Each record of the deletion log |
| `mirror` | The same as `manifest` | Each record of the deletion log, and each record in the scope of the target that is not in the data file |

### The deletion log

In a table with the mode `manifest` or `mirror`, the export keeps each record that was deleted in the source environment in `data/.deleted/tables/<table>.yaml`:

```yaml
table: contoso_item
records:
  - id: 8c7b6a59-4837-4261-9f0e-dcba98765432
    name: Rapid Sensor 00043
    deleted: "2026-11-16"
```

A relationship with a delete mode has `data/.deleted/relationships/<name>.yaml`, with the two GUIDs of each removed link and the date.

- The log only grows. The export adds entries, and nothing changes or removes one. Git keeps the history.
- A delete is by GUID only. A record in the target with the same code and a different GUID is not deleted.
- A record that comes back with the same GUID is in the data file again. The data file wins: the record is not deleted, and its log entry stays.
- A record that still exists in the source and is no longer in the scope (the filter or a value changed) is not logged. The export removes it from the data file, with a warning.
- So that each environment gets each delete, delete the record in the development environment, export, and merge.

### Run the delete

List the deletes first, then delete:

```
ppdo-cli dv data delete MySolution/reference-data --env test --check
ppdo-cli dv data delete MySolution/reference-data --env test
```

- `--check` lists each delete, deactivate and link removal with its GUID, name and reason (`manifest` or `mirror`), and writes nothing. It exits with code 6 when there is one.
- Without `--check`, the command lists the deletes on stderr and waits for a person to type `delete`. With a different answer it exits with code 7 and deletes nothing.
- With no person at a terminal, the command exits with code 7, unless you pass `--yes`. `--yes` is for a pipeline, after a review of `--check`.
- A record delete or a link removal needs mode `full`. The command stops with exit code 7 before the first write when the mode is lower.
- `delete.action: deactivate` deactivates the record instead: mode `read-write` is sufficient. Use it for records that business records point to.
- A delete that Dataverse refuses (for example, a record that is in use) does not stop the other deletes. It is in `failures`, and the exit code is 1. Because the log never changes, each later run tries it again.
- `--delete-log-file <file>` writes each record that this run deleted or deactivated, and each link that it removed, to a JSON file. The file has `folder`, `environment`, `time`, `records` and `links`.
- The delete never reads an overlay: it needs no `--overlay`. For a table with `perEnvironment`, give the same `--environment-name` as the import.

There is no delete maximum. With `mirror`, an empty or incomplete data file deletes each record in the scope. Always read `--check` first.

`statecode` and `statuscode` are ordinary columns. The import deactivates or activates a record when the data file gives a different state from the target. That is an update, not a delete.

## Progress and log files

`export`, `import` and `delete` can take minutes for a large folder.

- `--verbose` (`-v`) writes a line on stderr for each step as it occurs, and the requests. stdout stays the JSON result only.
- `--log-file <file>` writes the progress, each retry, each failure, the result and the error to a file. It works with or without `--verbose`. Keep the file as a pipeline artifact.

## Moving from the Configuration Migration Tool

`dv data convert` makes a `reference-data` folder from the CMT files:

```
ppdo-cli dv data convert MySolution/ReferenceData MySolution/reference-data --env dev
```

- The source is a `data.xml`, a folder that has `data.xml` or `Extracted/data.xml`, or a `.zip` from `pac data export` or the CMT.
- The CMT schema is `--cmt-schema <file>`. Without it, ppdo-cli uses `data_schema.xml` next to `data.xml`, or `schema.xml` in the source folder.
- `convert` reads the metadata of the environment, so use the environment that the CMT files came from. It sends reads only: a `read-only` group works. It exits with code 4 when the environment does not have a table, column or relationship of the CMT schema.
- It leaves out, with a warning, each column that cannot be written and each relationship to a table that is not in the CMT schema.
- Each schema file gets `nullValues: ignore` and no delete mode. Thus the import, like the CMT import, never removes a value or a record.
- It stops with exit code 6 when the target folder has files. `--force` replaces them.

Then:

1. `ppdo-cli dv data export MySolution/reference-data --env dev --check`. Exit code 6 is usual here: the export adds labels and `null` lines.
2. Export without `--check`, and review the diff.
3. `ppdo-cli dv data import MySolution/reference-data --env test --check`. The plan should have few changes.
4. Keep the CMT folder until the pipeline imports the new format. Do not let the two imports write the same tables.
5. Later, add delete modes and overlays, and remove `nullValues: ignore` when the plan shows that the `null` updates are wanted.

## In a pipeline

Run the import as an app, after the solution import (see [Running in pipelines](Running-in-Pipelines)). The delete is a separate step with `--yes` and mode `full`:

```yaml
steps:
  - script: >
      ppdo-cli dv data import MySolution/reference-data
      --env https://contoso-uat.crm.dynamics.com
      --tenant contoso.onmicrosoft.com
      --client-id $(clientId)
      --mode read-write
      --environment-name UAT
      --log-file $(Build.ArtifactStagingDirectory)/reference-data.log
    displayName: Import configuration data into UAT
    env:
      PPDEVOPS_CLIENT_SECRET: $(clientSecret)

  - script: >
      ppdo-cli dv data delete MySolution/reference-data
      --env https://contoso-uat.crm.dynamics.com
      --tenant contoso.onmicrosoft.com
      --client-id $(clientId)
      --mode full
      --environment-name UAT
      --yes
      --delete-log-file $(Build.ArtifactStagingDirectory)/deleted.json
    displayName: Delete configuration data in UAT
    env:
      PPDEVOPS_CLIENT_SECRET: $(clientSecret)
```

- `--environment-name UAT` uses the overlay `UAT` and the files `<table>.UAT.yaml` when they exist. In place of it, use `--overlay <name>` for an overlay only, or leave both out when the folder has no overlays and no table with `perEnvironment`.
- No person can confirm in a pipeline. Run `dv data delete --check` in the pull request or in an earlier stage, so that a person sees what the pipeline will delete.
- In a pull request build, `dv data export <folder> --check` against the development environment fails the step when the files are out of date.
- Each command exits with a code other than 0 when it did not do all of its work, so the step fails.

## Errors

An error of `dv data` has a `code`, in the same JSON error on stderr as each other error (see [Output and errors](Output-and-Errors#errors)).

| Exit code | `code` | When | What to do |
|---|---|---|---|
| 1 | `rows_failed` | Records failed. See `failures` in the output. | Correct the data or the target, and run again |
| 1 | `unresolved_lookup` | A lookup target is not in the target environment, the environment does not have exactly one root business unit for `businessunit.root`, or a role has no copy in the business unit. No write was sent. | Import the target table too, give the GUID of that environment in an overlay, or set `missingLookup: skip` |
| 1 | `schema_mismatch` | A data file does not agree with its schema file | Export again from the source, commit, then import |
| 2 | `schema_invalid` | A schema file is not valid, or is missing | Correct it. `init` makes a first file. |
| 2 | `data_invalid` | A data file or a deletion log is not valid | Correct the file, or export again |
| 2 | `overlay_required`, `overlay_not_found`, `overlay_invalid` | See [overlays](#values-for-one-environment-overlays) | Pass `--overlay <name>`, `--no-overlay` or `--environment-name <name>`, or correct the overlay file |
| 2 | (usage error) | `--environment-name` together with `--overlay` or `--no-overlay` | Give only `--environment-name` |
| 2 | `file_missing`, `file_too_large` | A file that a record names is not in `data/files/<table>`, or is larger than 40 MB | Export again, or add the file |
| 2 | `file_name_conflict` | A file name pattern gives one path to two files | Add `{$id}` to the pattern |
| 2 | `cmt_schema_missing` | `convert` found no CMT schema | Pass `--cmt-schema` |
| 4 | `not_found` | The environment does not have a table, column or relationship of the schema | Import the solution first, or correct the schema |
| 6 | `out_of_date`, `changes_pending` | `--check` found a difference | Run again without `--check` |
| 6 | `folder_not_empty` | The target folder of `convert` has files | Pass `--force` |
| 7 | `blocked` | The plan needs mode `full`, or `dv data delete` has no confirmation | Use a `full` group. Confirm, or pass `--yes` after a review of `--check`. |

The other exit codes are the usual ones: see [Output and errors](Output-and-Errors#exit-codes).

## Related

- [Dataverse: data](Dataverse-Data-Commands#dv-data) for every option
- [AI agents and skills](AI-Agents-and-Skills) for the `ppdo-cli-data` skill, which has the full rules of the file formats
- [Solutions in source control](Solutions-in-Source-Control) to keep the solution itself in git
- [Running in pipelines](Running-in-Pipelines) to run commands as an app
