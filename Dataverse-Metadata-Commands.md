# Dataverse: metadata

Read table, column and choice definitions in a compact form, and create tables, columns, choices and keys.

Every command also takes the [global options](Command-Reference#global-options). The **class** says what a command may do: see [Command reference](Command-Reference#command-classes).

| Command | Class | What it does |
|---|---|---|
| [`dv metadata attribute`](#dv-metadata-attribute) | R | One column's definition, with choice options |
| [`dv metadata create choice`](#dv-metadata-create-choice) | W | Create a global choice |
| [`dv metadata create column`](#dv-metadata-create-column) | W | Create a column |
| [`dv metadata create key`](#dv-metadata-create-key) | W | Create an alternate key (its index builds in the background) |
| [`dv metadata create table`](#dv-metadata-create-table) | W | Create a table with its primary name column |
| [`dv metadata get`](#dv-metadata-get) | R | A table's definition (compact by default) |
| [`dv metadata list`](#dv-metadata-list) | R | List tables |
| [`dv metadata optionset`](#dv-metadata-optionset) | R | A global choice and its options |

## dv metadata

### dv metadata attribute

One column's definition, with choice options.

**Class:** R (Read)

```text
ppdo-cli dv metadata attribute [options] <entity> <attribute>
```

| Option | Description |
|---|---|
| `--raw` |  |

### dv metadata create choice

Create a global choice.

**Class:** W (Write)

```text
ppdo-cli dv metadata create choice [options] <name>
```

| Argument | Description |
|---|---|
| `name` | Name with the publisher prefix, e.g. `new_priority` |

| Option | Description |
|---|---|
| `--options <a,b,c>` |  |
| `--display-name <display_name>` | Default: the name |
| `--description <description>` |  |
| `--solution <name>` | Add it to this unmanaged solution |

### dv metadata create column

Create a column.

**Class:** W (Write)

```text
ppdo-cli dv metadata create column [options] <table> <name>
```

create a column

`--type` string\|memo\|int\|decimal\|money\|bool\|datetime\|choice\|lookup. A choice column uses a global choice (`--choice`) or its own options (`--options` a,b,c); a lookup needs `--target <table>`.

| Argument | Description |
|---|---|
| `table` | Table logical name |
| `name` | Schema name with the publisher prefix, e.g. `new_Code` |

| Option | Description |
|---|---|
| `--type <type>` |  |
| `--display-name <display_name>` |  |
| `--description <description>` |  |
| `--required` | Business required |
| `--max-length <n>` | String (default 100) and memo (default 2000) |
| `--precision <n>` | Decimal and money (default 2) |
| `--date-only` | Datetime: date only |
| `--choice <global choice>` | Choice: use this global choice |
| `--options <a,b,c>` | Choice: its own options |
| `--target <table>` | Lookup: the table it points to |
| `--solution <name>` | Add it to this unmanaged solution |

### dv metadata create key

Create an alternate key (its index builds in the background).

**Class:** W (Write)

```text
ppdo-cli dv metadata create key [options] <table> <name>
```

| Argument | Description |
|---|---|
| `table` | Table logical name |
| `name` | Schema name with the publisher prefix, e.g. `new_CodeKey` |

| Option | Description |
|---|---|
| `--columns <a,b>` | Column logical names |
| `--display-name <display_name>` | Default: the name |
| `--wait` | Wait until the index is Active |
| `--solution <name>` | Add it to this unmanaged solution |

### dv metadata create table

Create a table with its primary name column.

**Class:** W (Write)

```text
ppdo-cli dv metadata create table [options] <name>
```

create a table with its primary name column

`<name>` is the schema name with the publisher prefix, e.g. `new_Project.` The primary name column is `<prefix>``_name` unless `--primary-name`. Creating a table can take a minute.

| Option | Description |
|---|---|
| `--display-name <display_name>` |  |
| `--plural <text>` | Plural display name (default: display name + s) |
| `--description <description>` |  |
| `--ownership <user\|organization>` |  |
| `--primary-name <schema name>` |  |
| `--solution <name>` | Add it to this unmanaged solution |

### dv metadata get

A table's definition (compact by default).

**Class:** R (Read)

```text
ppdo-cli dv metadata get [options] <entity>
```

| Argument | Description |
|---|---|
| `entity` | Logical name, e.g. account |

| Option | Description |
|---|---|
| `--attributes` | Include columns |
| `--relationships` | Include relationships |
| `--keys` | Include alternate keys |
| `--raw` | The full EntityDefinitions document |

### dv metadata list

List tables.

**Class:** R (Read)

```text
ppdo-cli dv metadata list [options]
```

| Option | Description |
|---|---|
| `--custom-only` | Only custom tables |
| `--search <text>` | Logical name or display name contains |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv metadata optionset

A global choice and its options.

**Class:** R (Read)

```text
ppdo-cli dv metadata optionset [options] <name>
```

| Option | Description |
|---|---|
| `--raw` |  |

<!-- Generated from `ppdo-cli --help` (version 1.0.0-beta.0). Regenerate instead of editing the command sections by hand. -->
