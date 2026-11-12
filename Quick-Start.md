# Quick start

This page takes you from a fresh install to your first Dataverse and Azure DevOps commands. It takes about five minutes. You need ppdo-cli installed (see [Installation](Installation)).

ppdo-cli needs three things before it can run a command: an **identity** (the account to sign in as), a **group** (which identity to use and how much may change), and an **environment** (a Dataverse URL or an Azure DevOps project, in a group). [Identities, groups and environments](Identities-Groups-and-Environments) explains them in full.

## 1. Add an identity

An identity is one account in one tenant. This one signs in with a browser:

```
ppdo-cli identity add work --tenant contoso.onmicrosoft.com --username you@contoso.com
```

`--method` picks another way to sign in: `broker` (Windows single sign-on), `device_code`, `az_cli` or `spn` (a service principal). See [Signing in](Signing-In).

## 2. Add a group

A group says which identity its environments use, and its **mode** says how much commands may change there. A new group is `read-only` unless you say otherwise:

```
ppdo-cli group add contoso-dev --identity work --mode full
ppdo-cli group add contoso-prod --identity work
```

`full` allows reads, writes and deletes; `read-write` everything except deletes; `read-only` reads only. See [Safety modes](Safety-Modes).

## 3. Add environments

An environment is one Dataverse environment or one Azure DevOps project. Each belongs to one group:

```
ppdo-cli env add dev --in contoso-dev --dataverse https://contoso-dev.crm.dynamics.com
ppdo-cli env add prod --in contoso-prod --dataverse https://contoso.crm.dynamics.com
ppdo-cli env add platform --in contoso-dev --devops-org contoso --devops-project platform
```

Not sure of the URLs? Once you have signed in (next step), `ppdo-cli group discover contoso-dev` lists every Dataverse environment the group's account can reach, and `--add` adds them.

## 4. Sign in

```
ppdo-cli auth login work
```

Your browser opens on a ppdo-cli sign-in page, then goes on to Microsoft. When you finish, the terminal shows `signed in`. Commands never ask you to sign in by themselves: if a token is missing, they stop with exit code 3 and print the `ppdo-cli auth login` command to run.

## 5. Choose the defaults and check

Make `dev` and `platform` the environments commands use when you don't name one:

```
ppdo-cli env use dev
ppdo-cli env use platform
ppdo-cli whoami --check
```

`whoami` shows, for Dataverse and for Azure DevOps, the environment, its group and mode, and the account. `--check` calls each service to confirm the account works.

## 6. Run some commands

Dataverse:

```
ppdo-cli dv api GET WhoAmI
ppdo-cli dv query accounts --select name,accountnumber --top 5
ppdo-cli dv solution list --unmanaged
```

Azure DevOps:

```
ppdo-cli ado repo list
ppdo-cli ado pr list --status active
ppdo-cli ado pipeline list
```

Output is JSON. Add `-o table` for something easier to read in a terminal. To run against another environment once, add `--env prod`.

## Next steps

- Let an AI agent use ppdo-cli: [AI agents and skills](AI-Agents-and-Skills).
- Pin environments to a repo, or read from several at once: [Working with several environments](Working-with-Several-Environments).
- Move a solution from dev to test: [Moving solutions between environments](Moving-Solutions-Between-Environments).
- Find a command: [Command reference](Command-Reference), or `ppdo-cli commands`.
