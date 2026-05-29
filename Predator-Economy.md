# Predator Economy

Predator Economy is a native HCDE game mode (Step 12 of the stage-1
roadmap). The score, ecosystem, and crisis state are authority-owned
facts — clients only visualize them. The mutation surface is intentionally
small and authority-only so future actor pickups, monster tiering, debt
clocks, and portal events can all be wired into one canonical ledger.

Status doc: `docs/HCDE_PREDATOR_ECONOMY_STATUS.md`. Source:
`src/d_net_diag_commands.cpp`.

## Select the mode

```text
sv_gametype 5
```

`sv_gametype 5` currently reuses team-deathmatch spawn/team plumbing while
dedicated faction rules are built. The other gametype values are
unchanged.

## CVARs (server-side, archive + serverinfo)

| CVAR | Default | Purpose |
| --- | --- | --- |
| `sv_predator_economy_autostart` | `1` | Autostart the session when the mode is selected. |
| `sv_predator_economy_session_seconds` | `900` | Default session length in seconds. |
| `sv_predator_economy_debt_seconds` | `45` | Debt clock window in seconds. |
| `sv_predator_economy_debt_points_per_second` | `5` | Debt accrual rate. |

## Operator surfaces

| Command | Purpose |
| --- | --- |
| `hcde_predator_economy_surfaces` | Report the authority fact ledger (faction score, Essence on the floor, banked/spent Essence, marked monsters, evolution nodes, sealed portals, crisis tier, debt players, monster tiers, revision). |
| `hcde_predator_economy_reset <session_id>` | Reset the ledger; authority slot only. |
| `hcde_predator_economy_fact <key> [args]` | Mutate the ledger; authority slot only. Examples below. |

The `hcde_predator_economy_reset` and `hcde_predator_economy_fact` commands
require the local service authority slot.

## Smoke check

```text
sv_gametype 5
hcde_predator_economy_surfaces
hcde_predator_economy_reset 1
hcde_predator_economy_fact essence_drop 25
hcde_predator_economy_fact hunter_bank 10
hcde_predator_economy_fact crisis 1 3
```

The fact revision should increase on each authority mutation. Re-run
`hcde_predator_economy_surfaces` to confirm.

## Operator rules

- Faction score, Essence, debt, crisis, portal seals, evolution nodes, and
  monster tier facts must stay authority-owned.
- Future client HUDs read replicated mode facts; they must not invent
  score or economy state locally.
- Future pickups and monster events should feed this ledger through narrow
  authority events or replicated mode fields, not movement commands or
  prediction repair lanes.
