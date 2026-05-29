# Skin Taunts

`hcde_taunt` plays the local player's skin-resolved voice taunt sound on
`CHAN_VOICE`. Taunts are a cosmetic player-sound feature and intentionally
do not affect gameplay state.

Status doc: `docs/HCDE_SKIN_TAUNT_STATUS.md`. Source:
`src/d_net_diag_commands.cpp` (`HCDEPlayTauntForPlayer` and the
surface/CCMD pair).

## CVARs

| CVAR | Default | Scope | Purpose |
| --- | --- | --- | --- |
| `sv_hcde_taunts_allowed` | `1` | Server (archive + serverinfo) | Server policy gate. Setting to `0` blocks all taunts. |
| `cl_hcde_taunt_cooldown_tics` | `TICRATE * 3` | Client (archive + globalconfig) | Local cooldown in tics, clamped to `[TICRATE/2, TICRATE*30]`. |
| `cl_hcde_taunt_volume` | `1.0` | Client (archive + globalconfig) | Local playback volume, clamped to `[0.0, 1.0]`. |

## Commands

| Command | Purpose |
| --- | --- |
| `hcde_taunt [variant]` | Play the local player's `*taunt` (default) or `*taunt-<variant>` sound. |
| `hcde_taunt_surfaces` | Report server policy, local cooldown, sound-class resolution, default-sound presence, and request counters. |

## SNDINFO hook

Skins and mods define taunts using the same player-sound pattern as the
rest of the player voice set:

```text
$playersound <class-or-skin> <gender> *taunt <lump>
$playersound <class-or-skin> <gender> *taunt-rally <lump>
$playersound <class-or-skin> <gender> *taunt-victory <lump>
```

Default-game SNDINFO files alias `*taunt` to existing safe player sounds
so the command always has a baseline.

When a variant is requested, the command first tries `*taunt-<variant>`
and falls back to `*taunt` if the variant isn't defined.

## Cooldown / new-game safety

Cooldown bookkeeping uses a sentinel of `-1` to mean "never taunted".
On a new game (`G_DoNewGame`) the cooldown table is explicitly reset via
`HCDE_ResetTauntCooldowns()` so the surface shows clean state. If
`gametic` ever moves backward (savegame load, demo playback), the
cooldown check invalidates the stored tic instead of treating it as a
recent taunt.

## Operator rules

- Taunts are cosmetic voice events only.
- Taunts must not trigger damage, targeting, AI behavior, inventory
  changes, scoring, economy changes, or movement changes.
- Future multiplayer-wide playback should use a narrow cosmetic event
  channel, not movement commands, gameplay authority records, or
  prediction repair lanes.
