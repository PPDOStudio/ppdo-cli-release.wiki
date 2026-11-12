# Dataverse: environment and security

Environment details and settings, teams, security roles and privileges, and why someone can see a record.

Every command also takes the [global options](Command-Reference#global-options). The **class** says what a command may do: see [Command reference](Command-Reference#command-classes).

| Command | Class | What it does |
|---|---|---|
| [`dv org get`](#dv-org-get) | R | Version, ids, names, type and endpoints of the environment |
| [`dv setting get`](#dv-setting-get) | R | The value a setting actually has, and where it comes from |
| [`dv setting list`](#dv-setting-list) | R | Setting definitions with their type, default and where they can be overridden |
| [`dv team add-role`](#dv-team-add-role) | W | Give a team a security role (its business unit's copy) |
| [`dv team get`](#dv-team-get) | R | A team, its members and its roles |
| [`dv team list`](#dv-team-list) | R | Teams, with the Entra group id for group teams |
| [`dv team remove-role`](#dv-team-remove-role) | D | Take a security role away from a team |
| [`dv role get`](#dv-role-get) | R | A role and its privileges |
| [`dv role list`](#dv-role-list) | R | Security roles (the root business unit's copies) |
| [`dv user get`](#dv-user-get) | R | A user's business unit, teams and roles (direct and through teams) |
| [`dv user privileges`](#dv-user-privileges) | R | Every privilege a user has through their roles and teams |
| [`dv access origin`](#dv-access-origin) | R | Why a user or team can (or can't) see a record, and with which rights |
| [`dv access shared`](#dv-access-shared) | R | Who a record is shared with, and with which rights |

## dv org

### dv org get

Version, ids, names, type and endpoints of the environment.

**Class:** R (Read)

```text
ppdo-cli dv org get [options]
```

version, ids, names, type and endpoints of the environment

With `--env` a,b or `--group`, compare versions across environments.

## dv setting

### dv setting get

The value a setting actually has, and where it comes from.

**Class:** R (Read)

```text
ppdo-cli dv setting get [options] <name>
```

the value a setting actually has, and where it comes from

source is app (an app override, with `--app`), organization (an environment override) or default. With `--env` a,b or `--group`, compare across environments.

| Argument | Description |
|---|---|
| `name` | Setting unique name |

| Option | Description |
|---|---|
| `--app <uniquename>` | The value for this model-driven app |

### dv setting list

Setting definitions with their type, default and where they can be overridden.

**Class:** R (Read)

```text
ppdo-cli dv setting list [options]
```

| Option | Description |
|---|---|
| `--name <pattern>` | Setting name; `*` is a wildcard |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

## dv team

### dv team add-role

Give a team a security role (its business unit's copy).

**Class:** W (Write)

```text
ppdo-cli dv team add-role [options] <team> <role>
```

| Argument | Description |
|---|---|
| `team` | Team id or name |
| `role` | Role id or name |

### dv team get

A team, its members and its roles.

**Class:** R (Read)

```text
ppdo-cli dv team get [options] <team>
```

| Argument | Description |
|---|---|
| `team` | Team id or name |

| Option | Description |
|---|---|
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv team list

Teams, with the Entra group id for group teams.

**Class:** R (Read)

```text
ppdo-cli dv team list [options]
```

| Option | Description |
|---|---|
| `--type <type>` | (choices: "owner", "access", "aad-group", "aad-office") |
| `--name <pattern>` | Team name; `*` is a wildcard |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv team remove-role

Take a security role away from a team.

**Class:** D (Delete)

```text
ppdo-cli dv team remove-role [options] <team> <role>
```

take a security role away from a team

Unlinking is an HTTP DELETE, so it needs a full group.

| Argument | Description |
|---|---|
| `team` | Team id or name |
| `role` | Role id or name |

## dv role

### dv role get

A role and its privileges.

**Class:** R (Read)

```text
ppdo-cli dv role get [options] <role>
```

a role and its privileges

`--table` gives the role's access to one table, verb by verb (Create, Read, Write, Delete, Append, AppendTo, Assign, Share). Without it the privileges are listed, capped by `--limit`.

| Argument | Description |
|---|---|
| `role` | Role id or name |

| Option | Description |
|---|---|
| `--table <logical name>` |  |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv role list

Security roles (the root business unit's copies).

**Class:** R (Read)

```text
ppdo-cli dv role list [options]
```

| Option | Description |
|---|---|
| `--name <pattern>` | Role name; `*` is a wildcard |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

## dv user

### dv user get

A user's business unit, teams and roles (direct and through teams).

**Class:** R (Read)

```text
ppdo-cli dv user get [options] <user>
```

| Argument | Description |
|---|---|
| `user` | Me, a user id, or a sign-in name (UPN) |

### dv user privileges

Every privilege a user has through their roles and teams.

**Class:** R (Read)

```text
ppdo-cli dv user privileges [options] <user>
```

every privilege a user has through their roles and teams

`--table` gives the access to one table, verb by verb.

| Argument | Description |
|---|---|
| `user` | Me, a user id, or a sign-in name (UPN) |

| Option | Description |
|---|---|
| `--table <logical name>` |  |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

## dv access

### dv access origin

Why a user or team can (or can't) see a record, and with which rights.

**Class:** R (Read)

```text
ppdo-cli dv access origin [options] <entityset> <id>
```

why a user or team can (or can't) see a record, and with which rights

origin is Dataverse's own explanation, passed through as it is: it answers even when there is no access, so read it rather than assuming access.

| Option | Description |
|---|---|
| `--user <me\|id\|upn>` |  |
| `--team <id\|name>` |  |

### dv access shared

Who a record is shared with, and with which rights.

**Class:** R (Read)

```text
ppdo-cli dv access shared [options] <entityset> <id>
```

<!-- Generated from `ppdo-cli --help` (version 1.0.0-beta.0). Regenerate instead of editing the command sections by hand. -->
