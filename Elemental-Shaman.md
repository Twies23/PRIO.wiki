# Elemental Shaman (Shaman)

> Ranged spell DPS — PRIO's first fully-built spec. Ships tuned default lists for ST, Cleave, and AoE, built around the **Farseer** hero tree on patch 12.1 (Midnight).

| | |
|---|---|
| **Spec ID** | `262` |
| **Hero tree(s)** | Farseer (default, ~89% usage) / Stormbringer (supported by the same lists, not separately tuned) |
| **Game version** | 12.1 (Midnight) |
| **Support level** | Tuned defaults |
| **Modes** | Single-target (1–2), Cleave (3), AoE (4+) |

## Overview

Midnight simplified Elemental — fewer rotational abilities and auras to track, which suits PRIO well. The loop is Lava Burst–centric on the Farseer build: keep **Flame Shock** on the target (or let **Voltaic Blaze** apply it), line up **Stormkeeper → Ancestral Swiftness → Ascendance** for burst, spend **Maelstrom** on **Elemental Blast / Earthquake / Earth Shock** when you can afford it, and fill with **Lightning Bolt** (ST) or **Chain Lightning** (AoE). PRIO recommends the next ability from an editable, priority-ordered list per mode.

Because so much combat state is secret-valued in 12.1, PRIO can't read the live rotation truth. It runs a **local prediction model seeded by your own casts** and corrected by the clean booleans the game does expose (cooldown-ready, insufficient-power, proc glows, nameplate count, tracked-aura presence). Every default condition is written to **fail open** — an unreadable signal shows the ability rather than blanking the strip.

## Builds

PRIO ships **one all-inclusive list per mode** rather than separate lists per build. Untalented abilities are filtered out by `IsKnown`, buff-gated lines go inert when the buff never appears, and Master-of-the-Elements lines are gated on the MotE talent — so a single list covers the common Farseer variants.

- **Farseer + Voltaic Blaze (default)** — Voltaic Blaze applies Flame Shock and empowers the next Lava Burst; simpler filler-heavy loop. This is what the defaults assume.
- **Master of the Elements** — adds the MotE window (build with Lava Burst, spend with Elemental Blast/Tempest, consume with a Stormkeeper-empowered filler). These lines are gated on the MotE talent (`spec.moteTalentID = 16166`) and stay inert if you don't have it.
- **Stormbringer** — plays through the same lists but isn't separately tuned yet.

## Resources & signals

How PRIO knows the game state for this spec.

### Readable directly

- **Cooldown-ready** (Stormkeeper, Ascendance, Voltaic Blaze, Fire Elemental) — clean `isActive`/`isOnGCD` booleans, readable in combat.
- **Enemy count** — nameplate count (`C_NamePlate`), used to pick ST / Cleave / AoE mode. Needs "always show enemy nameplates" and is render-range bound.
- **Spender affordability** — `spec.affordGate` reads the game's own **insufficient-power flag** (`API.InsufficientPower`) for Earth Shock / Elemental Blast / Earthquake. This reads clean even though the Maelstrom bar itself is secret — an exact "can I afford it right now?" boolean. **Confirmed working in-game (2026-08-27).**
- **Free-spender proc (Ophidian Oracle 4-set)** — makes the next Earth Shock / Elemental Blast / Earthquake cost 0 Maelstrom; the game *lights that spender's button*. PRIO reads the **glow** (`spec.freeSpendGlow`) since `GetSpellPowerCost` doesn't reflect the discount.
- **Tracked auras (presence only)** — Flame Shock on target, Lava Surge, Purging Flames, Ascendance buff. Read live via the Cooldown Viewer's tracked frames (`:IsActive()`), *if you've added them to your Cooldown Manager* (see Setup). Presence is readable; **duration/stacks are not**.

### Predicted / modeled

- **Master of the Elements** — not Cooldown-Viewer-tracked, so it's predicted: granted by Lava Burst, consumed by the next damaging cast. Gated on the MotE talent.
- **Stormkeeper stacks** — predicted (Stormkeeper cast → 2 stacks, −1 per Lightning Bolt / Chain Lightning). Used for the instant-cast proc flash.
- **Lava Burst charges** — current charges are secret in combat; predicted (max 3 with Echo, 8s recharge, Lava Surge grants a charge) and clamped to the readable castable state.
- **Flame Shock duration / pandemic** — presence is readable but *remaining time* is secret; refresh timing is predicted (`assumeOnCast` holds it "up" ~4s after a cast so it isn't re-suggested immediately).
- **Maelstrom amount** — a *filling bar*, so it stays secret in combat (Midnight only un-secreted discrete point resources). PRIO predicts it (on-cast generation + Flame Shock periodic ticks) as a **fallback/debug** signal only — the primary spender gate is the readable insufficient-power flag above.

### Not modeled

- **Exact Maelstrom value in combat** — drifts too much to gate on; superseded by the insufficient-power boolean. Prediction is kept for the Debug window and as a safety-net fallback.
- **Buff/DoT *remaining* and stack *counts*** — never readable; the rotation uses presence + proc glows + predicted counters instead.
- **Overload/mastery procs and Farseer ancestor Maelstrom generation** — not modeled in the prediction.
- **Per-target selection** (`target_if=min:lightning_rod`) — no clean signal, dropped from the ported lists.

## Tracked buffs & spells

Verified IDs PRIO watches for this spec (from the in-game Cooldown Viewer dump).

| Name | Spell ID | Role in priority |
|---|---|---|
| Lightning Bolt | `188196` | ST filler / Maelstrom gen (8) |
| Chain Lightning | `188443` | AoE filler / Maelstrom gen (2 per target) |
| Lava Burst | `51505` | Core nuke; charge spell (max 3), Maelstrom gen (8) |
| Flame Shock | `470411` | DoT to keep on target (was wrongly `188389`) |
| Voltaic Blaze | `470057` | Applies Flame Shock + empowers next Lava Burst (talent gate) |
| Earth Shock | `8042` | ST Maelstrom spender |
| Earthquake | `462620` | AoE Maelstrom spender (was wrongly `61882`) |
| Elemental Blast | `117014` | Spender; MotE-window spend |
| Stormkeeper | `191634` | Burst cooldown + buff (free empowered fillers) |
| Ascendance | `114050` | Burst cooldown (buff aura `1219480`) |
| Tempest | `454009` | Proc spender (if talented) |
| Ancestral Swiftness | `443454` | Burst cooldown |
| Fire Elemental | `198067` | Cooldown (talent choice) |
| Lava Surge (buff) | `77762` | Instant Lava Burst proc (`77756` is the passive/proc, not the buff aura) |
| Purging Flames | `1259471` | From Voltaic Blaze; consumed by Lava Burst |

**Pre-combat:** Flametongue Weapon `318038` (imbue), Skyfury `462854`, Lightning Shield `192106`.

> **Do not hardcode IDs from the web.** They're verified against the live Cooldown Viewer; resolve at runtime from the spellbook + `C_CooldownViewer`. `IsKnown` filters wrong/renamed IDs safely (they simply don't appear).

## Priority logic

The lists live in `Spec_Elemental.lua` as **data** and are fully editable in the options UI. The engine already gates every entry on known + off-cooldown + usable, so most lines carry no extra condition. Descriptions below are the *intent*, highest priority first.

### Cooldowns / setup

- **Opener** (fires on pull when Stormkeeper or Ascendance is ready): Stormkeeper → Lava Burst → Ascendance → Ancestral Swiftness → Lava Burst → Lightning Bolt → Lightning Bolt.
- **Pre-combat** (shown out of combat when missing): Flametongue Weapon → Skyfury → Lightning Shield.
- Sync **Stormkeeper → Ancestral Swiftness → Ascendance** with Bloodlust where possible. Ascendance is gated on "Stormkeeper on cooldown OR its buff up" so it follows Stormkeeper.

### Single-target (1–2)

1. Stormkeeper
2. Ancestral Swiftness
3. Ascendance — *if Stormkeeper on CD or its buff is up*
4. Flame Shock — *if missing or refreshable* (button smart-swaps to Voltaic Blaze when talented)
5. Elemental Blast — *MotE up* → Lava Burst — *MotE down* → Lightning Bolt — *MotE up* (the MotE window; inert on non-MotE builds)
6. Elemental Blast (general spender)
7. Lava Burst — *Lava Surge proc (instant)*
8. Lava Burst (charge dump)
9. Tempest (proc, if talented)
10. Lightning Bolt (filler)

### Cleave (3)

1. Stormkeeper
2. Ancestral Swiftness
3. Flame Shock — *if missing/refreshable **and** Voltaic Blaze not talented*
4. Voltaic Blaze — *if talented* (on cooldown; applies Flame Shock)
5. Ascendance — *if Stormkeeper on CD or buff up*
6. Lava Burst — *Purging Flames **and** Lava Surge up*
7. Tempest — *MotE up*
8. Elemental Blast (spender at 3 targets)
9. Lava Burst — *Purging Flames up*
10. Tempest
11. Chain Lightning (filler, Stormkeeper-empowered via flash)

### AoE (4+)

Mirrors SimC's `actions.aoe`. Same as Cleave but the spender is **Earthquake** (Elemental Blast drops out at 4+):

1. Stormkeeper → 2. Ancestral Swiftness → 3. Flame Shock *(non-Voltaic builds)* → 4. Voltaic Blaze *(if talented)* → 5. Ascendance → 6. Lava Burst *(Purging Flames + Lava Surge)* → 7. Tempest *(MotE up)* → **8. Earthquake (spender)** → 9. Lava Burst *(Purging Flames)* → 10. Tempest → 11. Chain Lightning (filler).

## Known limitations & open questions

- **Ported lists are "correct order + boolean gates," not the live SimC APL.** Everything that needs a secret number was dropped: Maelstrom deficit thresholds, buff-stack thresholds (Tempest/Stormkeeper/Flowing Elements), cooldown/DoT *remaining* comparisons, and per-target `target_if` selection.
- **Flame Shock generation assumption** — modeled as ~3 Maelstrom per DoT tick (`maelstromPassive`). Unconfirmed whether that's per-tick vs per-cast; if spenders fire too early, lower `perTick`. (This only affects the fallback prediction, not the primary insufficient-power gate.)
- **Maelstrom prediction drifts** over long fights (approximate, talent-dependent generation; Overload/mastery and ancestor gen unmodeled). It re-syncs to the real value out of combat and is fallback/debug only.
- **Tracked-aura presence depends on user setup** — Flame Shock / Lava Surge must be added to the Cooldown Manager tracked frames for PRIO to read them (the first-run Setup checklist prompts this).
- **Stormbringer** isn't separately tuned; it runs through the shared lists.
- **Reset-to-default per mode** is required to pick up newly-shipped defaults — custom lists are copy-on-write and won't auto-update.

## Changelog

- `0.4.5` — Spenders gate on the readable insufficient-power flag instead of predicted Maelstrom (user: "prediction isn't really working, swap to boolean"). Confirmed working in-game.
- `0.4.4` — User-provided Maelstrom generation values; Flame Shock periodic generation modeled (`maelstromPassive`).
- `0.4.2–0.4.3` — Predicted-Maelstrom cost gate (`gatePredictedResource`) and Ophidian Oracle 4-set free-spender glow reads.
- `0.1.0` — Elemental shipped as PRIO's first spec: opener, pre-combat checks, all-inclusive per-mode lists, charge/MotE/Stormkeeper prediction, talent-gated lines.
