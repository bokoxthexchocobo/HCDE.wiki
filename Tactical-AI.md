# Tactical AI

The Tactical AI surface (Step 13 of the stage-1 roadmap) is a
server-authoritative scaffolding layer. C++ exposes deterministic tier
profiles and live probes; future ZScript or playsim behavior consumes
those facts on the authority. Step 13 by itself does not change monster
movement or targeting — it creates the authoritative input surface that
later tactical behavior can read.

Status doc: `docs/HCDE_TACTICAL_AI_STATUS.md`. Source:
`src/d_net_diag_commands.cpp`.

## CVARs (server-side, archive + serverinfo)

| CVAR | Default | Purpose |
| --- | --- | --- |
| `sv_hcde_tactical_ai` | `0` | Mode gate. Defaults off until concrete behavior consumers are wired. |
| `sv_hcde_tactical_ai_max_tier` | `2` | Maximum tier the AI surface will assign. |
| `sv_hcde_tactical_ai_probe_limit` | `64` | Maximum monsters considered per probe. |

## Operator surfaces

| Command | Purpose |
| --- | --- |
| `hcde_ai_surfaces` | Run a probe and print all tier profiles plus the latest probe summary. |
| `hcde_ai_probe [limit]` | Run a fresh probe of live monsters. |
| `hcde_ai_profile <tier> <agg> <cover> <flank> <suppression> <retreat> <portal>` | Mutate authority-owned tier profile weights. The profile revision increments on each mutation. |

The probe reports target pressure, player targeting, heard targets,
bosses, dormant monsters, line of sight, and the suggested Predator
Economy tier per actor.

## Smoke check

```text
hcde_ai_surfaces
hcde_ai_probe 64
hcde_ai_profile 3 70 35 35 25 20 15
hcde_ai_surfaces
```

After the profile mutation, the `revision=` field in
`hcde_ai_surfaces` output should advance.

## Operator rules

- Tactical decisions must run on the service authority in netgames.
- Clients may visualize AI state, but must not choose cover, flank,
  suppression, retreat, target, or tier decisions locally.
- Future ZScript actors should consume authoritative profile/probe state
  through narrow APIs or replicated facts.
- Predator Economy tier behavior should feed this surface before enabling
  high-risk monster behavior such as portal retreats or coordinated
  group hunts.
