# Configuration files

The `identity`, `group` and `env` commands write the configuration for you. Use them where you can: they check the [rules](Identities-Groups-and-Environments#rules-that-keep-it-unambiguous), and they ask a person at a terminal before anything gains a wider mode. The files are plain JSON, so you can also read or edit them by hand. Agents are told never to edit them.

## Where the files are

| File | Where | What it holds |
|---|---|---|
| `config.json` | `%APPDATA%\ppdo-cli\` on Windows; `$XDG_CONFIG_HOME/ppdo-cli/` elsewhere (default `~/.config/ppdo-cli/`) | Identities, groups, environments, defaults |
| `.ppdo-cli.json` | The root of a git repo | The environments to use in that repo (`ppdo-cli env pin`) |
| `tokens.<identity>.bin`, `msal.<identity>.bin` | `%LOCALAPPDATA%\ppdo-cli\` on Windows; `$XDG_STATE_HOME/ppdo-cli/` elsewhere (default `~/.local/state/ppdo-cli/`) | Token caches (see [Signing in](Signing-In#where-tokens-are-kept)) |

`PPDEVOPS_CONFIG_DIR` and `PPDEVOPS_STATE_DIR` move the two folders, for example to keep a test setup apart from your own.

## config.json

A `config.json` with one identity of each kind, three groups and four environments:

```json
{
  "current-dataverse": "dev",
  "current-devops": "platform",
  "output": "json",
  "identities": {
    "work": {
      "tenant": "contoso.onmicrosoft.com",
      "username": "you@contoso.com",
      "method": "browser"
    },
    "work-sso": {
      "tenant": "contoso.onmicrosoft.com",
      "username": "you@contoso.com",
      "method": "broker"
    },
    "az": {
      "tenant": "contoso.onmicrosoft.com",
      "username": "you@contoso.com",
      "method": "az_cli",
      "config_dir": "C:/Users/you/.azure-contoso"
    },
    "ci": {
      "tenant": "contoso.onmicrosoft.com",
      "method": "spn",
      "client_id": "00000000-0000-0000-0000-000000000001",
      "secret_env": "CONTOSO_SP_SECRET"
    },
    "ci-cert": {
      "tenant": "contoso.onmicrosoft.com",
      "method": "spn",
      "client_id": "00000000-0000-0000-0000-000000000001",
      "certificate": "C:/certs/contoso-sp.pem"
    }
  },
  "groups": {
    "contoso-dev": {
      "identity": "work",
      "mode": "full",
      "environments": {
        "dev": {
          "dataverse": "https://contoso-dev.crm.dynamics.com"
        },
        "platform": {
          "devops": "contoso/platform"
        }
      }
    },
    "contoso-test": {
      "identity": "work",
      "mode": "read-write",
      "environments": {
        "uat": {
          "dataverse": "https://contoso-uat.crm.dynamics.com"
        }
      }
    },
    "contoso-prod": {
      "identity": "ci",
      "mode": "read-only",
      "environments": {
        "prod": {
          "dataverse": "https://contoso.crm.dynamics.com"
        }
      }
    }
  }
}
```

ppdo-cli writes the file with two-space indents and its keys in this order, so a change touches only the lines it needs. Fields that aren't set are left out.

### Top level

| Key | Meaning |
|---|---|
| `current-dataverse`, `current-devops` | The default environment for each service, by name. Set with `ppdo-cli env use <name>`. |
| `output` | The default output format: `json`, `ndjson`, `table` or `tsv`. `-o` and `PPDEVOPS_OUTPUT` win over it. |
| `$schema` | Optional, for editors (see [the JSON schema](#the-json-schema)). |

### identities.&lt;name&gt;

One account in one tenant.

| Key | Meaning |
|---|---|
| `tenant` | Entra tenant ID or domain. Required, except for `pat`. |
| `method` | `browser` (default), `broker`, `device_code`, `az_cli`, `spn` or `pat`. See [Signing in](Signing-In#sign-in-methods). |
| `username` | The account to sign in as (UPN). Required for `browser`, `broker`, `device_code` and `pat`; a sign-in (or a PAT) for anyone else is refused. |
| `client_id` | The app (client) ID. For `spn`, the service principal's ID. For the other methods it defaults to the Azure CLI's public client; set it only to sign in through your own app registration. |
| `config_dir` | `az_cli` only: the `AZURE_CONFIG_DIR` to use, so one identity can have its own `az login`. |
| `secret_env` | `spn` only: the name of the environment variable that holds the client secret. The secret itself is never stored. |
| `certificate` | `spn` only, instead of `secret_env`: a PEM file with the private key and the certificate, or a PFX/P12 file without a password. |
| `organization` | `pat` only, and required: the one Azure DevOps organization the PAT is for. |
| `pat_env` | `pat` only: the name of the environment variable that holds the PAT, for pipelines. Without it, `ppdo-cli auth login` stores the PAT. See [Signing in](Signing-In#azure-devops-with-a-pat). |

### groups.&lt;name&gt;

An account and how much commands may change.

| Key | Meaning |
|---|---|
| `identity` | The identity every environment in the group uses. |
| `mode` | `read-only` (default), `read-write` or `full`. See [Safety modes](Safety-Modes). |
| `environments` | The group's environments, by name (below). |

### groups.&lt;group&gt;.environments.&lt;name&gt;

One Dataverse environment or one DevOps project. Exactly one of:

| Key | Meaning |
|---|---|
| `dataverse` | The environment URL, for example `https://contoso.crm.dynamics.com`. |
| `devops` | `<organization>/<project>`, for example `contoso/platform`. |

### When the file is wrong

ppdo-cli checks the rules every time it reads the file. A mistake made by hand stops every command with exit code 2 and names the file to fix. A value such as `"mode": "Full"` is refused, not read as `read-only`. A group whose identity uses `pat` may hold only DevOps environments of that identity's `organization`.

A group whose `identity` names an identity that isn't in the file is still read: commands that use it stop with "no identity named …". Add the identity again with `ppdo-cli identity add`.

## .ppdo-cli.json

Pins environments for one repo, by name, so everyone and every agent working in it uses the same ones:

```json
{
  "dataverse": "dev",
  "devops": "platform"
}
```

Write the pins with `ppdo-cli env pin dev platform`, and remove them with `ppdo-cli env unpin`. The names must exist in each person's own `config.json`. See [Working with several environments](Working-with-Several-Environments#pin-environments-to-a-repo).

The file can hold other sections too, for example the `plugins` section of [Registering plug-ins from attributes](Registering-Plug-ins-from-Attributes#project-settings):

- ppdo-cli uses the nearest `.ppdo-cli.json` that pins an environment, from the current folder up to the git root (outside a git repo, only in the current folder). A file that pins no environment, such as one with only a `plugins` section, is skipped, and the search goes on. With no pin found, the default (`ppdo-cli env use`) applies. A file that is not valid JSON is an error.
- A file that pins only one service does not stop the other: a `.ppdo-cli.json` with only `devops` leaves Dataverse commands on their default.
- `env pin` changes only the `dataverse` and `devops` keys and keeps every other key (`$schema`, `plugins`, ...).
- `env unpin` removes only the pins. It deletes the file only when nothing else is left in it (a `$schema` alone counts as nothing). Its output says which: `removed` is the deleted file, or `null` with `unpinned` and `kept` when the file stays.

## The JSON schema

A JSON schema for `config.json` ships with the package, as `schema/ppdo-cli.schema.json` (after a global install, in `@ppdostudio/ppdo-cli/schema/` under the folder `npm root -g` prints). To get completion and checks in an editor, add `"$schema"` with a path to it as the first key. ppdo-cli keeps that key when it rewrites the file, and never adds one itself. `.ppdo-cli.json` can hold a `$schema` too, which `env pin` keeps.

The package also has `schema/reference-data.schema.json`, for the schema files of a `reference-data` folder. See [Configuration data in source control](Configuration-Data-in-Source-Control#the-schema-file).

## Environment variables

| Variable | Effect |
|---|---|
| `PPDEVOPS_DATAVERSE`, `PPDEVOPS_DEVOPS` | The environment to use for each service, by name (instead of `.ppdo-cli.json` and the default) |
| `PPDEVOPS_IDENTITY` | The identity to use instead of the group's |
| `PPDEVOPS_OUTPUT` | The output format, instead of `output` in `config.json` |
| `PPDEVOPS_QUIET` | `1` hides notices on stderr, like `-q` |
| `PPDEVOPS_CLIENT_SECRET` | The client secret for a `--client-id` run (see [Running in pipelines](Running-in-Pipelines)) |
| `PPDEVOPS_CONFIG_DIR`, `PPDEVOPS_STATE_DIR` | Move the configuration folder and the token cache folder |

## What wins

When more than one source sets the same thing, the first one that is set wins:

| What | Order |
|---|---|
| Environment | `--env` → `PPDEVOPS_DATAVERSE` / `PPDEVOPS_DEVOPS` → `.ppdo-cli.json` → `current-dataverse` / `current-devops` |
| Identity | `--identity` → `PPDEVOPS_IDENTITY` → the environment's group |
| Output format | `-o` → `PPDEVOPS_OUTPUT` → `output` in `config.json` → `json` |

`ppdo-cli env current` and `ppdo-cli whoami` show which environment each service resolved to, and why.
