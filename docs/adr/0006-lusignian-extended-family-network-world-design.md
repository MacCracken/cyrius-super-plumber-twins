# 0006 — The Lusignian extended-family network as world-design

**Status**: Accepted
**Date**: 2026-04-25

## Context

[ADR 0005](0005-the-royals-armenian-lusignian-heritage.md) committed The Royals (Levon "Leo" and Constantine "Constance / Conny" Lusignian) and Cousin Job to Armenian / Lusignian heritage as a character-naming decision. The Boy was held heritage-open. Mouser, the Facility Sub-Managers, and the rest of the SPT cast (NPCs, side characters, villagers, quest-givers, shopkeepers) were unspecified at the heritage level.

Reviewing the roster post-0005 surfaced a structural opportunity that 0005 stopped short of: **the foreground roster is *almost* entirely Lusignian by blood already** (twins + Cousin Job), and small additions complete a pattern that's much sharper than the partial version.

The pattern: **the entire SPT world is one extended Lusignian family network.** Every named character — protagonists, antagonists, love-interest, final boss, sub-bosses, NPCs — is family by blood, marriage, or distant-cousin relation. There are no non-family characters in the foreground or background.

This is a world-design decision that goes beyond character heritage (ADR 0005's scope). It commits the game's *world shape* to a specific structural register, which has consequences for roster, romance subplot, final-boss emotional architecture, NPC naming convention, side-quest writing, and the overall comedic baseline.

## Decision

### The full family map

- **Levon "Leo" Lusignian** (twin) — Lusignian by blood. Per ADR 0005.
- **Constantine "Constance / Conny" Lusignian** (twin) — Lusignian by blood. Per ADR 0005.
- **Cousin Job** — Lusignian by blood. Per ADR 0002 + 0005. The twins' actual cousin (extant); the family-betrayal register stands.
- **The Boy / Jester-Scribe** — **Lusignian by marriage (future-state implied).** Constance's love-interest plot per ADR 0004 is now also a *marrying-into-the-Armenian-family* arc. The Boy's heritage of origin remains open — what's committed is the *future relation*, not his birth lineage. He stays his own person in present-tense (own work, own life, own agency per ADR 0002 + 0004); the family-by-marriage layer is implied future, not present-quest plot.
- **Mouser** — **Uncle Mouser, Lusignian by blood.** The General Contractor / Head of Facilities is the twins' uncle — the family member who went corporate and built his own parallel power structure inside the broader family network. The Disney-wink + Nintendo-wink + middle-manager layers from ADR 0002 stand intact; *Uncle* is a fourth layer that sharpens the final-boss confrontation with genuine family-betrayal weight.
- **Facility Sub-Managers** (~6–8) — **Uncle Mouser's own children, the twins' first cousins.** Per ADR 0002 they were already framed as "Mouser's kids"; this ADR clarifies the family relation in the Lusignian network: they're literal first cousins to the twins, same generation as the twins and Cousin Job, raised inside Mouser's corporate-family-business-from-hell. The Sub-Managers grew up alongside the twins — childhood cousin relationships (cousins-at-Thanksgiving, cousins-at-the-summer-house) now playing out as facility boss-fights. Mouser didn't gather scattered family branches; he built his villainy *as a parent*, raising his own kids into the corporate machine he constructed. The multi-generational family-betrayal — leaving the broader family network AND reproducing his villainy in his own children — sharpens his antagonism beyond what departed-from-family alone would carry.
- **Every NPC** (villagers, shopkeepers, quest-givers, background characters) — **Lusignian cousin.** The entire world is family network. There are no non-Lusignian characters in the SPT cast. Every introduction is "this is your cousin [name]."

### What this commits the game world to

- **All named characters get Armenian names.** Naming convention is now consistent across the entire roster — no ad-hoc fantasy nomenclature, no European-medieval default, no mixed-register inconsistencies.
- **Side-quest writing has a built-in comedic register.** Quest-givers are family asking for favors. Shopkeepers are cousins running family businesses. The "go fetch X" / "go fix Y" pattern becomes Armenian-family-favor comedy. The cousin whose sink broke because the plumber-cousins are stuck at the castle. The cousin whose wedding venue needs emergency drainage. The cousin who runs the bakery and needs the flour-mill aqueduct unblocked. Replaces Mario's generic-quest-giver pattern entirely.
- **The romance subplot is "marrying-into-the-family" comedy.** Constance's love-interest plot inherits a stock cultural-comedy register: in-law scrutiny, family scrutiny of The Boy's prospects, the eventual welcome, the cultural learning curve. This actively *strengthens* The Boy's "own life, own work" discipline from ADR 0004 — he's earning his place by being himself, not by being chosen.
- **The final-boss fight carries genuine emotional architecture.** Confronting Uncle Mouser is not just defeating-the-final-boss; it's a family confrontation with the uncle who chose corporate over family AND raised his own children into the same machine. The Sub-Manager boss-fights along the way are confrontations with first-cousins the twins grew up with — childhood relationships that became corporate antagonisms because Uncle Mouser made it so. The platformer mechanics carry Pixar-level emotional weight underneath, with a darker multi-generational layer than departed-from-family alone would carry. The game can play this for laughs, for surprising warmth, for genuine grief, or all three.
- **Cousin Job's antagonism sharpens.** He's a cousin in a world where *every* character is a cousin — and he's the only one being a jerk. Singularly distinguishing himself in the worst possible way. The trade-jealousy motivation gains additional bite: he's failing where his cousins are succeeding, in a world where the cousins are *everywhere*, and the comparison is unrelenting.
- **The "everyone is family" register is itself the joke and the warmth simultaneously.** This tracks how Armenian-American (and broader diaspora) extended-family networks actually function — "we're all cousins" is barely a joke in real diaspora contexts because the network really is that dense. The game is doing structural cultural specificity, not stunt absurdism.

### What does NOT change

- **Gameplay:** Heritage and family-network are dialogue, name, and texture. No mechanic, stat, or ability derives from family relations. Sub-Managers as distant cousins doesn't change their boss-fight mechanics — they're still Mouser's facility-tier antagonists, just with a family-network reading layered on top.
- **Palette and visual design:** ADR 0002's Royal/midnight Blue + Purple palette for The Royals stands. Facility Sub-Managers' visual designs (per ADR 0002) are unchanged — the family-network reading doesn't require visual-tribute markers.
- **Peer-protagonist discipline (ADR 0004):** Both twins share the family-network heritage equally; it's not gendered. Constance's marriage-future is character-texture, not gender-coded mechanics — Levon could equally have a future-spouse arc that goes unnamed in this game's scope. Family-network is a shared cultural fact, not a gendered narrative position.
- **The Boy's present-tense agency (ADR 0002 + 0004):** The Boy is not a quest objective, not waiting to be rescued, not a reward. The Lusignian-by-marriage layer is *future-state implied* — it doesn't compromise his current "own work, own life" discipline. If the game ever extends to a sequel/wedding-arc/etc., the marriage becomes present-tense; in the M1–M2 SPT scope, it's implication.
- **Mouser's existing four layers (mouse-catcher, Nintendo-wink, Disney-wink, middle-manager):** All stand. *Uncle* is layer five — additive, not replacing. The Disney-leadership-archetype slight from ADR 0002 still lands; Uncle Mouser just has a fourth motivation register on top.

### House-style fit

This decision is the world-design extension of the same craft-discipline that runs through SPT and the broader AGNOS library: **meaning lives in structure, never spelled out.** The "everyone is family" world-shape is the structural-encoding of the diaspora-cultural-warmth-and-density register — the game never tells the player "this is a story about family"; the player just notices, level after level, that every character they meet is another cousin. The realization is the joke; the realization is also the warmth.

Same pattern as Cousin Job's three-layer name, Mouser's four-going-on-five-layer name, the Royal/midnight Blue + Purple palette, and the asterisk-wordmark cultural signaling across LIGHT*OCEAN*STUDIOS / BE*CAN*DO. Encoded, not stated.

## Consequences

- **Positive**
  - **Replaces Mario's generic-NPC pattern with structural family-network comedy.** Mario's world is mushroom-people, koopas, princesses, random fantasy creatures. SPT's world is "everyone is your cousin." That's a world-shape Mario has never touched and structurally cannot — it's locked into its own franchise pattern. SPT now has a structural comedic register that scales across every level, every quest, every interaction.
  - **NPC naming becomes consistent overnight.** Every named NPC is Armenian, every named NPC is a Lusignian cousin. No ad-hoc fantasy nomenclature, no naming-convention drift, no "wait, what's this character's deal" moments. Naming work scales linearly with content rather than requiring fresh creative invention each time.
  - **Side-quest writing has a built-in comedic baseline.** Family-favor humor is consistent, culturally-specific, and writers can lean into it freely. The register doesn't need to be invented per-level; it's the world's default.
  - **Final boss carries Pixar-level emotional architecture under platformer mechanics.** Uncle Mouser as the family-member-who-left-AND-raised-his-own-kids-into-the-same-machine is genuinely affecting if the game leans into it (and still funny if it doesn't). The Sub-Manager fights along the way carry the same weight at smaller scale — childhood-cousin confrontations, not generic mid-bosses. This is a story shape Mario never had access to.
  - **Cousin Job's antagonism intensifies.** Singularly distinguishing himself as the only family-member-being-a-jerk in a world *full* of family is sharper than rival-cousin-in-isolation. The character carries more weight without changing his motivation.
  - **The romance subplot strengthens The Boy's own-work discipline.** Marrying-into-the-family comedy plays as "earning your place by being yourself, not by being chosen" — exactly the discipline ADR 0002 + 0004 wanted The Boy to carry. The family-by-marriage future-state lands on the right side of his agency, not against it.
  - **Distinctiveness from Mario at the *world-shape* level, not just the *roster* level.** ADR 0001 + 0002 + 0004 + 0005 each added distinctiveness layers; this ADR makes the SPT world architecturally non-Mario. The game now diverges from Mario in *what kind of place this is*, not just *who the characters are*.
  - **Cultural specificity at the world-design level.** The "everyone is family" register is genuinely how Armenian-American (and broader diaspora) extended-family networks function. The game does cultural-recovery work in its world-shape, not just its character names.
  - **Final-boss confrontation carries multiple readings simultaneously.** Defeat-the-corporate-tyrant + confront-the-family-betrayer + Disney-leadership-archetype-slight + Nintendo-Mouser-wink — all four register at once depending on what the player brings to it.

- **Negative**
  - **Naming load: every named NPC needs an Armenian name.** Small ongoing creative-discipline burden. Mitigation: Armenian naming has rich existing conventions (Levon, Constantine, Anahit, Vartan, Sarkis, Hovhannes, Ani, Tigran, Vahan, etc.) — the well is deep and the work is choosing well, not inventing from scratch.
  - **Consistency-tracking burden across the family network.** Which cousin is on which branch, who's an in-law, which side of the family Uncle Mouser comes from, etc. Small writers'-room consistency overhead. Mitigation: a one-page family-tree reference doc when dialogue work scales up handles this cheaply.
  - **The "everyone is family" structural commitment is somewhat irreversible at game-design level.** Once players know, you can't unknown it. If a future SPT game wants to introduce non-family characters, it needs to justify why the family network has a gap. Acceptable cost — the structural commitment IS the joke; partial would be muddier than total.
  - **Slightly raised sensitivity-read responsibility (per ADR 0005's existing note).** With a fully-Armenian-coded world, the dialogue-finalization sensitivity-read pass becomes more important, not less. Mitigation: the calibration is already captured (per ADR 0005's framing); the pass is cheap insurance.

- **Neutral**
  - No asset, palette, mechanic, or level-geometry changes. ADRs 0001–0005 carry through unchanged at the gameplay / visual layer.
  - Cousin Job's motivation, antagonism, and dialogue register stand as-is — the family-network reading sharpens his situation without changing his lines.
  - Mouser's first four layers (mouse-catcher / Nintendo-wink / Disney-wink / middle-manager) stand intact; Uncle is additive.

## Alternatives considered

- **Keep the family-network at the foreground-roster level only** (twins + Cousin Job + Uncle Mouser + The Boy by marriage; NPCs heritage-mixed). Rejected — partial commitment is muddier than total. The structural-joke payoff comes from the player realizing *every* character is family; partial breaks the realization. Mixed-cast also forfeits the consistent NPC-naming convention and the consistent side-quest comedic register.
- **Sub-Managers as the one outsider tier** (corporate hires from beyond the family network). Considered — would sharpen Mouser as the singular family-member-who-betrayed-his-roots. Rejected because (a) ADR 0002 already framed the Sub-Managers as "Mouser's kids," and the obvious right read in the family-network world is that they are literally his children = the twins' first cousins; (b) the multi-generational family-betrayal layer (Mouser left the family AND reproduced his villainy in his own children) is structurally darker and more affecting than departed-from-family alone; (c) the childhood-cousin layer for the Sub-Manager fights (the twins grew up with these people) gives every facility boss-fight emotional weight that outsider-corporate-hires couldn't carry.
- **Sub-Managers as distant cousins** (second-cousins-once-removed, in-laws of in-laws, hand-picked by Mouser into his branch). Considered briefly in the first draft of this ADR. Rejected — drifts from ADR 0002's already-canonical "Mouser's kids" framing in favor of a more elaborate but structurally weaker relation. First-cousins-via-Mouser is the obvious right answer once the Lusignian family-network is committed.
- **The Boy as Lusignian by birth** (not by marriage). Rejected — gender-flips the inversion ADR 0004 worked to achieve. The Boy's outsider-status-by-origin is part of the marrying-into-the-family comedic register; making him family-by-birth removes the marriage subplot's cultural-comedy hook entirely. Future-state-by-marriage is the right shape.
- **Mouser as non-family corporate-outsider.** Rejected — loses the family-betrayal layer that makes Uncle Mouser a fundamentally different final boss than generic-corporate-tyrant. The Disney-wink and middle-manager layers don't need outsider-status to land; family-member-who-went-corporate carries them all *plus* the additional family-betrayal register.
- **Multiple distinct family branches** (Lusignians + a second royal house, e.g., Bagratuni cousins on the maternal side). Considered — would add real Armenian-historical texture (multiple medieval royal houses inter-married). Rejected as a scope-discipline decision: one family is the structural joke; two families are world-building, which is heavier than the SPT M1–M2 scope wants to carry. Holdable for a sequel if the franchise lands.
- **Don't commit the world-design layer yet; leave it implied and let writers decide level-by-level.** Rejected — world-shape decisions are easier to commit early than retrofit. Per the encoded-in-structure house-style discipline, the structural commitment IS the joke; "implied and decide later" forfeits the structural-design lever entirely.

## Related

- [ADR 0001](0001-homage-from-observation.md) — distinctiveness bar (this ADR is the strongest single distinctiveness move in the SPT design history; the world-shape is now structurally non-Mario, not just detail-non-Mario)
- [ADR 0002](0002-original-characters-original-assets.md) — character roster (further amended per this ADR — Mouser is now Uncle, Sub-Managers are now distant-cousin Lusignians, all NPCs are cousins, The Boy gains a future-state Lusignian-by-marriage layer)
- [ADR 0004](0004-twins-pivot.md) — twins + male-rescuee pivot (unchanged; The Boy's present-tense agency and own-work discipline are explicitly preserved by this ADR)
- [ADR 0005](0005-the-royals-armenian-lusignian-heritage.md) — Lusignian heritage + twin names (extended by this ADR; 0005 was character-heritage scope, this ADR is world-design scope, both stand)
