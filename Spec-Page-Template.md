<!--
  SPEC PAGE TEMPLATE
  Copy this whole page to a new page named after the spec (e.g. "Elemental-Shaman").
  Replace every < ... > placeholder and delete guidance comments like this one.
  Keep the section order so all spec pages read the same way.
-->

# <Spec Name> (<Class>)

> One-line summary of what this spec is and PRIO's current support status for it
> (e.g. "Ranged spell DPS — fully tuned defaults, ST + AoE").

| | |
|---|---|
| **Spec ID** | `<numeric spec ID>` |
| **Hero tree(s)** | `<e.g. Farseer / Stormbringer>` |
| **Game version** | `<e.g. 12.1>` |
| **Support level** | `<Tuned defaults / In progress / Experimental / Parked>` |
| **Modes** | `<Single-target, AoE, ...>` |

## Overview

<2–4 sentences on the spec's core gameplay loop and what PRIO is trying to recommend.
What is the win condition of the rotation? What does a good sequence look like?>

## Builds

<Which talent/hero build(s) PRIO's defaults assume. Note anything the priority
depends on (a specific talent being taken, a tier set, etc.). If multiple builds
are supported, list each and how they differ.>

- **<Build name>** — <what it changes about the priority>

## Resources & signals

How PRIO knows the game state for this spec. Split into what can be read directly
vs. what must be predicted.

### Readable directly
<Resources/buffs the game exposes reliably in combat.>

- `<signal>` — <how it's read (e.g. combo points via API), and any gotchas>

### Predicted / modeled
<State that is secret-valued or otherwise unreadable and must be inferred by
counting casts, watching proc glows, etc.>

- `<signal>` — <how PRIO predicts it, and where the prediction can drift>

### Not modeled
<Anything relevant PRIO deliberately does not track, and why it's OK to skip.>

- `<signal>` — <why it isn't needed>

## Tracked buffs & spells

Key IDs PRIO watches for this spec. Keep these verified against the live game.

| Name | Spell ID | Role in priority |
|---|---|---|
| `<Buff/Ability>` | `<id>` | `<why PRIO cares — gate, proc, cooldown, filler>` |

## Priority logic

How the default priority list is structured. Describe the intent, not a line-by-line
dump — the actual list lives in the addon and is user-editable.

### Cooldowns / setup
<Opener and cooldown usage.>

### Single-target
<Core ST priority in plain language, highest priority first.>

1. <condition> → <action>
2. ...

### AoE / cleave
<How the priority changes with multiple targets, and the target-count threshold.>

1. <condition> → <action>
2. ...

## Known limitations & open questions

<Things that don't work perfectly yet, prediction edge cases, or unresolved
questions about what the game exposes. This is the "read before trusting it" section.>

- <limitation / open question>

## Changelog

<Notable PRIO changes for this spec, newest first. Tie to addon versions where useful.>

- `<version>` — <what changed>
