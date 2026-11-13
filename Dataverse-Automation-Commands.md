# Dataverse: flows, plug-ins and configuration

Environment variables, connection references and connections; cloud flows and other processes; plug-in registrations (also from attributes on the plug-in classes) and trace logs; and system jobs.

Every command also takes the [global options](Command-Reference#global-options). The **class** says what a command may do: see [Command reference](Command-Reference#command-classes).

| Command | Class | What it does |
|---|---|---|
| [`dv envvar get`](#dv-envvar-get) | R | One environment variable |
| [`dv envvar list`](#dv-envvar-list) | R | Environment variables with their default, current and effective values |
| [`dv envvar set`](#dv-envvar-set) | W | Set an environment variable's current value (creating the value row if needed) |
| [`dv connref get`](#dv-connref-get) | R | One connection reference |
| [`dv connref list`](#dv-connref-list) | R | Connection references and the connection each one uses |
| [`dv connref set`](#dv-connref-set) | W | Point a connection reference at a connection |
| [`dv connection list`](#dv-connection-list) | R | Connections you can use in this environment, and the references bound to each |
| [`dv workflow disable`](#dv-workflow-disable) | W | Turn processes off: those named, or every one in the solutions given |
| [`dv workflow enable`](#dv-workflow-enable) | W | Turn processes on: those named, or every one in the solutions given |
| [`dv workflow list`](#dv-workflow-list) | R | Processes, with whether each is on |
| [`dv workflow runs`](#dv-workflow-runs) | R | Recent runs of a cloud flow, newest first, with the error for failures |
| [`dv workflow summary`](#dv-workflow-summary) | R | Per solution: how many processes are on and off, and which are off |
| [`dv workflow swap-connref`](#dv-workflow-swap-connref) | W | Point a cloud flow at another connection reference |
| [`dv plugin assembly get`](#dv-plugin-assembly-get) | R | One assembly's version, size and SHA-256; save it or compare it with a DLL |
| [`dv plugin assembly list`](#dv-plugin-assembly-list) | R | Plugin assemblies with their versions |
| [`dv plugin inspect`](#dv-plugin-inspect) | L | Read the registration attributes of a plugin DLL and check them |
| [`dv plugin migrate`](#dv-plugin-migrate) | R | Print registration attributes for the classes of a DLL that use spkl attributes |
| [`dv plugin register`](#dv-plugin-register) | W | Register a plugin DLL from its attributes in a development environment |
| [`dv plugin stats`](#dv-plugin-stats) | R | Run statistics per plugin type: executions, failures, crashes, time |
| [`dv plugin step disable`](#dv-plugin-step-disable) | W | Turn plugin steps off: those named, or every step of an assembly |
| [`dv plugin step enable`](#dv-plugin-step-enable) | W | Turn plugin steps on: those named, or every step of an assembly |
| [`dv plugin step list`](#dv-plugin-step-list) | R | Steps with their plugin type, assembly, message, table and state |
| [`dv plugin trace get`](#dv-plugin-trace-get) | R | One trace log in full |
| [`dv plugin trace list`](#dv-plugin-trace-list) | R | Trace logs, newest first, with the error and trace cut to the useful lines |
| [`dv plugin tracing get`](#dv-plugin-tracing-get) | R | Show the plugin trace setting |
| [`dv plugin tracing set`](#dv-plugin-tracing-set) | W | Change the plugin trace setting |
| [`dv job cancel`](#dv-job-cancel) | W | Cancel a waiting, suspended or running system job |
| [`dv job get`](#dv-job-get) | R | Status of a system job |
| [`dv job list`](#dv-job-list) | R | System jobs, newest first |
| [`dv job wait`](#dv-job-wait) | R | Wait for a system job to finish; non-zero exit if it failed |

## dv envvar

### dv envvar get

One environment variable.

**Class:** R (Read)

```text
ppdo-cli dv envvar get [options] <name>
```

| Argument | Description |
|---|---|
| `name` | Schema name or definition id |

### dv envvar list

Environment variables with their default, current and effective values.

**Class:** R (Read)

```text
ppdo-cli dv envvar list [options]
```

| Option | Description |
|---|---|
| `--solution <name>[,<name>...]` | Only variables in these solutions |
| `--name <pattern>` | Schema name; `*` is a wildcard |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv envvar set

Set an environment variable's current value (creating the value row if needed).

**Class:** W (Write)

```text
ppdo-cli dv envvar set [options] <name>
```

set an environment variable's current value (creating the value row if needed)

The value is checked against the variable's type: a number, valid JSON, or yes/no for a boolean (true/false are stored as yes/no).

| Argument | Description |
|---|---|
| `name` | Schema name or definition id |

| Option | Description |
|---|---|
| `--value <text>\|@file\|-` | The value, a file with `@file`, or - for stdin |

## dv connref

### dv connref get

One connection reference.

**Class:** R (Read)

```text
ppdo-cli dv connref get [options] <name>
```

| Argument | Description |
|---|---|
| `name` | Logical name or id |

### dv connref list

Connection references and the connection each one uses.

**Class:** R (Read)

```text
ppdo-cli dv connref list [options]
```

| Option | Description |
|---|---|
| `--solution <name>[,<name>...]` | Only connection references in these solutions |
| `--name <pattern>` | Logical name; `*` is a wildcard |
| `--unbound` | Only those with no connection |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv connref set

Point a connection reference at a connection.

**Class:** W (Write)

```text
ppdo-cli dv connref set [options] <name>
```

point a connection reference at a connection

`--connection` is the connection's id, `<connector>`/`<id>`, or the connection's URL from Power Automate &gt; Connections; it must be a connection for the same connector.

| Argument | Description |
|---|---|
| `name` | Logical name or id |

| Option | Description |
|---|---|
| `--connection <id>\|<connector>/<id>\|<url>` | The connection |

## dv connection

### dv connection list

Connections you can use in this environment, and the references bound to each.

**Class:** R (Read)

```text
ppdo-cli dv connection list [options]
```

connections you can use in this environment, and the references bound to each

The id is what dv connref set `--connection` takes. Connections come from the Power Apps API with the environment's account: yours, and those shared with you.

| Option | Description |
|---|---|
| `--connector <name>` | E.g. `shared_commondataserviceforapps` or commondataserviceforapps |
| `--unused` | Only connections no connection reference here is bound to |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

## dv workflow

### dv workflow disable

Turn processes off: those named, or every one in the solutions given.

**Class:** W (Write)

```text
ppdo-cli dv workflow disable [options] [process...]
```

turn processes off: those named, or every one in the solutions given

Each process is tried once more after the others (a parent flow needs its child flows on first). Prints one result per process; exits 1 if any failed.

| Argument | Description |
|---|---|
| `process` | Process id or name |

| Option | Description |
|---|---|
| `--solution <name>[,<name>...]` | Only processes in these solutions |
| `--category <name>[,<name>...]` | Flow \| workflow \| business-rule \| action \| bpf (comma-separated) |

### dv workflow enable

Turn processes on: those named, or every one in the solutions given.

**Class:** W (Write)

```text
ppdo-cli dv workflow enable [options] [process...]
```

turn processes on: those named, or every one in the solutions given

Each process is tried once more after the others (a parent flow needs its child flows on first). Prints one result per process; exits 1 if any failed.

| Argument | Description |
|---|---|
| `process` | Process id or name |

| Option | Description |
|---|---|
| `--solution <name>[,<name>...]` | Only processes in these solutions |
| `--category <name>[,<name>...]` | Flow \| workflow \| business-rule \| action \| bpf (comma-separated) |

### dv workflow list

Processes, with whether each is on.

**Class:** R (Read)

```text
ppdo-cli dv workflow list [options]
```

| Option | Description |
|---|---|
| `--solution <name>[,<name>...]` | Only processes in these solutions |
| `--category <name>[,<name>...]` | Flow \| workflow \| business-rule \| action \| bpf (comma-separated) |
| `--state <state>` |  |
| `--name <pattern>` | Process name; `*` is a wildcard |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv workflow runs

Recent runs of a cloud flow, newest first, with the error for failures.

**Class:** R (Read)

```text
ppdo-cli dv workflow runs [options] <flow>
```

recent runs of a cloud flow, newest first, with the error for failures

`<flow>` is an id, a name, or a pasted make.powerautomate.com flow URL. Runs come from the flowrun table, which Dataverse fills a few minutes after a run and keeps for 28 days by default.

| Argument | Description |
|---|---|
| `flow` | Flow id, name or URL |

| Option | Description |
|---|---|
| `--state <state>` |  |
| `--since <when>` | Started in the last 30m, 12h, 7d, 2w, or since a date |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv workflow summary

Per solution: how many processes are on and off, and which are off.

**Class:** R (Read)

```text
ppdo-cli dv workflow summary [options]
```

per solution: how many processes are on and off, and which are off

Without `--solution`: every solution that contains processes (not Default).

| Option | Description |
|---|---|
| `--solution <name>[,<name>...]` | Only processes in these solutions |
| `--category <name>[,<name>...]` | Flow \| workflow \| business-rule \| action \| bpf (comma-separated) |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv workflow swap-connref

Point a cloud flow at another connection reference.

**Class:** W (Write)

```text
ppdo-cli dv workflow swap-connref [options] <flow>
```

point a cloud flow at another connection reference

Rewrites the flow definition on the server, replacing the logical name exactly (other names that start with it are left alone). Both references must be for the same connector.

| Argument | Description |
|---|---|
| `flow` | Flow id, name or URL |

| Option | Description |
|---|---|
| `--from <connref>` | Logical name to replace |
| `--to <connref>` | Logical name to use instead |

## dv plugin

### dv plugin assembly get

One assembly's version, size and SHA-256; save it or compare it with a DLL.

**Class:** R (Read)

```text
ppdo-cli dv plugin assembly get [options] <assembly>
```

one assembly's version, size and SHA-256; save it or compare it with a DLL

The hash is of the registered DLL's bytes, so `--compare` tells whether a local build is the one registered. An assembly in a plugin package has no content of its own to compare.

| Argument | Description |
|---|---|
| `assembly` | Assembly name or id |

| Option | Description |
|---|---|
| `--save <file.dll>` | Write the registered DLL to this file |
| `--compare <file.dll>` | Compare the registered DLL with this file |

### dv plugin assembly list

Plugin assemblies with their versions.

**Class:** R (Read)

```text
ppdo-cli dv plugin assembly list [options]
```

| Option | Description |
|---|---|
| `--solution <name>[,<name>...]` | Only assemblies in these solutions |
| `--name <pattern>` | Assembly name; `*` is a wildcard |
| `--hidden` | Include hidden (system) assemblies |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv plugin inspect

Read the registration attributes of a plugin DLL and check them.

**Class:** L (Local config or cache only)

```text
ppdo-cli dv plugin inspect [options] <file>
```

read the registration attributes of a plugin DLL and check them

Prints the manifest: each class with its steps, images, Custom API and workflow activity, from the registration attributes (PluginRegistration.cs) or spkl attributes. Reads the DLL without loading it (no .NET needed). Exits 1 if the attributes have an error.

See [Registering plug-ins from attributes](Registering-Plug-ins-from-Attributes).

| Argument | Description |
|---|---|
| `file` | The plugin assembly (.dll) |

### dv plugin migrate

Print registration attributes for the classes of a DLL that use spkl attributes.

**Class:** R (Read)

```text
ppdo-cli dv plugin migrate [options] <file>
```

print registration attributes for the classes of a DLL that use spkl attributes

For each class with CrmPluginRegistration, prints the PluginStep, CustomApi and WorkflowActivity attributes that give the same registration, with the Id of each step in the environment. Does not change source files. Lists what cannot be converted (images of type Both, Offline).

| Argument | Description |
|---|---|
| `file` | The plugin assembly (.dll) |

### dv plugin register

Register a plugin DLL from its attributes in a development environment.

**Class:** W (Write); D (Delete) with `--prune` or `--force`

```text
ppdo-cli dv plugin register [options] [file]
```

register a plugin DLL from its attributes in a development environment

Makes the environment match the attributes: the assembly, plugin types, steps, images, Custom APIs and workflow activities, in two change sets. Use --dry-run first: it prints the plan. Only for development environments: test and production get plugins through the solution. With no file, registers each assembly in plugins.assemblies of .ppdo-cli.json. Stops (exit 6) when a registered step or type is not in the code, unless --prune or --keep-undeclared; and when a Custom API column that cannot change has changed, unless --force. --prune and --force need mode full.

See [Registering plug-ins from attributes](Registering-Plug-ins-from-Attributes).

| Argument | Description |
|---|---|
| `file` | The plugin assembly (.dll) |

| Option | Description |
|---|---|
| `--solution <name>` | Add the assembly, steps and Custom APIs to this unmanaged solution |
| `--no-solution` | Do not use the solution of .ppdo-cli.json for this run |
| `--assembly` | Only the part assembly: content, plugin types, workflow activities |
| `--steps` | Only the part steps: steps and images |
| `--apis` | Only the part apis: Custom APIs, parameters and properties |
| `--prune` | Delete registered steps, images and types that the code does not declare |
| `--keep-undeclared` | Leave registered steps and images that the code does not declare |
| `--force` | Delete or replace Custom API rows when needed (columns that cannot change) |
| `--add-bound-apis` | With --solution: also add Custom APIs that use Define = false |

### dv plugin stats

Run statistics per plugin type: executions, failures, crashes, time.

**Class:** R (Read)

```text
ppdo-cli dv plugin stats [options]
```

| Option | Description |
|---|---|
| `--type <pattern>` | Plugin type name; matched anywhere unless it has a `*` |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv plugin step disable

Turn plugin steps off: those named, or every step of an assembly.

**Class:** W (Write)

```text
ppdo-cli dv plugin step disable [options] [step...]
```

turn plugin steps off: those named, or every step of an assembly

Prints one result per step; exits 1 if any failed.

| Argument | Description |
|---|---|
| `step` | Step id or name |

| Option | Description |
|---|---|
| `--assembly <name>` | Every (non-hidden) step of this assembly |

### dv plugin step enable

Turn plugin steps on: those named, or every step of an assembly.

**Class:** W (Write)

```text
ppdo-cli dv plugin step enable [options] [step...]
```

turn plugin steps on: those named, or every step of an assembly

Prints one result per step; exits 1 if any failed.

| Argument | Description |
|---|---|
| `step` | Step id or name |

| Option | Description |
|---|---|
| `--assembly <name>` | Every (non-hidden) step of this assembly |

### dv plugin step list

Steps with their plugin type, assembly, message, table and state.

**Class:** R (Read)

```text
ppdo-cli dv plugin step list [options]
```

| Option | Description |
|---|---|
| `--assembly <name>` | Assembly name |
| `--type <pattern>` | Plugin type name; matched anywhere unless it has a `*` |
| `--message <name>` | SDK message, e.g. Create, Update |
| `--table <logical name>` | Primary table, e.g. account |
| `--solution <name>[,<name>...]` | Only steps in these solutions |
| `--state <state>` |  |
| `--hidden` | Include hidden (system) steps |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv plugin trace get

One trace log in full.

**Class:** R (Read)

```text
ppdo-cli dv plugin trace get [options] <id>
```

| Argument | Description |
|---|---|
| `id` | Plugintracelogid |

### dv plugin trace list

Trace logs, newest first, with the error and trace cut to the useful lines.

**Class:** R (Read)

```text
ppdo-cli dv plugin trace list [options]
```

| Option | Description |
|---|---|
| `--type <pattern>` | Plugin type name; matched anywhere unless it has a `*` |
| `--message <name>` | SDK message, e.g. Create, Update |
| `--table <logical name>` | Primary table, e.g. account |
| `--correlation <id>` | Correlation id (one request and everything it triggered) |
| `--state <state>` | Only executions that threw an exception |
| `--since <when>` | 30m, 12h, 7d, 2w or a date |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv plugin tracing get

Show the plugin trace setting.

**Class:** R (Read)

```text
ppdo-cli dv plugin tracing get [options]
```

### dv plugin tracing set

Change the plugin trace setting.

**Class:** W (Write)

```text
ppdo-cli dv plugin tracing set [options] <level>
```

| Argument | Description |
|---|---|
| `level` | Off \| exception (traces only when a plugin throws) \| all |

## dv job

### dv job cancel

Cancel a waiting, suspended or running system job.

**Class:** W (Write)

```text
ppdo-cli dv job cancel [options] <id>
```

| Argument | Description |
|---|---|
| `id` | Asyncoperationid |

### dv job get

Status of a system job.

**Class:** R (Read)

```text
ppdo-cli dv job get [options] <id>
```

| Argument | Description |
|---|---|
| `id` | Asyncoperationid |

### dv job list

System jobs, newest first.

**Class:** R (Read)

```text
ppdo-cli dv job list [options]
```

`--type` takes an operation type number, e.g. 1 system event (async plugin), 10 workflow, 13 bulk delete, 54 execute async request (solution import/export), 57 rollup field.

| Option | Description |
|---|---|
| `--state <waiting\|suspended\|running\|succeeded\|failed\|canceled>` |  |
| `--name <pattern>` | Job name; `*` is a wildcard |
| `--type <n>` | Operation type number |
| `--since <when>` | Created in the last 30m, 12h, 7d, 2w, or since a date |
| `--limit <n>` | Return at most n rows (default 100) |
| `--all` | Return every row (no cap) |

### dv job wait

Wait for a system job to finish; non-zero exit if it failed.

**Class:** R (Read)

```text
ppdo-cli dv job wait [options] <id>
```

| Argument | Description |
|---|---|
| `id` | Asyncoperationid |

<!-- Generated from `ppdo-cli --help` (version 1.0.0-beta.0). Regenerate instead of editing the command sections by hand. -->
