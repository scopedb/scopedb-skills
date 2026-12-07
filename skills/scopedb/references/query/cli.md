# Use the ScopeDB CLI

Use the official `scope` CLI from `PATH` or a user-supplied executable path. These instructions target stable `0.3.x` releases; check `scope version` and `scope --help` (or the relevant subcommand help) first, and retain the executable path and exact version with the task's execution evidence. Use the [CLI installation guide](https://www.scopedb.io/docs/guides/scopedb-cli), the [CLI connection guide](https://www.scopedb.io/docs/guides/scopedb-cli/connect), and the [CLI query guide](https://www.scopedb.io/docs/guides/scopedb-cli/query) as the authoritative references. If an existing CLI is outside `0.3.x`, keep it in place rather than replacing or downgrading it; if subcommands, flags, or JSON output differ from this guide, follow `scope --help` and the CLI documentation for that version, or stop and report the mismatch if a required workflow cannot be verified safely.

## Install or locate the CLI

If `scope` is missing and the user wants to set up or connect in this environment, select the highest stable `v0.3.x` tag from the [official releases](https://github.com/scopedb/scopedb-cli/releases), excluding drafts and prereleases. Download that tag's archive (`scope_<version>_<os>_<arch>.tar.gz` on `darwin`/`linux` for `arm64`/`amd64`, or `.zip` on `windows`) and its `checksums.txt`, and verify the SHA-256 checksum before extracting. Install the extracted binary in a user-writable directory on `PATH`, such as `$HOME/.local/bin`. For a source build, use Go 1.27.3 or later and run `go install github.com/scopedb/scopedb-cli/cmd/scope@<selected-tag>`. Verify `scope version` before continuing. Do not modify shell profile files without asking, overwrite an existing installation silently, or install an unrelated package named `scope`.

## Resolve connection state

Check for a saved login with `scope auth status --format json`. For a saved login, `credential_source` is `keyring` or `plaintext`. If a workspace is selected, inspect its `connection.endpoint` and `provisioning.status` with `scope workspace get --format json`.

A saved login takes precedence for `scope query`, `scope catalog`, and `scope doctor`. When no login is saved (including in CI or runners without a keyring), check only whether `SCOPEDB_WORKSPACE_ID` and `SCOPEDB_OIDC_TOKEN` are set before prompting to sign in. Never read or print their values. With both set and a matching workspace trust policy, the CLI exchanges the token for a short-lived credential; proceed to the [readiness query](#verify-and-query). If only one variable is set or the exchange fails, follow the [CI OIDC sign-in guide](https://www.scopedb.io/docs/guides/scopedb-cli/automation#sign-in-with-oidc).

`SCOPEDB_ENDPOINT` and `SCOPEDB_API_KEY` configure SDK applications. The `0.3.x` CLI ignores both variables.

| Observed state                                                                   | Next step                                                                                                                                                                                                                |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| No saved login and no OIDC environment variables                                 | Guide the user through [signing in](#complete-an-authorized-login) in the environment where `scope` runs.                                                                                                                |
| Login is expired, revoked, or rejected                                           | Stop dependent queries and have the user sign in again.                                                                                                                                                                  |
| Logged in, but no workspace is selected                                          | Find the authorized workspace's ID with `scope workspace list --format json`. Run `scope workspace use '<workspace-id>'` with that ID. Display names are rejected.                                                       |
| Account is pending, no workspace exists, or `provisioning.status` is not `ready` | Preserve the login, report the state, and direct the user to [ScopeDB Console](https://console.scopedb.cloud/) (or `scope console`). Wait until `provisioning.status` is `ready`.                                        |
| Network or OS keyring restriction prevents execution                             | Report the actual restriction. For headless Linux without a D-Bus Secret Service keyring, see the [Linux credential storage guide](https://www.scopedb.io/docs/guides/scopedb-cli/connect#linux-servers-and-containers). |

## Complete an authorized login

Start login only when the user has requested connection setup or authorized signing in for the task. If the user does not have a ScopeDB Cloud account yet, ask them to [create an account](https://console.scopedb.cloud/?signup) first.

Choose the flow matching the execution environment:

- **Local computer with a browser:** run `scope auth login`. It opens the browser for approval in ScopeDB Console and waits for a localhost callback on the same device. If the browser does not open, give the user the printed URL to open on that computer.
- **SSH, container, or remote agent:** run `scope auth login --use-device-code --no-browser`. Show the user the printed verification URL as a clickable link and the displayed device code, and keep the command running while they approve it in their browser. (`--no-browser` alone only skips browser launch; `--use-device-code` is required for cross-device approval.)

The CLI prefers the OS keyring and falls back to an unencrypted `0600` file with a stderr warning when keyring storage fails (`--insecure-storage` explicitly selects plaintext for that login). Never ask the user to paste passwords, tokens, or credential files into chat.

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
