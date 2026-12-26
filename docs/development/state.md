# cyrius-super-plumber-twins — Current State

> Refreshed every release. CLAUDE.md is preferences/process/procedures (durable); this file is **state** (volatile).

## Version

**0.1.0** — scaffolded 2026-04-24 via `cyrius init cyrius-super-plumber-bros`. No game code yet: the program prints one line. Never tagged or released. ADR 0001 (homage-from-observation, Nintendo-stricter-distinctiveness) + ADR 0002 (character roster, original-assets-only) + ADR 0003 (ragdoll as M2 not M1) landed first. Same day: ADR 0004 (twins + male-rescuee pivot) accepted, repo renamed `cyrius-super-plumber-bros` → `cyrius-super-plumber-twins`. ADR 0005 (the twins' names and heritage) and ADR 0006 (extended-family world) followed on 2026-04-25.

## Toolchain

- **Cyrius pin**: `6.7.24`
- **Build**: 41,672 bytes on x86_64 Linux; 8,720 bytes with `CYRIUS_DCE=1`, which the release workflow sets

## Studio banner

**LIGHT*OCEAN*STUDIOS** — applied at README level; splash-screen integration lands at M5 art pass.

## Character roster (captured — post-pivot per ADR 0004)

- **The Royals** — boy + girl plumber **twins**. Royal/midnight Blue + Purple palette (either twin gets either color — not gender-mapped). Castle staff. Peer protagonists, treated identically in gameplay and by all other characters. Named Levon "Leo" and Constantine "Constance" / "Conny" Lusignian (ADR 0005); designs TBD.
- **The Boy** — the girl-twin's crush. Jester/scribe dual-role. Two outfits: scribe attire (forest green, for everyday castle work) + jester attire (motley, for performances). Replaces The Girl from the pre-pivot framing; gender-flips the Mario princess-rescuee archetype per ADR 0004.
- **Cousin Job** — rival. Family-betrayal register. Wario-esc visual inspiration. Three-layer name. Equal antagonism toward both twins (no gendered dimension).
- **Mouser** — final boss / GC / Head of Facilities. Corporate-politics antagonist. Three-layer name (mouse-catcher + Mario 2 wink + Disney wink).
- **Facility Sub-Managers** — Mouser's "kids." Koopalings × Mega Man Robot Masters hybrid. ~6–8, one per castle facility world. Specific names / designs TBD.

## Worlds (planned)

~6–8 castle-facility worlds corresponding to Facility Sub-Managers. Candidate facilities (specific names TBD): kitchen water / steam, sewer / drainage, royal baths, aqueduct, dungeon plumbing, moat, laundry, banquet hall.

## Milestones

See [`roadmap.md`](roadmap.md). Immediate sequence:

- M0 — scaffold (✅ 2026-04-24)
- M1 — foundational loop (ball-joint-free platformer; first facility world playable end-to-end)
- M2 — ragdoll physics + remaining worlds
- M3 — Cousin Job cross-world sabotage encounters
- M4 — Mouser final-boss corporate-politics encounter
- M5 — art + audio pass (final asset production; ADR 0002 compliance review; The Boy's two-outfit asset pass)
- M6 — polish + playtest
- v1.0 — end-to-end playable

## Source

Scaffold only: `src/main.cyr` prints one line. Content deferred per "when time permits" posture (same as cyrius-brynns-tale, cyrius-stellar-swarm, cyrius-sunset-drive).

## Tests

- `tests/cyrius-super-plumber-twins.tcyr` — 3 assertions, on the toolchain and the vendored stdlib. The game's own unit tests come with its code
- `tests/cyrius-super-plumber-twins.fcyr`, `tests/cyrius-super-plumber-twins.bcyr` — fuzz and benchmark stubs
- CI — `lib/` and lock check, format, lint, build and run, test, fuzz, bench
- Playtest-gated milestones — feel proofing requires real playthroughs, not unit tests alone

## Dependencies

Declared in `cyrius.cyml`, all from the Cyrius stdlib; no git deps:

- `[deps]`: string, alloc, syscalls
- `[test]`: assert, bench

`lib/` holds these five and the files they include (21 in all), locked in `cyrius.lock`.

Planned, none in use yet:

- mabda, sankoch, sigil — come with the Cyrius toolchain
- impetus, shravan, hisab — Cyrius libraries with releases of their own. For M2's ragdoll: impetus 2.1.0 has revolute joints with limits and motors in its 2D profile; its 3D profile refuses them
- kiran — still a Rust crate (1.1.0, 2026-12-23). It has to be ported before the game can use it

## Next

1. Defer actual implementation until time permits. Scaffold state + creative direction is durable; next-session agent (or next-work-window) picks up from M1 with full character-roster + narrative + ADR context already captured.
2. If priority shifts and M1 becomes active: start with `src/main.cyr` gutting (currently scaffolded as CLI binary; needs game-loop shape) + single-level render-and-input wiring against kiran + mabda (kiran once it is ported, see above).
3. Knife-article / receipt piece outlines at v1.0 — not before. Project has its own reason to exist; it doesn't need to pre-commit to an article.

## Recent changes

- 2026-12-26 — Cyrius 5.6.26 → 6.7.24; CI runs the tests, and the release workflow can start. Details in [`CHANGELOG.md`](../../CHANGELOG.md).
- 2026-04-25 — ADR 0005 (the twins' names and heritage) and ADR 0006 (extended-family world) accepted.
- 2026-04-24 — ADR 0004 accepted; repo renamed `cyrius-super-plumber-bros` → `cyrius-super-plumber-twins`. Roster pivoted: brothers → boy+girl twins; The Girl → The Boy (jester/scribe love-interest). Peer-protagonist discipline locked in: gender enters the narrative only as the Mario-rescuee-trope inversion. Cousin Job's antagonism equalized across both twins.
