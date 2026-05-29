# RCON Operator Guide

HCDE ships an authenticated remote-console (RCON) lane that lets operators
queue allowlisted console commands against a running dedicated server. It
uses UDP on the same port the dedicated server already listens on, but a
distinct packet family — RCON traffic never enters gameplay authority,
prediction, snapshot, or input lanes.

Status doc: `docs/HCDE_RCON_STATUS.md`. Wire layout:
`protocol/hcde_rcon_protocol.h`. Server side: `src/common/engine/i_net.cpp`.
Client: `tools/hcdercon/`.

## Enable RCON on a dedicated server

```text
sv_rcon_password "long-random-string"
```

RCON is disabled while `sv_rcon_password` is empty. When set, the server
accepts loopback connections only.

To allow remote operators, also enable:

```text
sv_rcon_allow_remote 1
```

Restrict which console commands are allowed by listing them in
`sv_rcon_allowlist` (whitespace-separated tokens). `quit` and `exit` are
always rejected, even if you list them.

```text
sv_rcon_allowlist "hcde_maintenance_surfaces hcde_predator_economy_surfaces hcde_ai_surfaces map"
```

All four cvars are `CVAR_ARCHIVE`, so they persist in the server config.

## Run a command with `hcdercon`

The client lives under `tools/hcdercon/` in the repo. Usage:

```powershell
hcdercon <host[:port]> <password> <command...>
```

Example:

```powershell
hcdercon 127.0.0.1 long-random-string hcde_maintenance_surfaces
```

A successful command returns:

```text
status=queued message=RCON command queued
```

The console output of the command lands on the server console / log.

## Replay protection and rate limiting

- Every `(sender, nonce)` pair the server accepts is recorded in a
  process-lifetime replay ring. Duplicates are rejected with
  `StatusRejected`. Restarting the server clears the ring.
- The server maintains a per-source auth-failure counter. Sources that
  fail authentication more than `HCDERconRateMaxFailures` times within
  `HCDERconRateWindowMS` are silently dropped. The current drop count is
  reported by `hcde_maintenance_surfaces` as `rate-limited=`.

## Diagnostics

From any console (server, RCON-allowlisted, or local):

```text
hcde_maintenance_surfaces
```

Look for the `rcon:` line, which reports enabled state, remote policy,
accepted/rejected/disabled/queued counters, `replayed=` (replay-ring
rejections), and `rate-limited=` (rate-limiter drops).

## Operator rules

- Keep `sv_rcon_password` long and random; the protocol authenticates with
  FNV-1a over `(password, nonce, command)` and a leaked password is the
  whole bypass.
- Default to loopback-only. Only set `sv_rcon_allow_remote 1` when you
  need remote operator access.
- Keep the allowlist short. `quit` / `exit` are blocked even if listed,
  but other lifecycle commands (`changemap`, `kick`) belong on a small
  controlled list.
- Treat each command as audit-logged. The server console keeps the
  command and source for forensic review.
