# Outlaw Rogue (Rogue)

> Melee builder/spender with Roll the Bones — PRIO ships tuned **Trickster** default lists for ST and AoE on patch 12.1 (Midnight). **Fatebound** rides the same lists (its Deal Fate line self-gates on the talent) and is not separately tuned yet.

| | |
|---|---|
| **Spec ID** | `260` |
| **Hero tree(s)** | Trickster (default, tuned) / Fatebound (shares the lists; self-gating) |
| **Game version** | 12.1 (Midnight) |
| **Support level** | Tuned defaults (Trickster) · Fatebound in progress |
| **Modes** | Single-target (1) · AoE (2+) |

## Overview

Outlaw is a builder/spender built around **Roll the Bones (RtB)**. You build **combo points** (Sinister Strike, Pistol Shot, Ambush) and spend them on finishers (**Dispatch**, **Between the Eyes**), while keeping a good RtB roll up, holding **Adrenaline Rush** near 100% uptime, weaving **Killing Spree / Blade Rush**, and adding **Blade Flurry** in AoE. The win condition of the rotation is: never sit on a stage-1 roll, never overcap combo points, spend finishers at the right combo-point breakpoints, and fire cooldowns on cooldown.

Outlaw is unusual for PRIO in a good way: **combo points are a DISCRETE point resource, so Midnight leaves them readable in combat.** That means finisher/builder combo-point gates are *exact*, not predicted — the opposite of a filling bar like Maelstrom or Energy. The secret-value pain for Outlaw is concentrated in Roll the Bones' outcome and a couple of proc counters, which PRIO infers from your own casts.

## Builds

PRIO ships **one shared core list** driving both hero trees and both modes; hero- and mode-specific lines self-select.

- **Trickster (default, tuned)** — the shipped defaults are tuned for Trickster. Uses the Unseen Blade keystone (`441146`) as the auto-detect signature.
- **Fatebound (shares the lists)** — auto-selected when Unseen Blade is absent. The single-target line *"Sinister Strike at exactly 1 CP on a good roll"* is gated on the **Deal Fate** talent (`454419`) so it only activates on Fatebound and is inert on Trickster. Fatebound is not separately tuned yet.
- **Supercharger (`470347`)** — Adrenaline Rush supercharges 2 combo points; damaging finishers consume one. When talented, PRIO's supercharge-aware finisher lines fire (spend a supercharged point with Between the Eyes / Killing Spree). Inert without the talent.
- **Fang Strike 4-set (`1301405`)** — the tier buff makes the next Dispatch free; the "Dispatch on Fang Strike" line is inert without the set (and its Setup entry is flagged optional).

## Resources & signals

How PRIO knows the game state for this spec.

### Readable directly

- **Combo points** — DISCRETE, so read **clean in combat** via `API.Power(ComboPoints)`. Finisher/builder gates (`>= 6`, `<= 5`, `= 1`, etc.) are exact. This is the backbone of the whole rotation. (`spec.resource = ComboPoints`.)
- **Cooldown-ready** (Adrenaline Rush, Killing Spree, Blade Rush, Between the Eyes, Roll the Bones, Keep It Rolling, Preparation) — clean `isActive`/`isOnGCD` booleans via `GetSpellCooldown`/`GetSpellCharges`, read directly (not from the Cooldown Manager).
- **Finisher affordability** — finishers are castable at any combo points ≥ 1, but the game reports their *cost* as the max, so PRIO **clamps a finisher's cost to 1** (`spec.finishers`) — your own `cpMin` condition governs when to spend, and 0 CP still (correctly) blocks.
- **Opportunity presence** — read from the **Pistol Shot proc glow** (`IsSpellOverlayed(185763)`), a clean boolean. (This needs Pistol Shot present for the overlay to light — the Setup checklist flags it required.)
- **Tracked-aura presence** (Roll the Bones active, Blade Flurry, Adrenaline Rush buff, Fang Strike) — read live via the Cooldown Manager tracked frames (`:IsActive()`), **if you've added them to your Cooldown Manager**. Presence is readable in combat; *duration/stacks are not*.
- **Enemy count / Stealth** — nameplate count for ST vs AoE; `IsStealthed()` for the Stealth opener line.

### Predicted / modeled

- **Roll the Bones stage (reroll decision)** — the exact outcome is *not* readable (see below). PRIO infers the stage-1-vs-stage-2+ boundary from **combo-point timing**: a stage-2+ roll makes Sinister Strike grant an extra combo point *instantly*, an instant before the ~200–330 ms double-strike bump. So a Sinister Strike that yields only its base 1 CP proves a **stage-1 roll → reroll**. Disproof-only: a good roll is never mis-flagged. (`spec.stageInfer`, read as `predFlags.rtbStage2`.)
- **Opportunity count (0/3/6)** — predicted from detected Sinister Strike **double-strikes** (the delayed combo-point bump = one Opportunity proc, +3 with Fan the Hammer), anchored to the Pistol Shot glow (glow off ⇒ 0). Pistol Shot spends 3. (`spec.oppInfer`.)
- **Supercharged combo points (0–2)** — predicted from casts: Adrenaline Rush → 2; each damaging finisher (Dispatch / Between the Eyes / Killing Spree) → −1. Gated on the Supercharger talent; reset on combat end. Read via the "Supercharged CP ≥/≤/= N" conditions.

### Not modeled

- **Roll the Bones exact tier** — One of a Kind / Double Trouble / Triple Threat / Jackpot are **not distinguishable in combat**, confirmed three ways: the direct aura API is dead in combat (secret + tainted), the four outcome auras alias to one shared Cooldown-Manager frame (`IsAuraActive` only means "a roll is up"), and a filtered `AuraContainer` displays the tier but never exposes a readable boolean. So PRIO uses the stage-1-vs-2+ inference above and leaves the 3-vs-Jackpot judgment to you via the Keep It Rolling advisory alert.
- **Energy** — a filling bar, secret in combat. Outlaw doesn't pool Energy (Icy Veins), so PRIO doesn't model it — Sinister Strike as the bottom filler is the correct fallback. A spender blocked *only* by low Energy still shows (`softPowerUsable`), so you press it the instant Energy ticks up.
- **Buff/DoT remaining and stack counts** — never readable; the rotation uses presence + proc glows + predicted counters.

## Tracked buffs & spells

Verified IDs (from the live Cooldown Viewer dump, 2026-08-26).

| Name | Spell ID | Role in priority |
|---|---|---|
| Sinister Strike | `193315` | Baseline builder (bottom filler); stage/Opportunity signal source |
| Pistol Shot | `185763` | Opportunity spender; its **glow** = Opportunity present |
| Dispatch | `2098` | Combo-point finisher (clamped to a 1-CP minimum) |
| Between the Eyes | `315341` | Finisher; cooldown checked in Preparation |
| Roll the Bones | `1214909` | Cast + tracked bar; "a roll is active" (NOT `315508`) |
| — One of a Kind | `1214933` | RtB outcome tier 1 (display only) |
| — Double Trouble | `1214934` | RtB outcome tier 2 (display only) |
| — Triple Threat | `1214935` | RtB outcome tier 3 (display only) |
| — Jackpot | `1214937` | RtB outcome tier 4 (display only) |
| Blade Flurry | `13877` | AoE cleave-maintenance buff |
| Blade Rush | `271877` | Cooldown (used on CD) |
| Adrenaline Rush | `13750` | Cooldown + buff (Killing Spree window) |
| Killing Spree | `51690` | Cooldown finisher; consumes a supercharged CP |
| Keep It Rolling | `381989` | Advisory alert on a confirmed good roll |
| Opportunity (aura) | `279876` | Predicted 0/3/6 count |
| Fang Strike (4-set) | `1301405` | Tier buff → free Dispatch (optional / set-only) |
| Deal Fate (talent) | `454419` | Fatebound: gates the 1-CP Sinister Strike line |
| Supercharger (talent) | `470347` | Enables supercharged-CP tracking |
| Loaded Dice (buff) | `256171` | Editor aura (`256170` is the talent) |
| Flawless Form (buff) | `441326` | Trickster editor aura (`441321` is the talent) |

> **Do not hardcode IDs from the web.** They're verified against the live Cooldown Viewer and resolved at runtime; the classic RtB buff IDs (193356/etc.) and Slice and Dice `5171` / RtB `315508` are stale.

## Priority logic

The lists live in `Spec_Outlaw.lua` as **data**, editable in the options UI. A shared `core` drives every mode/hero; Stealth leads each mode (gated per mode) and AoE inserts the Blade Flurry lines. Descriptions below are the intent, highest priority first.

### Cooldowns / setup

- **Opener** (Icy Veins 12.1, fires on pull with Adrenaline Rush ready): Adrenaline Rush → Roll the Bones → Slice and Dice → Blade Rush → Sinister Strike → Sinister Strike → Between the Eyes, then hand off to the normal list.
- Hold **Adrenaline Rush** near 100% uptime; **Killing Spree** fires inside the AR window and right after AR; **Roll the Bones** rerolls a stage-1 (or no) roll.
- **Keep It Rolling** is *not* auto-suggested — it's an advisory alert when a confirmed good roll (stage 2+) is up and KiR is ready, since whether to extend depends on the exact tier (which PRIO can't read but you can see).

### Single-target

1. Stealth — *not already stealthed* (opener / unusable in combat)
2. Roll the Bones — *needs reroll* (no roll, or inferred stage 1)
3. Preparation — *Between the Eyes, Adrenaline Rush, Killing Spree all on CD*
4. Adrenaline Rush — *≤ 2 combo points*
5. Between the Eyes — *Supercharged CP ≥ 2 and ≥ 6 CP* (spend a supercharge)
6. Killing Spree — *Supercharged CP ≥ 1 and ≥ 6 CP*
7. Killing Spree — *Adrenaline Rush buff up and AR on cooldown* (the AR window)
8. Dispatch — *Fang Strike buff (4-set free Dispatch)*
9. Blade Rush — *always* (on CD)
10. Between the Eyes — *≥ 6 combo points*
11. Dispatch — *≥ 6 combo points*
12. Sinister Strike — *Deal Fate talented and good roll and exactly 1 CP* (Fatebound only)
13. Pistol Shot — *Opportunity ≥ 6* (dump at cap)
14. Pistol Shot — *Opportunity glow up and ≤ 3 CP*
15. Sinister Strike — *≤ 5 combo points* (baseline builder)

### AoE / cleave

AoE (2+ enemies) is the same core with two Blade Flurry lines inserted right after Stealth:

1. Stealth — *always*
2. Blade Flurry — *no Blade Flurry buff* (put the cleave buff up)
3. Blade Flurry — *buff up, ≥ 4 enemies, ≤ 4 CP* (recast at low CP on big packs)
4. …then the same core as single-target (Roll the Bones → … → Sinister Strike).

## Known limitations & open questions

- **Roll the Bones tier is read from a self-owned native aura frame.** As of `0.9.9`, PRIO reads the *real* roll (Blizzard drives an `AuraContainer`'s visibility; PRIO never reads the secret tier value) rather than inferring stage-1-vs-2+ from combo-point timing. When you roll a **Triple Threat or Jackpot** and **Keep It Rolling** is ready, a roll-keeper prompt masks the primary so you extend it, then clears itself — exact, and it no longer over-nudges on Double Trouble. Works with or without a Cooldown Manager setup. Toggle: **Roll-keeper prompt** (`showRollKeeper`, on by default).
- **Opportunity count and Supercharged CP are predicted** from your own casts — accurate as long as PRIO sees every relevant cast, resynced each pull. Can drift on missed/queued casts.
- **Fatebound is not separately tuned** — it shares Trickster's lists (with the self-gating Deal Fate line). Real Fatebound defaults are pending in-game rework.
- **Setup dependency** — the tracked auras (Roll the Bones, Blade Flurry, Adrenaline Rush) and the glow-driving Pistol Shot must be added to your Cooldown Manager or PRIO can't read them in combat. The first-run Setup checklist (auto-derived) prompts exactly what's needed.
- **Reset-to-default per mode** is required to pick up newly-shipped defaults — custom lists are copy-on-write.

## Changelog

- `0.9.9` — Keep It Rolling roll-keeper prompt: reads the **real** roll via a self-owned native `AuraContainer` and masks the primary exactly on a Triple Threat / Jackpot (no longer an inference-based advisory; no longer over-nudges on Double Trouble). Toggle `showRollKeeper`.
- `0.4.11` — Finalized Trickster default ST/AoE lists; Loaded Dice / Flawless Form aura ID fixes.
- `0.4.10` — Shipped the tuned default lists for both hero trees; Deal Fate line (`454419`).
- `0.4.9` — Supercharged Combo Points counter + conditions; `=` operator; Stealth ability + Stealthed condition.
- `0.4.8` — Finishers fire at the combo points you set, not only at max (finisher cost-gate clamp).
- `0.4.7` — Fixed inverted pass/fail display for `>=` / glowing / usable conditions in Rotation Debug.
- `0.4.6` — Added the Fatebound hero tree (shares Trickster's lists).
- `0.4.0` — Outlaw shipped: complete ST/AoE priorities, Roll the Bones read from combo-point timing, Opportunity tracking (0/3/6), Keep It Rolling advisory alert, free Dispatch on the 4-set.
