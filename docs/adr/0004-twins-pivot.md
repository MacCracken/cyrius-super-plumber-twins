# 0004 — Twins + male-rescuee pivot from the original bros framing

**Status**: Accepted
**Date**: 2026-04-24

## Context

cyrius-super-plumber-bros was scaffolded earlier on 2026-04-24 with the following roster:
- **The Royals** — two plumber **brothers** (Royal Blue + Purple)
- **The Girl** — one brother's crush, explicitly not-a-princess, had her own life
- **Cousin Job** — trade-rival antagonist
- **Mouser** + **Facility Sub-Managers** — corporate-politics boss tier

That scaffold was complete and ADR 0002 was accepted. A short review of the roster surfaced two adjustable design decisions:

1. **Two brothers vs boy+girl twins**: the two-brothers shape mirrors Mario-Luigi directly. While the Royal Blue + Purple palette and working-class-castle-staff premise distinguish the duo narratively, the sibling-structure itself was identical to Mario's.
2. **Princess-adjacent love interest**: even though the Girl was explicitly not-a-princess and had her own work, the archetypal *"male hero has a female love interest"* structure remained unchallenged. SMB's single most iconic narrative move — male hero rescues female captive — is arguably the single biggest source of cultural recognition between platformers.

Both were recoverable shapes from the Mario archetype even after the surrounding detail was distinctive.

## Decision

**Pivot the roster with two simultaneous inversions:**

### Inversion 1 — The Royals are boy+girl twins, not two brothers

- **Structural differentiation from Mario.** Nintendo never did boy+girl sibling co-leads in the mainline Mario universe. The twin-siblings shape exists in platformer history (e.g., Jill of the Jungle, Dustforce, various co-op platformers) but not as a Mario-parallel. Going twins puts SPT into a different lineage entirely.
- **Peer-protagonist discipline.** The twins are treated identically in gameplay and by every other character. No gender-specific skills, stats, or antagonism. Their differences are in personality and body type, not in game-mechanics or NPC treatment.
- **Palette carries no gender signal.** Either twin gets either Royal/midnight Blue or Purple; the color-to-twin mapping is a design-pass judgment, not gender-mapped. This prevents the palette from accidentally encoding "blue = male / purple = female" pop-culture associations.
- **"The Royals" collective name survives intact.** Royalty is gender-inclusive.

### Inversion 2 — The love-interest archetype is gender-flipped

- **The Boy** replaces The Girl as the love-interest character.
- The girl-twin Royal has a crush on The Boy; the structural move is *"female co-protagonist's personal-life-texture is a male supporting character with his own work."*
- The Boy carries the same discipline the original Girl character had: has his own life, his own agency, his own visible work on screen — **not** a quest objective, **not** waiting to be rescued, **not** a reward.
- **The Boy's dual-role**: jester/scribe. Historically accurate for medieval court staff. Two distinct outfits (scribe attire in **forest green** + jester attire in motley) give the player readable state about which role he's in at any moment.
- This inversion is the **only** place gender specificity enters the narrative. Everywhere else, characters are treated on their individual merits without gendered dimension.

### Cousin Job — unchanged motivation, equal antagonism

- Core motivation ("trying to prove he's the better plumber") is unchanged.
- **Antagonism is identical toward both twins.** No gendered dimension — he's a jerk to both because both are Royals and he resents them both. Rejected: a "trade-rival to brother + dismissive-sexist to sister" variant that would have introduced an unnecessary gendered layer.

### Mouser + Facility Sub-Managers — unchanged

The corporate-politics boss tier is independent of the twins pivot. ADR 0002 carries through post-pivot with the roster amended per this ADR.

### Rename

The repo and project name change from `cyrius-super-plumber-bros` to `cyrius-super-plumber-twins` to match the new shape. All internal references (cyrius.cyml, README, CLAUDE.md, build output, ADRs, state, roadmap, design) follow the rename.

## Consequences

- **Positive**
  - **Stronger Nintendo-distinctiveness posture.** Twin-boy-girl sibling co-leads + male-rescuee love-interest are two structural differentiations from Mario that the original brothers + not-a-princess-but-still-the-girl roster couldn't claim. The game is now distinctive from Mario at the *roster-shape level*, not just the *detail level*.
  - **Richer narrative texture.** A boy+girl twin pair has intrinsic dynamic possibilities (shared childhood + shared trade + different perspectives) that two-brothers-plus-girlfriend didn't reach. The Boy's jester/scribe dual-role adds a third fully-realized character with his own visible work.
  - **Inverts the single most iconic Mario trope (princess rescue) directly.** Not by refusing the romance (ADR 0002 pre-pivot did this) but by *flipping* it. That's a stronger creative move — it engages the archetype instead of sidestepping it.
  - **Peer-protagonist discipline prevents lazy gendering.** Explicit rule: gender enters the narrative only when it's being inverted. Everywhere else, characters are peers.

- **Negative**
  - **Repo + directory rename is a one-time friction.** Git-remote rename, directory rename, cross-repo documentation updates (shared-crates.md, MEMORY.md, game library cross-references). All one-off.
  - **The Boy adds asset load.** Two outfits (scribe-green + jester-motley) vs the original Girl character's single shape. Small increment; worth it for the readability.
  - **ADR 0002 has to be amended post-acceptance.** Not a structural problem — amendment is noted at the top of ADR 0002 and this ADR carries the delta — but the record shows the original shape existed first.

- **Neutral**
  - Same creative-commission workload as pre-pivot for character art (three named characters in the foreground: two twins + The Boy). Same music workload. Same level-design workload. Same impetus ragdoll work.

## Alternatives considered

- **Keep the original bros roster.** Rejected — on review, the sibling-structure mirror to Mario-Luigi was the single biggest recoverable-Mario-shape in the scaffold, and the twins pivot specifically closes it.
- **Twin brothers (two-boys-twins).** Considered — would preserve the "two male protagonists" pattern with the twins differentiation from Mario. Rejected because it doesn't also invert the rescuee-gender trope, and boy+girl twins specifically opens the male-rescuee-flip as a second simultaneous inversion.
- **Twin sisters (two-girl-twins + male love-interest for one of them).** Considered — would be the full inversion of Mario's "two brothers + one princess" roster. Rejected as a matter of creative judgment: boy+girl twins carries more narrative range (two perspectives on the shared work) and avoids the surface-read of "gender-swap stunt" that two-sisters could invite. Boy+girl twins is less doctrinaire and more flexible.
- **Keep The Girl character instead of gender-flipping.** Considered — the Girl-with-own-life was already a discipline-worthy refusal of the princess trope. Rejected because the twins pivot opens a *stronger* move (invert the archetype rather than sidestep it) and the male-rescuee-with-his-own-work version of the same discipline is narratively richer.
- **Gender-mapped Royal palette** (e.g., boy-twin = Royal Blue, girl-twin = Purple or vice versa as a locked rule). Rejected — the palette carries no gender signal; locking the mapping would implicitly code gender into the color scheme. Design-pass judgment handles this without needing a rule.
- **Add a "dismissive-sexist" layer to Cousin Job's antagonism toward the sister-twin.** Rejected — introduces gendered antagonism where none is needed. Cousin Job's pickiness is identical toward both twins; the simpler motivation is stronger and prevents the character from carrying narrative weight he doesn't earn.

## Related

- [ADR 0001](0001-homage-from-observation.md) — homage-from-observation, Nintendo-IP-stricter-distinctiveness (unchanged)
- [ADR 0002](0002-original-characters-original-assets.md) — character roster (amended per this ADR)
- [ADR 0003](0003-ragdoll-physics-as-m2-differentiator.md) — ragdoll as M2 (unchanged)
