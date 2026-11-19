![ppdo-cli: one CLI for Dataverse and Azure DevOps, for agents and people](https://raw.githubusercontent.com/PPDOStudio/ppdo-cli-release/main/docs/assets/banner.svg)

**ppdo-cli** is one command-line tool for **Dataverse** and **Azure DevOps**, built for coding agents and the people who work with them. You sign in once, outside any agent. Claude Code, GitHub Copilot and your own scripts then run the same commands and get the same JSON back.

```
ppdo-cli whoami --check
ppdo-cli dv query accounts --select name --top 5
ppdo-cli dv solution export MySolution --both --unpack solutions/MySolution
ppdo-cli ado pr list --status active
```

ppdo-cli is in **beta**: commands, options and output can still change between beta releases.

## Start here

1. [Installation](Installation): install it from npm.
2. [Quick start](Quick-Start): set up an account and an environment, sign in, and run your first commands.
3. [AI agents and skills](AI-Agents-and-Skills): let Claude Code or GitHub Copilot use it.

## How it works

| Page | Read it to learn |
|---|---|
| [Identities, groups and environments](Identities-Groups-and-Environments) | How ppdo-cli knows which account to use for which environment |
| [Safety modes](Safety-Modes) | How `read-only`, `read-write` and `full` limit what commands can change |
| [Signing in](Signing-In) | The sign-in methods, the browser sign-in page, and where tokens are kept |
| [Configuration files](Configuration-Files) | `config.json`, `.ppdo-cli.json`, the JSON schema and the environment variables |
| [Output and errors](Output-and-Errors) | JSON output, other formats, errors and exit codes |

## Guides

| Guide | For when you want to |
|---|---|
| [Working with several environments](Working-with-Several-Environments) | Switch environments, pin them to a repo, or read from many at once |
| [Moving solutions between environments](Moving-Solutions-Between-Environments) | Export, import, upgrade and check a solution |
| [Solutions in source control](Solutions-in-Source-Control) | Keep solutions in git without pac: clone, sync, unpack, pack |
| [Configuration data in source control](Configuration-Data-in-Source-Control) | Keep configuration data (reference data) in git as YAML and move it between environments without pac or the Configuration Migration Tool: export, import, delete |
| [Registering plug-ins from attributes](Registering-Plug-ins-from-Attributes) | Declare steps, images and Custom APIs on the plug-in classes and register them in a development environment; move from spkl |
| [Running in pipelines](Running-in-Pipelines) | Run commands as an app (service principal), with no config |
| [Troubleshooting](Troubleshooting) | Fix sign-in, mode and PowerShell problems |

## Command reference

[Command reference](Command-Reference) lists every command, with its options and examples, grouped by area: setup and sign-in, Dataverse, Azure DevOps and Microsoft Graph.

## Project

- Releases and the changelog: [Releases](https://github.com/PPDOStudio/ppdo-cli-release/releases) and [CHANGELOG.md](https://github.com/PPDOStudio/ppdo-cli-release/blob/main/CHANGELOG.md)
- Questions and bugs: [Issues](https://github.com/PPDOStudio/ppdo-cli-release/issues) (see [SUPPORT.md](https://github.com/PPDOStudio/ppdo-cli-release/blob/main/SUPPORT.md))
- Security: [SECURITY.md](https://github.com/PPDOStudio/ppdo-cli-release/blob/main/SECURITY.md)
- Licence: free to use under the [ppdo-cli Free Use Licence](https://github.com/PPDOStudio/ppdo-cli-release/blob/main/LICENSE)
- ppdo-cli is part of [Power Platform DevOps Studio](https://powerplatformdevops.studio/).
