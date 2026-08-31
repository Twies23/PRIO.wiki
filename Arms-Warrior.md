# Arms Warrior (Warrior)

> Rage-fuelled two-hander melee built around the **Colossus Smash** window and **Rend** upkeep — PRIO ships **tuned Slayer defaults** (single-target, AoE, and auto-swapping execute-phase variants) on patch 12.1 (Midnight). **Colossus** is supported but parked on older defaults. The headline trick here is reading otherwise-secret buff stacks from **button glows**.

| | |
|---|---|
| **Spec ID** | `71` |
| **Hero tree(s)** | Slayer (tuned) · Colossus (parked, older defaults) |
| **Game version** | 12.1 (Midnight) |
| **Support level** | Tuned defaults (Slayer) · Colossus parked |
| **Modes** | Single-target (1) · AoE (2+, configurable) · ST/AoE **Execute** (auto in execute range) |

## Overview

Arms builds **Rage** from auto-attacks and abilities and spends it on **Mortal Strike / Overpower / Execute**, structured around the recurring **Colossus Smash** debuff window (amplified damage) and constant **Rend** upkeep. The win condition of the rotation is: keep Rend on the target, land your burst inside the Colossus Smash window, dump **Sudden Death** free-Execute procs, and — for Slayer — fire **Bladestorm at 3 Imminent Demise** during Colossus Smash. Below ~35% target health you enter an **execute phase** where Execute becomes the main spender.

Arms is a good fit for a secret-value patch in one way and a hard one in another: **cooldowns and ability usability read clean**, but the buffs that actually drive the rotation — Sudden Death, Imminent Demise, Collateral Damage, Executioner's Precision — have **secret stack counts**, and **Rage** and **target health** are secret too. PRIO works around this by reading **proc glows** as boolean stand-ins for stack thresholds, **predicting** the one stack it can't glow-read, and **inferring execute range** from Execute's usability.

## Builds

PRIO auto-detects the hero tree and serves that tree's list. Detection uses a **strict known check on Demolish (`436358`)** — the Colossus capstone ability that Slayer never has. The check is strict (spellbook/talent only) so it can't flip mid-combat, and swaps cleanly when you change hero trees.

- **Slayer (tuned)** — the fully-maintained build. Weaves **Bladestorm** at 3 Imminent Demise inside Colossus Smash, spends **Sudden Death** Executes, and uses the **Heroic Strike** proc. Ships ST, AoE, and execute-phase variants.
- **Colossus (parked)** — casts **Demolish** inside the Colossus Smash window (no Bladestorm weave). Left on its earlier defaults on purpose — it's a small slice of players and isn't the tuning focus; the lists still work and are editable.

Talents the priority adapts to, all self-gating (inert unless specced):

- **Warbreaker (`262161`)** — replaces Colossus Smash; the "Colossus Smash" lines smart-swap to it via `IsKnown`.
- **Demolish (`436358`)** — Colossus capstone; doubles as the hero-detection signature.
- **Crushing Combo (`1261056`)** — makes your next 2 Cleaves after Colossus Smash free (no cooldown). **Not modeled** — Cleave's cooldown is haste-scaled and unreadable, so PRIO treats Cleave as single-use in the queue rather than guessing the free window.
- **Storm Bolt (`107570`)**, **Champion's Spear (`376079`)**, **Ravager (`228920`)**, **Thunderous Roar (`384318`)** — optional cooldowns, selectable in the editor; talent-gated so they fold in only when taken.

## Resources & signals

The readable-vs-predicted split is the whole story for Arms.

### Readable directly

- **Cooldown-ready** — clean `isActive` / `isOnGCD` booleans via `GetSpellCooldown`. Colossus Smash / Warbreaker, Bladestorm, Avatar, Champion's Spear, etc. read reliably. Drives the `Off cooldown` gates.
- **Ability usable** — `C_Spell.IsSpellUsable`'s clean `isUsable` flag. Crucially, **Execute's usable flag reads clean**, which is the basis for execute-range detection (below).
- **Proc glows (spell activation overlay)** — `IsSpellOverlayed` reads clean even when the underlying **stack count is secret**. This is the key technique for Arms:
  - **Execute glowing** ⇒ a **Sudden Death** proc is up.
  - **Bladestorm glowing** ⇒ **Imminent Demise at 3** (empowered Bladestorm ready).
  - **Cleave glowing** ⇒ **Collateral Damage at 3** (AoE Cleave dump ready).
  These are surfaced as named conditions ("Sudden Death up", "Imminent Demise (3)", "Collateral Damage (3)") so you never touch the raw glow.
- **Tracked-aura presence** — **Rend** (target debuff) and the **Colossus Smash** debuff window, read live from the Cooldown Manager tracked frames, **if you've added them to your Cooldown Manager**. Presence (and Rend's pandemic window) is readable; stacks/duration generally aren't.
- **Rend pandemic** — the Cooldown Manager's "Pandemic Time" alert exposes a clean `in pandemic` boolean, driving the `Rend in pandemic` refresh lines (needs the alert enabled on Rend).
- **Enemy count** — nameplate count drives ST (1) vs AoE (2+, threshold configurable).

### Predicted / modeled

- **Executioner's Precision (0/1/2)** — **has no glow**, so PRIO predicts it with a **cast counter**: +1 on every **Execute**, capped at 2, reset on **Mortal Strike**. Drives the `Exec. Precision (2)` gate on the execute-window Mortal Strike. Advanced in both the live handler and the look-ahead sim.
- **Execute range (latched)** — target health is a **secret value**, so "< 35%" can't be read directly. Instead it's inferred: Execute is only usable in execute range **or** on a Sudden Death proc, so **usable *without* the Execute glow ⇒ genuinely in range**. Because Rage also gates usability, the flag is **latched** — it holds through brief Rage dips and only drops after a few seconds out of range (or on target change / combat end). This is what auto-swaps ST → ST(Execute) and AoE → AoE(Execute).
- **Rage** — a filling bar, **secret in combat**. Spenders therefore **fail open** — they're never hard-gated on a predicted Rage value in combat, relying instead on the readable usability flag to avoid suggesting something you can't afford.

### Not modeled

- **Sudden Death / Imminent Demise / Collateral Damage stack counts** — the rendered stack numbers read secret / unreliable, so PRIO uses the **button glows** (above) for the thresholds the rotation cares about (proc up, at 3) rather than the exact count.
- **Rend remaining duration** — secret in combat, and Rend is a **target debuff** (per-GUID), so a cast-seeded timer would lie on target swaps. PRIO doesn't predict Rend's timer; it relies on the tracked **missing** read plus the optional **pandemic** alert.
- **Crushing Combo free Cleaves** — Cleave's cooldown is haste-scaled and unreadable, so the free-after-Colossus-Smash window isn't modeled; Cleave is single-use in the look-ahead so it can't be recommended as a fake filler.
- **Colossal Might stacks (Colossus)** — not tracked; Colossus is parked on presence-based lists.

## Tracked buffs & spells

Verified IDs used by the spec. Only the **Cooldown-Manager** items below actually need tracking (the first-run Setup checklist prompts exactly which); the glow- and prediction-based buffs need nothing.

| Name | Spell ID | Role in priority |
|---|---|---|
| Mortal Strike | `12294` | Core spender; execute line gates on 2 Executioner's Precision |
| Overpower | `7384` | 2-charge builder / spender |
| Execute | `163201` | Sudden Death / execute-range spender; **glow = Sudden Death up** |
| Slam | `1464` | Bottom filler (the only true no-cooldown filler) |
| Cleave | `845` | Rend applier / AoE spender; **glow = Collateral Damage at 3** |
| Bladestorm | `227847` | Slayer burst in the Colossus Smash window; **glow = Imminent Demise at 3** |
| Colossus Smash | `167105` | Damage window (also tracked as a **debuff** — needs Cooldown Manager) |
| Warbreaker | `262161` | Talent; replaces Colossus Smash (smart-swap via IsKnown) |
| Rend | `772` | Maintenance bleed (target debuff — **needs Cooldown Manager** + optional pandemic alert) |
| Avatar | `107574` | Damage cooldown (opener/on CD) |
| Sweeping Strikes | `260708` | AoE enabler (leads the AoE list/opener) |
| Demolish | `436358` | **Colossus** capstone + **hero-detection signature** |
| Heroic Strike | `1269383` | Slayer proc (Slam-swap) |
| Storm Bolt | `107570` | Talent (stun + damage) — selectable |
| Charge | `100` | Gap-closer (AoE opener lead-in) |
| Champion's Spear | `376079` | Talent cooldown |
| Ravager | `228920` | Talent cooldown |
| Thunderous Roar | `384318` | Talent cooldown |
| Skullsplitter | `260643` | Talent generator |
| Sudden Death (buff) | `29725` | Free Execute proc — **read via the Execute glow**, no tracking needed |
| Imminent Demise (buff) | `445606` | Empowers Bladestorm — **read via the Bladestorm glow** at 3 |
| Collateral Damage (buff) | `334779` | Empowers Cleave — **read via the Cleave glow** at 3 |
| Executioner's Precision (buff) | `386634` | Mortal Strike amp — **predicted** from Execute/Mortal Strike casts |
| Crushing Combo (talent) | `1261056` | Free Cleaves after Colossus Smash — **not modeled** |

> Setup only asks you to track **Rend** and **Colossus Smash** in the Cooldown Manager (plus the optional Rend pandemic alert). Sudden Death / Imminent Demise / Collateral Damage are read from button glows and Executioner's Precision is predicted, so they show as **Automatic** — no tracking required.

## Priority logic

Lists live in `Spec_Arms.lua` as **data**, editable in the options UI. A live metatable proxy resolves `spec.priority[mode]` to the active hero's list, and the engine overlays the **execute variant** of the current mode while the latched execute-range flag is on. Descriptions below are the intent (Slayer), highest priority first.

### Cooldowns / setup

- **Openers** are split into **ST** and **AoE** (picked by pull size) and **show before the pull** — they arm out of combat once your signature cooldowns are up and flow straight into the fight, with a gold **▶ OPENER** badge while playing. An optional **"only when all cooldowns are ready"** gate holds the opener until every signature CD is up.
  - **ST opener:** Cleave → Avatar → Colossus Smash → Execute → Bladestorm → Storm Bolt → Heroic Strike → Mortal Strike → Overpower.
  - **AoE opener:** Sweeping Strikes → Charge → Cleave → Avatar → Colossus Smash → Bladestorm → Cleave → Overpower → Execute → Cleave.
- **Execute overlay:** at ~35% the latched *in execute range* signal auto-swaps ST → **ST (Execute)** and AoE → **AoE (Execute)**, lifting Execute to the main spender. It swaps straight back out of range.

### Single-target

**Slayer ST** (highest first):

1. Cleave — *enemy missing Rend* (apply it)
2. Cleave — *didn't just Cleave AND Colossus Smash ready* (refresh Rend into the window)
3. Avatar — *on CD*
4. Colossus Smash — *on CD*
5. Execute — *Bladestorm ready AND Imminent Demise ≤ 3* (dump before Bladestorm)
6. Bladestorm — *during Colossus Smash* (empowered at 3 Imminent Demise)
7. Heroic Strike — *Slayer proc*
8. Mortal Strike
9. Execute — *Sudden Death up* (glow)
10. Overpower
11. Cleave — *Rend in pandemic* (keep it up)
12. Slam — *filler*

**ST (Execute)** reshapes this so Execute is the main spender: Avatar (gated on Colossus Smash ready-or-up), Colossus Smash, Heroic Strike, Bladestorm in the window, **Mortal Strike at 2 Executioner's Precision**, Execute on the Sudden Death proc, then Execute as the bare spender (self-gating on Rage via usability), Overpower.

### AoE / cleave

There is **no Cleave tier** — Arms uses ST (1) and AoE (2+, threshold configurable in Behavior → *AoE at N+ targets*, default 2). **AoE (Execute)** reuses the AoE list (nothing execute-specific there).

**Slayer AoE** (highest first):

1. Sweeping Strikes — *on CD*
2. Cleave — *enemy missing Rend*
3. Cleave — *Rend in pandemic AND Colossus Smash ready*
4. Avatar
5. Colossus Smash
6. Cleave — *Collateral Damage at 3* (glow)
7. Bladestorm
8. Execute — *Sudden Death up* (glow)
9. Cleave — *main AoE spender*
10. Overpower
11. Execute
12. Mortal Strike
13. Slam

## Known limitations & open questions

- **Rage is secret in combat** — spenders fail open and lean on the usable flag; there's no exact Rage gate.
- **Execute range is inferred, not read** — the latched "usable-without-a-proc" signal is a very good proxy, but it can briefly lag on a target swap (resets to out-of-range) or during a sustained Rage drought in execute phase; the debounce covers normal dips.
- **Stack thresholds are glow-based** — Sudden Death (Execute glow), Imminent Demise 3 (Bladestorm glow), Collateral Damage 3 (Cleave glow). PRIO reads the *threshold*, not the intermediate 1-vs-2 counts (nothing in the rotation needs them). The ST "Imminent Demise ≤ 3" line uses a raw stack read that effectively always passes, so it behaves as "Execute before Bladestorm".
- **Executioner's Precision is predicted** — the +1/Execute counter can drift if a cast event is missed, and re-syncs on the next Mortal Strike (reset).
- **Rend duration isn't predicted** — relies on the tracked *missing* read plus the optional pandemic alert; enable the Rend pandemic alert for clean no-clip refreshes.
- **Crushing Combo isn't modeled** — the free post-Colossus-Smash Cleaves aren't predicted (haste-scaled cooldown); Cleave stays single-use in the queue.
- **Colossus is parked** — it works but is on older, presence-based defaults; Slayer is the tuning focus.
- **Setup dependency** — Rend and Colossus Smash must be in your Cooldown Manager or PRIO can't read them in combat; the Setup checklist prompts what's needed.

## Changelog

- `0.3.0` — Second stable release: Arms rebuilt around readable proc glows + a predicted Executioner's Precision counter, latched execute-range with an auto-swapping execute overlay, per-mode (ST/AoE) openers shown pre-pull, and channel prediction (Bladestorm).
- `0.2.74` — Keeps predicting during Bladestorm's channel instead of collapsing to a filler.
- `0.2.73` — Cleave is no longer a spammable filler (it has a hasted cooldown).
- `0.2.68` / `0.2.72` — Separate ST/AoE openers; openers show before the pull.
- `0.2.60` — Execute-phase overlay (ST/AoE Execute variants); Cleave tier dropped; configurable AoE threshold.
- `0.2.59` — Latched "in execute range" detection (usable-without-a-proc).
- `0.2.56` — Named condition presets (Sudden Death up, Imminent Demise (3), etc.); "Enemy has/missing debuff".
- `0.2.55` — Rotation driven by readable proc glows + predicted Executioner's Precision counter.
- `0.2.47` — Hero-tree split (Slayer / Colossus) via a strict Demolish check.
- `0.2.9` — Arms rebuilt to the Slayer priority (stacks-based, pre-glow era).
- `0.2.0` — Initial Arms support.
