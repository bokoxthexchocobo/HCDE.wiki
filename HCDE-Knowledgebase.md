# HCDE Wiki

How-to guides and reference documentation for HCDE.

## Recent updates

- **Windows desktop OpenGL is auto-routed to OpenGL ES.** Vulkan stays the default; stale `vid_preferbackend 0` configs no longer black-screen after the splash. Tracked in [issue #31](https://github.com/bokoxthexchocobo/HCDE/issues/31).
- **Visible startup status during slow launches.** Big ZDL/single-player mod stacks now keep an "HCDE is loading…" window on screen during ZDL parsing, IWAD selection, mod scan, compat patching, and archive mounting.
- **NanoBSP loader and Eternity Spatial Audio facade landed** ([#4](https://github.com/bokoxthexchocobo/HCDE/issues/4), [#3](https://github.com/bokoxthexchocobo/HCDE/issues/3)). Surfaces: `hcde_nanobsp_loader`, `r_nanobsp_status`, `snd_backend eternity`, `snd_eternity_status`.
- **Invasion announcements polished.** "Prepare for Invasion! Wave 1 starting in 5,4,3,2,1.. BEGIN!" on the first wave, `Wave N starting in 5,4,3,2,1.. BEGIN!` on later waves, and `Wave N complete!` between waves; `BEGIN!` is highlighted.

## How-to

- [Getting Started](Getting-Started) — build, host, and join a dedicated server
- [Building](Building) — compile from source (Windows and Linux)
- [Windows Updater](Windows-Updater) — launcher update flow, backups, and recovery

## Reference

- [Launcher Protocol](Launcher-Protocol) — dedicated launch, master list (legacy + NMS1), per-server query
- [Network Protocol](Network-Protocol) — engine session lanes, RCON, net diagnostics, debug traces
- [Engine Subsystems](Engine-Subsystems) — rewind, RCON, Invasion, Predator Economy, Tactical AI, taunts, gyro, framerate, replication guard, updater
- [HCDE CVAR Reference](HCDE-CVAR-Reference) — console variables and defaults (snapshot)
- [Stage 1 CVAR & Command Delta](Stage-1-CVAR-Delta) — cvars/commands added on top of the snapshot reference

## Operator guides

- [RCON Operator Guide](RCON-Operator-Guide) — `sv_rcon_*`, `hcdercon` utility, replay protection, rate limiting
- [Predator Economy](Predator-Economy) — `sv_gametype 5`, authority fact ledger, mutation commands
- [Tactical AI](Tactical-AI) — profile/probe surfaces, server-authoritative decisions
- [Skin Taunts](Skin-Taunts) — `hcde_taunt`, cooldown, sndinfo skin hook
- [Framerate Presets](Framerate-Presets) — `hcde_crispy_framerate_preset`, fixed-tic vs presentation pacing
- [Operator Surfaces Index](Operator-Surfaces) — every `hcde_*_surfaces` and `net_rewind_*` diagnostic command in one place
