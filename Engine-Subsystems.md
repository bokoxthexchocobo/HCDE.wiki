# Engine Subsystems

This page is the operator-facing index for the gameplay, netcode, and tooling
surfaces that have been wired up in HCDE on top of the GZDoom/UZDoom playsim.
Each entry links to the in-tree status doc with deeper detail (CVARs, on-the-wire
layout, diagnostics) and to the relevant source location.

All in-tree status docs live in `docs/HCDE_*_STATUS.md`. They are the source of
truth — this page is just an index.

## Netcode and infrastructure

- **Rewind & lag compensation** — server-side rewind keyframe ring used by
  hitscan and short-projectile lag compensation. Operator surfaces:
  `net_rewind_dump`, `net_rewind_capture_now`, `net_rewind_reset`,
  `net_rewind_test_restore`, `net_rewind_lagcomp_probe`, `net_rewind_selfcheck`,
  `net_rewind_selfcheck_sweep`. CVARs: `net_rewind_enable`,
  `net_rewind_interval`, `net_rewind_depth`, `net_rewind_max_mb`.
  Source: `src/d_net_rewind.cpp`. Hitscan integration:
  `src/playsim/p_map.cpp` (`P_LineAttack`, `P_RailAttack`).
  Status doc: `docs/HCDE_REWIND_SELFCHECK_STATUS.md`.
- **RCON utility** — authenticated UDP remote console on the game port.
  See [RCON Operator Guide](RCON-Operator-Guide). CVARs: `sv_rcon_password`,
  `sv_rcon_allow_remote`, `sv_rcon_allowlist`. Client tool: `tools/hcdercon/`.
  Source: `src/common/engine/i_net.cpp` and `protocol/hcde_rcon_protocol.h`.
  Status doc: `docs/HCDE_RCON_STATUS.md`.
- **Net diagnostics & black box** — packet ring + replayable trace files
  emitted via `debugtrace_enable 1` / `debugtrace_stream`. Operator surfaces:
  `debugtraceopen`, `debugtrace [channel]`, `debugtraceflush`, `debugtracesave`.
  See [Network Protocol](Network-Protocol).
- **Maintenance & replication guard** —
  `hcde_maintenance_surfaces` reports RCON enabled/remote state, replayed
  packets, and rate-limited drops; `hcde_replication_guard_surfaces` reports
  invasion mirror replication guard counters. Source:
  `src/d_net_diag_commands.cpp`, `src/d_net_snapshot_part1.cpp`.

## Game modes

- **Invasion mode** — wave-based co-op (roadmap #15). CVARs are grouped under
  `sv_invasion*` and `sv_invasionsimlod*` and documented in
  `docs/HCDE_GAMEPLAY_SURFACE_STATUS.md` and the CVAR reference. Tests:
  `tests/invasion_stage9/` and
  `tests/netcode_step12/f6_invasion_latejoin_replay.py`.
- **Predator Economy** — `sv_gametype 5` selects this native team mode.
  Authority fact ledger surfaces: `hcde_predator_economy_surfaces`,
  `hcde_predator_economy_reset`, `hcde_predator_economy_fact`. CVARs:
  `sv_predator_economy_autostart`, `sv_predator_economy_session_seconds`,
  `sv_predator_economy_debt_seconds`,
  `sv_predator_economy_debt_points_per_second`. See
  [Predator Economy](Predator-Economy) and
  `docs/HCDE_PREDATOR_ECONOMY_STATUS.md`.
- **Tactical AI** — server-authoritative AI profile/probe scaffolding behind
  `sv_hcde_tactical_ai`. Surfaces: `hcde_ai_surfaces`, `hcde_ai_profile`,
  `hcde_ai_probe`. CVARs: `sv_hcde_tactical_ai_max_tier`,
  `sv_hcde_tactical_ai_probe_limit`. See [Tactical AI](Tactical-AI) and
  `docs/HCDE_TACTICAL_AI_STATUS.md`.

## Compatibility imports

- **ID24 / MBF21 / Dehacked compatibility surface** — the `compat_*` gating
  inventory plus XLAT entries for Eternity/EDGE. Surface command:
  `hcde_compat_surfaces`. Status doc:
  `docs/HCDE_COMPATIBILITY_SURFACE_STATUS.md`.
- **International Doom surface** — locale/font surface for the international
  Doom mods. Surface command: `hcde_international_surfaces`. Status doc:
  `docs/HCDE_INTERNATIONAL_DOOM_SURFACE_STATUS.md`.

## Client feel and presentation

- **Gyro input** — controller gyro look samples. CVARs: `cl_gyro_enable`,
  `cl_gyro_invert_yaw`, `cl_gyro_invert_pitch`, `cl_gyro_sensitivity_yaw`,
  `cl_gyro_sensitivity_pitch`. Sample CCMD: `hcde_gyro_sample <yaw> <pitch>`.
  Source: `src/g_game.cpp` (queued and drained inside `G_BuildTiccmd`).
- **Idle breathing weapon bob** — adds slow, low-amplitude breathing to the
  weapon sprite (2D and 3D bob paths). CVARs: `cl_hcde_idle_breathing_amount`,
  `cl_hcde_idle_breathing_speed`. Source: `src/playsim/p_pspr.cpp`.
- **Night vision blend** — adjustable low-light overlay. CVARs:
  `cl_hcde_nightvision_lowlight`, `cl_hcde_nightvision_alpha`.
  Source: `src/rendering/2d/v_blend.cpp`.
- **Skin taunts** — `hcde_taunt [variant]`. CVARs: `sv_hcde_taunts_allowed`,
  `cl_hcde_taunt_cooldown_tics`, `cl_hcde_taunt_volume`. Surface command:
  `hcde_taunt_surfaces`. See [Skin Taunts](Skin-Taunts) and
  `docs/HCDE_SKIN_TAUNT_STATUS.md`.
- **Framerate presets** — `hcde_crispy_framerate_preset <35|60|70|uncapped>`
  configures `cl_capfps`, `vid_maxfps`, and `r_ticstability` together. See
  [Framerate Presets](Framerate-Presets) and
  `docs/HCDE_CRISPY_FRAMERATE_STATUS.md`. Presentation-only — fixed-tic
  playsim still runs at 35 Hz.
- **Input/feel surface inventory** — `hcde_input_feel_surfaces` enumerates the
  existing player-feel hooks (crouch, autoaim, death camera, quake/shake API).
  Status doc: `docs/HCDE_INPUT_FEEL_SURFACE_STATUS.md`.
- **Presentation surface inventory** — `hcde_presentation_surfaces` enumerates
  the renderer/timing knobs. Status doc:
  `docs/HCDE_PRESENTATION_SURFACE_STATUS.md`.

## Tooling

- **Dedicated server GUI** — `hcdeserv` Windows UI auto-applies setting changes
  via cached last-applied values. Source:
  `src/common/platform/win32/i_mainwindow.{cpp,h}`. Status doc:
  `docs/HCDE_DEDICATED_SERVER_UI_STATUS.md`.
- **Updater** — `tools/package-hcde-prerelease.ps1` packages a release with
  `SHA256SUMS.txt`; `tools/verify-hcde-updater.ps1` validates trusted URLs,
  selects the runtime zip, downloads `SHA256SUMS.txt`, and checks the
  selected asset hash before extraction. See
  [Windows Updater](Windows-Updater) and
  `docs/HCDE_UPDATER_REVIEW_STATUS.md`.

## Validation

Each subsystem has either a Python smoke harness or an in-engine surface
command. The shipped harnesses are:

| Subsystem              | Test location                                            |
| ---------------------- | -------------------------------------------------------- |
| Netcode soak           | `tests/netcode_step12/`                                  |
| Invasion (stage 9)     | `tests/invasion_stage9/`                                 |
| Invasion late-join     | `tests/netcode_step12/f6_invasion_latejoin_replay.py`    |

The smoke harnesses launch `hcdeserv.exe` and `hcde.exe` from the
`build/RelWithDebInfo` tree; see `tests/netcode_step12/README.md` for
the conventions they share.

For runtime-only checks, every gameplay surface has an `hcde_*_surfaces`
console command — see [Operator Surfaces Index](Operator-Surfaces).
