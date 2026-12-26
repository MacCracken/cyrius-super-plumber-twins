# cyrius-super-plumber-twins — Claude Code Instructions

> **Core rule**: this file is **preferences, process, and procedures** —
> durable rules that change rarely. Volatile state (current version,
> milestone status, level count, asset inventory, Cousin-Job-appearance
> count, etc.) lives in [`docs/development/state.md`](docs/development/state.md).
> Do not inline state here.

## Project Identity

**cyrius-super-plumber-twins** ("SPT") — 2.5D platformer starring **The Royals**, two Royal/midnight Blue + Purple plumber twins (boy + girl) who work for the Castle. Homage to *Super Mario Bros* (Nintendo, 1985).

- **Type**: Binary (game)
- **License**: GPL-3.0-only
- **Language**: Cyrius (toolchain pinned in `cyrius.cyml [package].cyrius`)
- **Version**: `VERSION` at the project root is the source of truth
- **Genesis repo**: [agnosticos](https://github.com/MacCracken/agnosticos)
- **Studio banner**: LIGHT*OCEAN*STUDIOS

## Goal

Ship a 2.5D platformer in Cyrius that proves the game stack carries the genre credibly — and refuses every Mario trope while honoring the mechanical lineage. The Royals are insiders, not outsiders. The Royals are boy+girl twins, not two brothers. The Boy (love-interest, jester/scribe) inverts the princess-rescuee archetype. Cousin Job is trade-rival, not power-villain. All character design, music, and level geometry original.

**Creative direction captured in ADRs**:
- [ADR 0001](docs/adr/0001-homage-from-observation.md) — reimplementation from observation; Nintendo-IP-stricter-distinctiveness clause
- [ADR 0002](docs/adr/0002-original-characters-original-assets.md) — full character roster (The Royals + The Boy + Cousin Job + Mouser + Facility Sub-Managers); Royal/midnight Blue + Purple palette; The Boy's forest-green scribe + motley jester attire; original music / level geometry
- [ADR 0003](docs/adr/0003-ragdoll-physics-as-m2-differentiator.md) — ragdoll limb physics land in M2, not M1; basic platformer ships first
- [ADR 0004](docs/adr/0004-twins-pivot.md) — pivot from Royals-as-brothers to Royals-as-boy+girl-twins + gender-flipped love-interest (The Boy); peer-protagonist discipline; Mario-rescuee-trope inversion
- [ADR 0005](docs/adr/0005-the-royals-armenian-lusignian-heritage.md) — the twins' names (Levon "Leo" and Constantine "Constance" / "Conny" Lusignian) and their Armenian / Lusignian heritage
- [ADR 0006](docs/adr/0006-lusignian-extended-family-network-world-design.md) — every character belongs to one extended Lusignian family; Mouser is the twins' uncle, the Sub-Managers are their first cousins

## Current State

> Volatile state lives in [`docs/development/state.md`](docs/development/state.md).

## Scaffolding

Project was scaffolded with `cyrius init cyrius-super-plumber-bros` on 2026-04-24, then renamed to `cyrius-super-plumber-twins` per ADR 0004. **Do not manually create project structure** — use the tools.

## Quick Start

```bash
cyrius deps
cyrius build src/main.cyr build/cyrius-super-plumber-twins
cyrius test
CYRIUS_DCE=1 cyrius build src/main.cyr build/cyrius-super-plumber-twins
```

## Key Constraints

- **Reimplementation from observation, not port.** Nintendo's source / assets are never touched. Every mechanic traces to public documentation (design writeups, interviews, gameplay footage). The original-ROM disassembly / emulator-frame-dump paths are explicitly refused. See ADR 0001.
- **Nintendo-IP distinctiveness bar is the strictest in the retro-port series.** Nintendo is the most aggressive IP-enforcer in gaming. Any similarity between SPT and Mario is a risk we don't take. Character designs, level geometry, enemy types, music, power-ups all original.
- **The Royals are human-proportioned, not mascot-cartoon.** Stylized illustration, Royal/midnight Blue + Purple palette explicitly (not red-and-green), real plumber signifiers (overalls, work boots, tool belts) without Mario-likeness.
- **The Royals are twins (boy + girl), peer protagonists.** Identical treatment in gameplay and by all other characters. No gender-specific skills, stats, or antagonism. Color-to-twin mapping is design-pass choice, not gender-mapped — either twin gets either Royal color. Per ADR 0004.
- **The only gender specificity in the narrative is the love-interest inversion.** The Boy (jester/scribe, forest-green scribe attire) replaces the Mario princess-rescuee. Elsewhere, the twins are treated as peer plumbers with no gendered dimension. Per ADR 0004.
- **Ragdoll physics is M2 differentiator, not M1.** Basic platformer ships first; ragdoll tunes for feel post-demo. Player controls character normally; limbs react during impacts / falls / deaths. NOT per-limb control.
- **Castle-insider premise, not outsider-storms-castle.** The Royals work at the castle; levels are real infrastructure emergencies. No kidnapping plot. The Boy has his own work on screen. Cousin Job is trade-rival.
- **No FFI.** Same rule as the rest of AGNOS.

## Development Process

### Work Loop

1. Pick the next item from `docs/development/roadmap.md`
2. Implement against the Cyrius game stack (mabda / kiran / impetus / shravan). [`state.md`](docs/development/state.md) says which of them can be used today
3. `cyrius build` → `cyrius test` → run the built binary
4. Playtest — platformer feel is playtest-gated, not unit-test-gated
5. Update `CHANGELOG.md` and `docs/development/state.md` if milestone boundary crossed

### Closeout Pass (before minor/major bump)

1. Full test suite — all `.tcyr` green
2. Manual playthrough of all shipped levels + Cousin Job encounter
3. `cyrius lint src/*.cyr` — clean
4. `CYRIUS_DCE=1 cyrius build` — release binary; note size in CHANGELOG + `state.md`
5. Version triple (`VERSION`, `cyrius.cyml`, CHANGELOG header) in sync

## Key Principles

- **The narrative inversions are the game's identity.** Insider-castle-staff instead of outsider-princess-rescuer. Boy+girl twins instead of two brothers. Male-rescuee-with-his-own-job instead of captive-princess. Trade-rival antagonist instead of power-villain. These aren't just Mario-distinctiveness moves; they're the shape of the story.
- **Peer-protagonist discipline on the twins.** No gendered anything between them except as the explicit Mario-rescuee-trope inversion elsewhere. Don't drift into differentiating their gameplay or treatment by gender.
- **Ragdoll is secondary, not primary.** Tight platformer controls first; physics-reactions on impacts second.
- **Feel is playtest territory.** Platformer jump-feel is playtest-gated; no unit test proves a jump is satisfying.
- **Character motivation over power-fantasy.** Cousin Job wants to prove he's the better plumber. That's richer than "he wants to rule the world."

## Rules (Hard Constraints)

- **Read the genesis repo's CLAUDE.md first** — `CLAUDE.md` in a local checkout of agnosticos; it is not on GitHub
- **Do not commit or push** — the user handles all git operations
- **NEVER use `gh` CLI** — use `curl` to the GitHub API if needed
- Do not reference Mario / Luigi / Wario / Peach / Bowser by name in any code / comment / asset
- Do not use red-and-green as a primary Royals palette (it's Royal/midnight Blue + Purple)
- Do not gender-map the Royal palette (either twin gets either color)
- Do not differentiate the twins by gender in gameplay, stats, treatment, or antagonism-received
- Do not reverse-engineer Nintendo ROMs — documented public sources only
- Do not ship assets that could confuse with Nintendo's
- Do not inline volatile state in this file

## Docs

- [`docs/adr/`](docs/adr/) — ADRs. 0001 (homage-from-observation) + 0002 (original characters and assets) + 0003 (ragdoll as M2) + 0004 (twins + male-rescuee pivot) + 0005 (names and heritage) + 0006 (extended-family world).
- [`docs/architecture/`](docs/architecture/) — non-obvious invariants
- [`docs/design/`](docs/design/) — character design, palette, level-setting references
- [`docs/development/roadmap.md`](docs/development/roadmap.md) — milestone sequence
- [`docs/development/state.md`](docs/development/state.md) — live state snapshot
- [`CHANGELOG.md`](CHANGELOG.md)

## CHANGELOG Format

Follow [Keep a Changelog](https://keepachangelog.com/). Playtest-observation notes get a **Feel** subsection.
