# Dataverse: views, forms and web resources

Edit views and forms as XML files, and push web resources from files.

Every command also takes the [global options](Command-Reference#global-options). The **class** says what a command may do: see [Command reference](Command-Reference#command-classes).

| Command | Class | What it does |
|---|---|---|
| [`dv view create`](#dv-view-create) | W | Create a public view (empty, a copy, or from XML files), then publish |
| [`dv view get`](#dv-view-get) | R | A view's columns, sort and filter; `--save-``*` write its XML to edit |
| [`dv view list`](#dv-view-list) | R | A table's views |
| [`dv view update`](#dv-view-update) | W | Change a view's name or description, or replace its XML, then publish |
| [`dv form create`](#dv-form-create) | W | Create a form (empty, or a copy), then publish |
| [`dv form get`](#dv-form-get) | R | A form's tabs, sections and fields; `--save` writes its form XML to edit |
| [`dv form list`](#dv-form-list) | R | A table's forms |
| [`dv form update`](#dv-form-update) | W | Change a form's details or state, or replace its form XML, then publish |
| [`dv webresource get`](#dv-webresource-get) | R | A web resource and its content (the draft, if there is one) |
| [`dv webresource list`](#dv-webresource-list) | R | Web resources (hidden system ones only with `--hidden`) |
| [`dv webresource push`](#dv-webresource-push) | W | Create or update a web resource from a file, then publish it |

## dv view

### dv view create

Create a public view (empty, a copy, or from XML files), then publish.

**Class:** W (Write)

```text
ppdo-cli dv view create [options] <table>
```

create a public view (empty, a copy, or from XML files), then publish

Empty shows the table's primary name column. `--copy` takes another view's XML; the XML options replace either part. The XML is checked before anything is written.

| Argument | Description |
|---|---|
| `table` | Table logical name |

| Option | Description |
|---|---|
| `--name <name>` |  |
| `--copy <view>` | View to copy (id or name) |
| `--fetchxml <@file>` |  |
| `--layoutxml <@file>` |  |
| `--description <description>` |  |
| `--solution <name>` | Add it to this unmanaged solution |
| `--no-publish` | Leave it unpublished |

### dv view get

A view's columns, sort and filter; `--save-``*` write its XML to edit.

**Class:** R (Read)

```text
ppdo-cli dv view get [options] <view>
```

| Argument | Description |
|---|---|
| `view` | View id or name |

| Option | Description |
|---|---|
| `--table <logical name>` | The table, when the view name isn't unique |
| `--save-fetchxml <file>` |  |
| `--save-layoutxml <file>` |  |

### dv view list

A table's views.

**Class:** R (Read)

```text
ppdo-cli dv view list [options] <table>
```

| Argument | Description |
|---|---|
| `table` | Table logical name |

| Option | Description |
|---|---|
| `--type <type>` |  |
| `--name <pattern>` | View name; `*` is a wildcard |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv view update

Change a view's name or description, or replace its XML, then publish.

**Class:** W (Write)

```text
ppdo-cli dv view update [options] <view>
```

change a view's name or description, or replace its XML, then publish

The XML is checked first: well-formed, layout columns that are in the query, and a query that runs.

| Argument | Description |
|---|---|
| `view` | View id or name |

| Option | Description |
|---|---|
| `--table <logical name>` | The table, when the view name isn't unique |
| `--name <name>` |  |
| `--description <description>` |  |
| `--fetchxml <@file>` |  |
| `--layoutxml <@file>` |  |
| `--no-publish` | Leave the change unpublished |

## dv form

### dv form create

Create a form (empty, or a copy), then publish.

**Class:** W (Write)

```text
ppdo-cli dv form create [options] <table>
```

create a form (empty, or a copy), then publish

Empty is one tab with one section holding the primary name column. `--copy` copies another form's XML (and its type, unless `--type`).

| Argument | Description |
|---|---|
| `table` | Table logical name |

| Option | Description |
|---|---|
| `--name <name>` |  |
| `--type <type>` | Default main, or the copied form's type |
| `--copy <form>` | Form to copy (id or name) |
| `--description <description>` |  |
| `--solution <name>` | Add it to this unmanaged solution |
| `--no-publish` | Leave it unpublished |

### dv form get

A form's tabs, sections and fields; `--save` writes its form XML to edit.

**Class:** R (Read)

```text
ppdo-cli dv form get [options] <form>
```

| Argument | Description |
|---|---|
| `form` | Form id or name |

| Option | Description |
|---|---|
| `--table <logical name>` | The table, when the form name isn't unique |
| `--save <file>` |  |

### dv form list

A table's forms.

**Class:** R (Read)

```text
ppdo-cli dv form list [options] <table>
```

| Argument | Description |
|---|---|
| `table` | Table logical name |

| Option | Description |
|---|---|
| `--type <type>` |  |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv form update

Change a form's details or state, or replace its form XML, then publish.

**Class:** W (Write)

```text
ppdo-cli dv form update [options] <form>
```

change a form's details or state, or replace its form XML, then publish

The form XML is checked first: well-formed, a `<form>` root, unique control ids, and bound fields that exist on the table. Only main forms can be made inactive.

| Argument | Description |
|---|---|
| `form` | Form id or name |

| Option | Description |
|---|---|
| `--table <logical name>` | The table, when the form name isn't unique |
| `--name <name>` |  |
| `--description <description>` |  |
| `--state <state>` |  |
| `--body <@form.xml>` |  |
| `--no-publish` | Leave the change unpublished |

## dv webresource

### dv webresource get

A web resource and its content (the draft, if there is one).

**Class:** R (Read)

```text
ppdo-cli dv webresource get [options] <name>
```

a web resource and its content (the draft, if there is one)

Text content is shown inline; `--save` writes the file (needed for images).

| Argument | Description |
|---|---|
| `name` | Name or id |

| Option | Description |
|---|---|
| `--save <file>` |  |

### dv webresource list

Web resources (hidden system ones only with `--hidden`).

**Class:** R (Read)

```text
ppdo-cli dv webresource list [options]
```

| Option | Description |
|---|---|
| `--solution <name>[,<name>...]` |  |
| `--name <pattern>` | Name; `*` is a wildcard |
| `--type <type>` |  |
| `--hidden` | Include hidden (system) web resources |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv webresource push

Create or update a web resource from a file, then publish it.

**Class:** W (Write)

```text
ppdo-cli dv webresource push [options] <file>
```

create or update a web resource from a file, then publish it

The type comes from the file extension unless `--type`. An unchanged file is skipped. The name needs a publisher prefix, e.g. `contoso_`/scripts/app.js.

| Option | Description |
|---|---|
| `--name <prefix_/path>` |  |
| `--display-name <display_name>` |  |
| `--description <description>` |  |
| `--type <type>` |  |
| `--solution <name>` | Add it to this unmanaged solution |
| `--no-publish` | Leave it unpublished |

<!-- Generated from `ppdo-cli --help` (version 1.0.0-beta.0). Regenerate instead of editing the command sections by hand. -->
