# cyrius-super-plumber-twins

> *Super Plumber Twins* — 2.5D platformer homage with **The Royals** (Royal Blue + Purple — boy + girl twins). Cyrius game library's platformer genre slot.
> A **LIGHT\*OCEAN\*STUDIOS** production.

---

## What this is

A 2.5D platformer in the tradition of *Super Mario Bros.* (Nintendo, 1985), reimplemented from observation in Cyrius. Stars **The Royals** — two human-proportioned plumber twins, boy and girl, in Royal Blue and Purple.

**The premise**: The Royals work for the Castle. They're called Royals because their standard of work earned them the royal appointment, AND because their literal job is plumbing for royalty. Double meaning, earned both ways.

**The narrative inversion — part one**: *Super Plumber Twins* flips Mario's "outsider-storms-castle-to-save-princess" framing into **"insiders-maintain-the-castle-infrastructure."** The Royals ARE the plumbing staff. Levels are real castle emergencies — sewers backing up, moat drainage during a siege, royal bath overflow during a state visit, kitchen water failing during a banquet, dungeon flooding, aqueduct breaks. Enemies are pests infesting the castle plumbing (giant rats, sewer critters, displaced dungeon denizens) and occasional rival-kingdom sabotage-plumbers sent to undermine the king's infrastructure. No princess kidnapping needed — the work itself has real stakes, and the Royals are the essential staff nobody notices until the pipes burst.

**The narrative inversion — part two**: the love-interest archetype is **gender-flipped**. One of The Royals (the girl-twin) has a crush on **the Boy** — a castle jester/scribe who is deliberately *not* a prince. SMB's single most iconic trope — male hero rescues princess — is structurally inverted: the female co-protagonist is a full heroic peer, and the rescuee-register character is a boy. The Boy has his own work on screen (jester/scribe dual-role, historically accurate for medieval court staff who held multiple support functions) — he is not a quest objective, he is a person with his own job whose smile one of the Royals wants to see.

**Peer-protagonist discipline**: the twins are treated identically in gameplay and by every other character. No gender-specific skills, stats, treatment, or antagonism. Cousin Job is antagonistic to both identically. The only place gender enters the narrative is as the deliberate Mario-rescuee-trope inversion above; otherwise the twins are peer plumbers full-stop. Per ADR 0004.

Structurally impossible to confuse with Mario because the entire premise is different: *they're not coming from outside the castle; they ARE the castle's staff. They're a brother-and-sister plumber pair, not two brothers. The rescuee-archetype is a boy, not a princess. And the romance is texture; the plumbing is the game.*

## Character roster

- **The Royals** — the two plumber twins, boy and girl. Royal Blue and Purple (either twin gets either color; palette carries no gender-signal). Human-proportioned, not mascot-cartoon. Castle staff; their work is the game. Distinct personalities + body types so they read as individuals on their own merits. Peer protagonists — identical gameplay roles, identical treatment by all other characters. Their names are Levon "Leo" and Constantine "Constance" / "Conny" Lusignian ([ADR 0005](docs/adr/0005-the-royals-armenian-lusignian-heritage.md)).

- **The Boy** — supporting character; the girl-twin Royal's crush. **Jester/scribe dual-role** (historically accurate — medieval court staff commonly held combined duties, and the literate-entertainer pattern fits the castle setting). He has his own work on screen (scribing, performing) visible to the player. Not a prince, not waiting to be rescued, not a quest objective — a person with his own job whose smile one of The Royals wants to see. **He exists specifically to invert the Mario-princess-rescuee trope** (see ADR 0004). Character texture, not quest motivation; the castle plumbing emergencies motivate the game.

- **Cousin Job** — primary antagonist. The Royals' actual cousin — family-betrayal register; he could have been a Royal but went the other way. Wario-esque visual and tonal inspiration (greedy, crude, over-ambitious) with name, motivation, and relationship all independently distinct from Wario. **Core motivation: he's trying to prove he's the better plumber.** Not generic power/greed — working-class professional jealousy within the trade itself. He sabotages the castle's infrastructure to create emergencies The Royals can't solve cleanly, or undercuts them with shoddy-but-fast work, or undermines their reputation so his name rises. Equal antagonism toward both twins — no gendered dimension to his pickiness; he's a jerk to both because both are Royals and he resents them both. Layered name: *Job* (biblical suffering-testing irony for a villain), *job* (work — the cousin who wanted theirs), *jobber* (wrestling lowest-tier-opponent — matches the Wario register exactly).

  Quiet sovereignty subtext woven in: Cousin Job wins via sabotage and shortcuts (the VC-scaled-cheater register); The Royals win via doing the actual work well (the couch-founder-ships-real-artifacts register). The AGNOS philosophy built into the game's antagonist structure without ever naming it explicitly.

- **Mouser** — the final / biggest boss. Head of Facilities at the Castle / the GC. **Three-layer name**: (1) *mouse-catcher* — middle-manager who handles small problems while missing the big picture; (2) *Nintendo wink* — Mouser is a minor Mario 2 villain, phonetically parallel to Bowser; (3) *Disney wink* — "The Mouse" is Disney's industry nickname, and a greedy-corporate-boss-who-enables-bad-actors-and-takes-credit named *Mouser* is a quiet Disney-leadership-archetype jab. Layer 3 is an indirect slight at Disney's corporate practices delivered in *wink* register — not overt, there for those who see it. Same naming standard as the rest of the project (BECANDO / BE-CAN-DO, OWL / Observant Watcher of Lines, Cousin Job's three puns). Middle-manager archetype: micromanaging, budget-slashing, glory-stealing, bureaucratic. Takes credit when things work, blames The Royals when they don't. **Hires Cousin Job behind The Royals' backs** because Cousin Job is cheaper — creates the antagonist pipeline: Mouser's cost-cutting enables Cousin Job's sabotage enables the castle emergencies The Royals clean up without credit. The final boss is corporate politics, not a fantasy monster. That's a working-class-platformer narrative shape no Mario-era title touched. "Boss fight" navigates budget-denials, scope-change memos, emergency meetings, layoff threats — expressed through platformer mechanics the same way regular levels are.

- **The Facility Sub-Managers** — *Mouser's "kids."* Koopalings × Mega Man Robot Masters design hybrid: each sub-manager owns an administrative domain (a castle facility), each with thematic gameplay matching their domain, each a petty middle-manager fiefdom-holder. Beat each one to resolve that facility's crisis and advance toward Mouser. Mario's Koopalings own *castles*; Mega Man's Robot Masters own *elemental zones*; SPT's sub-managers own **administrative domains** — fresher + more grounded because it's how real middle management actually works. Each is individually silly / petty in their territorial fiefdom. **Facilities to think about** (names TBD, placeholders here): Boiler Boss / kitchen-water-and-steam; Sewage Overseer / sewer-and-drainage; Bath Manager / royal-baths-and-flooding; Aqueduct Director / high-altitude-balance-and-water-redirection; Dungeon Ops / flooding-in-the-dungeons; Moat Keeper / moat-drainage-and-siege-defense; Laundry Captain / steam-and-slippery; Banquet-Hall Supervisor / kitchen-backflow-during-state-events. ~6–8 worlds corresponding to facilities; each level / world = that sub-manager's fiefdom.

**Four-tier antagonist hierarchy** grounded in real plumber working life:
1. **Minor mobs** (pests infesting castle plumbing — rats, roaches, sewer critters)
2. **Rival** (Cousin Job — trade-jealousy, sabotage-for-hire, appears across multiple facility worlds as the connecting sabotage-agent)
3. **Facility Sub-Managers** (Mouser's kids — each owns an administrative domain; ~6–8 of them, one per castle facility world)
4. **Final / biggest boss** (Mouser — corporate politics, enabled-the-whole-pipeline)

Every tier is an antagonist a working plumber would actually recognize. That grounding is what makes the comedy land AND what makes SPT structurally distinct from every princess-kidnapping platformer in history.

Rounds out the Cyrius game library with the platformer genre:

| Title | Genre | Homage |
|-------|-------|--------|
| cyrius-doom | FPS | id Software (1993) |
| cyrius-brynns-tale | story game with time-rewind | none: original (began as cyrius-braid, a homage to Blow, 2008) |
| cyrius-bb | arcade | Atari / Bushnell (1976) |
| cyrius-nba-jam | sports | Midway / Turmell (1993) |
| cyrius-stellar-swarm | arcade fixed-shooter | Namco (1981) |
| cyrius-sunset-drive | arcade racer | Sega / Yu Suzuki (1986) |
| encom-hits | retro arcade collection | TRON / ENCOM |
| **cyrius-super-plumber-twins** | **platformer** | **Nintendo / Miyamoto (1985)** |

## Creative direction

- **2.5D visual treatment** — consistent with the Cyrius game-library house style (parallax depth, painted-background energy). NOT full 3D; NOT NES-pixel-for-pixel.
- **Human-proportioned characters, not mascot-cartoon** — stylized illustration, expressive faces, real plumber signifiers (overalls, work boots, tool belts) without Mario likeness.
- **The Royals**: boy + girl twins, **Royal/midnight Blue + Purple palette** (explicitly NOT red-and-green). Distinct body types + personalities so each twin reads as an individual on their own merits. Color-to-twin mapping is design-pass choice, not gender-mapped. *"Plumber Royalty"* — working-class who carry dignity in their own domain. That's the tonal register.
- **The Boy**: jester/scribe dual-role with **two distinct outfits** — everyday **scribe attire in forest green** (the outfit he's in during castle work, visible to the player in the background of most castle scenes, holding inkwell / scroll / quill), and **jester attire** (motley / jester-cap, worn during performances). The two outfits let the player read which role he's in at a glance. Green palette distinct from The Royals' Royal Blue + Purple — reads on-screen without competing. His work is visible to the player in the background of castle scenes in both attires.
- **Ragdoll physics as M2 differentiator** (not M1) — basic platformer ships first; ragdoll-limb reactions on impacts / falls / deaths add in the polish window. Pattern: player controls character normally; limbs react physically during events. Reference register: Trials HD death animations, LittleBigPlanet impacts. NOT per-limb control (that's Octodad territory, different game).

## What this isn't

- **Not a direct Mario port.** Original source + assets aren't public; this is structural fidelity to documented platformer mechanics, not byte-equivalence.
- **Not using Nintendo assets.** All character designs, music, level geometry, enemy types are original per ADR 0002. Distinctiveness bar is stricter than the other retro ports because Nintendo is the most aggressive IP-enforcer in gaming history — even accidental similarity is a risk we don't take.
- **Not a brothers-plus-princess structure.** The twin-boy-girl protagonist pair and the male-rescuee love-interest are deliberate inversions of Mario's iconic roster shape. Nintendo never did boy+girl sibling co-leads in the mainline Mario universe, and never flipped the rescuee gender. Per ADR 0004, these inversions strengthen the Nintendo-distinctiveness posture, not weaken it.
- **Not the Octodad / Human Fall Flat register** — ragdoll is secondary (reacts to physics), not primary (per-limb control). Tight platformer controls are the primary input; ragdoll is the visual+kinetic delight on top.
- **Not NES 8-bit aesthetic.** The Cyrius game library does 2.5D painted-depth; SPT fits that register, not the retro-pixel-art one.

## Dependencies

The plan. The scaffold uses none of these yet. All are first-party. `kiran` is still a Rust crate and has to be ported to Cyrius before the game can use it. The others are Cyrius libraries; `mabda`, `sankoch` and `sigil` come with the Cyrius toolchain.

| Subsystem | Purpose |
|-----------|---------|
| [mabda](https://github.com/MacCracken/mabda) | GPU rendering (2.5D parallax + sprite composition) |
| [kiran](https://github.com/MacCracken/kiran) | Game engine (ECS, scene hierarchy, input) |
| [impetus](https://github.com/MacCracken/impetus) | Physics (rigid-body + joint constraints for ragdoll) |
| [shravan](https://github.com/MacCracken/shravan) | Audio (SFX + music, all original) |
| [hisab](https://github.com/MacCracken/hisab) | Vector / transform math |
| [sankoch](https://github.com/MacCracken/sankoch) | Save-file / progress compression |
| [sigil](https://github.com/MacCracken/sigil) | Save-file integrity hash |

No C. No FFI.

**Port-feedback note**: impetus 2.1.0 has joint constraints, revolute joints with limits and motors among them (in its 2D profile). Ragdoll limb physics may still surface features that it doesn't have yet. That port-feedback is how Cyrius crates mature — expected and productive.

## Build

```sh
cyrius deps
cyrius build src/main.cyr build/cyrius-super-plumber-twins
cyrius test
```

## Status

**0.1.0 — scaffold.** There is no game yet: the program prints one line. Nothing has been tagged or released; the [roadmap](docs/development/roadmap.md) has the milestones. Decided so far: ADR 0001 (homage-from-observation, Nintendo-stricter-distinctiveness) + ADR 0002 (character roster: twins + The Boy + Cousin Job + Mouser + Facility Sub-Managers; Royal Blue + Purple palette; original-assets-only) + ADR 0003 (ragdoll as M2 not M1) + ADR 0004 (twins + male-rescuee pivot from the original bros framing) + ADR 0005 (the twins' names and heritage) + ADR 0006 (the extended family as world design). Actual implementation deferred to when time permits — same posture as cyrius-brynns-tale and other late-line games in the library.

## License

GPL-3.0-only.

---

*Part of [AGNOS](https://github.com/MacCracken/agnosticos). See also: [cyrius-doom](https://github.com/MacCracken/cyrius-doom), [cyrius-brynns-tale](https://github.com/MacCracken/cyrius-brynns-tale), [cyrius-bb](https://github.com/MacCracken/cyrius-bb), [cyrius-nba-jam](https://github.com/MacCracken/cyrius-nba-jam), [cyrius-stellar-swarm](https://github.com/MacCracken/cyrius-stellar-swarm), [cyrius-sunset-drive](https://github.com/MacCracken/cyrius-sunset-drive), [encom-hits](https://github.com/MacCracken/encom-hits).*
