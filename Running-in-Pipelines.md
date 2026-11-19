# Running in pipelines

In a pipeline or a one-off job, `dv`, `ado` and `graph` commands can run as an **app** (a service principal) with **no configuration at all**: no identity, group or environment, and nothing saved, not even a token cache.

## Run as an app

`--client-id` turns this on. Nothing else does, not even an environment variable, so an app ID left over in a shell can't change who a command runs as.

```
ppdo-cli dv api GET WhoAmI \
  --env https://contoso-uat.crm.dynamics.com \
  --tenant contoso.onmicrosoft.com \
  --client-id <app-id>
```

| Option | Meaning |
|---|---|
| `--client-id <id>` | The app (client) ID |
| `--tenant <id\|domain>` | The app's tenant |
| `--env <url or name>` | The target. For Dataverse, the environment URL. For Azure DevOps, `https://dev.azure.com/<org>/<project>`. A configured environment name works too. |
| `--certificate <pem\|pfx>` | Sign in with a certificate instead of a secret: a PEM file with the private key and the certificate, or a PFX file without a password |
| `--mode <mode>` | `read-only` (default), `read-write` or `full`. See [Safety modes](Safety-Modes). |

The secret comes from the `PPDEVOPS_CLIENT_SECRET` environment variable. At a terminal, ppdo-cli asks for it when the variable isn't set. The mode is always `--mode`, never a group's, and it is `read-only` unless you raise it, so a pipeline step can only write when you say so.

## What the app needs

- **Dataverse:** an application user for the app in each environment, with a security role that allows what the commands do.
- **Azure DevOps:** the app added as a user in the organization, with access to the project.

## Azure Pipelines

Map the secret variable into the step's environment. Pin the ppdo-cli version, so a new beta can't change a release:

```yaml
steps:
  - task: NodeTool@0
    inputs:
      versionSpec: '24.x'

  - script: npm install -g @ppdostudio/ppdo-cli@1.0.0-beta.2
    displayName: Install ppdo-cli

  - script: >
      ppdo-cli dv solution import out/MySolution_managed.zip
      --env https://contoso-uat.crm.dynamics.com
      --tenant contoso.onmicrosoft.com
      --client-id $(clientId)
      --mode read-write
      --settings @settings/uat.json
      --async
    displayName: Import MySolution into UAT
    env:
      PPDEVOPS_CLIENT_SECRET: $(clientSecret)
```

## GitHub Actions

```yaml
steps:
  - uses: actions/setup-node@v4
    with:
      node-version: 24

  - run: npm install -g @ppdostudio/ppdo-cli@1.0.0-beta.2

  - name: Check the solution in source control matches dev
    env:
      PPDEVOPS_CLIENT_SECRET: ${{ secrets.DATAVERSE_CLIENT_SECRET }}
    run: >
      ppdo-cli dv solution sync solutions/MySolution --check
      --env https://contoso-dev.crm.dynamics.com
      --tenant contoso.onmicrosoft.com
      --client-id ${{ vars.DATAVERSE_CLIENT_ID }}
```

`sync --check` exits with code 6 when the environment has changes that aren't in the repo, which fails the step. See [Solutions in source control](Solutions-in-Source-Control#keep-it-up-to-date-sync).

## Tips

- Each command exits with a meaningful code (see [Output and errors](Output-and-Errors#exit-codes)), so a pipeline step fails when a command does.
- `dv solution import` without `--async` only starts the import. In a pipeline, pass `--async` so the step waits and fails if the import fails.
- After the solution import, `dv data import` writes the configuration data, and `dv data delete --yes` does the deletes as a separate step. `--log-file <file>` keeps the progress and the result of each as a pipeline artifact. See [Configuration data in source control](Configuration-Data-in-Source-Control#in-a-pipeline).
- `-o ndjson` and `-q` make output easy to process in later steps.
- For a long-lived service account that you also use from your own machine, an identity with `--method spn` is an alternative. See [Signing in](Signing-In#sign-in-methods).
- For Azure DevOps only, an identity with `--method pat` and `--pat-env <VAR>` reads a personal access token from that variable. See [Signing in](Signing-In#in-a-pipeline).
