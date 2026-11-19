# Command reference

ppdo-cli has 196 commands in four areas. Each reference page below lists its commands with their usage, examples, arguments and options. The pages are generated from ppdo-cli's own `--help`, so they match the CLI.

| Page | Commands |
|---|---|
| [Setup and sign-in](Setup-and-Sign-In-Commands) | `identity`, `group`, `env`, `auth`, `whoami`, `commands`, `skills` |
| **Dataverse** (`dv`, or `dataverse`) | |
| [Data](Dataverse-Data-Commands) | `api`, `query`, `get`, `create`, `update`, `delete`, `upsert`, `batch`, `associate`, `disassociate`, `fn`, `action`, `history`, and `data`: configuration data as YAML files |
| [Metadata](Dataverse-Metadata-Commands) | `metadata`: tables, columns, choices and keys |
| [Solutions](Dataverse-Solution-Commands) | `solution`, `publisher`, `component`, `dependency` |
| [Flows, plug-ins and configuration](Dataverse-Automation-Commands) | `envvar`, `connref`, `connection`, `workflow`, `plugin`, `job` |
| [Views, forms and web resources](Dataverse-Customization-Commands) | `view`, `form`, `webresource` |
| [Environment and security](Dataverse-Environment-and-Security-Commands) | `org`, `setting`, `team`, `role`, `user`, `access` |
| **Azure DevOps** (`ado`, or `devops`) | |
| [Repos and pull requests](DevOps-Repo-and-Pull-Request-Commands) | `api`, `project`, `repo`, `pr`, `user` |
| [Work items](DevOps-Work-Item-Commands) | `wi` |
| [Pipelines](DevOps-Pipeline-Commands) | `pipeline`, `run`, `environment`, `pool`, `vargroup` |
| **Microsoft Graph** | |
| [Microsoft Graph](Graph-Commands) | `graph group` |

## Finding a command

- `ppdo-cli commands` lists every command with its class. `ppdo-cli commands dv` (or `ado`) lists one area.
- `ppdo-cli <command> --help` shows a command's options and examples, for example `ppdo-cli dv solution import --help`.
- When no command fits, `ppdo-cli dv api` and `ppdo-cli ado api` send any request, with sign-in, retries, paging and errors handled.

## Command classes

Every command has a class. It says what the command may do, and so which [safety modes](Safety-Modes) allow it.

| Class | Meaning | Allowed in |
|---|---|---|
| **R** | Read | every mode |
| **W** | Write | `read-write`, `full` |
| **D** | Delete | `full` |
| **M** | Depends on the HTTP method of each request (`dv api`, `ado api`, `dv batch`) | checked per request |
| **L** | Local only: changes local files or configuration, sends nothing to a service | every mode |

## Global options

These work with every command.

| Option | Meaning |
|---|---|
| `--env <name>[,<name>...]` | The environment to use instead of the default. Several (comma-separated) run a read command against each. See [Working with several environments](Working-with-Several-Environments). |
| `--group <name>` | Run a read command against every environment in a group |
| `--identity <name>` | Use another identity's account instead of the group's |
| `-o, --output <format>` | `json` (default), `ndjson`, `table` or `tsv`. See [Output and errors](Output-and-Errors). |
| `--dry-run` | Run the mode check and show the request without sending it |
| `-v, --verbose` | Log requests to stderr, with secrets and tokens redacted |
| `-q, --quiet` | Hide notices on stderr |
| `--timeout <seconds>` | An overall deadline, retries included |
| `-V, --version` | Print the version |
| `-h, --help` | Show help |

## Options for running as an app

`dv`, `ado` and `graph` commands also take these, to run as a service principal with no configuration. See [Running in pipelines](Running-in-Pipelines).

| Option | Meaning |
|---|---|
| `--client-id <id>` | Run as this app. The secret comes from `PPDEVOPS_CLIENT_SECRET` (or a prompt at a terminal). |
| `--tenant <id\|domain>` | With `--client-id`: the app's tenant |
| `--certificate <path>` | With `--client-id`: a PEM (key and certificate) or PFX file instead of a secret |
| `--mode <mode>` | With `--client-id`: `read-only` (default), `read-write` or `full` |

## Common option patterns

- **Lists** return 100 rows by default. `--limit <n>` changes that, and `--all` returns every row.
- **Bodies and queries** come from files: `--body @body.json`, `--fetchxml @query.xml`, `--wiql @query.wiql`, or `-` for stdin.
- **Times**: `--since` and `--until` take `30m`, `12h`, `7d`, `2w` or a date such as `2026-10-01`.
- **Names**: `--name` patterns use `*` as a wildcard.
- **Ids**: Azure DevOps commands take numbers or pasted `dev.azure.com` URLs.
