# Stage 1 CVAR & Command Delta

The [HCDE CVAR Reference](HCDE-CVAR-Reference) was generated from a runtime
snapshot captured on 2026-05-27. The cvars and console commands listed
here were added or extended after that snapshot, as part of the stage-1
ship work. The next full regeneration of the reference (which requires a
fresh runtime CSV from `hcde.exe`) will roll these in; until then, this
page is the source of truth.

Source of truth for each item is the in-repo path listed in the
"Source" column.

## New CVARs

### Gyro look (client)

| CVAR | Type | Default | Notes |
| --- | --- | --- | --- |
| `cl_gyro_enable` | Bool | `false` | Enables gyro look samples in `G_BuildTiccmd`. Toggling clears any queued samples on either edge. |
| `cl_gyro_invert_yaw` | Bool | `false` | Inverts queued yaw samples. |
| `cl_gyro_invert_pitch` | Bool | `false` | Inverts queued pitch samples. |
| `cl_gyro_sensitivity_yaw` | Float | `1.0` | Yaw scale, clamped `[0, 10]`. |
| `cl_gyro_sensitivity_pitch` | Float | `1.0` | Pitch scale, clamped `[0, 10]`. |

Source: `src/g_game.cpp` (~line 341 onwards). All five are
`CVAR_GLOBALCONFIG | CVAR_ARCHIVE`.

### Idle breathing weapon bob (client)

| CVAR | Type | Default | Notes |
| --- | --- | --- | --- |
| `cl_hcde_idle_breathing_amount` | Float | `0.55` | Idle breathing amplitude (2D and 3D bob). |
| `cl_hcde_idle_breathing_speed` | Float | `0.18` | Idle breathing speed multiplier. |

Source: `src/playsim/p_pspr.cpp`. Both are
`CVAR_ARCHIVE | CVAR_GLOBALCONFIG`. Applied via `HCDEApplyIdleBreathingBob`
(2D) and `HCDEApplyIdleBreathingBob3D` (3D).

### Night vision blend (client)

| CVAR | Type | Default | Notes |
| --- | --- | --- | --- |
| `cl_hcde_nightvision_lowlight` | Int | `96` | Low-light threshold used by the blend layer. |
| `cl_hcde_nightvision_alpha` | Float | `0.22` | Night-vision overlay alpha. |

Source: `src/rendering/2d/v_blend.cpp`. Both are
`CVAR_ARCHIVE | CVAR_GLOBALCONFIG`.

### Skin taunts

| CVAR | Type | Default | Scope | Notes |
| --- | --- | --- | --- | --- |
| `sv_hcde_taunts_allowed` | Bool | `true` | Server (archive + serverinfo) | Server-side policy gate. |
| `cl_hcde_taunt_cooldown_tics` | Int | `TICRATE * 3` | Client (archive + globalconfig) | Clamped `[TICRATE/2, TICRATE*30]`. |
| `cl_hcde_taunt_volume` | Float | `1.0` | Client (archive + globalconfig) | Clamped `[0.0, 1.0]`. |

Source: `src/d_net_diag_commands.cpp` (~lines 2385-2391).

### Predator Economy (server)

All `CVAR_ARCHIVE | CVAR_SERVERINFO`. Source:
`src/d_net_diag_commands.cpp`.

| CVAR | Type | Default | Notes |
| --- | --- | --- | --- |
| `sv_predator_economy_autostart` | Bool | `true` | Autostart the session when `sv_gametype 5` is active. |
| `sv_predator_economy_session_seconds` | Int | `900` | Default session length in seconds. |
| `sv_predator_economy_debt_seconds` | Int | `45` | Debt clock window in seconds. |
| `sv_predator_economy_debt_points_per_second` | Int | `5` | Debt accrual rate. |

### Tactical AI (server)

All `CVAR_ARCHIVE | CVAR_SERVERINFO`. Source:
`src/d_net_diag_commands.cpp`.

| CVAR | Type | Default | Notes |
| --- | --- | --- | --- |
| `sv_hcde_tactical_ai` | Bool | `false` | Master gate for the AI surface. |
| `sv_hcde_tactical_ai_max_tier` | Int | `2` | Maximum tier the surface assigns. |
| `sv_hcde_tactical_ai_probe_limit` | Int | `64` | Maximum monsters considered per probe. |

### RCON (server)

Source: `src/common/engine/i_net.cpp`.

| CVAR | Type | Default | Notes |
| --- | --- | --- | --- |
| `sv_rcon_password` | String | `""` | RCON is disabled while empty. `CVAR_ARCHIVE`. |
| `sv_rcon_allow_remote` | Bool | `false` | Required for non-loopback access. `CVAR_ARCHIVE`. |
| `sv_rcon_allowlist` | String | (default list) | Whitespace-separated allowlist of command tokens. `CVAR_ARCHIVE`. |

### Rewind system (server)

Source: `src/d_net_rewind.cpp`. All
`CVAR_ARCHIVE | CVAR_GLOBALCONFIG | CVAR_SERVERINFO`.

| CVAR | Type | Default | Notes |
| --- | --- | --- | --- |
| `net_rewind_enable` | Bool | `false` | Master gate for keyframe capture and lag compensation. |
| `net_rewind_interval` | Float | `1.0` | Seconds between keyframes. |
| `net_rewind_depth` | Int | `10` | Ring depth (number of keyframes retained). |
| `net_rewind_max_mb` | Int | `32` | Memory cap for the keyframe ring. |

## Extended CVARs

### `sv_gametype`

`sv_gametype` was extended from `0..4` to `0..5`. Value `5` selects
Predator Economy and currently reuses team-deathmatch spawn/team
plumbing until dedicated faction rules ship. Source:
`src/g_game.cpp` (clamp + switch ~line 368).

## New console commands

### Gyro

| Command | Source | Purpose |
| --- | --- | --- |
| `hcde_gyro_sample <yaw> <pitch>` | `src/g_game.cpp` | Queue a local gyro look sample drained by the next `G_BuildTiccmd`. Drops samples if `cl_gyro_enable` is false. |

### Rewind / lag compensation

Source: `src/d_net_rewind.cpp`.

| Command | Purpose |
| --- | --- |
| `net_rewind_dump` | Print the keyframe ring summary. |
| `net_rewind_capture_now` | Force a capture into the ring (authority slot only). |
| `net_rewind_reset` | Clear the ring. |
| `net_rewind_test_restore <index>` | Restore a specific keyframe (authority slot only). |
| `net_rewind_lagcomp_probe <player>` | Bracket the nearest keyframe to a player's view tic. |
| `net_rewind_selfcheck [index]` | Restore-then-restore CRC check on one keyframe. |
| `net_rewind_selfcheck_sweep [count] [max_cost_ms] [max_memory_mb] [min_age_tics]` | Sweep recent keyframes with granular verdict (`pass` / `pass-partial` / `fail` / `no-coverage`) and skip counts. |

### Surface inventory

Source: `src/d_net_diag_commands.cpp` unless noted.

| Command | Purpose |
| --- | --- |
| `hcde_maintenance_surfaces` | RCON + maintenance counters (replay-ring rejections, rate-limiter drops). |
| `hcde_compat_surfaces` | ID24 / MBF21 / Dehacked / Eternity / EDGE XLAT compat inventory. |
| `hcde_presentation_surfaces` | Renderer/timing knobs; references `hcde_crispy_framerate_preset`. |
| `hcde_crispy_framerate_preset <35\|60\|70\|uncapped>` | Configure `cl_capfps`, `vid_maxfps`, `r_ticstability` together. |
| `hcde_input_feel_surfaces` | Crouch, autoaim, death camera, quake API inventory. |
| `hcde_international_surfaces` | Locale/font surface inventory. |
| `hcde_predator_economy_surfaces` | Predator Economy authority fact ledger. |
| `hcde_predator_economy_reset <session_id>` | Reset the ledger (authority slot only). |
| `hcde_predator_economy_fact <key> [args]` | Mutate the ledger (authority slot only). |
| `hcde_ai_surfaces` | Probe + print all tier profiles. |
| `hcde_ai_probe [limit]` | Run a fresh probe of live monsters. |
| `hcde_ai_profile <tier> <agg> <cover> <flank> <suppression> <retreat> <portal>` | Mutate tier profile weights. |
| `hcde_taunt [variant]` | Play the local player's `*taunt` (or `*taunt-<variant>`) sound. |
| `hcde_taunt_surfaces` | Server policy + cooldown + sound-class resolution + counters. |
| `hcde_gameplay_surfaces` | Native gameplay surface inventory (invasion + native modes). |
| `hcde_replication_guard_surfaces` (in `src/d_net_snapshot_part1.cpp`) | Invasion mirror replication guard counters. |
| `hcde_lag_hud` / `hcde_lag_stat` | Live lag-compensation HUD/stat surface. |

## Cross-cutting helper

| Symbol | Where | Purpose |
| --- | --- | --- |
| `HCDE_ResetTauntCooldowns()` | declared in `src/d_net_diag_commands.cpp`, called from `src/g_level.cpp` (`G_DoNewGame`) | Clears the taunt cooldown table so a new game starts with clean state, and protects the inline gametic-rewind guard from edge cases. |
| `I_GetHCDERconRateLimitedCount()` | declared in `src/common/engine/i_net.h` | Exposes the RCON auth-failure rate-limiter drop count for `hcde_maintenance_surfaces`. |

## How to regenerate the full reference

Run `tools/generate-cvars-doc.ps1` against a fresh runtime CSV / set-pass
report captured from a live `hcde.exe` session. The output overwrites
`docs/Cvars.md`; copy that into the wiki as
`HCDE-CVAR-Reference.md` to refresh the snapshot. See the script's
parameter block for the expected input file locations.
