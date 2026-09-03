# Windwalker Monk (Monk)

> Melee Chi builder/spender with the Combo Strikes mastery — PRIO ships tuned default lists for **both** hero trees (Shado-Pan and Conduit of the Celestials), single-target + AoE, on patch 12.1 (Midnight). Chi reads clean; Energy, charges, buff durations and cooldown timers are secret and modeled.

> ✅ **Tuned as of 0.8.0.** Both hero trees are built and tuned for single-target and AoE. Shado-Pan was iterated hands-on and the Conduit lists were validated against top-player Warcraft Logs. As always the defaults are a strong starting point you can edit; a couple of secret-value gaps (proc stack counts, Fists of Fury's dynamic cooldown) are worked around rather than read exactly — see [Known limitations](#known-limitations--open-questions).

| | |
|---|---|
| **Spec ID** | `269` |
| **Hero tree(s)** | Shado-Pan · Conduit of the Celestials |
| **Game version** | 12.1 (Midnight) |
| **Support level** | **Tuned** — Shado-Pan hand-iterated, Conduit log-validated |
| **Modes** | Single-target (1) · AoE (2+) — Windwalker has no separate cleave tier |

## Overview

Windwalker builds **Chi** with Tiger Palm and spends it on Rising Sun Kick / Fists of Fury / Blackout Kick / Spinning Crane Kick, gated by the **Combo Strikes** mastery (never cast the same ability twice in a row) and paced by a secret **Energy** bar. The win condition of the rotation is: keep Combo Strikes rolling, don't waste Energy at cap or overcap Chi, spend proc-empowered abilities (Blackout Kick!, Dance of Chi-Ji, Rushing Wind Kick) before they overcap, and align burst (Zenith / Invoke Xuen / Celestial Conduit / Whirling Dragon Punch) with cooldowns.

Windwalker is a hard case for a secret-value patch: **Chi is a discrete point resource, so it reads clean in combat**, but almost everything else that matters — Energy, ability charges, buff durations, cooldown remaining, aura stacks — is secret. PRIO leans heavily on the [secret-safe read techniques](#resources--signals) and on cast-seeded prediction to fill the gaps.

Windwalker uses **one shared list shape across all target counts**, so there's no distinct cleave tier: the mode tabs are just **ST** and **AoE**, and auto mode goes straight from single-target to AoE.

## Builds

PRIO auto-detects the hero tree and serves that tree's list. Detection uses a **strict talent check on Invoke Xuen (`123904`)** — a Conduit-of-the-Celestials ability Shado-Pan doesn't have. The check is strict (spellbook/talent only) so it can't flip mid-combat just because Xuen became tracked or was summoned.

- **Shado-Pan** — Zenith-centric, with **separate tuned single-target and AoE lists**. Zenith opens a window that makes Chi spenders cheaper and Blackout Kick free. The AoE list is a **Fists-of-Fury-pooling build**: Tiger Palm and a free Energy-Burst Blackout Kick bank Chi, and the AoE spenders hold while Fists is on cooldown so they don't drain the pool right before it comes up.
- **Conduit of the Celestials** — Invoke Xuen / Celestial Conduit / Heart of the Jade Serpent centric, single-target and AoE. Built to match the Icy Veins priority and cross-checked against three top Conduit logs (Tiger Palm ~22%, Rising Sun Kick ~16%, Fists of Fury ~14%, Rushing Wind Kick ~5%). The **Invoke Xuen → Celestial Conduit → Zenith** burst is recommended in order; Whirling Dragon Punch and Strike of the Windlord hold for the Xuen window; Fists of Fury dumps before Heart of the Jade Serpent falls off; Celestial Conduit also holds until Whirling Dragon Punch is on cooldown.

Talents the priority (and the Chi/Energy model) adapt to, all self-gating so they're inert unless specced:

- **Obsidian Spiral (`1249832`)** — Blackout Kick *generates* a Chi instead of consuming one, so it's modeled as a +1 Chi builder (always, castable at 0 Chi). This is what makes the aggressive Blackout Kick! dumps also pool Chi for Fists of Fury.
- **Inner Peace (`397768`)** — Tiger Palm's Energy cost −5 (folded into the Energy model's checkpoints/spend).
- **Ascension (`115396`)** — +1 max Chi, +20 max Energy, +10% Energy regen (regen and max feed the Energy prediction).
- **Drinking Horn Cover (`391370`)** — Zenith's window lasts +5s (folded into the Zenith duration timer).
- **Yu'lon's Avatar (`1262667`)** — Zenith also grants a 4s Heart of the Jade Serpent (added as a second timed grant on Zenith casts).
- **Xuen's Bond (`392986`)** — Invoke Xuen cooldown −30s (folded into the Xuen cooldown prediction).
- **Energy Burst (`451498`)** — Blackout Kick! refunds resources; the Shado-Pan AoE list uses a free BoK! at 2 Chi to help pool for Fists.
- **Airborne Rhythm / Slicing Winds / Shadowboxing Treads** — gate specific lines / Chi generation.

## Resources & signals

How PRIO knows the game state for this spec — the readable-vs-predicted split is the whole story here.

### Readable directly

- **Chi** — DISCRETE, so read **clean in combat** via `API.Power(Chi)`. Every `Chi ≥ / ≤ / = N` gate is exact. This is the one solid resource. (`spec.resource = Chi`.)
- **Cooldown-ready** — clean `isActive` / `isOnGCD` booleans via `GetSpellCooldown`, read directly. "Off cooldown / on cooldown" is reliable.
- **Ability usable / insufficient power** — `C_Spell.IsSpellUsable` exposes a clean `isUsable` and an **`insufficientPower`** flag that stays readable even though the Energy *number* is secret. Used both to gate castability and as an Energy checkpoint (below).
- **Charges at max** — `GetSpellCharges().isActive` is a clean bool that is **false only at max charges**. Combined with the usable flag it pins a 2-charge ability (Zenith) to an exact **0 / 1 / 2** with no secret read.
- **Proc glows** — `C_SpellActivationOverlay.IsSpellOverlayed` is a clean boolean, and it's the *only* in-combat-readable form of several proc signals. PRIO reads the **Zenith glow** (lit up at 20 Tigereye Brew stacks), the **Blackout Kick glow** (Blackout Kick! / Combo Breaker), and the **Spinning Crane Kick glow** (Dance of Chi-Ji). These are surfaced as named editor conditions (below) and shown in Rotation Debug.
- **Tracked-aura presence** (Zenith, Unbroken Rhythm, Combo Breaker, Dance of Chi-Ji, Blackout Kick!, Rushing Wind Kick proc, Heart of the Jade Serpent, Touch of Death, Tigereye Brew) — read live via the Cooldown Manager tracked frames (`:IsActive()`), **if you've added them to your Cooldown Manager**. Presence is readable in combat; *duration and stacks are not*.
- **Enemy count** — nameplate count drives ST (1) vs AoE (2+).

### Predicted / modeled

- **Energy** — a filling bar, **secret in combat and even out of combat** (`UnitPower` and `UnitPowerPercent` both read secret here). PRIO **dead-reckons** it: a fixed **10/sec** regen, `×(1 + haste)` and `×1.1` for Ascension, integrated against the readable max (`UnitPowerMax`), re-anchored up to a **checkpoint floor** (an ability being usable ⇒ Energy ≥ its cost — Tiger Palm ⇒ ≥55/60, Crackling Jade Lightning / Paralysis ⇒ ≥20, Detox ⇒ ≥10), and dropped on each spender cast. A small **+10% conservative bias** makes it err high so avoid-cap fires before wasting regen. Surfaced as the `Energy near cap` boolean and `Energy % ≥/≤` conditions.
- **Zenith charges (0/1/2)** — exact where possible from `isActive` + usable (above); prediction fills the ambiguous middle for 3+ charge spells. Drives `Charges ≥ 2`.
- **Zenith window / Heart of the Jade Serpent duration** — buff remaining is secret, so timed from the cast: Zenith 15s (+5 Drinking Horn Cover); Heart of the Jade Serpent 6s from Strike of the Windlord / Whirling Dragon Punch, 4s from Zenith with Yu'lon's Avatar. A single cast can grant several timed auras. Drives `Buff time left ≤ N`.
- **Invoke Xuen cooldown** — remaining is secret, so seeded on cast (120s, −30s with Xuen's Bond) and counted down, anchored to the clean off-cooldown flag. Drives the Conduit `Whirling Dragon Punch / Strike of the Windlord if Xuen CD ≥ 10s` lines.
- **Tigereye Brew stacks** — secret; predicted (every 3 Chi spent = +1, cap 30, Zenith eats 20) and shown in Rotation Debug. In practice the **Zenith glow** is the real 20-stack signal, so the lists gate the overcap dump on the glow rather than the predicted number.
- **Chi cost/generation model** — Zenith makes spenders cost 1 less and Blackout Kick free; Tiger Palm / Zenith Stomp build +2; Obsidian Spiral flips Blackout Kick to a +1 builder; Energy Burst / Airborne Rhythm add Chi. The look-ahead advances predicted Chi so "not enough Chi" gates stay accurate a beat ahead.
- **Combo Strikes** — the mastery is enforced engine-wide from readable cast history: PRIO never queues the same ability twice in a row.

### Not modeled

- **Blackout Kick! and Dance of Chi-Ji stack counts (1 vs 2)** — the rendered stack number isn't reliably readable for these, so PRIO can't tell 1 stack from 2. The default lists compensate by spending these procs **aggressively on the glow/presence** (any stack), placed high so they never sit at cap. Presence is read fine; only the count is missing.
- **Tier-set 4-piece detection** — not exposed, so 4pc-vs-non-4pc line splits collapse to the Unbroken Rhythm buff they share.
- **Fists of Fury's live cooldown** — dynamically slashed by Heart of the Jade Serpent, so its remaining time isn't reliably predictable; PRIO doesn't pool Chi *ahead* of Fists on that basis (the Shado-Pan AoE list instead builds when Fists is ready + Chi low, and holds spenders while Fists is on cooldown).

## Tracked buffs & spells

Verified IDs used by the spec. Add the auras to your Cooldown Manager (the first-run Setup checklist prompts exactly which) so their presence reads in combat.

| Name | Spell ID | Role in priority |
|---|---|---|
| Tiger Palm | `100780` | Chi builder (+2) / Energy dump / bottom filler |
| Blackout Kick | `100784` | Chi spender / free during Zenith / +1 builder with Obsidian Spiral |
| Rising Sun Kick | `107428` | Chi spender (Heart of the Jade Serpent / Zenith windows) |
| Fists of Fury | `113656` | Chi spender cooldown; channel shortened by Heart of the Jade Serpent |
| Spinning Crane Kick | `101546` | AoE spender / Dance of Chi-Ji & Unbroken Rhythm dump |
| Whirling Dragon Punch | `152175` | Cooldown; grants a 6s Heart of the Jade Serpent |
| Strike of the Windlord | `392983` | Cooldown; grants a 6s Heart of the Jade Serpent (build-dependent) |
| Rushing Wind Kick | `1250566` | Proc ability — only cast when its proc buff is up |
| Zenith | `1249625` | 2-charge Shado-Pan window (cast + buff share the ID); charge-tracked |
| Zenith Stomp | `1272696` | Chi generator / low-Chi & window-ending line |
| Touch of Death | `322109` | Execute / on-cooldown finisher |
| Invoke Xuen, the White Tiger | `123904` | Conduit signature (hero detection) + burst cooldown |
| Celestial Conduit | `443028` | Conduit burst channel |
| Slicing Winds | `1217413` | Talent ability (on CD) |
| Heart of the Jade Serpent (buff) | `443294` | Conduit CDR window; duration-tracked (6s / 4s) |
| Zenith (buff) | `1249625` | Window; duration-tracked (15s, +5 Drinking Horn Cover) |
| Unbroken Rhythm (buff) | `1296624` | Empowered Spinning Crane Kick gate (tied to the 4-set) |
| Combo Breaker (buff) | `137284` | Free Blackout Kick proc |
| Dance of Chi-Ji (buff) | `325202` | Free Spinning Crane Kick proc |
| Blackout Kick! (buff) | `116768` | Free/empowered Blackout Kick proc |
| Rushing Wind Kick available (buff) | `1250554` | Gates Rushing Wind Kick castability |
| Tigereye Brew (buff) | `1261724` | Editor/Debug aura; the Zenith glow is its readable 20-stack signal |
| Obsidian Spiral (talent) | `1249832` | Blackout Kick becomes a +1 Chi builder |
| Energy Burst (talent) | `451498` | Blackout Kick! refunds resources (Shado-Pan AoE pooling) |
| Inner Peace (talent) | `397768` | Tiger Palm Energy cost −5 |
| Ascension (talent) | `115396` | +1 Chi, +20 Energy, +10% Energy regen |
| Drinking Horn Cover (talent) | `391370` | Zenith window +5s |
| Yu'lon's Avatar (talent) | `1262667` | Zenith grants a 4s Heart of the Jade Serpent |
| Xuen's Bond (talent) | `392986` | Invoke Xuen cooldown −30s |

> IDs are resolved/verified against the live Cooldown Viewer; add the buffs to your Cooldown Manager so PRIO can read them in combat.

### Proc-glow conditions (editor)

Because these procs' stack counts are secret, PRIO exposes their **glows** as friendly named conditions in the priority editor — you don't need the glow spell IDs:

- **Zenith lit up (20 Tigereye stacks)** — the overcap-dump signal for Zenith's 2nd charge.
- **Blackout Kick! proc** — glow OR the Blackout Kick! / Combo Breaker buff.
- **Dance of Chi-Ji proc** — glow OR the Dance of Chi-Ji buff.
- Plus **Heart of the Jade Serpent up** and **Zenith window active**.

## Priority logic

Lists live in `Spec_Windwalker.lua` as **data**, editable in the options UI. A live metatable proxy resolves `spec.priority[mode]` to the active hero's list, so the engine, editor and export always see the right tree and it swaps automatically on a talent change. Descriptions below are the intent, highest priority first.

### Openers

Hero-split and configurable (Options → Opener, with a Shado-Pan / Conduit switch and per-mode ST/AoE sequences):

- **Shado-Pan** (ST & AoE): Tiger Palm → Zenith → Strike of the Windlord → Fists of Fury → Rising Sun Kick.
- **Conduit** (ST & AoE): Tiger Palm → Invoke Xuen → Zenith → Strike of the Windlord → Fists of Fury → Rising Sun Kick.

Steps that aren't known/ready are skipped. An "only when all cooldowns are ready" gate (hero-aware) holds the opener until the key cooldown is up, and a gold **▶ OPENER** badge shows while it's playing.

### Shado-Pan — single target

1. Zenith — *at 2 charges, or lit up (20 Tigereye stacks)*
2. Whirling Dragon Punch — *always*
3. Zenith Stomp — *low Chi, or Zenith window ending*
4. Tiger Palm — *Energy near cap, no Zenith buff, Chi ≤ 4 (energy dump / build)*
5. Fists of Fury — *always*
6. Rushing Wind Kick — *proc up*
7. Spinning Crane Kick — *Dance of Chi-Ji proc + Unbroken Rhythm*
8. Rising Sun Kick — *always*
9. Blackout Kick — *Blackout Kick! proc, Chi ≤ 5*
10. Touch of Death
11. Tiger Palm — *build at low Chi (≤ 2)*
12. Spinning Crane Kick — *free Dance of Chi-Ji*
13. Slicing Winds — *talent, on CD*
14–15. Tiger Palm / Blackout Kick fillers

*(Strike of the Windlord isn't in the Shado-Pan list by default — the tuned build doesn't talent it — but it's in the opener and lights up automatically if you spec it.)*

### Shado-Pan — AoE (Fists-of-Fury pooling)

Same top (Zenith / Whirling Dragon Punch / Zenith Stomp), then the pooling core: a **free Energy-Burst Blackout Kick at 2 Chi** and **Tiger Palm to build for Fists**, then Fists of Fury. Below Fists, the AoE spenders (Unbroken-Rhythm Spinning Crane Kick, Rising Sun Kick to enable Whirling Dragon Punch, the Zenith 5+-target Spinning Crane Kick, Obsidian/Shadowboxing lines) **gate on Fists being on cooldown** so they don't rob the Chi pool, with the aggressive Blackout Kick! / Dance dumps and Touch of Death worked in, then Tiger Palm / Blackout Kick fillers.

### Conduit — single target & AoE

Leads with the Xuen window and Heart of the Jade Serpent management: Whirling Dragon Punch / Strike of the Windlord (held unless Invoke Xuen is >10s away), Fists of Fury before Heart of the Jade Serpent falls off, **Celestial Conduit (while Whirling Dragon Punch is on cooldown)**, Invoke Xuen (to open the Celestial Conduit window), and the **burst Zenith right after Celestial Conduit** plus the 2-charge/lit-up overcap dump. Then the Chi spenders, the aggressive Blackout Kick! / Dance proc dumps, Rushing Wind Kick on its proc, and fillers. AoE adds the multi-target Spinning Crane Kick lines (including a Zenith 5+-target line).

## Known limitations & open questions

- **Blackout Kick! / Dance of Chi-Ji stack counts are unreadable** — the lists spend on the glow/presence aggressively instead of at exactly 2 stacks.
- **Energy is fully secret** (in and out of combat) — the dead-reckoned estimate can drift briefly on haste procs, but re-anchors to the usable-flag checkpoints and to each cast. The `Energy near cap` boolean (threshold 100/150) is the practical avoid-cap signal.
- **Fists of Fury Chi pooling** — because Fists' cooldown is dynamically reduced by Heart of the Jade Serpent, PRIO can't reliably pool Chi *ahead* of it by timer; the Shado-Pan AoE list pools by building when Fists is ready and holding spenders while it's on cooldown.
- **Tier 4-piece isn't detectable** — 4pc line splits fall back to the Unbroken Rhythm buff.
- **Zenith→Fists pairing** — top-log analysis shows Zenith is almost always followed immediately by Fists of Fury; this isn't hard-encoded in the lists yet (an optional refinement).
- **Setup dependency** — the tracked auras must be added to your Cooldown Manager or PRIO can't read them in combat; the Setup checklist prompts what's needed.
- **Reset-to-default** is required to pick up newly-shipped defaults — custom lists are copy-on-write. Openers have their own "Reset to default" button.

## Tools

- **Rotation Debug** — `/prio rotdebug` (or `/prio rotation`) opens a standalone window showing the raw signals the rotation keys off: the Zenith / Blackout Kick / Spinning Crane Kick proc glows, key buffs (Heart of the Jade Serpent, Zenith window, Unbroken Rhythm, Combo Breaker, Blackout Kick!, Dance of Chi-Ji), and the predicted Tigereye Brew stack count.

## Changelog (Windwalker highlights)

- `0.8.0` — First stable of the 0.8 line: Windwalker fully tuned for both hero trees, ST + AoE.
- `0.7.20`–`0.7.22` — Shado-Pan finalized (split ST/AoE, Fists-pooling AoE); Conduit Celestial Conduit gated on Whirling Dragon Punch on cooldown; openers updated.
- `0.7.19` — Cleave tier removed from the Windwalker UI (ST/AoE only).
- `0.7.14`–`0.7.18` — Rotation Debug window; proc glows exposed as named editor conditions; aggressive Blackout Kick! / Dance proc spending; editor display fixes.
- `0.7.5`–`0.7.13` — Conduit rebuilt to top-player logs + Icy Veins; Invoke Xuen / Zenith recommended and timed to the burst; Zenith overcap dump gated on the lit-up glow; hero-split configurable openers.

For the full cross-spec changelog see the [in-game changelog](https://github.com/Twies23/PRIO/blob/main/CHANGELOG.md).
