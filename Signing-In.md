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

`browser`, `broker` and `device_code` need `--username`. A sign-in as any other account is refused, so the wrong account can't end up in the cache.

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

## Where tokens are kept

Each identity has two cache files in the state folder:

| File | Holds |
|---|---|
| `tokens.<identity>.bin` | The access tokens ppdo-cli uses, and the signed-in account |
| `msal.<identity>.bin` | The sign-in library's cache, used to refresh tokens |

On Windows they are encrypted with DPAPI for your Windows account, using the optional `@azure/msal-node-extensions` package that npm installs with ppdo-cli. On macOS and Linux they are files only you can read (permissions `0600`). The state folder is `%LOCALAPPDATA%\ppdo-cli` on Windows, or `$XDG_STATE_HOME/ppdo-cli` (default `~/.local/state/ppdo-cli`) elsewhere. See [Configuration files](Configuration-Files#where-the-files-are).

Service principal secrets are never stored. A `spn` identity reads its secret from the environment variable named by `--secret-env` each time.

If a cache can't be read (for example, it came from another computer), `ppdo-cli auth status` shows the error on that identity, and `ppdo-cli auth login <identity>` replaces it.

## Running as an app without configuration

For pipelines and one-off jobs, `dv`, `ado` and `graph` commands can run as a service principal with no identity, group or environment at all. See [Running in pipelines](Running-in-Pipelines).
