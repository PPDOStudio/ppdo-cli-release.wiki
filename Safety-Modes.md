# Safety modes

Every group has a **mode**. It limits what commands may change in the group's environments, whoever runs them: you, a script or an AI agent.

| Mode | Allows |
|---|---|
| `read-only` (the default) | Reads, plus requests that only read but use POST: a `$batch` of GETs, a solution export, a WIQL query |
| `read-write` | Everything except deletes |
| `full` | Everything: reads, writes and deletes |

A command that the mode doesn't allow stops **before anything is sent**, with exit code 7 and an error like:

```json
{"error": "blocked: this command writes; mode is 'read-only'", "service": "dataverse", "hint": "..."}
```

## How ppdo-cli decides

Every command has a **class**, shown by `ppdo-cli commands` and in the [Command reference](Command-Reference#command-classes):

| Class | Meaning | Allowed in |
|---|---|---|
| R | Read | every mode |
| W | Write | `read-write`, `full` |
| D | Delete | `full` |
| M | Depends on the HTTP method (`dv api`, `ado api`, `dv batch`) | checked per request |
| L | Local only: no request to a service (setup, `pack`, `unpack`) | every mode |

For `dv api`, `ado api` and `dv batch`, ppdo-cli checks each request, and each part of a `$batch`, on its own.

`dv data import` and `dv data delete` are class W, and they also check their plan before the first write. A record delete, a link removal and a bypass of plug-ins or flows need `full`. With `--check` they send reads only, so the plan works in a `read-only` group. See [Configuration data in source control](Configuration-Data-in-Source-Control).

`--dry-run` runs the same check and prints the request without sending it. A dry run of a blocked write also exits 7, so it is a safe way to ask "would this be allowed?".

## Choosing modes

- **Production:** `read-only`. Agents can investigate, but not change anything.
- **Test and UAT:** `read-write`. Imports and data fixes work; deletes don't.
- **Your own dev environment:** `full`.

Put environments with different risk in different groups, even if they use the same account. See [Identities, groups and environments](Identities-Groups-and-Environments#typical-layouts).

## Widening needs a person

Anything that would let commands change more needs a person typing at a terminal. These are:

- raising a group's mode;
- adding an environment to a group that can write, or moving one into it;
- pointing a writable environment, or its group's identity, somewhere new.

Without a terminal (for example from an agent or a script), the command exits 7. An agent therefore can't give itself more permission.

The same goes for `ppdo-cli group discover <group> --add ...` on a writable group: the person at the terminal confirms it.

## What modes don't do

- **They don't replace permissions in Dataverse or Azure DevOps.** The account still needs the right security roles and project permissions. A request the account isn't allowed to make fails with exit code 8.
- **A command run as an app has no group.** With `--client-id`, the mode comes from `--mode` instead (`read-only` by default). See [Running in pipelines](Running-in-Pipelines).

## Tokens stay where they belong

Tokens are sent only to the environment's own host or Azure DevOps organization. If a response redirects anywhere else, the token is dropped from the redirected request.
