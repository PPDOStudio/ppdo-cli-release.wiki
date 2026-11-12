# Microsoft Graph

Read-only look-ups of Entra groups and their members. Every request is a GET to Microsoft Graph, whatever the mode.

Every command also takes the [global options](Command-Reference#global-options). The **class** says what a command may do: see [Command reference](Command-Reference#command-classes).

| Command | Class | What it does |
|---|---|---|
| [`graph group get`](#graph-group-get) | R | An Entra group, its member count, and optionally its members |
| [`graph group search`](#graph-group-search) | R | Entra groups whose display name contains words |

## graph

### graph group get

An Entra group, its member count, and optionally its members.

**Class:** R (Read)

```text
ppdo-cli graph group get [options] <group>
```

an Entra group, its member count, and optionally its members

`<group>` is the object id (as a Dataverse group team's `entra_group`) or the exact display name. The account is `--identity`, or the one the environment (`--env`, or the current one) uses.

| Argument | Description |
|---|---|
| `group` | Object id or display name |

| Option | Description |
|---|---|
| `--members` | List members (users, groups, service principals) |
| `--limit <n>` | Members to list (default 100) |
| `--all` | List every member |

### graph group search

Entra groups whose display name contains words.

**Class:** R (Read)

```text
ppdo-cli graph group search [options] <text>
```

| Option | Description |
|---|---|
| `--limit <n>` | At most n groups (default 25) |

<!-- Generated from `ppdo-cli --help` (version 1.0.0-beta.0). Regenerate instead of editing the command sections by hand. -->
