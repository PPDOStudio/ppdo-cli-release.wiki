# Output and errors

ppdo-cli is built to be read by programs as well as people. stdout carries only the result; everything else goes to stderr.

## Output

- **stdout** carries the result, as JSON by default. Nothing else is ever printed there.
- **stderr** carries notices (for example "showing the first 100 rows; pass --limit n or --all for more"), the request log with `-v`, and errors.

JSON output is indented and ASCII-escaped, so it survives any console code page.

| Format | Option | Use it for |
|---|---|---|
| JSON (default) | `-o json` | Scripts and agents |
| NDJSON | `-o ndjson` | One JSON object per line, for streaming and large lists |
| Table | `-o table` | Reading in a terminal |
| TSV | `-o tsv` | Spreadsheets and shell tools |

Set a default with `"output"` in `config.json` or `PPDEVOPS_OUTPUT` (see [Configuration files](Configuration-Files#what-wins)).

## Lists and paging

List commands return **100 rows** by default, and say so on stderr when there are more. Narrow the query first (`--filter`, `--select`, `--name`), or pass `--limit <n>` or `--all`. `dv api` follows server paging with `--paginate`.

## Passing data in

- Bodies and queries go in files: `--body @body.json`, `--fetchxml @query.xml`, `--wiql @query.wiql`. Use `-` to read from stdin.
- `--since` and `--until` take `30m`, `12h`, `7d`, `2w` or a date such as `2026-10-01`.
- `--name` patterns use `*` as a wildcard.

In PowerShell, quote values that contain commas, such as `--env 'dev,uat'` or `--select 'name,accountnumber'`. Unquoted, PowerShell passes them on as separate words. Don't put JSON inline on the command line in Windows PowerShell 5.1: use `@file.json`.

## Errors

An error is **one JSON object on one line on stderr**, in the same layout as Python's `json.dumps`:

```json
{"error": "identity 'work' is not signed in", "hint": "run: ppdo-cli auth login work"}
```

| Field | Meaning |
|---|---|
| `error` | What went wrong |
| `hint` | What to do next, when ppdo-cli knows |
| `service`, `status`, `code`, `request_id` | The service, HTTP status, service error code and request ID, for errors returned by Dataverse or Azure DevOps |

An error of a `dv data` command also has a `code` that a script can read, such as `schema_mismatch` or `overlay_required`. See [Configuration data in source control](Configuration-Data-in-Source-Control#errors).

Commands that act on many items (`dv batch`, `dv upsert`, `dv workflow enable`, `dv data import`, and others) report a result per item, and exit 1 if any item failed.

## Exit codes

| Code | Meaning | What to do |
|---|---|---|
| 0 | OK | |
| 1 | Error, or some items of a many-item command failed | Read the error, or each item's result |
| 2 | Usage: a wrong command, option or configuration | Fix the command (see `--help`) or the file it names |
| 3 | Not signed in, or the wrong account | Run the `ppdo-cli auth login …` command in the hint |
| 4 | Not found | Check names and IDs |
| 5 | Throttled, after retries | Wait, then try again |
| 6 | Conflict or precondition failed; also "would change" for `--check` | Re-read the record, then try again |
| 7 | Blocked by the environment's mode | See [Safety modes](Safety-Modes) |
| 8 | Forbidden: the account lacks permission | Ask for the role or permission |
| 130 | Interrupted (Ctrl+C) | |

## Seeing what is sent

| Option | Effect |
|---|---|
| `--dry-run` | Runs the mode check and prints the request without sending it |
| `-v`, `--verbose` | Logs each request to stderr, with secrets and tokens redacted |
| `-q`, `--quiet` | Hides notices on stderr |
| `--timeout <seconds>` | An overall deadline, retries included |

`dv data export`, `import` and `delete` also show their progress on stderr with `-v`, and `--log-file <file>` keeps the progress, each retry, the result and the error in a file.

Requests that are throttled or fail with a passing error are retried with back-off, within the deadline.
