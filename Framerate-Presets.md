# Framerate Presets

HCDE already has fixed-tic playsim (35 Hz) plus renderer interpolation.
The Crispy-style framerate work is exposed as **presentation presets** over
the existing timing controls — it never touches the simulation loop.

Status doc: `docs/HCDE_CRISPY_FRAMERATE_STATUS.md`. Source:
`src/d_net_diag_commands.cpp` (`CCMD(hcde_crispy_framerate_preset)` and
`CCMD(hcde_presentation_surfaces)`).

## Command

```text
hcde_crispy_framerate_preset <35|60|70|uncapped>
```

Run without arguments to print usage plus the current
`cl_capfps`, `vid_vsync`, `vid_maxfps`, `r_ticstability`, and `ticrate`
values.

## Presets

| Preset | `cl_capfps` | `vid_maxfps` | `r_ticstability` | Use case |
| --- | --- | --- | --- | --- |
| `35` | `1` | `TICRATE` (35) | `1` | Original fixed-tic presentation. |
| `60` | `0` | `60` | `1` | LCD-friendly fixed frame cap with interpolation. |
| `70` | `0` | `70` | `1` | CRT-friendly double-tic cap matching the 35 Hz target. |
| `uncapped` (or `0`) | `0` | `0` | `1` | Interpolated renderer pacing with no upper cap. |

All presets leave `r_ticstability=1` so frame-to-frame interpolation uses
stable tic timing where possible.

## Smoke check

```text
hcde_crispy_framerate_preset 60
hcde_presentation_surfaces
hcde_crispy_framerate_preset 70
hcde_presentation_surfaces
hcde_crispy_framerate_preset 35
hcde_presentation_surfaces
```

Each `hcde_presentation_surfaces` dump should report the requested
`vid_maxfps` / `cl_capfps` and the fixed `ticrate=35` boundary.

## Operator rules

- These presets are presentation-only. They must never change `TICRATE`,
  command construction, net prediction, or authoritative playsim timing.
- Dedicated servers do not need the visual presets — server CPU budgeting
  should continue to use server/runtime profiling rather than renderer
  caps.
- Future fast-mouse-polling work belongs in the normal input/event
  pipeline and should not bypass `G_BuildTiccmd`.
