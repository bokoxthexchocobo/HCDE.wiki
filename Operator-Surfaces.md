# Operator Surfaces Index

Every HCDE subsystem exposes a `*_surfaces` or `net_rewind_*` console
command that prints its current state and the boundary it is allowed to
operate within. Run any of these from the dedicated-server console (or
via RCON, if allowlisted) to inspect runtime state without attaching a
debugger.

| Command | What it reports | In-tree status doc |
| --- | --- | --- |
| `hcde_maintenance_surfaces` | RCON enabled/remote/allowlist state, accepted/rejected/disabled/queued counters, replay-ring rejections (`replayed=`), rate-limiter drops (`rate-limited=`). | `docs/HCDE_MAINTENANCE_TOOLING_STATUS.md` |
| `hcde_replication_guard_surfaces` | Invasion mirror replication guard counters and over/undercount protections. | (snapshot module) `src/d_net_snapshot_part1.cpp` |
| `hcde_compat_surfaces` | ID24 / MBF21 / Dehacked / Eternity / EDGE XLAT compat inventory. | `docs/HCDE_COMPATIBILITY_SURFACE_STATUS.md` |
| `hcde_international_surfaces` | International Doom locale/font surface inventory. | `docs/HCDE_INTERNATIONAL_DOOM_SURFACE_STATUS.md` |
| `hcde_gameplay_surfaces` | Native gameplay surface inventory (invasion + native modes). | `docs/HCDE_GAMEPLAY_SURFACE_STATUS.md` |
| `hcde_predator_economy_surfaces` | Predator Economy authority fact ledger. | `docs/HCDE_PREDATOR_ECONOMY_STATUS.md` |
| `hcde_ai_surfaces` / `hcde_ai_probe` | Tactical AI profiles + live monster probe summary. | `docs/HCDE_TACTICAL_AI_STATUS.md` |
| `hcde_taunt_surfaces` | Skin taunts: policy, cooldown, sound-class resolution, request counters. | `docs/HCDE_SKIN_TAUNT_STATUS.md` |
| `hcde_presentation_surfaces` | Renderer / timing knobs; calls out the `hcde_crispy_framerate_preset` shortcut. | `docs/HCDE_PRESENTATION_SURFACE_STATUS.md` |
| `hcde_input_feel_surfaces` | Crouch, autoaim, death camera, quake/screen-shake API inventory. | `docs/HCDE_INPUT_FEEL_SURFACE_STATUS.md` |
| `hcde_lag_hud` / `hcde_lag_stat` | Live lag-compensation HUD overlay and stat snapshot. | (rewind subsystem) `src/d_net_rewind.cpp` |
| `net_rewind_dump` | Print the rewind keyframe ring summary. | `docs/HCDE_REWIND_SELFCHECK_STATUS.md` |
| `net_rewind_capture_now` | Force a capture into the rewind ring (authority slot only). | same |
| `net_rewind_reset` | Clear the rewind ring. | same |
| `net_rewind_test_restore <index>` | Restore a specific keyframe (authority slot only). | same |
| `net_rewind_lagcomp_probe <player>` | Bracket the nearest keyframe to a player's view tic. | same |
| `net_rewind_selfcheck [index]` | Restore-then-restore CRC check on one keyframe. | same |
| `net_rewind_selfcheck_sweep [count] [max_cost_ms] [max_memory_mb] [min_age_tics]` | Sweep recent keyframes with a granular verdict (`pass` / `pass-partial` / `fail` / `no-coverage`) and skip counts for too-young / missing frames. | same |

## Conventions

- Surface commands are read-only unless the help text says otherwise.
- Authority-only commands explicitly check the local service authority
  slot and refuse if the caller isn't authoritative.
- Surface output always finishes with a `boundary:` or `=====` line so
  log scraping can find the end of one dump cleanly.
