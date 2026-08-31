# Windwalker Monk (Monk)

> Melee Chi builder/spender with the Combo Strikes mastery — PRIO ships default lists for **both** hero trees (Shado-Pan and Conduit of the Celestials), ST + Cleave/AoE, on patch 12.1 (Midnight). Chi reads clean; Energy, charges, buff durations and cooldown timers are secret and modeled.

> ⚠️ **Work in progress — not well tuned yet.** The engine plumbing (hero detection, secret-safe reads, Chi/Energy/charge/duration/cooldown prediction) is solid and tested, but the **priority lists themselves are still being iterated and have not been performance-validated** against a sim or logs. Expect rough edges in ordering and thresholds. Treat the current defaults as a starting point to edit, not a finished rotation.

| | |
|---|---|
| **Spec ID** | `269` |
| **Hero tree(s)** | Shado-Pan · Conduit of the Celestials |
| **Game version** | 12.1 (Midnight) |
| **Support level** | **In progress** — lists being iterated, not yet performance-tuned |
| **Modes** | Single-target (1) · Cleave (2+) · AoE (3+) |

## Overview

Windwalker builds **Chi** with Tiger Palm and spends it on Rising Sun Kick / Fists of Fury / Blackout Kick / Spinning Crane Kick, gated by the **Combo Strikes** mastery (never cast the same ability twice in a row) and paced by a secret **Energy** bar. The win condition of the rotation is: keep Combo Strikes rolling, don't waste Energy at cap or overcap Chi, spend proc-empowered abilities (Blackout Kick!, Dance of Chi-Ji, Rushing Wind Kick) before they overcap, and align burst (Zenith / Invoke Xuen / Celestial Conduit / Whirling Dragon Punch) with cooldowns.

Windwalker is a hard case for a secret-value patch: **Chi is a discrete point resource, so it reads clean in combat**, but almost everything else that matters — Energy, ability charges, buff durations, cooldown remaining, aura stacks — is secret. PRIO leans heavily on the [secret-safe read techniques](#resources--signals) and on cast-seeded prediction to fill the gaps.

## Builds

PRIO auto-detects the hero tree and serves that tree's list. Detection uses a **strict talent check on Invoke Xuen (`123904`)** — a Conduit-of-the-Celestials ability Shado-Pan doesn't have. The check is strict (spellbook/talent only) so it can't flip mid-combat just because Xuen became tracked or was summoned.

- **Shado-Pan** — Zenith-centric. Two lists: single-target, and a shared cleave/AoE list. Zenith opens a window that makes Chi spenders cheaper and Blackout Kick free.
- **Conduit of the Celestials** — Invoke Xuen / Celestial Conduit / Heart of the Jade Serpent centric. Two lists: single-target, and a shared cleave/AoE list. Whirling Dragon Punch and Strike of the Windlord hold for the Xuen window; Fists of Fury dumps before Heart of the Jade Serpent falls off.

Talents the priority (and the Chi/Energy model) adapt to, all self-gating so they're inert unless specced:

- **Obsidian Spiral (`1249832`)** — Blackout Kick *generates* a Chi instead of consuming one, so it's modeled as a +1 Chi builder (always, castable at 0 Chi). This is what makes the aggressive Blackout Kick! dumps also pool Chi for Fists of Fury.
- **Inner Peace (`397768`)** — Tiger Palm's Energy cost −5 (folded into the Energy model's checkpoints/spend).
- **Ascension (`115396`)** — +1 max Chi, +20 max Energy, +10% Energy regen (regen and max feed the Energy prediction).
- **Drinking Horn Cover (`391370`)** — Zenith's window lasts +5s (folded into the Zenith duration timer).
- **Yu'lon's Avatar (`1262667`)** — Zenith also grants a 4s Heart of the Jade Serpent (added as a second timed grant on Zenith casts).
- **Xuen's Bond (`392986`)** — Invoke Xuen cooldown −30s (folded into the Xuen cooldown prediction).
- **Airborne Rhythm / Energy Burst / Slicing Winds / Shadowboxing Treads** — gate specific lines / Chi generation.

## Resources & signals

How PRIO knows the game state for this spec — the readable-vs-predicted split is the whole story here.

### Readable directly

- **Chi** — DISCRETE, so read **clean in combat** via `API.Power(Chi)`. Every `Chi ≥ / ≤ N` gate is exact. This is the one solid resource. (`spec.resource = Chi`.)
- **Cooldown-ready** — clean `isActive` / `isOnGCD` booleans via `GetSpellCooldown`, read directly. "Off cooldown / on cooldown" is reliable.
- **Ability usable / insufficient power** — `C_Spell.IsSpellUsable` exposes a clean `isUsable` and an **`insufficientPower`** flag that stays readable even though the Energy *number* is secret. Used both to gate castability and as an Energy checkpoint (below).
- **Charges at max** — `GetSpellCharges().isActive` is a clean bool that is **false only at max charges**. Combined with the usable flag it pins a 2-charge ability (Zenith) to an exact **0 / 1 / 2** with no secret read.
- **Tracked-aura presence** (Zenith, Unbroken Rhythm, Combo Breaker, Dance of Chi-Ji, Blackout Kick!, Rushing Wind Kick proc, Heart of the Jade Serpent, Touch of Death, Tigereye Brew) — read live via the Cooldown Manager tracked frames (`:IsActive()`), **if you've added them to your Cooldown Manager**. Presence is readable in combat; *duration and stacks are not*.
- **Enemy count** — nameplate count drives ST (1) / Cleave (2+) / AoE (3+).

### Predicted / modeled

- **Energy** — a filling bar, **secret in combat and even out of combat** (`UnitPower` and `UnitPowerPercent` both read secret here). PRIO **dead-reckons** it: a fixed **10/sec** regen, `×(1 + haste)` and `×1.1` for Ascension, integrated against the readable max (`UnitPowerMax`), re-anchored up to a **checkpoint floor** (an ability being usable ⇒ Energy ≥ its cost — Tiger Palm ⇒ ≥55/60, Crackling Jade Lightning / Paralysis ⇒ ≥20, Detox ⇒ ≥10), and dropped on each spender cast. A small **+10% conservative bias** makes it err high so avoid-cap fires before wasting regen. Surfaced as the `Energy near cap` boolean and `Energy % ≥/≤` conditions.
- **Zenith charges (0/1/2)** — exact where possible from `isActive` + usable (above); prediction fills the ambiguous middle for 3+ charge spells. Drives `Charges ≥ 2`.
- **Zenith window / Heart of the Jade Serpent duration** — buff remaining is secret, so timed from the cast: Zenith 15s (+5 Drinking Horn Cover); Heart of the Jade Serpent 6s from Strike of the Windlord / Whirling Dragon Punch, 4s from Zenith with Yu'lon's Avatar. A single cast can grant several timed auras. Drives `Buff time left ≤ N`.
- **Invoke Xuen cooldown** — remaining is secret, so seeded on cast (120s, −30s with Xuen's Bond) and counted down, anchored to the clean off-cooldown flag. Drives the Conduit `Whirling Dragon Punch / Strike of the Windlord if Xuen CD ≥ 10s` lines.
- **Chi cost/generation model** — Zenith makes spenders cost 1 less and Blackout Kick free; Tiger Palm / Zenith Stomp build +2; Obsidian Spiral flips Blackout Kick to a +1 builder; Energy Burst / Airborne Rhythm add Chi. The look-ahead advances predicted Chi so "not enough Chi" gates stay accurate a beat ahead.
- **Combo Strikes** — the mastery is enforced engine-wide from readable cast history: PRIO never queues the same ability twice in a row.

### Not modeled

- **Blackout Kick! and Dance of Chi-Ji stack counts (1 vs 2)** — the rendered stack number isn't reliably readable for these, so PRIO can't tell 1 stack from 2. The default lists compensate by spending these procs **aggressively on presence** (any stack), placed high so they never sit at cap. Presence is read fine; only the count is missing.
- **Tier-set 4-piece detection** — not exposed, so 4pc-vs-non-4pc line splits collapse to the Unbroken Rhythm buff they share.
- **Fists of Fury's live cooldown** — dynamically slashed 75% by Heart of the Jade Serpent, so its remaining time isn't reliably predictable; PRIO doesn't pool Chi *ahead* of FoF on that basis (it builds when FoF is ready + Chi low instead).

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
| Strike of the Windlord | `392983` | Cooldown; grants a 6s Heart of the Jade Serpent |
| Rushing Wind Kick | `1250566` | Proc ability — only cast when its proc buff is up |
| Zenith | `1249625` | 2-charge Shado-Pan window (cast + buff share the ID); charge-tracked |
| Zenith Stomp | `1272696` | Chi generator / low-Chi & window-ending line |
| Touch of Death | `322109` | Execute (usable gate) |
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
| Tigereye Brew (buff) | `1261724` | Editor/Debug aura |
| Obsidian Spiral (talent) | `1249832` | Blackout Kick becomes a +1 Chi builder |
| Inner Peace (talent) | `397768` | Tiger Palm Energy cost −5 |
| Ascension (talent) | `115396` | +1 Chi, +20 Energy, +10% Energy regen |
| Drinking Horn Cover (talent) | `391370` | Zenith window +5s |
| Yu'lon's Avatar (talent) | `1262667` | Zenith grants a 4s Heart of the Jade Serpent |
| Xuen's Bond (talent) | `392986` | Invoke Xuen cooldown −30s |

> IDs are resolved/verified against the live Cooldown Viewer; add the buffs to your Cooldown Manager so PRIO can read them in combat.

## Priority logic

Lists live in `Spec_Windwalker.lua` as **data**, editable in the options UI. A live metatable proxy resolves `spec.priority[mode]` to the active hero's list, so the engine, editor and export always see the right tree and it swaps automatically on a talent change. Descriptions below are the intent, highest priority first.

### Cooldowns / setup

- **Opener** fires on pull: Invoke Xuen → Strike of the Windlord → Rising Sun Kick → Fists of Fury → Whirling Dragon Punch → Blackout Kick → Tiger Palm, then hands off to the normal list.
- **Combo Strikes** is enforced everywhere — no ability is recommended twice in a row.
- **Zenith** is used at **2 charges** (bank it for a high-value moment; it resets Rising Sun Kick and grants 2 Chi). **Invoke Xuen** (Conduit) syncs with Zenith. **Whirling Dragon Punch / Strike of the Windlord** (Conduit) hold unless Invoke Xuen is more than 10s away.

### Single-target

**Shado-Pan ST** (highest first):

1. Zenith — *at 2 charges*
2. Whirling Dragon Punch — *always*
3. Zenith Stomp — *low Chi and Zenith window ending*
4. Tiger Palm — *build Chi, not near a Blackout Kick! overcap*
5. Fists of Fury — *always*
6. Strike of the Windlord — *always*
7. Blackout Kick — *low Chi*
8. Rushing Wind Kick — *proc up*
9. Spinning Crane Kick — *Dance of Chi-Ji + Unbroken Rhythm*
10. Rising Sun Kick — *always*
11–14. Blackout Kick / Spinning Crane Kick spends during procs and the Zenith window
15. Touch of Death — *usable*
16+. Dance of Chi-Ji free Spinning Crane Kick, Slicing Winds, Tiger Palm / Blackout Kick fillers

**Conduit ST** leads with the Xuen window and Heart of the Jade Serpent management: Whirling Dragon Punch / Strike of the Windlord (Xuen > 10s), Fists of Fury before Heart of the Jade Serpent falls off, Celestial Conduit / Invoke Xuen, then the Chi spenders and proc dumps.

### AoE / cleave

Cleave (2+) and AoE (3+) share one list per hero. Both start with the burst/window abilities, then insert the aggressive proc dumps and the multi-target Spinning Crane Kick lines (including a Zenith 5+-target line). Because **Blackout Kick! and Dance of Chi-Ji stacks can't be read**, their spend lines sit high so procs are dumped before they overcap.

## Known limitations & open questions

- **Lists are not performance-tuned yet** — ordering and thresholds are hand-iterated from Icy Veins guidance and in-game feel, not validated against a sim or logs. The *engine* reads/predicts state correctly; the *rotation* still needs refinement. This is the headline caveat.
- **Energy is fully secret** (in and out of combat) — the dead-reckoned estimate can drift briefly on haste procs, but re-anchors to the usable-flag checkpoints and to each cast. The `Energy near cap` boolean (threshold 100/150) is the practical avoid-cap signal.
- **Blackout Kick! / Dance of Chi-Ji stack counts are unreadable** — the lists spend on presence aggressively instead of at exactly 2 stacks.
- **Fists of Fury Chi pooling** — because FoF's cooldown is dynamically reduced by Heart of the Jade Serpent, PRIO can't reliably pool Chi *ahead* of it; on an Obsidian Spiral build the aggressive Blackout Kick! generation covers this.
- **Tier 4-piece isn't detectable** — 4pc line splits fall back to the Unbroken Rhythm buff.
- **Setup dependency** — the tracked auras must be added to your Cooldown Manager or PRIO can't read them in combat; the Setup checklist prompts what's needed.
- **Reset-to-default per mode** is required to pick up newly-shipped defaults — custom lists are copy-on-write.

## Changelog

- `0.2.46` — Chi model handles Obsidian Spiral (Blackout Kick becomes a +1 builder, talent-gated).
- `0.2.45` — Conduit cleave + AoE default (shared list); aggressive Blackout Kick! / Dance proc dumps.
- `0.2.44` — Hero detection keyed to Invoke Xuen via a strict talent check (no mid-combat flip).
- `0.2.42` — Queue never goes short: look-ahead Energy regen + fallback that relaxes only the soft gates.
- `0.2.37` — Conduit ST default; Heart of the Jade Serpent duration modeled; a cast can grant multiple timed buffs.
- `0.2.36` — Invoke Xuen cooldown prediction + "Cooldown ≥/≤ N" condition.
- `0.2.34` / `0.2.35` — Shado-Pan ST and cleave/AoE tuned defaults.
- `0.2.30` — "Energy near cap" boolean condition.
- `0.2.27` — Full Energy dead-reckoning (fixed regen + haste + checkpoints + casts).
- `0.2.23` — "Buff time left" condition; cast-seeded Zenith window prediction.
- `0.2.20` — Exact secret-safe charge reads (isActive + usable); "Zenith ≥ 2 charges".
- `0.2.12` — Windwalker rebuilt to the hero-split model (Shado-Pan / Conduit).
