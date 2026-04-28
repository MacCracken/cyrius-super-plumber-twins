# 0001 — Homage from observation, not source port

**Status**: Accepted
**Date**: 2026-04-24

## Context

*Super Mario Bros* (Nintendo / Miyamoto, 1985) is the canonical side-scrolling platformer. Its source, ROM, and all associated assets are Nintendo's property. Nintendo is the single most aggressive IP-enforcer in gaming history — they have sued fan projects, emulator developers, ROM-distribution sites, and parody works where their lawyers deemed them close enough to the original to confuse consumers.

A Cyrius retro-port of a Mario-adjacent platformer has three available paths:

- **Source port** — source isn't public. Not available.
- **ROM reverse-engineering / emulator frame-dumps** — technically feasible. Ethically compromised, legally dangerous, culturally wrong for this project.
- **Reimplementation from observation** — rebuild mechanics from the public documentation trail (design writeups, interviews, Miyamoto's published GDC talks, gameplay footage, academic game-studies work). Same path any historian uses.

Same ADR shape as [cyrius-braid ADR 0001](https://github.com/MacCracken/cyrius-braid/blob/main/docs/adr/0001-reimplementation-from-observation.md) and [cyrius-bb ADR 0001](https://github.com/MacCracken/cyrius-bb/blob/main/docs/adr/0001-homage-from-observation.md), but **stricter** — Nintendo's IP-enforcement aggression pushes the distinctiveness bar higher than any other retro port in the Cyrius library.

## Decision

**cyrius-super-plumber-bros is a reimplementation from observation.** Every mechanic traces to a documented public source. The Nintendo ROM / emulator frame-dumps are never touched. The distinctiveness bar is the **strictest in the retro-port series**:

- **Character design**: NOT Mario / Luigi / Wario / Peach / Bowser / Koopaling likenesses in any form. Original characters (The Royals, The Girl, Cousin Job, Mouser, Facility Sub-Managers) with independently-designed silhouettes, palettes, and personality shapes.
- **Music**: new original compositions. No chiptune melodies echoing the Mario overworld theme, underground theme, or any signature SMB tune.
- **Level geometry**: original level layouts. NOT reproducing World 1-1 or any specific SMB level. Level design follows the *castle-plumbing-emergency* framing (sewers, moats, royal baths, aqueducts, dungeons) rather than the mushroom-world fantasy framing.
- **Enemy design**: castle-plumbing pests (rats, roaches, sewer critters) + Cousin Job's sabotage instruments. NOT Goombas, Koopas, Piranha Plants, Bullet Bills, etc.
- **Power-ups**: plumber tools that upgrade mid-level (wrench of speed, pipe-sealer of invincibility, force-pump of jump, etc.). NOT Super Mushroom, Fire Flower, Starman.
- **Narrative framing**: insider-castle-staff premise (The Royals work FOR the castle) NOT outsider-storms-castle-to-save-princess.

The mechanics homage is the point — jump, run, stomp, pipe-traversal are genre conventions that are not copyrightable. The visual / audio / narrative identity is fully new work.

## Consequences

- **Positive**
  - Respects Nintendo's commercial IP and legal posture. Nothing shipped is Nintendo's work in disguise.
  - Preserves AGNOS's sovereignty stance — same rule that refuses C dependencies refuses reverse-engineering-the-incumbent-binary shortcuts.
  - Produces a legitimately independent implementation. Every design decision lands through creative work, not by matching an emulator reference.
  - Distinctiveness at both aesthetic AND legal levels. Nintendo lawyers looking at SPB see a different game, not Mario-in-disguise.
- **Negative**
  - Feel-fidelity requires more careful playtesting; can't match-against-reference-ROM.
  - Every creative decision earns scrutiny against "could this be confused with Nintendo IP?" That's load-bearing work throughout the project.
- **Neutral**
  - Documentation-trail research becomes a deliverable — `docs/references/` accumulates source citations per mechanic.

## Alternatives considered

- **ROM reverse-engineering**. Technically easy. Rejected on ethical (commercial IP), legal (Nintendo enforcement), and cultural (sovereignty stance) grounds.
- **Do a different platformer that's not Mario-adjacent to avoid Nintendo.** Considered. Rejected — the point is the specific homage to SMB as the genre's origin. A non-Mario-adjacent platformer doesn't carry the same lineage message.
- **Commission a Nintendo license.** Cost prohibitive, licensing terms would contradict the GPL-3.0-only project model.
