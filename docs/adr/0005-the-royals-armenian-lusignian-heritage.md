# 0005 — The Royals: Armenian / Lusignian heritage and twin names

**Status**: Accepted
**Date**: 2026-04-25

## Context

[ADR 0002](0002-original-characters-original-assets.md) (amended by [ADR 0004](0004-twins-pivot.md)) committed The Royals to a boy+girl twin protagonist duo with Royal/midnight Blue + Purple palette, working as castle plumbing staff. Names, heritage, and individuating texture were left as TBD design-pass work.

Two adjacent decisions opened up at once:
1. The twins needed actual names — placeholder "boy-twin / girl-twin" was running out of road for design and dialogue work.
2. The "Royals" identity was carrying double meaning (royal-caliber craftsmen + royal clientele) but no third anchor. Without a heritage layer, "The Royals" could read as branding-only rather than earned.

Naming the twins as **Armenian, of the Lusignian line** resolves both at once and adds a third reading to "The Royals" without adding any gameplay surface.

## Decision

### The twins

- **Levon "Leo" Lusignian** — brother
- **Constantine "Constance" / "Conny" Lusignian** — sister

Both names are full-form on the page (Levon, Constantine), nicknamed in dialogue (Leo, Constance, Conny). Either nickname works for Constantine depending on register — Constance for peers and adults, Conny for family and close friends.

### Heritage

The twins are **Armenian**, of the **Lusignian** line. The Lusignian house (Armenianized form of the historical Lusignan dynasty) ruled the Kingdom of Cilician Armenia in the 14th century. This is real medieval royalty in a real medieval kingdom — not invented heraldry.

This makes "The Royals" land **three** ways:
1. Royal-caliber craftsmen (the work)
2. Royal clientele (the castle they serve)
3. **Actual descended-from-royalty** (the Lusignian line)

The third reading is earned, not asserted. Cilician Armenian royals working as castle plumbers in another castle, in another era, is itself the joke and the dignity at the same time.

### Three-layer naming (per house style)

- **Levon "Leo"** — *Levon* is Armenian for *lion*; *Leo* is the same animal in Latin/English/zodiac register. The nickname is not a translation-cheat or an Anglicization — it's the same word in two languages, so Leo carries his name into rooms where Levon would be unfamiliar without losing the meaning.
- **Constantine "Constance" / "Conny"** — *Constantine* is a recurring Cilician Armenian royal name (multiple kings of Cilician Armenia bore it). *Constance* softens the regnal weight into peer-register without losing the root. *Conny* is the daily, family-register handle.
- **Lusignian** — Armenianized spelling of the historical Lusignan dynasty. The deliberate `-ian` ending (rather than the French `-an`) signals the Armenian descent rather than the French origin point. The line went through Armenia; the spelling reflects where it lives now.

### Glendale jokes

The twins make **Glendale jokes**. Glendale, CA has the largest Armenian-American population outside Armenia, and is treated as the modern Armenian-American cultural anchor in pop reference. Glendale jokes give The Royals a contemporary register against the medieval-castle setting — a quiet anachronism layer that grounds them as characters rather than period-piece dolls.

The jokes are insider-affectionate, not punchline-at. Either twin can deliver them; both share the heritage. They land for players who know Glendale, pass invisibly for those who don't, and never require a footnote.

### What does NOT change

- **Palette**: Royal/midnight Blue + Purple stays. Armenian flag colors (red/blue/orange) are not the Royals' palette — the heritage is character-texture, not visual-design driver. The palette decision in ADR 0002 stands on its own merits.
- **Peer-protagonist discipline**: Both twins share the heritage equally; it's not gendered. The Armenian layer adds shared cultural texture, not differentiation between them.
- **Gameplay**: Heritage is dialogue, name, and texture. No mechanic, stat, or ability derives from it.
- **Cousin Job**: Per ADR 0002 + 0004, his antagonism is identical toward both twins. Cousin Job is also a Lusignian (he is their actual cousin) — same heritage, same family — which sharpens the "could have been a Royal" register without changing his motivation.
- **The Boy**: The Boy is a separate character; his heritage is open. No pressure to make every named character Armenian — that would flatten the choice.

### House-style fit

This decision sits in the same naming tradition as the rest of AGNOS — three-layer names where every layer earns its place. Cousin Job (biblical / job / jobber), Mouser (mouse-catcher / Nintendo wink / Disney wink), and now Levon-Leo, Constantine-Constance-Conny, and Lusignian-as-Armenianized-Lusignan. Names carry weight; assume layers.

## Consequences

- **Positive**
  - The Royals get a real heritage instead of a vague-medieval-Europe default. Cultural specificity beats generic-fantasy in every dimension.
  - "The Royals" becomes triply earned (craftsmen / clientele / lineage) — strongest reading of the collective name to date.
  - The Lusignian / Cilician Armenia thread is **historically real and lookup-able** — players curious enough to search find a real medieval kingdom with a real royal house, which deepens the world without requiring exposition in-game.
  - Glendale jokes give the writers a comedic register that doesn't depend on fantasy-medieval pastiche. Modern-anchored humor against medieval-setting is a comedy lane Mario can't enter.
  - Names now exist for design, dialogue, and marketing work. Unblocks the next stretch of M5+ character-sheet production.
  - Cultural specificity sharpens the Nintendo-distinctiveness posture further. Mario's protagonists are Italian-coded mostly through stereotype; The Royals' Armenian identity is specific, historically grounded, and not a stereotype layer.

- **Negative**
  - The writing room (whoever ends up on dialogue) carries a small responsibility to get Armenian-American voice right. Glendale jokes especially — they need to read as insider-affectionate, not outsider-observational. Sensitivity-read pass is cheap insurance at dialogue-finalization time.
  - Cousin Job is now also a Lusignian by implication (he is their cousin). Trivial consequence but worth pinning here so it doesn't drift.

- **Neutral**
  - No asset, palette, or mechanic changes. ADR 0002 + 0004 carry through unchanged at the visual / gameplay layer.

## Alternatives considered

- **Keep the twins generically medieval-European-named.** Rejected — abandons the chance to give The Royals real cultural specificity, leaves "The Royals" landing only twice (craftsmen + clientele), and forfeits the comedic and narrative range that Armenian-American + Lusignian-lineage opens up.
- **Lusignan (French original spelling).** Considered — historically accurate to the dynasty's French origin point. Rejected because the line is Armenian by the time it shows up in the game; the `-ian` suffix signals Armenian descent and lands the heritage cleanly. French spelling would invite "wait, are they French?" reads that the `-ian` form prevents.
- **Lusinian (no `-g-`).** Considered — user's original draft spelling. Rejected after one iteration because `Lusignian` reads more visibly as the Armenianized-Lusignan thread (the `-ign-` cluster preserves the dynastic lineage in the eye).
- **Different Armenian royal houses** (Bagratuni, Artsruni, Rubenid). Considered — all real Armenian royal lines. Rejected because Lusignian / Lusignan specifically connects to Cilician Armenia (the late-medieval kingdom most likely to have had complex castle-plumbing infrastructure for the game's premise) AND has the cross-Mediterranean royal-line texture (the dynasty also held Cyprus and Jerusalem at various points), which gives the family a "we've been everywhere" cosmopolitan-royalty register.
- **Greek heritage instead of Armenian.** Considered first. Rejected because Greek-coded reads too close to Italian-coded for the Nintendo-distinctiveness bar (per [ADR 0001](0001-homage-from-observation.md)) — Mario's protagonists are Italian-coded, and Greek/Italian both sit in the Mediterranean / classical-world cultural zone, which would muddy the "could this be confused with Nintendo's?" test. Armenian keeps the cross-Mediterranean royal-line weight (Lusignian → Cilicia → Cyprus → Jerusalem) without landing adjacent to Mario's cultural neighborhood. The Armenian diaspora register also opens a wider joke-surface than Greek would have — Glendale, family dynamics, the trades/craftsmanship cultural affinity (which actively *deepens* the castle-plumber premise rather than fighting it), and the contemporary Armenian-American comedic register that Greek-American doesn't carry as cleanly in pop-culture shorthand. Two wins from one swap: stronger distinctiveness posture AND richer comedic range.
- **Make heritage gendered or mechanically-relevant.** Rejected — violates ADR 0004's peer-protagonist discipline. Heritage is shared, equal, and texture-only.
- **Make every named character Armenian.** Rejected — over-applies the choice. The Boy, Mouser, and Facility Sub-Managers stay heritage-open. The Royals (and Cousin Job by family) carry the Armenian thread; the rest of the cast doesn't need to.
- **Skip the nicknames; use Levon and Constantine only.** Rejected — Constance and Conny give dialogue writers register-flexibility (regnal / peer / family) that single-name characters don't have. Same logic for Leo. Nicknames are texture, not noise.
- **Drop the Glendale-joke layer.** Rejected — the modern-anchored humor against medieval-setting is a real comedic lane and a quiet dignity-marker. Glendale carries the contemporary Armenian-American community center; the joke-register lands the heritage in lived register, not museum-register.

## Related

- [ADR 0001](0001-homage-from-observation.md) — distinctiveness bar (unchanged)
- [ADR 0002](0002-original-characters-original-assets.md) — character roster (amended per this ADR — twins now named, Cousin Job is also Lusignian by family)
- [ADR 0004](0004-twins-pivot.md) — twins pivot + male-rescuee flip (unchanged; this ADR sits on top)
- [ADR 0006](0006-lusignian-extended-family-network-world-design.md) — extended-family-network world-design (extends this ADR; 0005 is character-heritage scope, 0006 is world-design scope)
