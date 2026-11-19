# Setup and sign-in commands

Commands that set up ppdo-cli and sign in: identities, groups and environments, sign-in and tokens, `whoami`, the command list and the agent skills. They change only local files, apart from signing in. For the ideas behind them, see [Identities, groups and environments](Identities-Groups-and-Environments).

Every command also takes the [global options](Command-Reference#global-options). The **class** says what a command may do: see [Command reference](Command-Reference#command-classes).

| Command | Class | What it does |
|---|---|---|
| [`identity add`](#identity-add) | L | Add an identity |
| [`identity list`](#identity-list) | L | List identities |
| [`identity remove`](#identity-remove) | L | Remove an identity and delete its token caches |
| [`identity show`](#identity-show) | L | Show one identity and its cache files |
| [`identity update`](#identity-update) | L | Change fields of an identity |
| [`group add`](#group-add) | L | Add a group |
| [`group discover`](#group-discover) | R | List every Dataverse environment the group's account can reach |
| [`group list`](#group-list) | L | List groups with their mode, identity and environments |
| [`group remove`](#group-remove) | L | Remove an empty group |
| [`group show`](#group-show) | L | Show a group and its environments |
| [`group update`](#group-update) | L | Change a group's identity or mode |
| [`env add`](#env-add) | L | Add an environment to a group |
| [`env current`](#env-current) | L | Print the environment each service resolves to, and why |
| [`env list`](#env-list) | L | List environments with their group, mode and account |
| [`env move`](#env-move) | L | Move an environment to another group |
| [`env pin`](#env-pin) | L | Pin environments in .ppdo-cli.json at the git root so every agent in the repo uses them; other keys stay |
| [`env remove`](#env-remove) | L | Remove an environment |
| [`env rename`](#env-rename) | L | Rename an environment |
| [`env show`](#env-show) | L | Show one environment |
| [`env unpin`](#env-unpin) | L | Remove the environment pins from .ppdo-cli.json; the file goes only if nothing else is in it |
| [`env update`](#env-update) | L | Change an environment's URL or DevOps project |
| [`env use`](#env-use) | L | Make an environment the default for its service |
| [`auth login`](#auth-login) | L | Interactive sign-in for an identity |
| [`auth logout`](#auth-logout) | L | Delete an identity's token caches |
| [`auth status`](#auth-status) | L | Sign-in state and cached tokens per identity |
| [`auth token`](#auth-token) | L | Print an access token for scripts (curl, PowerShell) |
| [`whoami`](#whoami) | L | Show the resolved environment, mode and account per service |
| [`commands`](#commands) | L | List every command with its class (R/W/D/M/L) |
| [`skills install`](#skills-install) | L | Copy the bundled skills into an agent's skill folder |
| [`skills list`](#skills-list) | L | Bundled skills and where they are installed |
| [`skills uninstall`](#skills-uninstall) | L | Remove the skills ppdo-cli installed |

## identity

### identity add

Add an identity.

**Class:** L (Local)

```text
ppdo-cli identity add [options] <name>
```

| Option | Description |
|---|---|
| `--tenant <id\|domain>` | Entra tenant ID or domain (required, except for pat) |
| `--username <upn>` | Account to sign in as (required for broker, browser, `device_code`) |
| `--method <method>` | How to sign in (default: browser) (choices: "broker", "browser", "`device_code`", "`az_cli`", "spn", "pat") |
| `--client-id <id>` | App (client) ID; default: the Azure CLI's public client |
| `--config-dir <path>` | `az_cli` only: `AZURE_CONFIG_DIR` for this identity |
| `--secret-env <VAR>` | spn only: env var holding the client secret |
| `--certificate <path>` | spn only: certificate (PEM) path |
| `--organization <org>` | Pat only: the one Azure DevOps organization the PAT is for |
| `--pat-env <VAR>` | Pat only: env var holding the PAT (for pipelines); otherwise auth login stores it encrypted |

### identity list

List identities.

**Class:** L (Local)

```text
ppdo-cli identity list [options]
```

### identity remove

Remove an identity and delete its token caches.

**Class:** L (Local)

```text
ppdo-cli identity remove [options] <name>
```

| Option | Description |
|---|---|
| `--force` | Remove even if a group uses it |

### identity show

Show one identity and its cache files.

**Class:** L (Local)

```text
ppdo-cli identity show [options] <name>
```

### identity update

Change fields of an identity.

**Class:** L (Local)

```text
ppdo-cli identity update [options] <name>
```

| Option | Description |
|---|---|
| `--tenant <id\|domain>` | Entra tenant ID or domain |
| `--username <upn>` | Account to sign in as (required for broker, browser, `device_code`) |
| `--method <method>` | How to sign in (default: browser) (choices: "broker", "browser", "`device_code`", "`az_cli`", "spn", "pat") |
| `--client-id <id>` | App (client) ID; default: the Azure CLI's public client |
| `--config-dir <path>` | `az_cli` only: `AZURE_CONFIG_DIR` for this identity |
| `--secret-env <VAR>` | spn only: env var holding the client secret |
| `--certificate <path>` | spn only: certificate (PEM) path |
| `--organization <org>` | Pat only: the one Azure DevOps organization the PAT is for |
| `--pat-env <VAR>` | Pat only: env var holding the PAT (for pipelines); otherwise auth login stores it encrypted |

## group

### group add

Add a group.

**Class:** L (Local)

```text
ppdo-cli group add [options] <name>
```

add a group; `--identity <name>` (required) is the account its environments use

| Option | Description |
|---|---|
| `--mode <mode>` | Read-only (default) \| read-write \| full (read, write and delete) (choices: "read-only", "read-write", "full") |

### group discover

List every Dataverse environment the group's account can reach.

**Class:** R (Read)

```text
ppdo-cli group discover [options] <name>
```

list every Dataverse environment the group's account can reach

Uses the Global Discovery Service with the group's identity. 'added' names the ppdo-cli environment that already points at it. `--add` puts the named ones (their url name, or 'all') in the group; for a group agents can write to, you confirm at a terminal.

| Argument | Description |
|---|---|
| `name` | Group |

| Option | Description |
|---|---|
| `--add <url name>[,<url name>...]\|all` |  |

### group list

List groups with their mode, identity and environments.

**Class:** L (Local)

```text
ppdo-cli group list [options]
```

### group remove

Remove an empty group.

**Class:** L (Local)

```text
ppdo-cli group remove [options] <name>
```

### group show

Show a group and its environments.

**Class:** L (Local)

```text
ppdo-cli group show [options] <name>
```

### group update

Change a group's identity or mode.

**Class:** L (Local)

```text
ppdo-cli group update [options] <name>
```

| Option | Description |
|---|---|
| `--mode <mode>` | (choices: "read-only", "read-write", "full") |

## env

### env add

Add an environment to a group.

**Class:** L (Local)

```text
ppdo-cli env add [options] <name>
```

| Option | Description |
|---|---|
| `--in <group>` | The group it belongs to |
| `--dataverse <url>` | Dataverse environment URL |
| `--devops-org <org>` | Azure DevOps organization |
| `--devops-project <project>` | Azure DevOps project |

### env current

Print the environment each service resolves to, and why.

**Class:** L (Local)

```text
ppdo-cli env current [options]
```

### env list

List environments with their group, mode and account.

**Class:** L (Local)

```text
ppdo-cli env list [options]
```

| Option | Description |
|---|---|
| `--service <service>` | (choices: "dv", "dataverse", "ado", "devops") |

### env move

Move an environment to another group.

**Class:** L (Local)

```text
ppdo-cli env move [options] <name>
```

| Option | Description |
|---|---|
| `--to <group>` |  |

### env pin

Pin environments in .ppdo-cli.json at the git root so every agent in the repo uses them; other keys stay.

**Class:** L (Local)

```text
ppdo-cli env pin [options] <name...>
```

| Argument | Description |
|---|---|
| `name` | One Dataverse and/or one DevOps environment |

| Option | Description |
|---|---|
| `--path <repo>` | Repo folder (default: git root above the current folder) |

### env remove

Remove an environment.

**Class:** L (Local)

```text
ppdo-cli env remove [options] <name>
```

### env rename

Rename an environment.

**Class:** L (Local)

```text
ppdo-cli env rename [options] <name> <new-name>
```

rename an environment

Keeps its URL or project, group and default. A .ppdo-cli.json pin that names it isn't changed: ppdo-cli warns when the pin above the current folder still names it.

### env show

Show one environment.

**Class:** L (Local)

```text
ppdo-cli env show [options] <name>
```

### env unpin

Remove the environment pins from .ppdo-cli.json; the file goes only if nothing else is in it.

**Class:** L (Local)

```text
ppdo-cli env unpin [options]
```

| Option | Description |
|---|---|
| `--path <repo>` |  |

### env update

Change an environment's URL or DevOps project.

**Class:** L (Local)

```text
ppdo-cli env update [options] <name>
```

| Option | Description |
|---|---|
| `--dataverse <url>` | Dataverse environment URL |
| `--devops-org <org>` | Azure DevOps organization |
| `--devops-project <project>` | Azure DevOps project |

### env use

Make an environment the default for its service.

**Class:** L (Local)

```text
ppdo-cli env use [options] <name>
```

## auth

### auth login

Interactive sign-in for an identity.

**Class:** L (Local)

```text
ppdo-cli auth login [options] [identity]
```

```text
ppdo-cli auth login <identity>        sign in one identity
ppdo-cli auth login --service ado     sign in the identity the default DevOps environment uses
ppdo-cli auth login --env <name>      sign in the identity that environment's group uses
ppdo-cli auth login                   sign in every identity the default environments need that
                                      has no valid session
```

| Option | Description |
|---|---|
| `--service <service>` | (choices: "dv", "dataverse", "ado", "devops") |
| `--device-code` | Use the device code flow this time |
| `--expires <date>` | Pat only: the PAT's expiry date (YYYY-MM-DD), to be warned before it ends |

### auth logout

Delete an identity's token caches.

**Class:** L (Local)

```text
ppdo-cli auth logout [options] [identity]
```

| Option | Description |
|---|---|
| `--all` | Every identity |

### auth status

Sign-in state and cached tokens per identity.

**Class:** L (Local)

```text
ppdo-cli auth status [options] [identity]
```

### auth token

Print an access token for scripts (curl, PowerShell).

**Class:** L (Local)

```text
ppdo-cli auth token [options]
```

| Option | Description |
|---|---|
| `--service <service>` | (choices: "dv", "dataverse", "ado", "devops") |
| `--scope <scope>` | Any other resource scope, e.g. https://graph.microsoft.com/.default |
| `--show` | Print even when stdout is a terminal |

## whoami

Show the resolved environment, mode and account per service.

**Class:** L (Local)

```text
ppdo-cli whoami [options]
```

| Option | Description |
|---|---|
| `--service <service>` | (choices: "dv", "dataverse", "ado", "devops") |
| `--check` | Call each service to confirm the account works |

## commands

List every command with its class (R/W/D/M/L).

**Class:** L (Local)

```text
ppdo-cli commands [options] [group]
```

| Argument | Description |
|---|---|
| `group` | Only this command group, e.g. dv or ado |

| Option | Description |
|---|---|
| `--json` | Same as `-o` json (the default) |

## skills

### skills install

Copy the bundled skills into an agent's skill folder.

**Class:** L (Local)

```text
ppdo-cli skills install [options]
```

| Option | Description |
|---|---|
| `--target <target>` | (choices: "claude", "copilot") |
| `--scope <scope>` | (choices: "user", "repo") |
| `--path <repo>` | Repo folder for `--scope` repo (default: git root) |
| `--force` | Overwrite skill folders ppdo-cli didn't create |
| `--link` | Link to the skills instead of copying them, so they follow the installed ppdo-cli (for npm link or a local build, your repo) |

### skills list

Bundled skills and where they are installed.

**Class:** L (Local)

```text
ppdo-cli skills list [options]
```

| Option | Description |
|---|---|
| `--target <target>` | (choices: "claude", "copilot") |
| `--scope <scope>` | (choices: "user", "repo") |
| `--path <repo>` |  |

### skills uninstall

Remove the skills ppdo-cli installed.

**Class:** L (Local)

```text
ppdo-cli skills uninstall [options]
```

| Option | Description |
|---|---|
| `--target <target>` | (choices: "claude", "copilot") |
| `--scope <scope>` | (choices: "user", "repo") |
| `--path <repo>` | Repo folder for `--scope` repo (default: git root) |

<!-- Generated from `ppdo-cli --help` (version 1.0.0-beta.0). Regenerate instead of editing the command sections by hand. -->
