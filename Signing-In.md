# Signing in

Each [identity](Identities-Groups-and-Environments) signs in one way, set by its `--method`. You sign in once with `ppdo-cli auth login`. After that, commands use and refresh the cached tokens on their own.

**Commands never prompt for a sign-in.** If an identity has no valid session, the command stops with exit code 3 and prints the command to run:

```json
{"error": "identity 'work' is not signed in", "hint": "run: ppdo-cli auth login work"}
```

This keeps agents and scripts from getting stuck on a sign-in prompt. A person signs in, and the agent carries on.

## Sign-in methods

| Method | How it signs in | Good for |
|---|---|---|
| `browser` (default) | Opens your browser on a ppdo-cli page, then on to Microsoft | Most people |
| `broker` | Windows single sign-on through the Windows account broker (WAM) | Windows, when your work account is the one you're signed in with |
| `device_code` | Prints a code to enter at microsoft.com/devicelogin | A machine with no browser, or a remote session |
| `az_cli` | Uses the Azure CLI's own sign-in (`az login`), optionally with its own `--config-dir` | When you already use the Azure CLI |
| `spn` | A service principal: client ID plus a secret (`--secret-env`) or a certificate (`--certificate`) | Unattended jobs |
| `pat` | An Azure DevOps personal access token, for one organization (`--organization`) | Azure DevOps, when an Entra sign-in is blocked. See [below](#azure-devops-with-a-pat) |

`browser`, `broker`, `device_code` and `pat` need `--username`. A sign-in as any other account is refused, so the wrong account can't end up in the cache.

By default, user sign-ins go through the Azure CLI's public client app. Set `--client-id` on the identity only to sign in through your own app registration.

## Signing in and out

| To | Run |
|---|---|
| Sign in one identity | `ppdo-cli auth login <identity>` |
| Sign in every identity your default environments need | `ppdo-cli auth login` |
| Sign in the identity an environment uses | `ppdo-cli auth login --env <name>` |
| Use the device code flow once | `ppdo-cli auth login <identity> --device-code` |
| See who is signed in, and token expiry | `ppdo-cli auth status` |
| Sign out | `ppdo-cli auth logout <identity>` (or `--all`) |
| Get a token for your own script | `ppdo-cli auth token --service dv` (or `ado`, or `--scope <scope>`) |

`auth token` doesn't print to a terminal unless you add `--show`, so a token doesn't end up on screen by accident.

For `az_cli` identities, run `az login` (with the identity's `AZURE_CONFIG_DIR`, if it has one) instead of `auth login`.

## The browser sign-in page

With the `browser` method, ppdo-cli opens its own page first, at `http://localhost:<port>/sign-in/<id>`. It shows:

- the account, tenant and identity you're about to sign in;
- the environments that use this identity, with their modes;
- a **Continue to Microsoft sign-in** button;
- a **Copy sign-in link** button, to finish the sign-in in another browser or browser profile on this computer. Use it when the browser that opened is signed in to Microsoft as someone else.

The page expires after 5 minutes. After Microsoft, you land on a **Signed in** page that closes itself after 10 seconds, or a page that explains why the sign-in failed and how to try again.

### Sign-in IDs

Each browser sign-in has an ID, such as `K7Q4-MD2X`. It appears in the terminal line that opens the browser, in the page URL, in the tab title, and on the page itself. Each sign-in also gets a colour, used for the tab's icon and a stripe on the page. With several sign-ins open at once, match each tab to its terminal by the ID.

A link with another ID, or an old one, shows "This sign-in link isn't active" and nothing else.

## Azure DevOps with a PAT

Use a personal access token (PAT) only when an Entra sign-in to Azure DevOps isn't possible, for example on a device that Conditional Access blocks. A PAT lives for months, carries its own access, and skips the device checks a sign-in gets, so ppdo-cli limits what it can do:

- **One organization.** A `pat` identity names one Azure DevOps organization. ppdo-cli sends the PAT to `https://dev.azure.com/<organization>/` only, and checks this on every request. A group that uses the identity can hold only DevOps environments of that organization. The PAT never goes to Dataverse or Graph.
- **A person enters it.** Only a person at a terminal can store a PAT, and the input is hidden. Agents can't sign in, store, change or re-point it. Changing a writable group's PAT identity needs a person too (see [Safety modes](Safety-Modes)).
- **Azure DevOps confirms it first.** Before ppdo-cli keeps a PAT, Azure DevOps must confirm it belongs to the identity's `--username`.
- **Never shown.** No command shows it: not `auth token`, `auth status`, `whoami`, `--dry-run` or `-v`. Child processes (az, dotnet, the browser) don't get the variable that holds it.

### Set it up

```
ppdo-cli identity add ado --method pat --organization contoso --username you@contoso.com
ppdo-cli group add contoso-ado --identity ado --mode read-write
ppdo-cli env add platform --in contoso-ado --devops-org contoso --devops-project platform
ppdo-cli auth login ado --expires 2026-12-31
ppdo-cli whoami --check
```

`auth login` shows the organization and the environments that will use the PAT, then asks for it. Paste it; nothing appears as you type.

### Create the PAT

In Azure DevOps, go to **User settings > Personal access tokens > New Token**:

- **Organization:** this one organization, not "All accessible organizations". ppdo-cli refuses a PAT that is already stored for an identity of another organization.
- **Scopes:** the fewest your commands need. For example, Code (Read) for repos and pull requests, Work Items (Read) and Build (Read). Add write scopes only for a writable group.
- **Expiration:** short. Pass the same date to `--expires`: ppdo-cli warns a week before, and stops sending the PAT when it expires.

### Where it is kept

The PAT is kept in `pat.<identity>.bin` in the state folder. On Windows it is encrypted with DPAPI, and ppdo-cli refuses to store or read it without DPAPI. On macOS and Linux it is protected by file permissions only, so `auth login` asks you to type `yes` first. Both keep it from other users of the computer, not from other programs running as you.

`ppdo-cli auth logout <identity>` deletes it, and prints the link to revoke the PAT in Azure DevOps. Revoke it there too.

### In a pipeline

Set `--pat-env <VAR>` on the identity, and map the PAT into that variable in the pipeline step. ppdo-cli reads that variable only (never `AZURE_DEVOPS_EXT_PAT` or other variables) and confirms each new value with Azure DevOps on its first use. On disk it keeps only that confirmation, never the PAT.

## Where tokens are kept

Each identity has two cache files in the state folder:

| File | Holds |
|---|---|
| `tokens.<identity>.bin` | The access tokens ppdo-cli uses, and the signed-in account |
| `msal.<identity>.bin` | The sign-in library's cache, used to refresh tokens |

On Windows they are encrypted with DPAPI for your Windows account, using the optional `@azure/msal-node-extensions` package that npm installs with ppdo-cli. On macOS and Linux they are files only you can read (permissions `0600`). The state folder is `%LOCALAPPDATA%\ppdo-cli` on Windows, or `$XDG_STATE_HOME/ppdo-cli` (default `~/.local/state/ppdo-cli`) elsewhere. See [Configuration files](Configuration-Files#where-the-files-are).

A `pat` identity has a `pat.<identity>.bin` file instead (see [above](#where-it-is-kept)).

Service principal secrets are never stored. A `spn` identity reads its secret from the environment variable named by `--secret-env` each time.

If a cache can't be read (for example, it came from another computer), `ppdo-cli auth status` shows the error on that identity, and `ppdo-cli auth login <identity>` replaces it.

## Running as an app without configuration

For pipelines and one-off jobs, `dv`, `ado` and `graph` commands can run as a service principal with no identity, group or environment at all. See [Running in pipelines](Running-in-Pipelines).
