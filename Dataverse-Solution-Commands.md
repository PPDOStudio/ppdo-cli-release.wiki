# Dataverse: solutions

Inspect, create, change, export and import solutions; keep them in source control without pac; and look at components, layers and dependencies. For step-by-step use, see [Moving solutions between environments](Moving-Solutions-Between-Environments) and [Solutions in source control](Solutions-in-Source-Control).

Every command also takes the [global options](Command-Reference#global-options). The **class** says what a command may do: see [Command reference](Command-Reference#command-classes).

| Command | Class | What it does |
|---|---|---|
| [`dv solution add-component`](#dv-solution-add-component) | W | Add a component to an unmanaged solution |
| [`dv solution clone`](#dv-solution-clone) | R | Export a solution into a new source project (like pac solution clone) |
| [`dv solution components`](#dv-solution-components) | R | Components in a solution |
| [`dv solution create`](#dv-solution-create) | W | Create an unmanaged solution |
| [`dv solution dependencies`](#dv-solution-dependencies) | R | Missing dependencies, or what blocks uninstalling |
| [`dv solution export`](#dv-solution-export) | R | Export a solution to a .zip (async, waits for the file) |
| [`dv solution get`](#dv-solution-get) | R | One solution's details and version |
| [`dv solution history`](#dv-solution-history) | R | Past imports, upgrades, exports and uninstalls, newest first |
| [`dv solution import`](#dv-solution-import) | W | Import a solution .zip (async) |
| [`dv solution import-results`](#dv-solution-import-results) | R | Why an import failed: the per-component results of an import job |
| [`dv solution list`](#dv-solution-list) | R | List visible solutions |
| [`dv solution pack`](#dv-solution-pack) | L | Pack a source folder into a solution .zip (no pac needed) |
| [`dv solution patch`](#dv-solution-patch) | W | Create a patch of an unmanaged solution (CloneAsPatch) |
| [`dv solution promote`](#dv-solution-promote) | D | Apply a staged upgrade: replace a solution with its `_Upgrade` holding solution |
| [`dv solution publish`](#dv-solution-publish) | W | Publish customizations |
| [`dv solution remove-component`](#dv-solution-remove-component) | W | Remove a component from a solution (the component itself stays) |
| [`dv solution sync`](#dv-solution-sync) | R | Re-export a solution into its source folder (like pac solution sync) |
| [`dv solution unpack`](#dv-solution-unpack) | L | Unpack a solution .zip into a source folder (no pac needed) |
| [`dv solution update`](#dv-solution-update) | W | Change a solution's version, display name or description |
| [`dv publisher create`](#dv-publisher-create) | W | Create a publisher |
| [`dv publisher list`](#dv-publisher-list) | R | Publishers with their prefixes |
| [`dv component customizable`](#dv-component-customizable) | R | Whether a component can be customised |
| [`dv component dependencies`](#dv-component-dependencies) | R | What a component requires, what depends on it, or what blocks deleting it |
| [`dv component layers`](#dv-component-layers) | R | The layers on a component, bottom to top, and what each one changes |
| [`dv component names`](#dv-component-names) | R | Names for many components, with the material for their keys |
| [`dv component remove-active`](#dv-component-remove-active) | D | Remove a component's unmanaged (Active) layer, going back to the managed one |
| [`dv component unpublished`](#dv-component-unpublished) | R | Whether a component has unpublished changes, and which properties |
| [`dv dependency list`](#dv-dependency-list) | R | Dependency rows for solutions or one component, read from the dependencies table |

## dv solution

### dv solution add-component

Add a component to an unmanaged solution.

**Class:** W (Write)

```text
ppdo-cli dv solution add-component [options] <uniquename> <type> <component>
```

add a component to an unmanaged solution

`<type>`: table, column (`<table>`.`<column>`), choice, relationship, role, view, form, process, webresource, sitemap, app, assembly, step, canvas-app, envvar, connref, email-template, or a component type number. `<component>` is an id, or a name for every type except view, form, relationship and email-template.

A table goes in with all its subcomponents unless one of these is given:

```text
--shell              include as shell only: no table metadata, no columns, forms or views
--no-subcomponents   the table's metadata without its columns, forms and views
```

Adding a table that's already in the solution changes how it's included, except a table with all its subcomponents: remove that one first.

| Argument | Description |
|---|---|
| `uniquename` | Solution unique name |
| `type` |  |
| `component` | Id or name |

| Option | Description |
|---|---|
| `--shell` | Tables only: include as shell only (behavior 2) |
| `--no-subcomponents` | Tables only: include the table's metadata but no subcomponents (behavior 1) |
| `--with-required` | Also add the components it requires |

### dv solution clone

Export a solution into a new source project (like pac solution clone).

**Class:** R (Read)

```text
ppdo-cli dv solution clone [options] <uniquename>
```

| Option | Description |
|---|---|
| `--folder <folder>` | Default ./`<uniquename>`; must be empty or new |
| `--package-type <type>` | Default both (choices: "unmanaged", "managed", "both", default: "both") |
| `--no-project` | No .cdsproj; unpack into the folder itself |
| `--async` | Export with async jobs (for very large solutions) |
| `--max-wait <minutes>` | How long to wait for an async export (default 60) (default: 60) |
| `--map <map.xml>` | A mapping file: files it maps are not written (the build owns them) |

### dv solution components

Components in a solution.

**Class:** R (Read)

```text
ppdo-cli dv solution components [options] <uniquename>
```

| Option | Description |
|---|---|
| `--type <componenttype>` | E.g. 1 = table, 61 = web resource |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv solution create

Create an unmanaged solution.

**Class:** W (Write)

```text
ppdo-cli dv solution create [options] <uniquename>
```

| Option | Description |
|---|---|
| `--publisher <prefix\|uniquename>` |  |
| `--version <x.y.z.w>` | Default 1.0.0.0 (default: "1.0.0.0") |
| `--display-name <text>` | Default: the unique name |
| `--description <text>` |  |

### dv solution dependencies

Missing dependencies, or what blocks uninstalling.

**Class:** R (Read)

```text
ppdo-cli dv solution dependencies [options] <uniquename>
```

| Option | Description |
|---|---|
| `--for-uninstall` | What depends on this solution |

### dv solution export

Export a solution to a .zip (async, waits for the file).

**Class:** R (Read)

```text
ppdo-cli dv solution export [options] <uniquename>
```

export a solution to a .zip (async, waits for the file)

`--both` exports it unmanaged to `<file.zip>` and managed to `<file>``_managed.zip.` `--unpack` unpacks it into a source folder in pac's layout (as dv solution unpack does; no pac needed); without `--save` the zips are temporary. For a folder made before, dv solution sync is shorter.

| Option | Description |
|---|---|
| `--managed` | Export as managed |
| `--both` | Export unmanaged and managed |
| `--save <file.zip>` | Where to write the zip (required without `--unpack`) |
| `--unpack <folder>` | Unpack into this source folder |
| `--allow-delete` | With `--unpack`: delete files for components no longer in the solution |

### dv solution get

One solution's details and version.

**Class:** R (Read)

```text
ppdo-cli dv solution get [options] <uniquename>
```

### dv solution history

Past imports, upgrades, exports and uninstalls, newest first.

**Class:** R (Read)

```text
ppdo-cli dv solution history [options] [uniquename]
```

| Argument | Description |
|---|---|
| `uniquename` | Only this solution |

| Option | Description |
|---|---|
| `--state <failed\|succeeded>` |  |
| `--operation <import\|uninstall\|export\|publish\|publish-all>` | Only this kind of operation |
| `--since <when>` | 30m, 12h, 7d, 2w or a date |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv solution import

Import a solution .zip (async).

**Class:** W (Write)

```text
ppdo-cli dv solution import [options] [file.zip]
```

Stages the file first and stops on missing dependencies, then starts the import and prints the job id. `--async` polls the job until it finishes. `--settings` applies a deployment-settings JSON (EnvironmentVariables, ConnectionReferences, Workflows) to the staged components. With no file, a folder holding one .cdsproj imports its newest .zip.

Without `--holding` or `--upgrade` an import of a newer managed version is an update: components it no longer has stay. `--upgrade` (StageAndUpgradeAsync) deletes them, with their data; `--holding` stages the upgrade for dv solution promote.

On a new install workflows and flows arrive on or off as the file has them, and plug-in steps arrive off; on an update or upgrade all of them stay as they were. Each `--activate` option turns on one kind after the import and leaves the others alone.

| Option | Description |
|---|---|
| `--path <file.zip>` | The file, as an option |
| `--settings <@settings.json>` | Deployment settings to apply |
| `--overwrite-unmanaged` | Overwrite unmanaged customizations |
| `--activate-plugins` | After the import, turn on its plug-in steps |
| `--activate-workflows` | After the import, turn on its workflows, business rules, actions and process flows |
| `--activate-flows` | After the import, turn on its cloud flows; Workflows in `--settings` names who for each |
| `--publish-changes` | Publish all customizations after the import |
| `--skip-dependency-check` | Don't enforce dependencies flagged as product updates, and don't stop at staging |
| `--skip-lower-version` | Do nothing if the same or a newer version is installed |
| `--holding` | Import as a holding solution (stage for upgrade) |
| `--upgrade` | Upgrade in one step, deleting components the new version no longer has |
| `--async` | Poll the job until it finishes |

### dv solution import-results

Why an import failed: the per-component results of an import job.

**Class:** R (Read)

```text
ppdo-cli dv solution import-results [options] <importjob|solution>
```

`<target>` is an import job id (`import_job_id` from dv solution import) or a solution unique name, which picks that solution's latest import. Returns the failed components with their error text; `--components` adds every component that was processed.

| Option | Description |
|---|---|
| `--components` | Include every component, not just failures |

### dv solution list

List visible solutions.

**Class:** R (Read)

```text
ppdo-cli dv solution list [options]
```

| Option | Description |
|---|---|
| `--unmanaged` | Only unmanaged solutions |
| `--managed` | Only managed solutions |
| `--publisher <prefix>` | Publisher customization prefix |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv solution pack

Pack a source folder into a solution .zip (no pac needed).

**Class:** L (Local)

```text
ppdo-cli dv solution pack [options] <folder>
```

| Option | Description |
|---|---|
| `--save <file.zip>` | The zip to write |
| `--package-type <type>` | Default: the folder's type (unmanaged for both) (choices: "unmanaged", "managed", "both") |
| `--map <map.xml>` | A mapping file: pack these files from where it points |
| `--remap-plugins` | Name plug-in records after the version and key of the .dll packed |
| `--configuration <name>` | With a .cdsproj: the build configuration (default Debug) (default: "Debug") |
| `--no-build` | With a .cdsproj: don't build the references, use their last output |

### dv solution patch

Create a patch of an unmanaged solution (CloneAsPatch).

**Class:** W (Write)

```text
ppdo-cli dv solution patch [options] <parent>
```

create a patch of an unmanaged solution (CloneAsPatch)

The version must keep the parent's major.minor and be higher; by default the next build number after the parent and its existing patches (1.2.3.0 -&gt; 1.2.4.0).

| Argument | Description |
|---|---|
| `parent` | Parent solution unique name |

| Option | Description |
|---|---|
| `--version <x.y.z.w>` |  |
| `--display-name <text>` | Default: '`<parent display name>` patch' |

### dv solution promote

Apply a staged upgrade: replace a solution with its `_Upgrade` holding solution.

**Class:** D (Delete)

```text
ppdo-cli dv solution promote [options] <uniquename>
```

apply a staged upgrade: replace a solution with its `_Upgrade` holding solution

The second step after dv solution import `--holding` (DeleteAndPromoteAsync). Components no longer in the new version are deleted, with their data, so it needs a full group.

| Argument | Description |
|---|---|
| `uniquename` | The base solution (not the `_Upgrade` one) |

| Option | Description |
|---|---|
| `--async` | Poll the job until it finishes |

### dv solution publish

Publish customizations.

**Class:** W (Write)

```text
ppdo-cli dv solution publish [options]
```

| Option | Description |
|---|---|
| `--all` | Publish all customizations |
| `--entity <logical name>` | Publish one table (repeatable) |

### dv solution remove-component

Remove a component from a solution (the component itself stays).

**Class:** W (Write)

```text
ppdo-cli dv solution remove-component [options] <uniquename> <type> <component>
```

| Argument | Description |
|---|---|
| `uniquename` | Solution unique name |
| `type` |  |
| `component` | Id or name |

### dv solution sync

Re-export a solution into its source folder (like pac solution sync).

**Class:** R (Read)

```text
ppdo-cli dv solution sync [options] [folder]
```

| Argument | Description |
|---|---|
| `folder` | Default . (default: ".") |

| Option | Description |
|---|---|
| `--package-type <type>` | Default both (choices: "unmanaged", "managed", "both", default: "both") |
| `--keep-stale` | Don't delete files of removed components |
| `--check` | Write nothing; exit 6 if the folder differs |
| `--async` | Export with async jobs (for very large solutions) |
| `--max-wait <minutes>` | How long to wait for an async export (default 60) (default: 60) |
| `--map <map.xml>` | A mapping file: files it maps are not written (the build owns them) |

### dv solution unpack

Unpack a solution .zip into a source folder (no pac needed).

**Class:** L (Local)

```text
ppdo-cli dv solution unpack [options] <file.zip>
```

| Option | Description |
|---|---|
| `--folder <folder>` | The source folder to write |
| `--package-type <type>` | Default: what the zip is (choices: "unmanaged", "managed", "both") |
| `--managed-zip <file.zip>` | With both: the managed zip (default `<file>``_managed.zip`) |
| `--allow-delete` | Delete files no longer in the solution |
| `--check` | Write nothing; exit 6 if the folder differs |
| `--map <map.xml>` | A mapping file: files it maps are not written (the build owns them) |

### dv solution update

Change a solution's version, display name or description.

**Class:** W (Write)

```text
ppdo-cli dv solution update [options] <uniquename>
```

change a solution's version, display name or description

`--bump` increases one part of the version and sets the parts after it to 0.

| Option | Description |
|---|---|
| `--version <x.y.z.w>` |  |
| `--bump <major\|minor\|build\|revision>` |  |
| `--display-name <text>` |  |
| `--description <text>` |  |

## dv publisher

### dv publisher create

Create a publisher.

**Class:** W (Write)

```text
ppdo-cli dv publisher create [options] <prefix>
```

| Argument | Description |
|---|---|
| `prefix` | Customization prefix: 2-8 lower-case letters or digits, starting with a letter |

| Option | Description |
|---|---|
| `--name <uniquename>` |  |
| `--display-name <text>` | Default: the unique name |
| `--option-prefix <10000-99999>` | Choice value prefix; default derived from the prefix |

### dv publisher list

Publishers with their prefixes.

**Class:** R (Read)

```text
ppdo-cli dv publisher list [options]
```

| Option | Description |
|---|---|
| `--name <pattern>` | Unique name; `*` is a wildcard |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

## dv component

### dv component customizable

Whether a component can be customised.

**Class:** R (Read)

```text
ppdo-cli dv component customizable [options] <type> <component>
```

whether a component can be customised

`<type>` and `<component>` as for dv solution add-component: a type name (table, column, form, view, webresource, process, role, step, envvar, connref, ...) or number, and an id or, for most types, a name (a column is `<table>`.`<column>`).

| Argument | Description |
|---|---|
| `type` |  |
| `component` | Id or name |

### dv component dependencies

What a component requires, what depends on it, or what blocks deleting it.

**Class:** R (Read)

```text
ppdo-cli dv component dependencies [options] <type> <component>
```

what a component requires, what depends on it, or what blocks deleting it

`<type>` and `<component>` as for dv solution add-component: a type name (table, column, form, view, webresource, process, role, step, envvar, connref, ...) or number, and an id or, for most types, a name (a column is `<table>`.`<column>`).

| Argument | Description |
|---|---|
| `type` |  |
| `component` | Id or name |

| Option | Description |
|---|---|
| `--dependents` | What depends on the component |
| `--blocking-delete` | What stops the component being deleted |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv component layers

The layers on a component, bottom to top, and what each one changes.

**Class:** R (Read)

```text
ppdo-cli dv component layers [options] <type> <component>
```

the layers on a component, bottom to top, and what each one changes

`<type>` and `<component>` as for dv solution add-component: a type name (table, column, form, view, webresource, process, role, step, envvar, connref, ...) or number, and an id or, for most types, a name (a column is `<table>`.`<column>`).

The top layer wins. 'Active' is the unmanaged layer; `--values` adds what each layer sets.

| Argument | Description |
|---|---|
| `type` |  |
| `component` | Id or name |

| Option | Description |
|---|---|
| `--values` | Include the value each layer sets for each property |

### dv component names

Names for many components, with the material for their keys.

**Class:** R (Read)

```text
ppdo-cli dv component names [options] [type] [component]
```

names for many components, with the material for their keys

`<type>` `<component>` names one; `--file` names every component in an NDJSON file (or - for stdin): lines of {"type", "id", "`parent_id`"}, solutioncomponents rows, or dv dependency list rows (both sides). .gz files are read as gzip. Each component gets `name_status` resolved, not-found or type-unsupported, its name, logical and schema name, and its parent table (columns, keys, forms, views, ...) or column (local choices).

| Argument | Description |
|---|---|
| `type` |  |
| `component` | Id or name |

| Option | Description |
|---|---|
| `--file <file.ndjson\|->` | Components to name, one JSON object per line |
| `--save <file>` | Write the rows to a file as NDJSON (gzip if it ends .gz); stdout gets a summary |

### dv component remove-active

Remove a component's unmanaged (Active) layer, going back to the managed one.

**Class:** D (Delete)

```text
ppdo-cli dv component remove-active [options] <type> <component>
```

remove a component's unmanaged (Active) layer, going back to the managed one

RemoveActiveCustomization. Unmanaged changes to the component are lost. `<type>` and `<component>` as for dv solution add-component: a type name (table, column, form, view, webresource, process, role, step, envvar, connref, ...) or number, and an id or, for most types, a name (a column is `<table>`.`<column>`).

| Argument | Description |
|---|---|
| `type` |  |
| `component` | Id or name |

### dv component unpublished

Whether a component has unpublished changes, and which properties.

**Class:** R (Read)

```text
ppdo-cli dv component unpublished [options] <type> <component>
```

whether a component has unpublished changes, and which properties

For forms, views, web resources and apps. `--show` includes the draft values.

| Argument | Description |
|---|---|
| `type` |  |
| `component` | Id or name |

| Option | Description |
|---|---|
| `--show` | Include the unpublished values of the changed properties |

## dv dependency

### dv dependency list

Dependency rows for solutions or one component, read from the dependencies table.

**Class:** R (Read)

```text
ppdo-cli dv dependency list [options]
```

dependency rows for solutions or one component, read from the dependencies table

`--solution`: rows where either side is a component of the solutions. A table included with all its subcomponents counts with its columns, keys, relationships, local choices, forms and views. A managed solution also brings the rows whose base solution it is. Each row's `found_by` says how it was found: membership, base-solution or component. `--required <type>` `<component>`: rows where it is the required component (what depends on it). `--dependent <type>` `<component>`: rows where it is the dependent component (what it requires). `<type>` and `<component>` as for dv solution add-component. `--type` n keeps rows whose component at the other end has type n. Each row has both sides' type, id, parent id, and base and top (winning layer) solution.

| Option | Description |
|---|---|
| `--solution <a,b>` | Solution unique names |
| `--required <type> <component>` | Rows where this component is required |
| `--dependent <type> <component>` | Rows where this component is the dependent |
| `--type <n>` | Only rows whose component at the other end has this type |
| `--include-system` | Allow `--all` with no filter (a bare environment has about 200,000 rows) |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |
| `--save <file>` | Write the rows to a file as NDJSON (gzip if it ends .gz); stdout gets a summary |

<!-- Generated from `ppdo-cli --help` (version 1.0.0-beta.0). Regenerate instead of editing the command sections by hand. -->
