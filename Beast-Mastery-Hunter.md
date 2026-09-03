# Beast Mastery Hunter (Hunter)

> Ranged pet DPS — tuned default lists for ST and Cleave/AoE covering both **Pack Leader** (the tuned default) and **Dark Ranger** on patch 12.1 (Midnight). Midnight ability changes are baked in and spell IDs are verified against the live client.

| | |
|---|---|
| **Spec ID** | `253` |
| **Hero tree(s)** | Pack Leader / Dark Ranger (one merged list per mode, filtered by `IsKnown`) |
| **Game version** | 12.1 (Midnight) |
| **Support level** | **Tuned** — Pack Leader default (Dark Ranger supported) |
| **Modes** | Single-target (1), Cleave / AoE (2+) |

## Overview

Beast Mastery is a charge-and-pet spec: keep **Frenzy** up on the pet with **Barbed Shot**, spend on **Kill Command**, and sync **Bestial Wrath** (and **Call of the Wild** / **Bloodshed**) for burst. **Cobra Shot** is the Focus dump / filler. In multi-target, **Wild Thrash** is the AoE spender and is what grants **Beast Cleave** so Kill Command and pet melee splash. PRIO recommends the next button from an editable, priority-ordered list per mode.

**Midnight changes baked in:** Multi-Shot and Dire Beast are **gone** from BM — Dire Beast is a passive proc, not a button, and **Wild Thrash** (8s CD, grants Beast Cleave) replaces Multi-Shot as the cleave enabler. Most combat state is secret-valued, so PRIO runs a **cast-seeded prediction model** corrected by clean booleans (cooldown-ready, charges, tracked-aura presence, nameplate count). Default conditions **fail open**.

## Builds

PRIO ships **one all-inclusive list per mode**. Untalented abilities (Black Arrow, Bloodshed, Call of the Wild) are filtered by `IsKnown`, and buff-gated lines go inert when the buff never appears.

- **Pack Leader** — adds **Bloodshed** on cooldown; otherwise the shared list.
- **Dark Ranger** — adds **Black Arrow** on cooldown / as an execute hit.

## Resources & signals

### Readable directly

- **Cooldown-ready** (Bestial Wrath, Call of the Wild, Bloodshed, Kill Shot, Explosive Shot, Wild Thrash) — clean booleans in combat.
- **Barbed Shot / Kill Command charges** — both run on 2 charges (Barbed ~12s, Kill Command ~7.5s recharge). Predicted, with the castable state re-syncing to the readable value.
- **Beast Cleave (presence)** — `268877`, read live from the Cooldown Viewer tracked frame *if tracked* (see Setup). Used to keep Wild Thrash up in AoE.
- **Enemy count** — nameplate count for ST / Cleave / AoE selection.

### Predicted / modeled

- **Beast Cleave** — granted by Wild Thrash (`spellEffects`), ~10s buff; predicted for the look-ahead queue and also read from the tracked frame when present.
- **Focus** — a *filling bar*, **secret in combat**. PRIO predicts it (Barbed Shot generation, Cobra Shot / Kill Command costs) as fallback/debug only; the rotation doesn't hard-gate on an exact Focus number.

### Not modeled

- **Frenzy** — the Frenzy buff lives on the **pet**, and the Cooldown Viewer only tracks *player* buffs, so it **can never be read**. The `Barbed Shot if Frenzy is down` gate therefore always **fails open** (permissive). That's fine in practice: Barbed Shot on cooldown/charges keeps Frenzy up on its own. This is the one deliberate "can't-read, let-it-ride" gate in the spec.
- **Exact Focus value in combat**, **buff remaining / stack counts**, **pet-side state** beyond Frenzy — not modeled.

## Tracked buffs & spells

Best-guess IDs PRIO watches — **verify with `/prio spells` and `/prio tracked` in-game** before trusting them.

| Name | Spell ID | Role in priority |
|---|---|---|
| Kill Command | `34026` | Primary spender; charge spell (max 2) |
| Barbed Shot | `217200` | Keeps Frenzy up; charge spell (max 2), Focus gen |
| Bestial Wrath | `19574` | Burst cooldown |
| Cobra Shot | `193455` | Focus dump / filler |
| Kill Shot | `53351` | Execute |
| Wild Thrash | `1264359` | AoE spender; grants Beast Cleave (replaces Multi-Shot) |
| Bloodshed | `321530` | Pack Leader (talent): on CD |
| Black Arrow | `466930` | Dark Ranger: on CD / execute |
| Call of the Wild | `359844` | Burst cooldown (talent) |
| Explosive Shot | `212431` | On CD |
| Frenzy (pet buff) | `272790` | *Untrackable* (pet-side); gate fails open |
| Beast Cleave (buff) | `268877` | AoE gate — keep up with Wild Thrash |

## Priority logic

Lists live in `Spec_BeastMastery.lua` as editable data. Intent below, highest priority first.

### Cooldowns / setup

- **Opener** (fires on pull when Bestial Wrath is ready): Barbed Shot → Bestial Wrath → Kill Command → Bloodshed → Barbed Shot → Cobra Shot → Kill Command.

### Single-target (1)

Wild Thrash is AoE-only and never appears here.

1. Bestial Wrath → 2. Call of the Wild → 3. Bloodshed *(Pack Leader)* → 4. Barbed Shot *(Frenzy down — keep it up)* → 5. Kill Command *(primary spender, charges)* → 6. Black Arrow *(Dark Ranger)* → 7. Kill Shot → 8. Explosive Shot → 9. Barbed Shot *(dump charges)* → 10. Cobra Shot *(filler)*.

### Cleave / AoE (2+)

1. Wild Thrash *(Beast Cleave down — put it up)* → 2. Bestial Wrath → 3. Call of the Wild → 4. Wild Thrash *(on CD)* → 5. Barbed Shot *(Frenzy down)* → 6. Bloodshed → 7. Kill Command → 8. Black Arrow → 9. Explosive Shot → 10. Kill Shot → 11. Barbed Shot → 12. Cobra Shot *(filler)*. Same list at 3+.

## Known limitations & open questions

- **Frenzy is unreadable (pet buff).** The keep-Frenzy-up line fails open and leans on Barbed Shot charge cadence instead of a real uptime read. If Frenzy ever drops in practice, the fix is behavioral (cast Barbed on cooldown), not a PRIO read.
- **Spell IDs are verified against the live client.** The Midnight-changed abilities — **Wild Thrash (`1264359`)** and **Beast Cleave (`268877`)** — should be tracked in your Cooldown Manager (first-run Setup prompts this).
- **Coarse secret-value gates.** Focus and buff stacks/remaining aren't readable in combat, so the lists gate on booleans (cooldown-ready, charges, tracked-aura presence, glows) rather than Focus-deficit or stack thresholds — the tuning is built around what reads.
- **Beast Cleave presence depends on user setup** — track it in the Cooldown Manager (first-run Setup prompts this). With the untracked-buff rule, the `Beast Cleave down` line **fails** until you track the buff, so AoE won't fire Wild Thrash to refresh it if it's untracked.
- **Reset-to-default per mode** is required to pick up newly-shipped defaults.

## Changelog

- Midnight update — removed Multi-Shot and Dire Beast (Dire Beast is now a passive proc); added **Wild Thrash** as the AoE spender / Beast Cleave enabler; Kill Command given 2-charge tracking; corrected the "Beast Mastery Shaman" class label.
- Initial support — spec 253, all-inclusive Pack Leader + Dark Ranger lists (ST / Cleave / AoE), Barbed Shot + Kill Command charge tracking, Frenzy fail-open gate, opener, first-run Setup checklist.
