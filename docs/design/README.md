# Design — characters, palette, world setting

> Living art / audio direction document. Governed by [ADR 0001](../adr/0001-homage-from-observation.md) (homage-from-observation, Nintendo-stricter-distinctiveness), [ADR 0002](../adr/0002-original-characters-original-assets.md) (original characters and assets), and [ADR 0004](../adr/0004-twins-pivot.md) (twins + male-rescuee pivot). Populated as M5 lands; placeholder notes live here during M1–M4.

## Character design direction

### The Royals (boy + girl twins)

- **Human-proportioned**, 2.5D painted / illustrated — NOT mascot-cartoon round-body-pill-shaped.
- **Royal / midnight Blue and Purple** palette. Locked per ADR 0002. One twin in Royal/midnight Blue primary, one in Purple primary — **color-to-twin mapping is design-pass choice, NOT gender-mapped** (either twin gets either color). Secondary palette colors (accents, gear, tool belt, hair) complementary but distinctive per twin.
- **Plumber signifiers**: overalls, work boots, tool belt, gloves, wrench / plunger / pipe-wrench as carried tools. Hats: flat cap / newsboy / page cap (not the iconic Mario rounded cap). No M / L monograms.
- **Different body types + personalities**. Two twins should read as individuals on their own merits — siblings, not clones. Possible shape: one taller + thinner + more thoughtful; one shorter + stockier + more impulsive. Twin dynamic: shared childhood + shared trade + different perspectives. Names: Levon "Leo" and Constantine "Constance" / "Conny" Lusignian, per [ADR 0005](../adr/0005-the-royals-armenian-lusignian-heritage.md).
- **Peer-protagonist discipline**: the twins are treated identically in gameplay and by all other characters. No gender-specific skills, stats, or animation work. Animation rigs should be shared where possible to reinforce the peer treatment.
- **Expressive faces**. Enough personality to carry emotional beats. Not photorealistic; stylized-readable.

### The Boy (love-interest — jester/scribe)

- Distinct from any prince archetype at every visible level. Per ADR 0004, this character replaces The Girl in the original bros framing and carries the same discipline: his own life, his own work, his own agency.
- **Jester/scribe dual-role.** Historically accurate for medieval court staff (literate entertainers often carried combined duties).
- **Two distinct outfits** — both visible in different scenes:
  - **Scribe attire** — **forest green**, everyday castle work. Tunic, leather belt, shoulder bag / satchel with scroll + inkwell + quill visible. This is the outfit for most background-of-castle-scenes moments. His work (scribing, record-keeping, letter-drafting) is visible to the player.
  - **Jester attire** — **motley**, for performances. Traditional jester-cap (bells optional), patchwork tunic in contrasting colors that are distinct from The Royals' Royal/midnight Blue + Purple AND from Cousin Job's rust/mustard register. Suggest: cream + teal + warm-ochre patchwork, or similar combo that doesn't conflict with the established palettes. Character's body is the same; the outfit is what changes — the player should read "oh, he's performing" from the outfit swap.
- **His work depicted on screen** in both attires — scribing at a desk in the royal library, performing in the banquet hall, reading letters aloud to the court, etc. He's not waiting for anyone.
- **Narrative function**: the girl-twin Royal has a crush on him. That's it — no quest structure around him, no kidnapping, no rescue. Character texture.

### Cousin Job

- **Wario-esque** visual inspiration: bulkier, rougher, crude aesthetic. But with independent-design distinctiveness: no pink/yellow/purple Wario palette (Royals own purple anyway). Suggest: dark-brown + mustard-yellow, or rust-orange + black. Something that reads "working-class rival" not "fantasy villain."
- Plumber signifiers present (overalls, tools) but scruffier / older / more patched-together than The Royals'.
- Face: petulant, resentful, smirky — the look of someone who believes they deserve what the Royals have.
- Body language: pushy, shoulder-forward, always trying to claim more space than warranted.
- **Equal antagonism toward both twins** — no gendered dimension to his pickiness. He's a jerk to both because both are Royals and he resents them both.

### Mouser

- Middle-manager archetype. Probably bigger / stockier than The Royals (corporate-exec-bodied). Suit instead of overalls — tweed jacket, waistcoat, period-appropriate. Cane / walking stick if that helps middle-manager-ness. Pocket-watch.
- Silly detail: he actually has a pet mouse (named something like "Junior") — which eats his papers sometimes. One-note visual joke that runs through the game.
- Facial expression: performatively calm + micro-aggressive. The look of someone who will say "I'm so disappointed in this quarter's bathroom-leak numbers" in a meeting.
- Palette: beige / tweed / dull-brown — bureaucratic colors. Explicitly not vibrant.

### Facility Sub-Managers (Mouser's "kids")

- Each gets a distinct domain-themed aesthetic. Koopalings × Mega Man Robot Masters hybrid.
- Examples (names + exact designs TBD):
  - *Sewage Overseer* — drab green / murky palette; domain: sewer-world
  - *Boiler Boss* — steam-stained beige / brass accents; domain: kitchen / boiler-room
  - *Aqueduct Director* — high-altitude / slate-grey + sky-blue; domain: aqueduct-balance-challenges
  - *Bath Manager* — pristine white + gold-accented but flooding-themed; domain: royal-baths-and-slippery-surfaces
  - *Moat Keeper* — muddy green + chain-mail accents; domain: moat / siege-context
  - *Dungeon Ops* — torchlight-orange + deep-black; domain: flooded-dungeons
  - *Laundry Captain* — steamy-grey + soap-white; domain: steam-and-slippery-floors
  - *Banquet-Hall Supervisor* — gilded / ornate / food-stained; domain: kitchen-backflow-during-events
- Each individually petty / silly / territorial over their fiefdom. Petty middle-manager personality traits dial up.

## Palette summary

| Character | Primary palette | Distinct-from |
|-----------|-----------------|----------------|
| The Royals (twin A) | Royal / midnight Blue | Mario's red |
| The Royals (twin B) | Purple | Luigi's green |
| The Boy (scribe attire) | Forest green | Prince-archetype regalia, Luigi green's brightness |
| The Boy (jester attire) | Motley — cream / teal / warm-ochre patchwork | Traditional red-and-yellow jester motley |
| Cousin Job | Rust-brown + mustard or dark-brown + yellow | Wario's pink + yellow |
| Mouser | Tweed beige / bureaucratic neutrals | Bowser's orange-red |
| Sub-Managers | Per-facility thematic palette | Per-Koopaling individual colors |

**Color-to-twin mapping rule**: either twin can have either Royal color. Palette carries no gender signal. Design-pass judgment on the specific pairing (e.g., "taller twin in blue, stockier twin in purple" OR "thoughtful twin in purple, impulsive twin in blue") — the rule is just that the mapping isn't locked to gender.

## Castle setting

- Fantasy-kingdom register. Not sci-fi, not cyberpunk, not mushroom-kingdom.
- Medieval / Renaissance-adjacent visual references fine — stone walls, wooden beams, torch sconces, tapestries, period-appropriate pipes-and-plumbing anachronisms.
- The castle is **functional + lived-in**, not decorative. Plumbing emergencies happen because real people use the castle's water systems.
- 2.5D depth layering: parallax backgrounds convey castle-scale (distant spires, further-back walls), foreground carries gameplay.

## Sound direction

- Music: new original compositions. Suggest a loose *medieval-folk-meets-chiptune* register for the facility-world themes — lute-and-pipe melody over period-plausible rhythm, with each facility world having its own mood (sewer = murky-low-strings; aqueduct = airy-harp; boiler-room = percussive-hammers). NOT chiptune-Mario-melody-recall.
- SFX: plumber-realistic (wrench sounds, pipe-clangs, water-rush, steam-hiss) synthesized via shravan.
- Voice: no voice acting in v1.0 unless the Dave-Matthews-reconnect path lands (see private back-pocket-allies memory). Text only for dialogue, cutscenes.

## Reference games (for design inspiration, NOT for asset copying)

- **Trials HD** — death animation register, ragdoll feel
- **LittleBigPlanet** — 2.5D platformer depth + expressive character
- **Human: Fall Flat** — ragdoll-platformer tonality
- **Kingdom** (Noio / Licorice) — pastoral-medieval aesthetic, 2.5D depth
- **Hollow Knight** — tight platformer feel + rich environmental storytelling
- **Pikuniku** — silly + working-class-sympathy character register (closer SPT tonal match than most)

Explicitly NOT references: Super Mario Bros, Super Mario World, any Mario game (these are the homage subject, studying them beyond documented public mechanics is off-limits per ADR 0001).

## Commission + asset pipeline notes

Per ADR 0002, asset production options:
- Newly-created in-house
- Commissioned with clear license (contract template in `commissions/` when applicable)
- Public-domain reference material (classical-painting studies for castle environment textures, etc.)
- CC-BY community art under license audit

**Asset load note**: The Boy's two outfits (scribe-green + jester-motley) adds one costume-swap design pass beyond what a single-costume supporting character would need. Worth the increment — the outfit-swap carries real narrative readability (player sees which role he's in at a glance).

No ROM-ripping. No ML-generated assets trained on Nintendo art. No Atari-era or Mario-era asset theft.
