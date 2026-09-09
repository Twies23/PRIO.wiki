# PRIO Wiki

**PRIO** is a configurable, Mekili-style priority-helper addon for World of Warcraft. It reads what the game will let it read, predicts what it can't, and shows you the next recommended action for your spec based on editable priority lists.

This wiki is the reference for how PRIO works and how each supported spec is set up.

## Start here

- **[Spec Pages](Spec-Pages)** — one page per supported spec, describing its rotation, tracked buffs/resources, and how PRIO models it.
- **[Encounters — Raid Planner](Encounters-Raid-Planner)** — assign cooldowns to fight timings / boss casts / phases; PRIO pulls them out of your rotation and fires them on cue.
- **[Spec Page Template](Spec-Page-Template)** — the template every new spec page should follow. Copy it when documenting a spec.

## Supported specs

Specs are grouped by how finished they are. **Fully done** ships tuned, performance-validated defaults; **in refinement** has complete structure and correct-order lists that aren't performance-tuned yet (and, for the newer specs, spell IDs still to verify in-game).

### ✅ Fully done — tuned defaults

- **[Arms Warrior](Arms-Warrior)** — spec 71, Slayer / Colossus, 12.1. Tuned defaults (Slayer; Colossus parked).
- **[Elemental Shaman](Elemental-Shaman)** — spec 262, Farseer, 12.1. Tuned defaults (ST / Cleave / AoE).
- **[Outlaw Rogue](Outlaw-Rogue)** — spec 260, Trickster / Fatebound, 12.1. Tuned defaults (Trickster).
- **[Windwalker Monk](Windwalker-Monk)** — spec 269, Shado-Pan / Conduit of the Celestials, 12.1. Tuned (Shado-Pan hand-iterated, Conduit log-validated), ST + AoE.
- **[Beast Mastery Hunter](Beast-Mastery-Hunter)** — spec 253, Pack Leader / Dark Ranger, 12.1. Tuned defaults (Pack Leader), ST + Cleave/AoE.
- **[Retribution Paladin](Retribution-Paladin)** — spec 70, Herald of the Sun, 12.1. Tuned defaults (Herald), ST + AoE.

### 🔧 In refinement / development / optimizing

- **[Marksmanship Hunter](Marksmanship-Hunter)** — spec 254, Sentinel / Dark Ranger, 12.1. **Not tuned** — correct-order lists only, spell IDs still to verify. Experimental.
- **[Devourer Demon Hunter](Devourer-Demon-Hunter)** — spec 1480, Void-Scarred / Annihilator, 12.1. **Experimental / work in progress** — still figuring out the rotation and verifying IDs.

## About PRIO

PRIO is a personal-scope tool built around an editable priority engine. Priority lists are data, not hardcoded logic, so a spec's behavior can be tuned without touching the engine.

Key ideas:

- **Readable vs. predicted signals** — some game state (combo points, charges, certain proc glows) can be read directly; secret-value state (many buff stacks/durations in 12.1) must be *predicted* by counting casts. Each spec page spells out which is which.
- **Priority lists** — ordered condition→action lists, editable in the options UI.
- **Per-spec tuning** — each spec ships default lists that can be overridden.

## Contributing to this wiki

- One page per spec. Name it after the spec (e.g. `Elemental-Shaman`).
- Base every new spec page on the **[Spec Page Template](Spec-Page-Template)** so pages stay consistent.
- Add the new page to the **Supported specs** list above and to the sidebar.
