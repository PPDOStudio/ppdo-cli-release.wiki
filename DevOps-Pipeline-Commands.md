# Azure DevOps: pipelines

Pipelines and their runs, logs and stages; pipeline environments with their approvals and checks; agent pools; and variable groups.

Every command also takes the [global options](Command-Reference#global-options). The **class** says what a command may do: see [Command reference](Command-Reference#command-classes).

| Command | Class | What it does |
|---|---|---|
| [`ado pipeline get`](#ado-pipeline-get) | R | One pipeline |
| [`ado pipeline list`](#ado-pipeline-list) | R | Pipelines in the project |
| [`ado pipeline run`](#ado-pipeline-run) | W | Queue a run |
| [`ado pipeline stages`](#ado-pipeline-stages) | R | The stages a run would have, from the expanded YAML |
| [`ado run cancel`](#ado-run-cancel) | W | Cancel a run |
| [`ado run get`](#ado-run-get) | R | Run status, stages and errors |
| [`ado run list`](#ado-run-list) | R | Runs of a pipeline (newest first) |
| [`ado run logs`](#ado-run-logs) | R | Step logs (tails), optionally only failed steps |
| [`ado run retry`](#ado-run-retry) | W | Re-run failed or canceled stages of a finished run |
| [`ado environment checks`](#ado-environment-checks) | R | An environment's approvals and checks, and which pipelines may use it |
| [`ado environment create`](#ado-environment-create) | W | Create a pipeline environment |
| [`ado environment list`](#ado-environment-list) | R | Pipeline environments in the project |
| [`ado environment permit`](#ado-environment-permit) | W | Allow a pipeline to use an environment |
| [`ado pool agents`](#ado-pool-agents) | R | A pool's agents: online, enabled, busy, version |
| [`ado pool list`](#ado-pool-list) | R | Agent pools |
| [`ado pool usage`](#ado-pool-usage) | R | How long jobs waited for an agent, and how many ran at once |
| [`ado vargroup create`](#ado-vargroup-create) | W | Create a variable group |
| [`ado vargroup get`](#ado-vargroup-get) | R | One variable group |
| [`ado vargroup list`](#ado-vargroup-list) | R | Variable groups in the project |
| [`ado vargroup set`](#ado-vargroup-set) | W | Add, change or remove variables (the rest are kept, secrets included) |

## ado pipeline

### ado pipeline get

One pipeline.

**Class:** R (Read)

```text
ppdo-cli ado pipeline get [options] <pipeline>
```

| Argument | Description |
|---|---|
| `pipeline` | Pipeline id, name or URL |

### ado pipeline list

Pipelines in the project.

**Class:** R (Read)

```text
ppdo-cli ado pipeline list [options]
```

| Option | Description |
|---|---|
| `--folder <path>` | Only pipelines in this folder |
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

### ado pipeline run

Queue a run.

**Class:** W (Write)

```text
ppdo-cli ado pipeline run [options] <pipeline>
```

`--param` sets YAML parameters (templateParameters); `--variable` sets runtime variables.

**Examples**

```text
ppdo-cli ado pipeline run deploy --branch main --param env=test --wait --logs-on-failure
```

| Argument | Description |
|---|---|
| `pipeline` | Pipeline id, name or URL |

| Option | Description |
|---|---|
| `--branch <ref>` | Branch to run (default: the pipeline's default) |
| `--param <k=v>` | YAML parameter (repeatable) |
| `--variable <k=v>` | Runtime variable (repeatable) |
| `--wait` | Wait for the run; non-zero exit unless it succeeds |
| `--logs-on-failure` | With `--wait`: include failed steps' log tails |
| `--skip-stage <stage>[,<stage>...]` | Stages not to run |
| `--only-stage <stage>[,<stage>...]` | Run only these stages |

### ado pipeline stages

The stages a run would have, from the expanded YAML.

**Class:** R (Read)

```text
ppdo-cli ado pipeline stages [options] <pipeline>
```

the stages a run would have, from the expanded YAML

Uses a preview run (nothing is queued), so templates and parameters are applied. Stage names are what `--skip-stage`, `--only-stage` and run retry `--stage` take.

| Argument | Description |
|---|---|
| `pipeline` | Pipeline id, name or URL |

| Option | Description |
|---|---|
| `--branch <ref>` | Branch to read the YAML from (default: the pipeline's default) |
| `--param <k=v>` | YAML parameter (repeatable) |

## ado run

### ado run cancel

Cancel a run.

**Class:** W (Write)

```text
ppdo-cli ado run cancel [options] <run>
```

| Argument | Description |
|---|---|
| `run` | Run id or its dev.azure.com URL |

### ado run get

Run status, stages and errors.

**Class:** R (Read)

```text
ppdo-cli ado run get [options] <run>
```

| Argument | Description |
|---|---|
| `run` | Run id or its dev.azure.com URL |

### ado run list

Runs of a pipeline (newest first).

**Class:** R (Read)

```text
ppdo-cli ado run list [options] <pipeline>
```

| Argument | Description |
|---|---|
| `pipeline` | Pipeline id, name or URL |

| Option | Description |
|---|---|
| `--branch <ref>` |  |
| `--result <result>` | (choices: "succeeded", "partiallySucceeded", "failed", "canceled") |
| `--reason <a,b>` | What triggered the run: manual, individualCI, batchedCI, schedule, scheduleForced, pullRequest, resourceTrigger, buildCompletion, triggered, userCreated, validateShelveset, checkInShelveset |
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

### ado run logs

Step logs (tails), optionally only failed steps.

**Class:** R (Read)

```text
ppdo-cli ado run logs [options] <run>
```

step logs (tails), optionally only failed steps

`--save <dir>` writes each step's log to `<dir>`/`<job>`-`<step>`.log as plain text (the whole log unless `--tail` is given) and prints the files instead of the logs.

| Argument | Description |
|---|---|
| `run` | Run id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--failed-only` |  |
| `--step <name>` | Steps whose name contains this text |
| `--tail <n>` | Last n lines per step (default 100, or all with `--save`; 0 = all) |
| `--timestamps` | Keep each line's timestamp |
| `--save <dir>` | Write one .log file per step to this folder |

### ado run retry

Re-run failed or canceled stages of a finished run.

**Class:** W (Write)

```text
ppdo-cli ado run retry [options] <run>
```

re-run failed or canceled stages of a finished run

Without `--stage`, every failed or canceled stage. Only the failed jobs in a stage run again unless `--all-jobs`.

| Argument | Description |
|---|---|
| `run` | Run id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--stage <stage>[,<stage>...]` | Stage names or display names |
| `--all-jobs` | Re-run every job in the stage, not only failed ones |
| `--wait` | Wait for the run; non-zero exit unless it succeeds |
| `--logs-on-failure` | With `--wait`: include failed steps' log tails |

## ado environment

### ado environment checks

An environment's approvals and checks, and which pipelines may use it.

**Class:** R (Read)

```text
ppdo-cli ado environment checks [options] <environment>
```

| Argument | Description |
|---|---|
| `environment` | Environment id or name |

### ado environment create

Create a pipeline environment.

**Class:** W (Write)

```text
ppdo-cli ado environment create [options] <name>
```

| Option | Description |
|---|---|
| `--description <description>` |  |

### ado environment list

Pipeline environments in the project.

**Class:** R (Read)

```text
ppdo-cli ado environment list [options]
```

| Option | Description |
|---|---|
| `--name <pattern>` | Name; a trailing `*` is a wildcard |
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

### ado environment permit

Allow a pipeline to use an environment.

**Class:** W (Write)

```text
ppdo-cli ado environment permit [options] <environment>
```

allow a pipeline to use an environment

Without it, a run that deploys to the environment waits for someone to permit it.

| Argument | Description |
|---|---|
| `environment` | Environment id or name |

| Option | Description |
|---|---|
| `--pipeline <id\|name\|url>` |  |

## ado pool

### ado pool agents

A pool's agents: online, enabled, busy, version.

**Class:** R (Read)

```text
ppdo-cli ado pool agents [options] <pool>
```

| Argument | Description |
|---|---|
| `pool` | Pool id or name |

| Option | Description |
|---|---|
| `--status <status>` | (choices: "online", "offline") |

### ado pool list

Agent pools.

**Class:** R (Read)

```text
ppdo-cli ado pool list [options]
```

| Option | Description |
|---|---|
| `--name <pattern>` | Pool name; a trailing `*` is a wildcard |
| `--legacy` | Include the old retired hosted pools |
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

### ado pool usage

How long jobs waited for an agent, and how many ran at once.

**Class:** R (Read)

```text
ppdo-cli ado pool usage [options] <pool>
```

how long jobs waited for an agent, and how many ran at once

From the pool's job requests: wait = queued until an agent was assigned; run = assigned until finished; peak = most jobs running at the same time. `--top` adds the pipelines that used the pool most.

| Argument | Description |
|---|---|
| `pool` | Pool id or name |

| Option | Description |
|---|---|
| `--since <when>` | 30m, 12h, 7d, 2w or a date (default 7d) |
| `--limit <n>` | Job requests to read (default 5000) |
| `--top <n>` | Busiest pipelines to show (default 5) |

## ado vargroup

### ado vargroup create

Create a variable group.

**Class:** W (Write)

```text
ppdo-cli ado vargroup create [options] <name>
```

create a variable group

A value of `@file` is read from the file; prefer that for secrets, so they stay out of the command line. Secret values are never shown, `--dry-run` included.

| Option | Description |
|---|---|
| `--variable <k=v\|k=@file>` | Plain variable (repeatable) |
| `--secret <k=v\|k=@file>` | Secret variable (repeatable) |
| `--description <description>` |  |

### ado vargroup get

One variable group.

**Class:** R (Read)

```text
ppdo-cli ado vargroup get [options] <group>
```

| Argument | Description |
|---|---|
| `group` | Variable group id or name |

### ado vargroup list

Variable groups in the project.

**Class:** R (Read)

```text
ppdo-cli ado vargroup list [options]
```

| Option | Description |
|---|---|
| `--name <pattern>` | Name filter; a trailing `*` is a wildcard |
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

### ado vargroup set

Add, change or remove variables (the rest are kept, secrets included).

**Class:** W (Write)

```text
ppdo-cli ado vargroup set [options] <group>
```

add, change or remove variables (the rest are kept, secrets included)

Azure DevOps replaces the whole group on every write, so ppdo-cli sends back every variable it doesn't change, with secrets left as they are. A secret can't be made plain or empty.

| Argument | Description |
|---|---|
| `group` | Variable group id or name |

| Option | Description |
|---|---|
| `--variable <k=v\|k=@file>` | Set a plain variable (repeatable) |
| `--secret <k=v\|k=@file>` | Set a secret variable (repeatable) |
| `--remove <name>` | Remove a variable (repeatable) |
| `--description <description>` |  |

<!-- Generated from `ppdo-cli --help` (version 1.0.0-beta.0). Regenerate instead of editing the command sections by hand. -->
