# Troubleshooting

Start with `ppdo-cli whoami --check`. It shows which environment, mode and account each service uses, and calls each service to confirm the account works. Add `-v` to any command to see the requests it sends (secrets and tokens are redacted).

## Sign-in

**"identity 'x' is not signed in" (exit code 3)**
Run the command in the hint, for example `ppdo-cli auth login work`. Commands never sign in by themselves.

**"DPAPI decrypt failed" in `auth status` or `whoami`**
The token cache was written by another Windows user, another computer, or an earlier ppdo-cli version. Run `ppdo-cli auth login <identity>`: the new sign-in replaces the cache.

**"signed in as other@contoso.com, but identity 'work' expects you@contoso.com"**
The browser used another account. Run the sign-in again and pick the right account, or use the **Copy sign-in link** button on the sign-in page to finish in a browser profile that has the right account. See [Signing in](Signing-In#the-browser-sign-in-page).

**Several sign-in tabs are open and you don't know which is which**
Match the sign-in ID in each tab title (for example `K7Q4-MD2X`) with the one your terminal printed.

**"This sign-in link isn't active"**
The link belongs to another sign-in, or to one that has finished or expired (after 5 minutes). Use the link your terminal printed most recently, or run `ppdo-cli auth login` again.

**"the Windows broker is unavailable"**
Switch the identity to the browser method: `ppdo-cli identity update <identity> --method browser`.

**"storing a PAT for 'x' needs a person at a terminal" (exit code 7)**
Run `ppdo-cli auth login <identity>` yourself, in a terminal. An agent or a script can't store a PAT.

**"the PAT belongs to other@contoso.com, but identity 'x' expects you@contoso.com"**
The PAT was created by another account. Create it while signed in to Azure DevOps as the identity's `--username`, or fix the username with `ppdo-cli identity update`.

**"this PAT is also stored for identity 'y', which is for another organization"**
The PAT is probably for "All accessible organizations". Create a PAT for this one organization only.

**"the PAT for 'x' was rejected" or "expired" (exit code 3)**
The PAT expired, was revoked, lacks a scope the command needs, or is for another organization. Create a new one with the scopes you need and run `ppdo-cli auth login <identity> --expires <date>` (or set the identity's `pat_env` variable).

**"refusing to send the PAT for 'x' to organization 'y'" (exit code 7)**
A PAT identity reaches its own organization only. Use another identity for the other organization.

**"refusing to store a PAT unencrypted: DPAPI is not available"**
On Windows, reinstall ppdo-cli so npm installs the optional `@azure/msal-node-extensions` package, or set `--pat-env` on the identity and keep the PAT in that variable.

**A sign-in needs MFA again, or a policy changed**
The error says your session needs a fresh sign-in. Run `ppdo-cli auth login <identity>`.

## Modes and permissions

**"blocked: this command writes; mode is 'read-only'" (exit code 7)**
The environment's group doesn't allow the command. Use an environment whose group allows it, or change the group's mode yourself at a terminal: `ppdo-cli group update <group> --mode read-write`. See [Safety modes](Safety-Modes).

**Exit code 7 when adding or moving an environment, or changing a mode**
Widening what commands may change needs a person at a terminal. Run the command yourself, not through an agent or a script.

**Exit code 8 (forbidden)**
The account signed in, but lacks permission in Dataverse or Azure DevOps. Give it the security role or project permission, or use another identity.

## Configuration

**"no environment selected" (exit code 2)**
Pass `--env <name>`, or set a default with `ppdo-cli env use <name>`. `ppdo-cli env list` shows the names.

**ppdo-cli stops with an error naming config.json**
The file breaks a rule, for example a typo in a mode, or the same URL in two environments. Fix the file, or undo the hand edit. See [Configuration files](Configuration-Files#when-the-file-is-wrong).

**A notice about config.toml or .ppdevops.toml**
These are files from earlier versions. ppdo-cli doesn't read them. Set up again with the `identity`, `group` and `env` commands, then delete the old files.

## Configuration data

These are errors of the `dv data` commands. See [Configuration data in source control](Configuration-Data-in-Source-Control#errors) for the full list.

**"the folder has overlays (…): give --overlay &lt;name&gt; or --no-overlay" (exit code 2)**
The folder has values for single environments, so each import must say which to use. Pass `--overlay <name>` for the target environment, or `--no-overlay` for the base values only. In a pipeline, `--environment-name <name>` selects the overlay of that name when it exists.

**"--environment-name cannot be used with --overlay or --no-overlay" (exit code 2)**
`--environment-name` selects the overlay itself. Give only `--environment-name`.

**"a data file header does not agree with the schema; the schema changed after the export" (exit code 1)**
A schema file changed and the data files were not exported again. Run `ppdo-cli dv data export <folder>` against the source environment, commit the result, then import.

**"a lookup has no target in the environment" (exit code 1)**
The error lists each record and column. No write was sent. Import the table of the target too, give the GUID that the target has in that environment in an overlay, or set `missingLookup: skip` for the column in the schema file. For `{ $expr: businessunit.root }`, the environment must have exactly one business unit with no parent. For a role link, the business unit of the team or user must have a copy of the role: import the solution with the role first.

**"dv data delete needs a confirmation: no person at a terminal can give it" (exit code 7)**
`dv data delete` waits for a person to type `delete`. Run it yourself at a terminal. In a pipeline, review `dv data delete --check` first, then pass `--yes`.

**"blocked: the plan has requests that need mode 'full'" (exit code 7)**
A record delete, a link removal and a bypass of plug-ins or flows need a `full` group (with `--client-id`: `--mode full`). The error lists what needs it. See [Safety modes](Safety-Modes).

**"this command runs against one environment" or "writes go to one environment at a time" (exit code 2)**
A `reference-data` folder has one source environment, and a run has one target. Pass `--env` with one name, and no `--group`.

**An import right after a solution import waits**
A new or changed table can need some minutes before it accepts bulk requests. The import waits and sends the request again. Run with `-v` or `--log-file <file>` to see the progress.

## PowerShell

**A list such as `--env dev,uat` or `--select name,accountnumber` doesn't work**
PowerShell splits unquoted commas into separate arguments. Quote the value: `--env 'dev,uat'`.

**JSON passed on the command line arrives broken**
Windows PowerShell 5.1 changes quotes in arguments. Put the JSON in a file and pass `--body @body.json`.

## Installation

**`npm install` fails with EEXIST on `ppdo-cli`**
The old unscoped `ppdo-cli` package is installed. Run `npm uninstall -g ppdo-cli`, then install `@ppdostudio/ppdo-cli@beta` again.

**`ppdo-cli` isn't found after installing**
npm's global folder isn't on your PATH. `npm prefix -g` shows the folder; add it (on Windows) or its `bin` folder (elsewhere) to PATH.

## Network

**Requests fail behind a proxy**
ppdo-cli uses `HTTPS_PROXY` / `HTTP_PROXY` and `NO_PROXY`, and on Windows the system proxy from the registry when those aren't set. Run with `-v` to see where requests go.

**Certificate errors behind TLS inspection**
The proxy's root certificate must be in the operating system's certificate store, or set `SSL_CERT_FILE` to a file that holds it.

## Still stuck?

Open an issue at [PPDOStudio/ppdo-cli-release](https://github.com/PPDOStudio/ppdo-cli-release/issues). Include the command, the error JSON, `ppdo-cli --version` and the output of `whoami`. Remove tenant names, URLs and IDs you don't want to share.
