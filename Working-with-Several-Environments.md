# Working with several environments

Most commands run against one Dataverse environment or one Azure DevOps project. This page shows the ways to choose it, and how to read from several at once.

## Choose the environment for one command

Add `--env <name>` to any command:

```
ppdo-cli dv solution list --env uat
ppdo-cli ado pr list --env fabrikam-platform
```

## Change the default

`ppdo-cli env use <name>` makes an environment the default for its service (Dataverse or Azure DevOps):

```
ppdo-cli env use uat
ppdo-cli env current
```

`env current` prints the environment each service resolves to, and why.

## Pin environments to a repo

When you work on a project that always uses the same environments, pin them in the repo. Everyone working there, and every agent, then uses them:

```
ppdo-cli env pin dev platform
```

This writes `.ppdo-cli.json` at the git root:

```json
{
  "dataverse": "dev",
  "devops": "platform"
}
```

You can commit it. It names environments, not URLs, so each person needs environments with those names in their own configuration. `ppdo-cli env unpin` removes the pins, and deletes the file only when nothing else is in it. `env pin` keeps the other keys of the file, such as `plugins` (see [Configuration files](Configuration-Files#ppdo-clijson)).

The order in which ppdo-cli picks an environment is: `--env`, then `PPDEVOPS_DATAVERSE` / `PPDEVOPS_DEVOPS`, then `.ppdo-cli.json`, then the default. See [Configuration files](Configuration-Files#what-wins).

## Read from several environments at once

Pass a comma-separated list to `--env`, or `--group <name>` for every environment in a group, to any **read** command:

```
ppdo-cli dv solution get MySolution --env dev,uat,prod
ppdo-cli dv envvar list --group contoso-test -o table
```

You get one labelled result per environment. They run in parallel, a few at a time. Writes always go to one environment at a time, so a write command with several environments is refused.

In PowerShell, quote the list: `--env 'dev,uat,prod'`.

## Find environments to add

`ppdo-cli group discover <group>` lists every Dataverse environment the group's account can reach (through the Global Discovery Service), with its type and version, and marks the ones you have already added:

```
ppdo-cli group discover contoso-dev -o table
ppdo-cli group discover contoso-dev --add contoso-dev2,contoso-sandbox
```

`--add` takes environments by their URL name, or `all`. For a group that can write, a person at a terminal has to confirm it (see [Safety modes](Safety-Modes#widening-needs-a-person)).

## Use another account once

`--identity <name>` runs one command with another identity's account instead of the group's. The mode is still the environment's group's. Use it, for example, to check what a less privileged account can see.
