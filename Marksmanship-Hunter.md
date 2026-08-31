# Marksmanship Hunter (Hunter)

> Ranged physical DPS — supported with all-inclusive default lists for ST, Cleave, and AoE covering both **Sentinel** and **Dark Ranger** on patch 12.1. **In refinement:** the order and boolean gates are in place, but the lists aren't performance-tuned yet and several spell IDs are best-guess pending an in-game `/prio spells` verification.

| | |
|---|---|
| **Spec ID** | `254` |
| **Hero tree(s)** | Sentinel / Dark Ranger (one merged list per mode, filtered by `IsKnown`) |
| **Game version** | 12.1 (Midnight) |
| **Support level** | In refinement (structure complete, not yet tuned) |
| **Modes** | Single-target (1), Cleave (2), AoE (3+) |

## Overview

Marksmanship is a proc-and-charge shooter: **Aimed Shot** and **Rapid Fire** are the damage core and generate **Precise Shots**, which you spend with **Arcane Shot** / **Kill Shot** (and **Black Arrow** on Dark Ranger) so the next Aimed Shot isn't wasted. In multi-target, **Multi-Shot** puts up **Trick Shots**, which makes Aimed Shot / Rapid Fire cleave. **Trueshot** is the throughput cooldown; **Explosive Shot** and **Volley** go on cooldown. **Steady Shot** is the resource-starved filler and sits dead last. PRIO recommends the next shot from an editable, priority-ordered list per mode.

As with every 12.1 spec, most combat state is secret-valued, so PRIO runs a **local prediction model seeded by your own casts** and corrected by the clean booleans the game exposes (cooldown-ready, charges, tracked-aura presence, nameplate count). Default conditions **fail open** — an unreadable signal shows the ability rather than blanking the strip.

## Builds

PRIO ships **one all-inclusive list per mode** rather than separate lists per hero tree. Untalented abilities (Black Arrow, Wailing Arrow, Moonlight Chakram) are filtered out by `IsKnown`, and buff-gated lines go inert when the buff never appears — so a single list covers the common Sentinel and Dark Ranger variants.

- **Sentinel** — adds **Moonlight Chakram** on cooldown; otherwise plays the shared list.
- **Dark Ranger** — adds **Black Arrow** as a Precise Shots spender (ST) / on-cooldown hit (cleave) and **Wailing Arrow** where talented.

## Resources & signals

### Readable directly

- **Cooldown-ready** (Trueshot, Explosive Shot, Volley, Rapid Fire, Kill Shot) — clean booleans, readable in combat.
- **Aimed Shot charges** — a charge spell (max 2, ~12s recharge). Current charges are predicted, but the *castable* state re-syncs to the readable value.
- **Tracked auras (presence only)** — **Precise Shots** (`260242`) and **Trick Shots** (`257622`), read live via the Cooldown Viewer's tracked frames *if you've added them to your Cooldown Manager* (see Setup). Presence is readable; **stacks and remaining time are not**.
- **Enemy count** — nameplate count, used to pick ST / Cleave / AoE. Needs enemy nameplates enabled and is render-range bound.

### Predicted / modeled

- **Precise Shots** — modeled via `spellEffects`: granted by Aimed Shot / Rapid Fire, consumed by Arcane Shot / Kill Shot / Black Arrow / Multi-Shot. Presence is also read from the tracked frame when available; the model drives the look-ahead queue.
- **Trick Shots** — granted by Multi-Shot, consumed by Aimed Shot / Rapid Fire (predicted + tracked-frame presence).
- **Focus** — Focus is a *filling bar*, so it's **secret in combat** (Midnight only un-secreted discrete point resources). PRIO predicts it (Steady Shot generation, spender costs) as a fallback/debug signal; the rotation does not hard-gate on an exact Focus number.

### Not modeled

- **Exact Focus value in combat** — drifts too much to gate on; the priority relies on cooldowns, charges, and proc presence instead.
- **Buff/DoT remaining and stack counts** — never readable; presence + predicted counters are used.
- **Per-target selection / Hunter's Mark target logic** — no clean signal, not modeled.

## Tracked buffs & spells

Best-guess IDs PRIO watches for this spec — **verify with `/prio spells` and `/prio tracked` in-game** before trusting them.

| Name | Spell ID | Role in priority |
|---|---|---|
| Aimed Shot | `19434` | Core hit; charge spell (max 2), builds Precise Shots |
| Rapid Fire | `257044` | On CD; builds Precise Shots, cleaves under Trick Shots |
| Arcane Shot | `185358` | Precise Shots spender (ST) |
| Kill Shot | `53351` | Execute; Precise Shots spender |
| Multi-Shot | `257620` | Puts up Trick Shots; Precise Shots spender (cleave) |
| Explosive Shot | `212431` | On CD (2 casts via Unstable Trigger) |
| Volley | `260243` | On CD (AoE) |
| Trueshot | `288613` | Throughput cooldown |
| Steady Shot | `56641` | Resource-starved filler (last) |
| Precise Shots (buff) | `260242` | Spend gate — Arcane / Kill / Black Arrow |
| Trick Shots (buff) | `257622` | Cleave gate — Aimed / Rapid Fire |
| Black Arrow | `466930` | Dark Ranger: Precise Shots spender / on CD |
| Wailing Arrow | `392060` | Dark Ranger (talent) |
| Moonlight Chakram | `471847` | Sentinel: on CD |
| Hunter's Mark | `257284` | Pre-combat / opener |

## Priority logic

Lists live in `Spec_Marksmanship.lua` as editable data. The engine gates every entry on known + off-cooldown + usable, so most lines carry no extra condition. Intent below, highest priority first.

### Cooldowns / setup

- **Opener** (fires on pull when Trueshot is ready): Hunter's Mark → Aimed Shot → Explosive Shot ×2 → Volley → Trueshot → Rapid Fire → Aimed Shot → Arcane Shot → Aimed Shot.
- **Pre-combat** (shown out of combat when missing): Hunter's Mark.

### Single-target (1)

1. Explosive Shot → 2. Volley → 3. Trueshot → 4. Kill Shot *(Precise Shots up)* → 5. Arcane Shot *(Precise Shots up)* → 6. Rapid Fire → 7. Aimed Shot *(charges)* → 8. Moonlight Chakram *(Sentinel)* → 9. Black Arrow *(Dark Ranger, Precise Shots up)* → 10. Steady Shot *(filler)*.

### Cleave / AoE (2+)

1. Explosive Shot → 2. Volley → 3. Trueshot → 4. Multi-Shot *(Trick Shots down — put it up)* → 5. Multi-Shot *(Precise Shots up — spend)* → 6. Rapid Fire *(Trick Shots up)* → 7. Aimed Shot *(Trick Shots up)* → 8. Black Arrow → 9. Moonlight Chakram → 10. Steady Shot *(filler)*. Same list at 3+.

## Known limitations & open questions

- **Spell IDs are best-guess.** They need an in-game `/prio spells` / `/prio tracked` pass; `IsKnown` filters wrong/renamed IDs safely (they simply don't appear), but a wrong tracked-aura ID would make Precise/Trick lines mis-read.
- **Not performance-tuned.** The order is a sensible port, not a validated APL — no Focus-deficit thresholds, no buff-stack thresholds, no cooldown/DoT remaining comparisons (all secret-valued).
- **Tracked-aura presence depends on user setup** — Precise Shots / Trick Shots must be added to the Cooldown Manager for PRIO to read them (the first-run Setup checklist prompts this). With the untracked-buff rule, a Precise/Trick-gated line **fails** (rather than silently passing) until you track the buff.
- **Reset-to-default per mode** is required to pick up newly-shipped defaults — custom lists are copy-on-write.

## Changelog

- Initial support — spec 254, all-inclusive Sentinel + Dark Ranger lists (ST / Cleave / AoE), Aimed Shot charge tracking, Precise/Trick Shots `spellEffects` model, opener + Hunter's Mark pre-combat, first-run Setup checklist.
