# cyrius-super-plumber-twins — Roadmap

> Milestone plan through v1.0. State lives in [`state.md`](state.md); this file is the sequencing.

## Guiding objective

Ship a 2.5D platformer in Cyrius that demonstrates the game stack's genre-coverage AND carries a distinct working-class-castle narrative shape. Deliberately scope-restrictive at M1 (basic platformer loop); ragdoll differentiator at M2; narrative antagonists (Cousin Job + Mouser + Sub-Managers) layered across M3–M4; polish at M5–M6.

**When time permits.** Same posture as cyrius-brynns-tale and other late-line Cyrius game library titles — scaffold is durable; actual implementation picks up when there's attention to give.

## Milestones

### M0 — Scaffold (v0.1.0) — ✅ done 2026-04-24, not tagged

- `cyrius init cyrius-super-plumber-bros` (subsequently renamed `cyrius-super-plumber-twins` per ADR 0004)
- ADR 0001 (homage-from-observation; Nintendo-stricter-distinctiveness)
- ADR 0002 (character roster; original-assets-only; palette; three-layer naming) — amended post-pivot per ADR 0004
- ADR 0003 (ragdoll-as-M2-not-M1)
- ADR 0004 (twins + male-rescuee pivot; repo rename)
- ADR 0005 (the twins' names and heritage) and ADR 0006 (extended-family world), both added 2026-04-25
- Docs scaffolded per agnosticos's `first-party-documentation.md` (in a local checkout; it is not on GitHub)

### M1 — Foundational loop (v0.2.0)

*Basic platformer proves Cyrius runs the genre. No ragdoll yet.*

- `src/main.cyr` — game loop (fixed-timestep physics, variable-rate render)
- Player character: single rigid body, tight jumping feel, platform collisions, pipe-traverse
- One Facility World playable end-to-end (tentative first world: sewers / drainage — visually simple, gameplay introduces basic mechanics)
- One Facility Sub-Manager encounter at the end of the first world (tentative: *Sewage Overseer* with domain-themed gameplay)
- Basic enemy mobs (castle-plumbing pests — rats / roaches / sewer critters)
- Placeholder assets (solid-color shapes) — real art pass waits on M5
- HUD: score, lives, level indicator
- Render via mabda; physics via impetus (no joint constraints yet — single-body character)

**Acceptance**: first facility world playable end-to-end; sub-manager defeated; score counts; player can lose all lives and see game-over state.

### M2 — Ragdoll physics + remaining Facility Worlds (v0.3.0 – v0.5.0)

*Differentiator milestone. Ragdoll + world breadth.*

- Articulated character body with joint constraints (shoulder / elbow / hip / knee)
- Ragdoll-state transition on impacts / falls / deaths
- Enemy ragdoll responses to stomps + environmental hits
- Remaining 5–7 facility worlds land (one per minor patch within the M2 range)
- Each world has its corresponding Facility Sub-Manager encounter
- impetus port-feedback addressed (any needed joint-constraint-solver additions land as impetus PRs)

**Acceptance**: all facility worlds playable; all Sub-Managers defeated; ragdoll reactions tuned for feel via playtest.

### M3 — Cousin Job cross-world sabotage encounters (v0.6.0)

*Cousin Job appears across multiple worlds as the connecting sabotage-agent.*

- Cousin Job mini-encounters in several facility worlds (not every world; selective — 3–4 of the 6–8)
- Each encounter shows his sabotage causing the facility emergency The Royals are solving
- One mid-game dedicated Cousin Job boss fight — family-register, trade-rivalry, playable confrontation
- Narrative beats connecting Cousin Job's sabotage → facility emergencies → The Royals' cleanup pipeline

**Acceptance**: Cousin Job's role as the connecting sabotage-agent is narratively legible; one full boss encounter with him completes; playtest confirms the family-betrayal register lands.

### M4 — Mouser final-boss corporate-politics encounter (v0.7.0)

*Final boss — corporate politics as gameplay.*

- Mouser boss sequence: navigating budget-denial, scope-change memos, emergency meetings, layoff threats — expressed through platformer mechanics
- Reveal that Mouser hired Cousin Job (antagonist pipeline explicitly closed)
- Disney-wink layer present but subtle (Mouser's corporate-overlord visual register, not explicit name-drop)
- Multi-phase fight shape — each corporate-politics beat is a mechanical challenge

**Acceptance**: Mouser encounter playable end-to-end; narrative pipeline (Mouser hires Job; Job sabotages; Royals clean up) is legible; final-boss register lands as corporate-politics-comedy, not fantasy-monster.

### M5 — Art + audio pass (v0.8.0)

- Placeholder assets replaced with final original work per ADR 0002
- The Boy's two outfits (forest-green scribe attire + motley jester attire) land as a single coordinated design pass per ADR 0004
- Music: all new original compositions (no Mario-themes-in-disguise)
- Sound effects: plumber / castle-infrastructure era-appropriate
- Distinctiveness review: every asset checked against ADR 0001/0002/0004 bars before shipping
- LIGHT*OCEAN*STUDIOS splash-screen integration
- Optional: commission external artists or composers if budget allows

### M6 — Polish + playtest (v0.9.0)

- Menu screen (title, play, load, scores, quit)
- Pause functionality
- Windowed / fullscreen handling
- Accessibility pass (keyboard-only play, color-blind-friendly brick-destruction cues)
- Manual playthrough against feel targets
- Speedrun-viability check (deterministic physics makes frame-perfect runs practical)

### v1.0 — Ship (date TBD)

- All M1–M6 complete
- CI matrix green
- Receipt piece optional — no pre-commitment; project stands on its own

## Post-v1.0 (not scheduled)

- **Additional facility worlds / sub-managers** — room for expansion if the base game lands
- **Level editor** — community CC-BY levels; file-format versioning first
- **Multi-ball / multi-Royal co-op** — if the crush-character's story wants a second Royal playable path
- **Speedrun mode** — deterministic physics makes frame-perfect runs practical
- **New Game+** — maybe Cousin Job becomes playable as a "redeemed-cousin" path, or Mouser gets a "did-he-learn" epilogue

## Why this scope

Deliberately modest vs. cyrius-brynns-tale. No time-rewind buffer, no novel engineering bet. Ragdoll is the differentiator but it's genre-established (Trials HD / LittleBigPlanet did it first; we extend, not invent). Character-roster narrative is the main distinctive creative contribution — insider-castle-staff premise, boy+girl twin protagonists, male-rescuee love-interest (jester/scribe), corporate-politics final boss, trade-rival antagonist, three-layer named Mouser with Disney wink. The narrative is the reason to play SPT; the gameplay gets out of the way so it can land.

See [ADR 0001](../adr/0001-homage-from-observation.md), [ADR 0002](../adr/0002-original-characters-original-assets.md), [ADR 0003](../adr/0003-ragdoll-physics-as-m2-differentiator.md), [ADR 0004](../adr/0004-twins-pivot.md) for the decisions this roadmap executes on.
