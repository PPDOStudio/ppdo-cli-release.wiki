# Moving solutions between environments

This guide moves a solution from one Dataverse environment to another: export from the source, import into the target with deployment settings, and check the result. The examples move `MySolution` from `dev` to `uat`.

## Before you start

Check the source and target, their accounts and their modes:

```
ppdo-cli env list
ppdo-cli whoami --env uat
```

Exporting is a read, so it works in any mode. Importing and publishing are writes, so the target's group must be `read-write` or `full` (see [Safety modes](Safety-Modes)).

## 1. Look at the solution

```
ppdo-cli dv solution get MySolution --env dev,uat
ppdo-cli dv solution dependencies MySolution --env dev
```

`get` with two environments shows the version in each side by side. `dependencies` lists what the solution needs that isn't in it.

## 2. Export

```
ppdo-cli dv solution export MySolution --env dev --managed --save MySolution_managed.zip
```

`export` waits for the export to finish and writes the zip. `--both` exports the unmanaged and the managed solution together (`MySolution.zip` and `MySolution_managed.zip`).

## 3. Prepare the deployment settings

Environment variables, connection references and flow owners usually differ per environment. Put the target's values in a settings file:

```json
{
  "EnvironmentVariables": [
    { "SchemaName": "contoso_ApiUrl", "Value": "https://api-uat.contoso.com" }
  ],
  "ConnectionReferences": [
    {
      "LogicalName": "contoso_sharedoffice365_ref",
      "ConnectionId": "00000000000000000000000000000000",
      "ConnectorId": "/providers/Microsoft.PowerApps/apis/shared_office365"
    }
  ],
  "Workflows": [
    { "Name": "Notify on new case", "WorkflowId": "00000000-0000-0000-0000-000000000001", "UserEmail": "flows@contoso.com" }
  ]
}
```

These commands help you find the values in the target:

```
ppdo-cli dv envvar list --env uat
ppdo-cli dv connref list --env uat
ppdo-cli dv connection list --env uat
```

## 4. Import

```
ppdo-cli dv solution import MySolution_managed.zip --env uat --settings @settings.json --async --activate-flows
```

What happens:

1. ppdo-cli **stages** the file first. If the target is missing a dependency, it stops with exit code 6 and lists what is missing.
2. It starts the import as a system job.
3. With `--async` it waits for the job to finish. Without `--async` it prints the job ID and exits; that doesn't mean the import worked. Run `ppdo-cli dv job wait <id>` to wait for it later.

Useful options:

| Option | Effect |
|---|---|
| `--settings @settings.json` | Applies environment variables, connection references and flow owners |
| `--activate-flows`, `--activate-workflows`, `--activate-plugins` | Turn on the solution's cloud flows, classic processes or plug-in steps after the import (with `--async`) |
| `--publish-changes` | Publishes all customizations after the import (with `--async`) |
| `--skip-lower-version` | Does nothing if the same or a newer version is installed |
| `--overwrite-unmanaged` | Replaces unmanaged customizations in the target |
| `--dry-run` | Stages the file (reporting missing dependencies) and prints the import request, without importing |

On a new install, flows and workflows arrive on or off as the file has them, and plug-in steps arrive off. On an update, they stay as they were. The `--activate-…` options only turn things on, never off.

## 5. Upgrades: removing what the new version dropped

Importing a newer managed version is an **update** by default: components the new version no longer has stay in the target. To remove them:

- `--upgrade` does the upgrade in one step, deleting those components and their data.
- `--holding` imports the new version as `MySolution_Upgrade`. Then `ppdo-cli dv solution promote MySolution` applies it.

Deleting components counts as a delete, so `promote` needs a `full` group. Check with the owners of the data first.

## 6. Check the result

```
ppdo-cli dv solution get MySolution --env dev,uat
ppdo-cli dv solution history MySolution --env uat --limit 5
```

If the import failed:

```
ppdo-cli dv solution import-results MySolution --env uat
```

This shows the result, the counts per status and each failed component with its error. `ppdo-cli dv solution history --state failed --env uat` lists recent failed operations.

## Related

- [Solutions in source control](Solutions-in-Source-Control): keep the solution in git and build the zip from it.
- [Configuration data in source control](Configuration-Data-in-Source-Control): import the configuration data of the solution after the solution import.
- [Running in pipelines](Running-in-Pipelines): run the import from a pipeline as a service principal.
- All options: [Dataverse: solutions](Dataverse-Solution-Commands).
