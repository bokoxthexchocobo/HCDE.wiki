# Windows Launcher Updater

HCDE includes a Windows updater flow in the launcher `About` tab.

Scope:

- Windows x64 runtime package updates
- Source: latest GitHub release from `bokoxthexchocobo/HCDE`
- Install model: in-place update with automatic backup and rollback path

Launcher workflow:

1. Open `About`.
2. Click `Check for updates`.
3. If a newer version is found, click `Install update`.
4. HCDE exits, updater applies the package, then restarts HCDE.

UI controls:

- `Check for updates`
- `Install update`
- `Open updater backups`
- `Open last updater log`
- bottom-bar notice button appears when an update is available or updater attention is required

Release/API behavior:

- checks `https://api.github.com/repos/bokoxthexchocobo/HCDE/releases/latest`
- compares latest tag against local `VERSIONSTR`
- prefers runtime zips matching `HCDE-<version>-windows-x64.zip`
- de-prioritizes non-runtime zips (`symbols`, `pdb`, `debug`, `source`, `src`)

Update safety guards:

- download URL must be `https`
- allowed hosts: `github.com`, `api.github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`
- package must contain both `hcde.exe` and `hcdeserv.exe` at payload root
  (or in a single top-level folder)
- refuses update if install target resolves to filesystem root
- rejects archive entries with absolute paths, drive-qualified paths,
  `.` / `..` segments, or colons in names before extraction

Release checksums:

- each release includes `SHA256SUMS.txt` alongside the runtime, compat,
  and optional symbols assets
- the updater downloads `SHA256SUMS.txt`, locates the selected runtime
  asset entry, and verifies the SHA-256 of the downloaded payload before
  extraction; mismatched hashes abort the update
- `SHA256SUMS.txt` is produced by `tools/package-hcde-prerelease.ps1`
  during packaging

Updater files written under `<install dir>\backups`:

- `hcde-update.lock` (active updater lock)
- `hcde-update-last-status.txt` (last run summary)
- `hcde-update-<version>-<timestamp>.log` (per-run log)
- `hcde-backup-<version>-<timestamp>.zip` (pre-update backup)

Lock/cleanup behavior:

- lock prevents concurrent updater runs
- lock is treated as stale after `120` minutes
- stale lock is auto-cleared before a new run

Rollback and recovery:

1. If update fails and rollback succeeds, relaunch HCDE and inspect `hcde-update-last-status.txt`.
2. If update fails and rollback fails, restore manually from the newest `hcde-backup-*.zip` in `backups`.
3. If updater appears stuck, close all HCDE processes and re-open launcher; stale lock cleanup runs automatically.

Manual validation script (repo utility):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File C:\path\to\HCDE\tools\verify-hcde-updater.ps1
```

This script validates:

- release endpoint + asset selection
- `SHA256SUMS.txt` retrieval and asset hash verification
- runtime package structure (both `hcde.exe` and `hcdeserv.exe` at payload root)
- archive entry safety (absolute paths, drive-qualified paths,
  `.` / `..` segments, colon-bearing names are all rejected)
- success path (backup + replace)
- failure path (rollback restore)
- stale lock cleanup path

For local-only checks without contacting GitHub:

```powershell
powershell -ExecutionPolicy Bypass -File C:\path\to\HCDE\tools\verify-hcde-updater.ps1 -SkipLatestRelease
```
