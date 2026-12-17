# CLI Lifecycle

Read this file only when the task depends on local CLI availability, version, install, or update.

## Version Check

Dedicated MCP 2.0 design commands require Calicat CLI 0.2.0 or later. Check the executable on PATH.

```bash
calicat -V
```

Check whether a new version exists:

```bash
calicat update --check
```

Interpretation:

- check that `releaseBaseUrl` matches the intended channel and confirm the installed version meets the task requirements
- if `hasUpdate` is `true`, prefer updating before debugging strange CLI behavior

## Update

Preferred update command:

```bash
calicat update
```

On Windows wait for the separate installer window to finish. Reopen the shell if needed, run `calicat --version` and verify `calicat --help` includes `get-editor-state` and `read-layers`. If an older executable still runs, inspect `type -a calicat` or `Get-Command calicat -All`. Installing the agent Skill and upgrading the CLI are separate operations.

The CLI may also print a reminder during common commands like:

- `calicat login`
- `calicat status`
- `calicat tools-list`
- `calicat tools-call`

The reminder is informational. It does not silently auto-upgrade.

## Install

If the user does not have `calicat` installed, guide them by platform.

### macOS / Linux

```bash
curl -fsSL https://www.calicat.cn/cli/install.sh | bash
```

### Windows PowerShell

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://www.calicat.cn/cli/install.ps1 | iex"
```

After install, verify:

```bash
calicat --help
calicat -V
```

## Uninstall

### macOS / Linux

```bash
rm -f ~/.local/bin/calicat
rm -rf ~/.calicat-cli
```

### Windows PowerShell

```powershell
Remove-Item "$HOME\\.calicat-cli" -Recurse -Force
Remove-Item "$HOME\\.calicat-cli\\bin\\calicat.exe" -Force -ErrorAction SilentlyContinue
```

If the user only wants to clear auth state:

```bash
calicat logout
```

## Minimal Troubleshooting

If `calicat` exists but behaves unexpectedly:

- Check the version and path, then run `calicat update --check`.
- Confirm the active endpoint with `calicat status`. Check `CALICAT_MCP_BASE_URL` and OAuth overrides before changing accounts. Use `calicat login` for an expired session. A permission denial calls for checking file access.
- Check `calicat tools-list` against the requested operation. A successful handshake alone does not establish access to a file.
