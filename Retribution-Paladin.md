# Retribution Paladin (Paladin)

> Melee burst DPS — Herald of the Sun. Holy Power spender rotation with a Divine
> Arbiter proc loop. Default lists built from the guide and cross-checked against
> top logs; single-target + AoE.

| | |
|---|---|
| **Spec ID** | `70` |
| **Hero tree(s)** | `Herald of the Sun` |
| **Game version** | `12.1` |
| **Support level** | `In refinement — defaults built from guide + logs, actively tuned` |
| **Modes** | `Single-target, AoE (2+ targets)` |

## Overview

Retribution builds **Holy Power** with its abilities and spends it on **Final Verdict**
(single target) or **Divine Storm** (AoE). Spending Final Verdict / Divine Storm procs
**Divine Arbiter**, which empowers your *next* spender — so the loop is "build to a spend,
spend, cash the empowered follow-up." PRIO's job is to keep you spending near the Holy
Power cap (never overcapping), fire the empowered spender on the proc, keep the big
cooldowns rolling (Avenging Wrath, Execution Sentence, Wake of Ashes, Divine Toll), and
route your builders (Blade of Justice, Judgment) in between.

## Builds

Defaults assume the **Herald of the Sun** hero tree.

- **Herald of the Sun** — the priority is written around the Divine Arbiter empowerment and
  the Avenging Wrath window (during which Judgment becomes Hammer of Wrath). No separate
  hero split is modeled; Retribution's other hero tree isn't a default target.
- **Crusading Strikes** — the auto-attack replacement that generates Holy Power passively.
  It is *not* a pressed button, so it deliberately never appears in the priority.
- **Empyrean Legacy** (talent) and **Quickened Invocation** (talent) are accounted for when
  present (see below); the lists are harmless if you don't take them.

## Resources & signals

### Readable directly

- **Holy Power** — a discrete class power, so it reads **clean in combat**. Every Holy Power
  gate is exact: the "5 Holy Power" overcap dumps and the 3-Holy-Power normal spends.
- **Cooldowns** — Avenging Wrath, Execution Sentence, Wake of Ashes, Divine Toll use the
  clean off-cooldown read. These are **fixed (non-haste) cooldowns**, so PRIO also predicts
  their remaining time reliably (for "cooldown remaining" conditions and queue placement).
  Divine Toll's cooldown accounts for the **Quickened Invocation** talent (−30s).

### Predicted / modeled

- **Divine Arbiter**, **Art of War**, **Empyrean Legacy** — proc buffs, secret by ID in
  combat. Read from your **Cooldown Manager** if tracked, with the **button proc-glow** as a
  fallback. Surfaced as named editor conditions ("Divine Arbiter proc", "Art of War proc",
  "Empyrean Legacy (free Divine Storm armed)"). **Art of War's 2-stack count is not readable**
  — PRIO treats "proc up" as the gate.
- **Hammer of Wrath charges** — in Herald, Hammer of Wrath is Judgment *empowered during
  Avenging Wrath* (same button, same 2 charges, same cooldown). The charge count is secret
  and haste-scaled, so the "2 charges" line is an approximation; the Avenging Wrath gate is
  the reliable half. PRIO reads the real cooldown through the **currently-active spell** (the
  cooldown lives on the empowered Hammer of Wrath, not the base Judgment), so it correctly
  goes on cooldown instead of being suggested every global.

### Not modeled

- **Crusading Strikes** — passive auto-attack Holy Power; nothing to press, so it's excluded.
- **Exact Art of War stacks** — the count is secret; presence is enough for the rotation.

## Tracked buffs & spells

| Name | Spell ID | Role in priority |
|---|---|---|
| Avenging Wrath | `31884` | Major cooldown; also the window where Judgment → Hammer of Wrath |
| Execution Sentence | `343527` | Cooldown (fixed 60s) |
| Wake of Ashes | `255937` | Cooldown (fixed 30s); generates 3 Holy Power |
| Divine Toll | `375576` | Cooldown (60s, −30s with Quickened Invocation); Judgment on up to 5 targets |
| Final Verdict | `383328` | Single-target spender (3 HP); procs Divine Arbiter |
| Divine Storm | `53385` | AoE spender (3 HP); procs Divine Arbiter |
| Divine Arbiter | `1306161` | Proc buff: empowers the next spender (Divine Storm ST / Final Verdict AoE) |
| Blade of Justice | `184575` | Holy Power builder (2 HP); Art of War proc line |
| Art of War | `406064` | Proc buff: free/empowered Blade of Justice (stack count unreadable) |
| Judgment | `20271` | Holy Power builder (1 HP); becomes Hammer of Wrath during Avenging Wrath |
| Hammer of Wrath | `24275` | The empowered Judgment during Wings (its own 2 charges / ~6.7s recharge) |
| Empyrean Legacy | `387170` | Buff: next single-target spender auto-casts Divine Storm (+25%) |
| Hammer of Wrath castable | `1241410` | Readable "can be cast" buff (up during Wings); flash + debug |
| Quickened Invocation | `379391` | Talent: Divine Toll cooldown −30s |
| Crusading Strikes | `408385` | Passive auto-attack HP generation (not in the priority) |

## Priority logic

The default lists mirror the Herald of the Sun guide, with two log-derived builder lines
(Judgment and a plain Blade of Justice) added at the bottom so Holy Power keeps flowing.
The actual lists live in the addon and are user-editable.

### Cooldowns / setup

- **Opener:** Blade of Justice → Avenging Wrath (+ potion/trinkets) → Execution Sentence →
  Wake of Ashes → Final Verdict → spend → Divine Toll, then hand off to the rotation.
- Track **Divine Arbiter**, **Art of War**, **Avenging Wrath**, **Empyrean Legacy**, and the
  **Hammer of Wrath castable** buff in your Cooldown Manager (the first-run Setup checklist
  lists exactly what's needed). Holy Power needs no setup — it's read directly.

### Single-target

1. Avenging Wrath → on cooldown
2. Execution Sentence → on cooldown
3. Divine Storm → **Divine Arbiter proc + 5 Holy Power** (empowered dump)
4. Final Verdict → **5 Holy Power** (avoid overcap)
5. Wake of Ashes → on cooldown
6. Divine Toll → on cooldown
7. Blade of Justice → **Art of War proc, no Avenging Wrath**
8. Hammer of Wrath → during Wings, at 2 charges
9. Divine Storm → **Divine Arbiter buff + 3 Holy Power**
10. Final Verdict → **3 Holy Power** (normal spend)
11. Hammer of Wrath → during Wings, whenever a charge is up
12. Blade of Justice → builder, on cooldown
13. Judgment → builder, on cooldown (shows as Hammer of Wrath during Wings)

### AoE / cleave

Retribution swaps to the AoE list at **2+ targets**. Same shape, with the spender roles
swapped (Divine Storm becomes the main dump, Final Verdict cashes the Divine Arbiter proc),
plus an **Empyrean Legacy → Final Verdict** line so the free Divine Storm isn't wasted.

## Known limitations & open questions

- **Hammer of Wrath charge prediction is approximate.** The count is secret and the recharge
  is haste-scaled (and refilled by Avenging Wrath), so the "2 charges" line can drift — worse
  while levelling. The primary suggestion always uses the real off-cooldown read, so it stays
  correct; only the "next" queue guesses ahead (and not-yet-ready picks are dimmed).
- **Art of War stacks aren't readable** — the "2 stacks" nuance from the guide collapses to
  "proc up."
- **Divine Arbiter / Empyrean Legacy must be tracked** (Cooldown Manager) or PRIO leans on the
  proc glow — track them for the cleanest read.
- **Freshly built, still tuning** — defaults come from the guide + three top logs, not yet
  performance-validated in-game across gear/tier levels.

## Changelog

- `0.10.0` — Promoted to the stable line. Hammer of Wrath reads its cooldown through the active
  spell (correctly goes on cooldown); Empyrean Legacy tracking; Avenging Wrath / Execution
  Sentence / Divine Toll / Wake of Ashes cooldown tracking; ST + AoE default lists rebuilt to
  the tuned versions; no free-repeating fillers.
- `0.8.1` – `0.8.2` — Retribution added: ST + AoE Herald of the Sun priorities, exact Holy
  Power gates, Divine Arbiter / Art of War via Cooldown Manager + proc-glow, Judgment and
  Blade of Justice woven in as log-derived builders, Rotation Debug view + configurable opener.
