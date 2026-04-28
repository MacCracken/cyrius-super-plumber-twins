# 0002 — Original characters and original assets

**Status**: Accepted
**Date**: 2026-04-24
**Amended**: 2026-04-24 (see ADR 0004 for the twins + male-rescuee pivot)
**Amended**: 2026-04-25 (see ADR 0005 for Armenian / Lusignian heritage and twin names — Levon "Leo" and Constantine "Constance / Conny" Lusignian; Cousin Job is also Lusignian by family)
**Amended**: 2026-04-25 (see ADR 0006 for the Lusignian extended-family-network world-design — Uncle Mouser is family by blood, Sub-Managers are Mouser's children = first cousins to the twins, every NPC is a cousin, The Boy is Lusignian-by-marriage in implied future-state)

## Context

[ADR 0001](0001-homage-from-observation.md) committed cyrius-super-plumber-twins to the strictest distinctiveness bar in the retro-port series. Nintendo's IP enforcement is uniquely aggressive; every SPT character, asset, and design choice earns scrutiny against *"could this be confused with Nintendo's?"*

This ADR pins the character-design and asset-sourcing decisions that make the distinctiveness real. See also [ADR 0004](0004-twins-pivot.md) for the pivot from the original bros framing to the boy+girl twins + male-rescuee framing — this ADR reflects the post-pivot roster.

## Decision

### The Royals (protagonist duo — boy + girl twins)

- **Human-proportioned, not mascot-cartoon.** Stylized illustration, expressive faces, real plumber signifiers (overalls, work boots, tool belts). NOT Mario-silhouette round-proportioned-short-stocky cartoon shapes.
- **Boy + girl twins, peer protagonists.** Identical gameplay roles. Identical treatment by every other character. No gender-specific skills, stats, or antagonism. Per ADR 0004.
- **Palette: Royal / midnight Blue and Purple.** Explicitly not red-and-green (the Mario-Luigi palette is off-limits). The Royal Blue + Purple pairing is distinctive, carries its own cultural weight (authority / artistry), and visually impossible to confuse with Mario.
- **Color-to-twin mapping is a design-pass choice, NOT gender-mapped.** Either twin gets either color. The palette carries no gender signal.
- **Distinct body types / personalities.** The two twins are characters on their own merits, not palette-swap clones. Different heights, builds, communication styles — specific designs TBD.
- **"Royals" because they work for the Castle.** Double meaning: royal-caliber craftsmen AND literal-royal-clientele. The name is earned both ways. Royalty is gender-inclusive — the collective identity survives the twins pivot intact.
- **Collective identity**: *The Royals*. Brand triangle: *Super Plumber Twins* (game title) / *The Royals* (duo identity) / *Royal/midnight Blue + Purple* (palette).

### The Boy (love-interest — jester/scribe)

- **Replaces the Mario princess-rescuee archetype via gender-flip.** The girl-twin Royal has a crush on The Boy. Per ADR 0004, this inversion is deliberate and strengthens the Nintendo-distinctiveness argument (Nintendo never flipped this rescuee-gender in the mainline Mario universe).
- **Jester/scribe dual-role.** Medieval court staff commonly held combined duties; literate-entertainer is a historically grounded pattern that fits the castle setting.
- **Two outfits**:
  - **Scribe attire — forest green.** Worn during everyday castle work. Holds inkwell / scroll / quill. Visible to the player in the background of most castle scenes.
  - **Jester attire — motley.** Worn during performances. Jester-cap, traditional motley patterning in colors distinct from The Royals' Royal/midnight Blue + Purple and Cousin Job's register.
- **Has his own work on screen, in both attires.** Not a prince, not a quest objective, not passive — a person with visible work whose smile one of The Royals wants to see.
- **Character texture, not quest motivation.** The plumbing work motivates the game; the crush is one twin's personal life.

### Cousin Job (rival)

- The Royals' actual cousin. Family-betrayal register — could have been a Royal but went the other way.
- **Wario-esque visual inspiration only**: greedy, crude, over-ambitious. Name, motivation, relationship, visual design all independently distinct from Wario.
- **Core motivation: proving he's the better plumber.** Working-class trade-jealousy, not generic power/greed.
- **Equal antagonism toward both twins.** No gendered dimension to his pickiness — he's a jerk to both because both are Royals and he resents them both. Per ADR 0004.
- **Three-layer name**: (1) *Job* — biblical figure (patience / suffering / testing), ironic for a villain; (2) *job* — work, the cousin who wanted theirs; (3) *jobber* — wrestling slang for lowest-tier opponent, matches the Wario-analog register.
- Acts as the connecting sabotage-agent across multiple facility worlds.

### Mouser (final boss / GC / Head of Facilities)

- **Three-layer name**: (1) *mouse-catcher* — middle-manager who handles small problems; (2) *Nintendo wink* — Mouser is a minor Mario 2 villain; (3) *Disney wink* — "The Mouse" is Disney's industry nickname, and a greedy-corporate-boss-who-enables-bad-actors-and-takes-credit named Mouser is a quiet Disney-leadership-archetype jab.
- Middle-manager archetype: micromanaging, budget-slashing, glory-stealing, bureaucratic.
- Hires Cousin Job behind The Royals' backs because Job is cheaper — creates the antagonist pipeline.
- Corporate politics as final boss, not fantasy monster. Boss "fights" navigate budget denials, scope change memos, emergency meetings, layoff threats — expressed through platformer mechanics.
- The Disney slight is delivered in *wink* register — not overt polemic; there for those who see it.

### Facility Sub-Managers (Mouser's "kids")

- Koopalings × Mega Man Robot Masters hybrid. Each sub-manager owns an administrative domain (a castle facility) AND has thematic gameplay matching their domain.
- Each is individually silly / petty in their territorial fiefdom.
- ~6–8 total, each corresponding to one facility world. Possible facilities: kitchen water / steam, sewer / drainage, royal baths, aqueduct, dungeon plumbing, moat, laundry, banquet hall.
- Specific names and designs TBD; each must meet the ADR 0001 distinctiveness bar (NOT Koopaling designs, NOT Robot Master designs).

### Music, Level Geometry, Enemies

- **Music**: all new original compositions. No chiptune melodies echoing the Mario overworld / underground / athletic themes.
- **Level geometry**: original layouts grounded in the *castle-plumbing-emergency* framing (sewers, moats, baths, aqueducts, dungeons). Not reproducing World 1-1 or any SMB level.
- **Enemies (mobs)**: pests infesting castle plumbing — rats, roaches, sewer critters, displaced dungeon denizens, Cousin Job's sabotage devices. NOT Goombas, Koopas, Piranha Plants, Bullet Bills.
- **Power-ups**: plumber tools that upgrade mid-level (wrench of speed, pipe-sealer of invincibility, force-pump of jump, overflow-goggles, etc.). NOT Super Mushroom, Fire Flower, Starman.

## Consequences

- **Positive**
  - SPT lands as its own game with its own identity, not a Mario-in-disguise.
  - Character roster is richly different from Mario's — insider-staff narrative, boy+girl twin co-leads, male-rescuee-with-his-own-job, trade-rival antagonist, corporate-politics final boss, middle-management sub-boss tier. That's multiple game's-worth of narrative distinctiveness layered together.
  - Twins pivot (ADR 0004) specifically strengthens the Nintendo-distinctiveness argument — Nintendo never did boy+girl sibling co-leads in the mainline Mario universe and never flipped the rescuee gender.
  - Disney-slight layer adds depth without polemic; Mouser becomes quietly iconic if players see all three layers.
- **Negative**
  - Every asset production decision earns distinctiveness review.
  - Character and music commission budgets are real if external artists / composers are engaged.
  - The Boy has two outfits (scribe-green + jester-motley), which is more art than a single-costume side character would need.
- **Neutral**
  - `docs/design/` becomes the living home for character sheets, palette references, facility-specific art direction, music references. Populated as M5+ lands.

## Alternatives considered

- **Red-and-Green Royals palette** (closer to Mario-Luigi). Rejected — distinctiveness bar demands explicit palette deviation. Royal/midnight Blue + Purple is equally iconic on its own merits.
- **Two-brothers roster (the original pre-pivot shape)**. Superseded by ADR 0004 — twins pivot strengthens the Nintendo-distinctiveness argument and opens the male-rescuee-flip as a second inversion layer.
- **Princess-as-quest-objective romance subplot**. Rejected — gender-flipped-rescuee is the direction the pivot went; The Boy has his own life and work, same discipline the pre-pivot Girl character got.
- **Gender-mapped Royal palette** (e.g., boy-twin always Royal Blue / girl-twin always Purple). Rejected — the palette carries no gender signal; either twin can have either color per design-pass judgment. Per ADR 0004.
- **Fantasy-monster final boss** (Bowser-analog dragon-turtle). Rejected — Mouser-as-corporate-politics is the richer and more distinct choice. Workplace comedy + working-class grounding compound into a story shape Mario never had.
- **Koopaling-style fantasy kids for Mouser**. Rejected — facility sub-managers-as-middle-management is the richer hybrid. Each fiefdom is administrative, not fantasy-tribal.
- **Mouser as only-Nintendo-wink, no Disney layer**. Rejected — the Disney slight is earned (user's career-insider trajectory) and delivers the name's three-layer coherence. Two layers would be fine; three is stronger.
