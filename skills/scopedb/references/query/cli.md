# Use the ScopeDB CLI

Use the official `scope` CLI from `PATH` or a user-supplied executable path. Check `scope version` and `scope --help` (or the relevant subcommand help) first, and retain the executable path and exact version with the task's execution evidence. Use the [CLI installation guide](https://www.scopedb.io/docs/guides/scopedb-cli), the [CLI connection guide](https://www.scopedb.io/docs/guides/scopedb-cli/connect), the [CLI query guide](https://www.scopedb.io/docs/guides/scopedb-cli/query), the [CLI catalog guide](https://www.scopedb.io/docs/guides/scopedb-cli/catalog), and the [CLI automation guide](https://www.scopedb.io/docs/guides/scopedb-cli/automation) as the authoritative references. Keep an existing CLI installation in place rather than replacing or downgrading it silently; if subcommands, flags, or JSON output differ from this guide, follow `scope --help` and the official CLI documentation, or stop and report the mismatch if a required workflow cannot be verified safely.

## Install or locate the CLI

If `scope` is missing and the user wants to set up or connect in this environment, select the latest stable release from the [official releases](https://github.com/scopedb/scopedb-cli/releases), excluding drafts and prereleases, and follow the [CLI installation guide](https://www.scopedb.io/docs/guides/scopedb-cli). Prefer downloading that release's prebuilt archive (`scope_<version>_<os>_<arch>.tar.gz` on `darwin`/`linux` for `arm64`/`amd64`, or `.zip` on `windows`) and its `checksums.txt`, verify the SHA-256 checksum before extracting, and install the binary into a user-writable directory such as `$HOME/.local/bin/scope`. As a fallback when building from source with the Go version required by the installation guide, run `go install github.com/scopedb/scopedb-cli/cmd/scope@<selected-tag>` (ensuring `GOBIN` or `$(go env GOPATH)/bin` is on `PATH`). Verify `scope version` before continuing. Do not modify shell profile files without asking, overwrite an existing installation silently, or install an unrelated package named `scope`.

## Resolve connection state

Data commands (`scope query`, `scope catalog`, and `scope doctor`) authenticate with a saved CLI login first, and fall back to OIDC sign-in (`SCOPEDB_WORKSPACE_ID` and `SCOPEDB_OIDC_TOKEN`) when no saved login exists or the OS keyring is unavailable; SDK API-key variables (`SCOPEDB_ENDPOINT`, `SCOPEDB_API_KEY`) do not authenticate the CLI. Management commands such as `scope workspace` and `scope api-key` require a saved login.

First inspect the saved CLI login and, when logged in, the selected workspace:

```sh
scope auth status --format json
scope workspace get --format json
```

`scope auth status --format json` reports `credential_source` (`keyring` or `plaintext`), account status, and session expiry. When logged in, `scope workspace get --format json` reports the selected workspace's `connection.endpoint` and `provisioning.status`.

Whenever `scope auth status` reports no saved login or fails because the OS keyring is unavailable (such as on headless Linux or CI runners), check whether `SCOPEDB_WORKSPACE_ID` and `SCOPEDB_OIDC_TOKEN` are set in the environment—in CI or interactive shells alike—before treating the failure as a blocking keyring restriction or prompting to sign in. Never print, read, or clear environment variable values on the user's behalf.

| Observed state                                                                   | Next step                                                                                                                                                                                                                                                         |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No saved login (or keyring unavailable) and both OIDC variables are set          | Data commands exchange the OIDC token for a short-lived workspace credential without writing to disk; proceed directly to [verifying the connection](#verify-and-query).                                                                                          |
| No saved login (or keyring unavailable) and only one OIDC variable is set        | Report the incomplete OIDC configuration and link the [OIDC sign-in guide](https://www.scopedb.io/docs/guides/scopedb-cli/automation#sign-in-with-oidc) so the user can set both variables (or unset the partial variable to use a personal CLI login).           |
| OIDC token exchange fails                                                        | Report the error and link the [OIDC sign-in guide](https://www.scopedb.io/docs/guides/scopedb-cli/automation#sign-in-with-oidc) to verify `SCOPEDB_WORKSPACE_ID`, `SCOPEDB_OIDC_TOKEN`, the trust policy subject, and the requested audience.                     |
| No saved login and neither OIDC variable is set                                  | Guide the user through [signing in](#complete-an-authorized-login) in the environment where `scope` runs.                                                                                                                                                         |
| Saved login is expired, revoked, or rejected                                     | Stop dependent queries and have the user sign in again.                                                                                                                                                                                                           |
| Logged in, but no workspace is selected                                          | Run `scope workspace list --format json` to inspect available workspaces. When the target is clear and authorized, select it by workspace ID (not display name) with `scope workspace use '<workspace-id>'`.                                                      |
| Account is pending, no workspace exists, or `provisioning.status` is not `ready` | Preserve the login, report the state, and direct the user to [ScopeDB Console](https://console.scopedb.cloud/) (or `scope console --open`, or `scope console` to print the URL). Wait until `provisioning.status` is `ready`.                                     |
| Network or OS keyring restriction prevents execution (without OIDC configured)   | Report the actual restriction. For headless Linux without a D-Bus Secret Service keyring, see the [Linux credential storage guide](https://www.scopedb.io/docs/guides/scopedb-cli/connect#linux-servers-and-containers).                                          |

## Complete an authorized login

Start login only when the user has requested connection setup or authorized signing in for the task. If the user does not have a ScopeDB Cloud account yet, ask them to [create an account](https://console.scopedb.cloud/?signup) first.

Choose the flow matching the execution environment:

- **Local computer with a browser:** run `scope auth login`. It opens the browser for approval in ScopeDB Console and waits for a localhost callback on the same device. If the browser does not open, give the user the printed URL to open on that computer.
- **SSH, container, or remote agent:** run `scope auth login --use-device-code --no-browser`. Show the user the printed verification URL as a clickable link and the displayed device code, and keep the command running while they approve it in their browser. (`--no-browser` alone only skips browser launch; `--use-device-code` is required for cross-device approval.)

Pass `--workspace '<workspace-id>'` at login to select a specific workspace by ID, or select one later with `scope workspace use '<workspace-id>'`. The CLI prefers the OS keyring and falls back to an unencrypted `0600` file with a stderr warning when keyring storage fails (`--insecure-storage` explicitly selects plaintext for that login, and `SCOPEDB_HOME` overrides the CLI configuration directory). Never ask the user to paste passwords, tokens, or credential files into chat.

When prompting the user to complete a login step, state which operation is waiting, give the single action needed in their language, and explain how you will resume. Once login completes, re-verify `scope auth status --format json` and `scope workspace get --format json` before continuing the task.

## Verify and query

Before reporting that a connection is ready, run a live readiness query:

```sh
scope query --format json 'SELECT 1 AS ready'
```

Require a successful exit status and one row with `ready` equal to `1`. When deeper connection diagnostics are needed, run `scope doctor --format json --timeout 15s` and inspect `checks` (a passing `data plane` check confirms query access; exit code `0` alone can still include warnings for incomplete account setup).

For read-only queries, pass a statement inline or from a file:

```sh
scope query --file query.scopeql --format json --timeout 1m > result.json
```

`--format json` emits a JSON array of row objects (`table`, `jsonl`, and `csv` are also supported). Write redirected output to a fresh path so shell redirection (`>`) cannot truncate an existing result file before execution. Retain the exact statement, exit status, diagnostics, and raw output. If a query times out or is interrupted, retain the reported statement ID before deciding whether to retry. Do not switch workspaces silently or fall back to ad-hoc HTTP requests when a CLI query fails.
