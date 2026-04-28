# Architecture Decision Records

Decisions about cyrius-super-plumber-twins.

## Conventions

- **Filename**: `NNNN-kebab-case-title.md`, zero-padded to four digits. Never renumber.
- **One decision per ADR.**
- **Status lifecycle**: `Proposed` → `Accepted` → (optionally) `Superseded` or `Deprecated`.
- Use [`template.md`](template.md) to start a new ADR.

## Index

- [0001 — Homage from observation, not source port](0001-homage-from-observation.md) — mechanics traced to documented public sources; no Nintendo ROM reverse-engineering; Nintendo-IP distinctiveness bar stricter than other retro ports.
- [0002 — Original characters and assets](0002-original-characters-original-assets.md) — The Royals (boy+girl twins, Royal/midnight Blue + Purple, castle staff, human-proportioned), The Boy (jester/scribe love-interest, forest-green scribe attire + motley jester attire), Cousin Job (trade-rival, equal antagonism to both twins), Mouser (GC / final boss), Facility Sub-Managers (Koopalings × Mega Man hybrid). Amended per ADR 0004. No Nintendo asset ripping. Music, level geometry, enemy designs all original.
- [0003 — Ragdoll physics as M2 differentiator (not M1)](0003-ragdoll-physics-as-m2-differentiator.md) — basic platformer ships first; ragdoll-limb reactions land in M2 polish window. Player controls character normally; limbs react to physics during impacts / falls / deaths.
- [0004 — Twins + male-rescuee pivot from the original bros framing](0004-twins-pivot.md) — pivot from brothers to boy+girl twins; gender-flip the love-interest archetype (The Boy replaces The Girl); peer-protagonist discipline; gender enters narrative only as Mario-rescuee-trope inversion. Repo rename bros → twins.
- [0005 — The Royals: Armenian / Lusignian heritage and twin names](0005-the-royals-armenian-lusignian-heritage.md) — Levon "Leo" Lusignian (brother) and Constantine "Constance / Conny" Lusignian (sister); Armenian heritage of the Lusignian line (Armenianized Lusignan dynasty that ruled Cilician Armenia); makes "The Royals" land three ways (craftsmen / clientele / actual-royal-lineage); Glendale jokes ground the modern register; palette/gameplay/peer-discipline unchanged.
- [0006 — The Lusignian extended-family network as world-design](0006-lusignian-extended-family-network-world-design.md) — entire SPT world is one Lusignian extended-family network; Uncle Mouser (final boss is family by blood, left the family AND raised his own kids into his corporate machine), Sub-Managers are Mouser's children = first cousins to the twins (childhood relationships now playing out as facility boss-fights), every NPC is a cousin, The Boy is Lusignian-by-marriage in implied future-state; replaces Mario's generic-NPC pattern with structural family-network recognition-comedy; final boss carries Pixar-level multi-generational family-betrayal weight; distinctiveness from Mario at the world-shape level, not just the roster level.
