# Identities, groups and environments

ppdo-cli's configuration has three parts. Together they answer two questions for every command: **which account** signs in, and **how much** the command may change.

![How ppdo-cli's config works: a group uses an identity and holds environments; the modes read-only, read-write and full; every command picks an environment, signs in, checks the mode and sends](https://raw.githubusercontent.com/PPDOStudio/ppdo-cli-release/main/docs/assets/config-model.svg)

| Part | What it is | Example |
|---|---|---|
| **Identity** | One account in one tenant, and how it signs in | `work`: you@contoso.com, browser sign-in |
| **Group** | An identity and a [mode](Safety-Modes), for a set of environments | `contoso-dev`: identity `work`, mode `full` |
| **Environment** | One Dataverse URL or one Azure DevOps project, in exactly one group | `dev`: https://contoso-dev.crm.dynamics.com |

An environment gets its account and its mode from its group. So the mode is a property of the environment you run against, not of the command or the agent.

## How a command picks them

1. **Environment.** `--env <name>` if you pass it. Otherwise ppdo-cli takes the first of these that is set:
   - `PPDEVOPS_DATAVERSE` or `PPDEVOPS_DEVOPS`;
   - the repo's `.ppdo-cli.json`;
   - the default from `ppdo-cli env use`.
2. **Identity.** The environment's group names it. `--identity <name>` (or `PPDEVOPS_IDENTITY`) uses another one for a single command.
3. **Mode.** Always the group's. ppdo-cli checks it before any request is sent.

`ppdo-cli whoami` shows the result for Dataverse and for Azure DevOps, and where each part came from.

## Rules that keep it unambiguous

ppdo-cli refuses any change that breaks these, and checks them again each time it reads the configuration:

- An environment name is used once, in one group only.
- A Dataverse URL or DevOps project belongs to one environment only, so it always has exactly one account and one mode. (URLs are compared without case.)
- Every environment has a Dataverse URL or a DevOps project.
- A group whose identity uses a PAT holds only DevOps projects in that PAT's organization. See [Signing in](Signing-In#azure-devops-with-a-pat).

This is what makes the modes safe: a production environment in a `read-only` group can't also be reached through a writable group.

## Typical layouts

**One account, separate risk levels.** One identity, and a group per mode:

```
ppdo-cli identity add work --tenant contoso.onmicrosoft.com --username you@contoso.com
ppdo-cli group add contoso-dev  --identity work --mode full
ppdo-cli group add contoso-test --identity work --mode read-write
ppdo-cli group add contoso-prod --identity work                # read-only
ppdo-cli env add dev  --in contoso-dev  --dataverse https://contoso-dev.crm.dynamics.com
ppdo-cli env add uat  --in contoso-test --dataverse https://contoso-uat.crm.dynamics.com
ppdo-cli env add prod --in contoso-prod --dataverse https://contoso.crm.dynamics.com
```

**Different accounts for different services or tenants.** Put each account in its own group. For example, Dataverse through your work account and Azure DevOps through a different organization's account:

```
ppdo-cli identity add client --tenant fabrikam.onmicrosoft.com --username you@fabrikam.com
ppdo-cli group add fabrikam-devops --identity client --mode read-write
ppdo-cli env add fabrikam-platform --in fabrikam-devops --devops-org fabrikam --devops-project platform
```

**A pipeline or a service account.** An identity with `--method spn`, or no configuration at all: see [Running in pipelines](Running-in-Pipelines).

## Managing them

| To | Run |
|---|---|
| See everything | `ppdo-cli identity list`, `ppdo-cli group list`, `ppdo-cli env list` |
| Change an identity | `ppdo-cli identity update <name> ...` |
| Change a group's mode | `ppdo-cli group update <name> --mode <mode>` |
| Move an environment to another group | `ppdo-cli env move <name> --to <group>` |
| Rename an environment | `ppdo-cli env rename <old> <new>` |
| Remove one | `ppdo-cli identity remove`, `group remove`, `env remove` |

Raising a group's mode, or adding or moving an environment into a group that can write, needs a person at a terminal. See [Safety modes](Safety-Modes#widening-needs-a-person).

All options are in [Setup and sign-in commands](Setup-and-Sign-In-Commands). The file these commands write is described in [Configuration files](Configuration-Files).
