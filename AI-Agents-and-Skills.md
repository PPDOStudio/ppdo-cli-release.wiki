# AI agents and skills

ppdo-cli is built for coding agents such as Claude Code and GitHub Copilot. The person signs in and decides how much each environment allows; the agent runs commands and reads JSON back.

## Why it suits agents

- **Sign in once, outside the agent.** Commands never start a sign-in. When a token is missing they exit with code 3 and print the command for you to run. See [Signing in](Signing-In).
- **The mode is your decision, not the agent's.** A `read-only` environment can't be changed through ppdo-cli, and an agent can't widen a mode without a person at a terminal. See [Safety modes](Safety-Modes).
- **Predictable output.** JSON on stdout, one JSON error on stderr, and stable exit codes. See [Output and errors](Output-and-Errors).
- **One tool for both services.** The same commands, options and output for Dataverse and Azure DevOps, with retries, paging and errors handled.

## Install the skills

ppdo-cli ships five agent skills that teach an agent the commands and how to use them safely:

| Skill | Covers |
|---|---|
| `ppdo-cli` | Load first: checking the account and environment, modes, exit codes, output, and the raw `api` commands |
| `ppdo-cli-dataverse` | Data, metadata, solutions and source folders, flows and plug-ins, security, and finding out why something failed or changed |
| `ppdo-cli-devops` | Repos, pull requests, work items, pipelines and failed runs |
| `ppdo-cli-data` | Configuration data with `dv data`: the `reference-data` folder and its file formats, overlays, deletes, errors, the conversion from Configuration Migration Tool files, and pipeline steps. See [Configuration data in source control](Configuration-Data-in-Source-Control) |
| `ppdo-cli-plugins` | Registering plug-ins from attributes: the attribute file `PluginRegistration.cs`, setting it up in a project, adding steps and Custom APIs, `dv plugin register`, and moving from spkl. See [Registering plug-ins from attributes](Registering-Plug-ins-from-Attributes) |

Together they list every `dv`, `ado` and `graph` command with all of its options.

Install them for your agent:

```
ppdo-cli skills install --target claude
ppdo-cli skills install --target copilot --scope repo
```

| Option | Effect |
|---|---|
| `--target claude` or `copilot` | The agent to install for |
| `--scope user` (default) or `repo` | Your user's skill folder, or the current repo's (`--path <repo>` for another repo). See the folders below. |
| `--link` | Link to the skills instead of copying them, so they follow the installed ppdo-cli (a junction on Windows, a symlink elsewhere) |
| `--force` | Overwrite skill folders that ppdo-cli didn't create |

| Agent | `--scope user` | `--scope repo` |
|---|---|---|
| Claude Code | `~/.claude/skills` | `<repo>/.claude/skills` |
| GitHub Copilot | `~/.copilot/skills` | `<repo>/.github/skills` |

`ppdo-cli skills list` shows where they are installed. `ppdo-cli skills uninstall` removes only the copies and links ppdo-cli made.

After you update ppdo-cli, run `skills install` again so copied skills match the new version, or install with `--link` once.

## Set up for an agent

1. Set up identities, groups and environments, with the modes you're comfortable with (see [Quick start](Quick-Start)).
2. Sign in: `ppdo-cli auth login`.
3. In each project repo, pin the environments the agent should use: `ppdo-cli env pin dev platform` (see [Working with several environments](Working-with-Several-Environments#pin-environments-to-a-repo)).
4. Install the skills.

The skills tell the agent to run `ppdo-cli whoami` first, to check the mode against its plan, to tell you which environment and account it will use before it changes anything, and to stop and ask you when a command exits 3 or 7.

For configuration data, the `ppdo-cli-data` skill tells the agent to show you the plan (`dv data import --check`) before an import and each delete (`dv data delete --check`) before a delete, and never to pass `--yes` to `dv data delete` without your approval for that run.

## When the agent is blocked

| Exit code | What happened | What you do |
|---|---|---|
| 3 | No valid sign-in | Run the `ppdo-cli auth login …` command the agent shows you |
| 7 | The environment's mode doesn't allow the command | Decide: run it yourself, use another environment, or change the group's mode at your terminal |
| 8 | The account lacks permission in the service | Give the account the role, or use another identity |
