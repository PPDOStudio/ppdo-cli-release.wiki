# Azure DevOps: work items

Query, read, create and update work items, with comments, reactions, tags, attachments and links.

Every command also takes the [global options](Command-Reference#global-options). The **class** says what a command may do: see [Command reference](Command-Reference#command-classes).

| Command | Class | What it does |
|---|---|---|
| [`ado wi attachments`](#ado-wi-attachments) | R | A work item's attached files; `--save` downloads them |
| [`ado wi comment`](#ado-wi-comment) | W | Add a comment, or edit or delete one of yours |
| [`ado wi comments`](#ado-wi-comments) | R | A work item's comments, newest first |
| [`ado wi create`](#ado-wi-create) | W | Create a work item |
| [`ado wi fields`](#ado-wi-fields) | R | The fields a work item type has, with allowed values |
| [`ado wi get`](#ado-wi-get) | R | One work item |
| [`ado wi link`](#ado-wi-link) | W | Link a work item to a pull request or a commit |
| [`ado wi queries`](#ado-wi-queries) | R | Saved queries, by path |
| [`ado wi query`](#ado-wi-query) | R | Run WIQL (or a saved query) and fetch the items |
| [`ado wi react`](#ado-wi-react) | W | Add a reaction to a comment, or remove yours |
| [`ado wi tags`](#ado-wi-tags) | R | The tags defined in the project |
| [`ado wi update`](#ado-wi-update) | W | Update fields |

## ado wi

### ado wi attachments

A work item's attached files; `--save` downloads them.

**Class:** R (Read)

```text
ppdo-cli ado wi attachments [options] <id>
```

a work item's attached files; `--save` downloads them

Each has its id, name, size (bytes), added and comment. `--save <dir>` downloads them into the folder (a second file with the same name gets ' (2)'); `--name` picks some.

| Argument | Description |
|---|---|
| `id` | Work item id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--name <pattern>` | Only these files: `*` is a wildcard, a,b for several |
| `--save <dir>` | Download into this folder |

### ado wi comment

Add a comment, or edit or delete one of yours.

**Class:** W (Write)

```text
ppdo-cli ado wi comment [options] <id>
```

add a comment, written in Markdown (`--html` for HTML)

`--edit <comment>` replaces a comment's text; `--delete <comment>` deletes it, which is an HTTP DELETE, so it needs mode 'full'. `<comment>` is an id from wi comments. Only a comment's author can edit or delete it.

| Argument | Description |
|---|---|
| `id` | Work item id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--body <text\|@file\|->` | The comment (not with `--delete`) |
| `--html` | The comment is HTML, not Markdown |
| `--edit <comment>` | Replace this comment's text with `--body` |
| `--delete <comment>` | Delete this comment |

### ado wi comments

A work item's comments, newest first.

**Class:** R (Read)

```text
ppdo-cli ado wi comments [options] <id>
```

a work item's comments, newest first

Each has its id, author, created (and modified, when edited), format (markdown or html) and text. Deleted comments are left out. `--reactions` adds each comment's reaction counts and the ones you've added.

| Argument | Description |
|---|---|
| `id` | Work item id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--reactions` | Include reaction counts |
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

### ado wi create

Create a work item.

**Class:** W (Write)

```text
ppdo-cli ado wi create [options]
```

create a work item

Long-text fields (Description, Repro Steps, Acceptance Criteria, History, custom HTML fields) are written as Markdown; `--html` writes HTML. A field takes the format of the value written to it, so either one converts a field stored the other way. `--field` Description=`@desc.md` reads the value from a file.

| Option | Description |
|---|---|
| `--type <type>` | E.g. Task, Bug, 'User Story' |
| `--title <title>` |  |
| `--field <name=value>` | Any field (repeatable); name=`@file` reads the value from a file |
| `--parent <id\|url>` | Parent work item |
| `--assign <upn>` |  |
| `--html` | Long-text fields are HTML, not Markdown |

### ado wi fields

The fields a work item type has, with allowed values.

**Class:** R (Read)

```text
ppdo-cli ado wi fields [options]
```

the fields a work item type has, with allowed values

Each has its name, `reference_name`, type and whether it is required; when they apply, its default, `allowed_values` (dropdowns), `other_values_allowed` (a list that takes others too), `long_text` (written as Markdown), identity (a user) and `read_only.` State's values come in workflow order, with each state's category under states.

| Option | Description |
|---|---|
| `--type <type>` | E.g. Task, Bug, 'User Story' |
| `--required` | Only required fields |
| `--name <pattern>` | Only these fields: name or reference name, `*` is a wildcard, a,b for several (e.g. State, '`Microsoft.VSTS.*`') |

### ado wi get

One work item.

**Class:** R (Read)

```text
ppdo-cli ado wi get [options] <id>
```

| Argument | Description |
|---|---|
| `id` | Work item id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--fields <a,b>` | Only these fields (reference names) |
| `--relations` | Include links |

### ado wi link

Link a work item to a pull request or a commit.

**Class:** W (Write)

```text
ppdo-cli ado wi link [options] <id>
```

| Argument | Description |
|---|---|
| `id` | Work item id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--pr <id\|url>` | Pull request |
| `--commit <sha\|url>` | Commit (a SHA needs `--repo`; a URL names its repo) |
| `--repo <name>` | With `--commit <sha>`: the repository |

### ado wi queries

Saved queries, by path.

**Class:** R (Read)

```text
ppdo-cli ado wi queries [options] [folder]
```

saved work item queries (Shared Queries and My Queries), by path

Each has its id (for wi query `--saved`), name, path, type (flat, tree or oneHop), shared and modified. `<folder>` lists only the queries under it; `--name` finds queries whose name contains the text, at any depth; `--wiql` adds each query's WIQL.

| Argument | Description |
|---|---|
| `folder` | E.g. 'Shared Queries/Team' |

| Option | Description |
|---|---|
| `--name <text>` | Names containing this (ignoring case) |
| `--wiql` | Include each query's WIQL |
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

### ado wi query

Run WIQL (or a saved query) and fetch the items.

**Class:** R (Read)

```text
ppdo-cli ado wi query [options]
```

**Examples**

```text
ppdo-cli ado wi query --wiql @active-bugs.wiql
ppdo-cli ado wi query --wiql "SELECT [System.Id] FROM WorkItems WHERE [System.State] = 'Active'"
```

| Option | Description |
|---|---|
| `--wiql <@file\|text>` |  |
| `--saved <query id>` |  |
| `--fields <a,b>` | Fields to return (default: id, type, title, state, assignee, ...) |
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

### ado wi react

Add a reaction to a comment, or remove yours.

**Class:** W (Write)

```text
ppdo-cli ado wi react [options] <id> <comment> <reaction>
```

add a reaction to a comment, or remove yours with `--remove`

`<comment>` is a comment id from wi comments. `--remove` sends a DELETE, so it needs mode 'full'.

| Argument | Description |
|---|---|
| `id` | Work item id or its dev.azure.com URL |
| `comment` | Comment id |
| `reaction` | Like \| dislike \| heart \| hooray \| smile \| confused (choices: "like", "dislike", "heart", "hooray", "smile", "confused") |

| Option | Description |
|---|---|
| `--remove` | Remove your reaction instead |

### ado wi tags

The tags defined in the project.

**Class:** R (Read)

```text
ppdo-cli ado wi tags [options]
```

the tags defined in the project, by name

A tag stays listed for a while after the last work item loses it.

| Option | Description |
|---|---|
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

### ado wi update

Update fields.

**Class:** W (Write)

```text
ppdo-cli ado wi update [options] <id>
```

update fields

Long-text fields (Description, Repro Steps, Acceptance Criteria, History, custom HTML fields) are written as Markdown; `--html` writes HTML. A field takes the format of the value written to it, so either one converts a field stored the other way. `--field` Description=`@desc.md` reads the value from a file.

| Argument | Description |
|---|---|
| `id` | Work item id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--field <name=value>` | name=`@file` reads the value from a file |
| `--state <state>` |  |
| `--title <title>` |  |
| `--assign <upn>` |  |
| `--add-tag <a,b>` | Add tags, keeping the others (repeatable) |
| `--remove-tag <a,b>` | Remove tags, keeping the others (repeatable) |
| `--html` | Long-text fields are HTML, not Markdown |

<!-- Generated from `ppdo-cli --help` (version 1.0.0-beta.0). Regenerate instead of editing the command sections by hand. -->
