# Devourer (Demon Hunter)

> Void-based melee DPS built around the **Void Metamorphosis** form and **Soul Fragments** — PRIO ships form-gated default lists (ST / ST-Meta / AoE / AoE-Meta) on patch 12.1 (Midnight). **Void-Scarred** is the tuned hero; **Annihilator** shares the lists for now.

| | |
|---|---|
| **Spec ID** | `1480` (confirmed live) |
| **Hero tree(s)** | Void-Scarred (default, tuned) / Annihilator (shares the lists) |
| **Game version** | 12.1 (Midnight) |
| **Support level** | In progress · Void-Scarred defaults working · Annihilator untuned |
| **Modes** | Single-target · AoE (2+) · each with a **Void Metamorphosis** variant |

## Overview

Devourer is a new Midnight Demon Hunter spec whose entire loop revolves around **Void Metamorphosis** — a damage *form* you cycle in and out of. Outside the form you generate **Fury** and spawn/collect **Soul Fragments**; when you have enough Souls you transform, run the in-form rotation, and drop back out. The win condition is: keep **Soul Immolation** up, feed Souls into your spenders (**Reap** / **Eradicate**, or **Cull** in-form), enter Void Metamorphosis on cooldown once you have the Souls for it, and run the correct in-form sequence.

The whole rotation branches on whether you're transformed, so PRIO models Devourer as **four lists** — ST, ST (Meta), AoE, AoE (Meta) — and swaps to the "(Meta)" variant automatically while the form is up. This mirrors how Arms uses an execute-phase overlay.

## Builds

PRIO auto-detects the hero tree from its keystone passive and drives the matching lists.

- **Void-Scarred (default, tuned)** — detected off the **Voidsurge** passive (`452402`). The goal is to cycle in/out of Void Metamorphosis frequently, consuming Voidsurge procs. Its **inside-meta AoE is a strict fixed sequence** (see Priority logic), not a soft priority.
- **Annihilator (shares the lists)** — auto-selected when the **Voidfall** passive (`1253304`) is learned. Builds Voidfall stacks (Consume) and dumps them into a Reap meteor. Not separately tuned yet — it currently runs the shared default lists (the Void-Scarred strict sequence self-gates off for Annihilator).
- **Second Helping (`1239537`)** — gives Reap/Cull a 2nd charge; PRIO tracks Cull charges so the in-meta "Cull to avoid overcapping charges" line fires. Inert (reads 1 charge) without it.
- **Soul Glutton / Moment of Craving / Mass Acceleration / Violent Transformation** — cooldown/soul talents PRIO is aware of (see Resources & signals and cooldown resets below). Lines self-gate on the talent.

## Resources & signals

How PRIO knows the game state for this spec. Devourer is signal-rich but Fury and the *ground*-Soul count are secret, so a fair amount is predicted.

### Readable directly

- **Collected Souls (0–50)** — the soul aura's **stack count reads clean in combat** (its `.applications`, the in-game `N / 50` bar). The readable aura **pivots by form**: outside = `1225789`; inside Void Metamorphosis that goes away and **Collapsing Star (`1227702`)** carries the in-meta counter (→30). Drives the `Souls >= N` condition.
- **In Void Metamorphosis?** — the **form buff `1217607`** ("spells empowered, Fury draining") reads clean and is the branch signal for the whole ST/AoE ↔ Meta swap. *(Not the cast `1217605`, not the soul counter `1225789`.)*
- **Souls on the ground? (yes/no)** — `1245577` ("Soul Fragments nearby") — its **active boolean** reads in combat, so PRIO knows when the floor is empty (anchors the ground estimate to 0).
- **Cull charges** — `GetSpellCharges` gives a clean max + "recharging / at max" read, so `Charges >= 2` is exact at the cap even though the current count is otherwise secret.
- **Hungering Slash window** — after The Hunt / Voidblade damage, Voidblade is replaced by Hungering Slash for 6s; the CDM tracks that window under `1239519`, so its line gates on the buff being up.
- **Cooldown-ready** (Void Metamorphosis, Voidblade, The Hunt, Reaper's Toll, etc.) — clean `isActive`/`isOnGCD` booleans.
- **Enemy count** — nameplate count for ST vs AoE (threshold 2).

### Predicted / modeled

- **Souls on the ground (0–10)** — the *count* is secret, so PRIO runs a **running estimate**: casts add (Consume/Devour +2, Void Ray +4, Collapsing Star +5, Void Meta +5), Reap/Cull subtract 4, Hungering Slash −2, Eradicate clears it; the "souls nearby" boolean floors it to 0, and it clamps at the 10 cap. Drives `Ground souls >= N` (Reap/Cull at 4, Eradicate at 10). **Fails closed** — a soul-gated spender is withheld unless the estimate confirms the threshold, so you're never told to cast below it.
- **Voidstep grant chain** — Voidblade / The Hunt → the Hungering Slash window; Hungering Slash → **Voidstep** (a free Vengeful Retreat). PRIO predicts this chain (`spellEffects` for the queue look-ahead, `assumeOnCast` for the primary read) so the strip shows Voidblade → Hungering Slash → Vengeful Retreat.
- **Moment of Craving window (8s)** — a rising-edge predicted timer starts when the buff (`1238488`) is gained, so the "dump before it expires" line works via `Buff time left <= N` (remaining is otherwise secret).
- **Cast-triggered cooldown resets** — Moment of Craving (Void Ray → Reap), Mass Acceleration (Void Meta → Reap), Violent Transformation (Void Meta → Voidblade + The Hunt; The Hunt → Soul Immolation). Talent-gated; keeps the queue/predicted cooldowns honest.
- **Soul Immolation re-suggest guard** — it has 2 charges; PRIO marks its buff applied on cast (`spellEffects` + `assumeOnCast`) so the look-ahead doesn't recommend the 2nd charge back-to-back.

### Not modeled

- **Fury** — a filling bar, **secret in combat**. Spenders (Void Ray, etc.) **fail open** (`softPowerUsable`): a cast blocked *only* by low Fury still shows, so you press it the instant Fury allows. The "100 Fury" / "20 Fury" gates in the guide are therefore your judgment, not enforced.
- **Exact ground-Soul count** — genuinely unreadable in combat (the aura's count is a secret value, and the "nearby" aura only exposes a boolean). The running estimate above is the best available; passive walk-over pickups aren't seen (the boolean anchor catches an emptied floor).
- **Buff/stack durations** — not readable; the rotation uses presence + the readable collected count + predicted timers.

## Tracked buffs & spells

Verified from the live Cooldown Viewer dump + tooltips (2026-08-27/28). Resolve at runtime — do not hardcode from the web.

| Name | Spell ID | Role in priority |
|---|---|---|
| Consume | `473662` | Baseline Fury generator / filler (→ Devour in-form) |
| Devour | `1217610` | In-form generator (+2 Souls); Consume's form version |
| Reap | `1226019` | Outside spender / Soul gatherer (→ Cull in-form) |
| Cull | `1245453` | In-form spender, 2 charges w/ Second Helping |
| Eradicate | `1225826` | AoE spender (cast id; **buff is `1226033`**), gathers up to 10 |
| Void Ray | `473728` | Fury spender (Fury secret → fails open) |
| Soul Immolation | `1241937` | Maintain buff (2 charges); ability + buff share the id |
| Voidblade | `1245412` | Pre-transform cooldown; grants Hungering Slash window |
| The Hunt | `1246167` | Cooldown; grants Hungering Slash window (Devourer's own, not `370965`) |
| Hungering Slash | `1239519` | Replaces Voidblade 6s; shatters 2 Souls; grants Voidstep |
| Reaper's Toll | `1245470` | In-form combo ability |
| Pierce the Veil | `1245483` | In-form combo ability |
| Predator's Wake | `1259431` | In-form combo ability |
| Void Nova | `1234195` | AoE ability |
| Throw Glaive | `185123` | Ranged / late-meta filler |
| **Void Metamorphosis (cast)** | `1217605` | Transform (usable-gated at 50 Souls) |
| **Void Metamorphosis (form buff)** | `1217607` | **In-form branch signal** |
| Soul counter (outside) | `1225789` | Collected Souls 0–50 (readable stack) |
| Collapsing Star | `1227702` | In-form soul counter (→30) + in-form spender |
| Soul Fragments (nearby) | `1245577` | "Souls on ground?" boolean anchor |
| Voidstep | `1239520` | Free Vengeful Retreat proc |
| Voidsurge | `1246160` | Void-Scarred proc |
| Moment of Craving | `1238488` | 8s dump window (rising-edge timer) + Void Ray→Reap reset |
| Soulburst (2-set) | `1297432` | Empowered Consume/Devour — read via button **glow** |
| Second Helping (talent) | `1239537` | Reap/Cull 2nd charge |
| Voidsurge passive (hero) | `452402` | Auto-detects **Void-Scarred** |
| Voidfall passive (hero) | `1253304` | Auto-detects **Annihilator** |

## Priority logic

The lists live in `Spec_Devourer.lua` as **data**, editable in the options UI. There are four per hero — `st`, `st_meta`, `aoe`, `aoe_meta` — and the engine swaps to the `_meta` variant while the form buff (`1217607`) is up. Descriptions below are the intent, highest priority first.

### Cooldowns / setup

- **Enter Void Metamorphosis** on cooldown once you have the Souls — the game greys it until 50 (35 with Soul Glutton), so PRIO's usable-check handles the threshold; no soul-count prediction needed to gate the transform.
- **Pre-meta burst**: Voidblade → (Vengeful Retreat) → The Hunt → Void Metamorphosis, "smuggling" a Hungering Slash / Eradicate proc into the form.
- **Maintain Soul Immolation** (refresh when its buff is missing).

### Single-target

**Outside the form (ST):**
1. Reap — *ground Souls ≥ 4*
2. Soul Immolation — *buff missing*
3. Voidblade → pre-meta Vengeful Retreat → The Hunt → Void Metamorphosis
4. Hungering Slash — *its window is up*
5. Vengeful Retreat — *Voidstep up*
6. Void Ray → Consume (filler)

**Inside the form (ST-Meta):**
1. Collapsing Star (usable-gated at 30 in-meta Souls)
2. Cull — *ground Souls ≥ 4 **or** Cull at max charges (avoid overcap)*
3. Reaper's Toll → Vengeful Retreat (Voidstep) → Pierce the Veil → Predator's Wake
4. Void Ray → Devour (filler)

### AoE / cleave

AoE engages at **2+** enemies (no separate cleave tier). Outside-meta AoE leads with **Eradicate at ~10 ground Souls** (the AoE spender), then Voidblade / The Hunt / Void Metamorphosis / Void Nova / Soul Immolation / Void Ray / Consume.

**Inside-meta AoE (Void-Scarred) is a strict fixed sequence**, not a priority — PRIO ships it as a **sequence follower**:

> Eradicate → Void Ray → Reaper's Toll → Vengeful Retreat *(Voidstep)* → Pierce the Veil → Reaper's Toll → Vengeful Retreat → Predator's Wake → Reaper's Toll → Vengeful Retreat → Eradicate → Devour → Void Ray

The sequence **starts** when you're Void-Scarred and in the form, **steps on each cast** (skipping a step that isn't castable, e.g. Vengeful Retreat with no Voidstep), and **ends** on leaving the form / completion / combat end. An off-sequence cast (a defensive or interrupt) does **not** break it by default — you can configure it to end after N off-sequence casts. Sequences are editable in-game via **Priorities → ＋ Add strict sequence**.

## Known limitations & open questions

- **Ground-Soul count is an estimate** — the count is secret in combat, so `Ground souls >= N` is dead-reckoned from your casts (fails closed, so it under-shows rather than over-shows). Passive walk-over pickups aren't tracked; the "souls nearby" boolean resets it when the floor clears. Watch **"Ground souls (est)"** in the Rotation Debug and report drift.
- **Soulburst is a 2-set bonus** — read via the Consume/Devour button glow when you have the set; the empowered-cast line is inert otherwise.
- **Annihilator is not separately tuned** — it shares the Void-Scarred lists; the Void-Scarred strict AoE sequence self-gates off for it. Its Voidfall/meteor build defaults are pending.
- **Void-Scarred shouldn't cast Reap** (it starves Eradicate of Souls) — not yet enforced in the shared defaults; tune it out on the Void-Scarred lists if you're min-maxing.
- **Setup dependency** — track **Void Metamorphosis form (`1217607`)**, the **soul counters (`1225789` + `1227702`)**, **Soul Fragments (`1245577`)**, **Soul Immolation**, **Voidstep**, and **Moment of Craving** in your Cooldown Manager, or PRIO can't read them in combat. The first-run Setup checklist prompts what's needed.
- **The in-game sequence editor** is new and has only been syntax-checked, not runtime-tested — report anything that misbehaves (a likely rough edge is the spell picker's z-order when opened from the sequence window).

## Changelog

- `0.4.x` — Devourer shipped: verified spec/spell IDs (spec `1480`), four form-gated modes via the phase overlay, Void-Scarred / Annihilator hero split, running ground-Soul estimate + `Ground souls`/`Souls`/`Charges`/`Buff time left` conditions, Cull charge tracking, the Hungering Slash → Voidstep predicted grant chain, Moment of Craving dump timer, cast-triggered cooldown resets, and a generic **sequence follower** (with an in-game "Add strict sequence" editor) driving the Void-Scarred inside-meta AoE.
