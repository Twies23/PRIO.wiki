# Encounters — Raid Cooldown Planner

> Assign your cooldowns to fight timings, boss casts, or phases per encounter. PRIO
> pulls those cooldowns **out** of your normal rotation and jumps them to the primary
> slot when their trigger fires — the rest of the strip keeps your usual rotation.

Added in the **0.9** line; part of the **0.10.0** stable. Lives in **Options → Raid →
Encounters**.

## What it does

Normally PRIO recommends your rotation off priority lists. The encounter planner adds a
**precedence layer on top**: for a given boss, you assign specific cooldowns to specific
moments. When you're in that encounter, PRIO:

1. **Removes** the planned cooldowns from your normal rotation (so they aren't suggested
   randomly), and
2. **Injects** one into the **primary slot** the moment its trigger is live — while the rest
   of the strip keeps filling with your normal rotation underneath.

It's *inject-into-slot-1*, not a full takeover: you see the triggered cooldown up top with
your usual filler beneath, so the strip never blanks. If a planned cooldown has drifted onto
cooldown when its window opens, nothing injects and the normal rotation flows through
untouched.

Everything the plan reads — the pull clock, boss casts, phases — is **readable in combat**, so
there's no prediction layer here (unlike the buff/stack signals the specs model).

## Requirements

- **BigWigs** is required for **boss-cast** and **phase** triggers (the combat log isn't a
  usable source in 12.1, so PRIO leans on BigWigs' per-boss timing instead). The Encounters tab
  shows an "install BigWigs" state when it's absent.
- **Time-from-pull** triggers work **without** any addon.
- DBM is not supported (BigWigs only, for now).

## Triggers

Each planned entry is one cooldown + one trigger:

| Trigger | Fires | Needs BigWigs | Notes |
|---|---|---|---|
| **At time** `m:ss` | N seconds after the pull | No | Anchored to the pull clock; can drift if the pull runs long — prefer boss-cast/phase for anything past the opener. |
| **On boss cast** | Just after a boss ability is cast | Yes | Matched by spell, with an **occurrence count** ("the 2nd cast"). Self-re-anchoring, so no drift. BigWigs' bar starts *before* the cast, which also gives a natural heads-up. |
| **On phase** | At the start of a boss phase | Yes | Uses BigWigs stage messages. |

A planned cooldown only injects when it's actually castable — the real `known` / off-cooldown /
usable gates still apply.

## Authoring a plan

### Pick the encounter — no pull needed

Pick a raid from the dropdown and PRIO **force-loads that raid's BigWigs modules on the spot**,
so the encounter and boss-cast pickers list real boss names and their **full ability lists**
without ever entering the instance. Boss is a dropdown too; the list is exactly the selected
raid's bosses. Results are cached so they persist.

### Import an MRT / lorrgs note (the easy path)

Paste a **lorrgs export or a guild MRT note** and PRIO extracts **just your cooldowns** —
decoding `{time:}` / `SCC` / `SCS` / phase tags into triggers, carrying the occurrence index
(so "on the 2nd cast" survives), and keeping only lines assigned to *you*. Import is
best-effort and **always lands in the editor for review** before it goes live (notes are
strat-specific). Lines assigned by role/group rather than character name are flagged for manual
review.

### Manual entry + timeline

Add rows of *cooldown → trigger* directly, or use the **lorrgs-style timeline**: a fixed
10-minute pull clock with **boss abilities marked along the top** (they populate with exact
positions once you've pulled the boss with BigWigs — Blizzard only exposes real timings during
a pull) and **your cooldowns on the bottom, which you drag** to set their pull time.

### Master toggle

One switch at the top of the tab **enables/disables the whole planner**. When off, the engine
ignores all plans (normal rotation everywhere) and your plans are kept.

## How plans are stored

Plans are keyed per **spec**, per **encounter**, per **difficulty**, so a plan is
class-specific and you can keep separate Heroic/Mythic versions. New plans start empty (with a
"copy from difficulty" affordance).

## Diagnostics

- **`/prio bw`** — prints what BigWigs content PRIO can see (raids, bosses, per-boss ability
  counts), so you can tell whether a missing dropdown is a BigWigs-load issue.

## Known limitations & notes

- **BigWigs is a hard dependency** for boss-cast/phase triggers and for the no-pull ability
  lists. Time triggers are the only fully standalone option.
- **Exact boss-ability timings need a pull.** Before you've pulled a boss with BigWigs, its
  abilities show as a reference row without exact positions; they snap in once BigWigs times a
  real attempt.
- **Time triggers drift** on long pulls — use boss-cast/phase for anything past the opening.
- **The look-ahead queue doesn't advance the encounter clock**, so a window opening a few GCDs
  out won't pre-populate the queue (the triggered cooldown appears when its window is live).
- **Imports never go live silently** — they always land in the editor for confirmation.

## Changelog

- `0.9.8` — Master enable/disable toggle; boss abilities shown on the timeline as a reference
  row before a pull.
- `0.9.7` — Per-raid boss list fixed (no cross-raid leakage), boss dropdown, draggable
  lorrgs-style timeline.
- `0.9.6` — MRT import made format-agnostic (name-before-spell layouts, decimal seconds,
  personal-note fallback).
- `0.9.5` — Encounters tab redesigned to the mockup (Plan / Timeline / "What PRIO shows" cards).
- `0.9.2` – `0.9.4` — BigWigs integration fixes: raid dropdown finds installed raid packs, raids
  force-load their boss + ability lists with no pull, `/prio bw` diagnostic.
- `0.9.1` — Raid cooldown planner introduced: time / boss-cast / phase triggers, engine overlay
  (suppress from rotation + inject to primary), MRT note import, no-pull ability loading.
