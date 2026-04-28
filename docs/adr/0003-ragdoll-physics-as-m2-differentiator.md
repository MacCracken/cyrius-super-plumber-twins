# 0003 — Ragdoll physics as M2 differentiator (not M1)

**Status**: Accepted
**Date**: 2026-04-24

## Context

SPB's creative direction includes **ragdoll limb physics** as a visual / kinetic differentiator — characters have articulated, physics-responsive limbs that react during impacts, falls, and death animations. Reference register: *Trials HD* death animations, *LittleBigPlanet* impacts, *Human: Fall Flat*'s ragdoll-platformer tonality. Explicitly NOT the *Octodad / Surgeon Simulator* per-limb-control register — player controls the character normally; limbs react to physics during events.

Ragdoll physics is a real technical bet. It requires:

- Rigid-body dynamics for character core (already in impetus)
- **Joint constraints** for limb articulation (shoulder, elbow, hip, knee joints — impetus may or may not have these today)
- **Collision response** on articulated bodies during gameplay
- **Velocity preservation** so limbs keep momentum after impulses
- **Animation-to-ragdoll transitions** at impact moments (character animates normally until hit, then switches to ragdoll state)

Whether impetus supports all of this today or needs additions is an open question. This project will surface **port-feedback for impetus** — and that's productive, consistent with how the Cyrius crate ecosystem matures.

The decision facing SPB is **timing**: does ragdoll land in M1 (foundational loop) or M2 (polish)?

## Decision

**Ragdoll physics lands in M2, not M1.**

### M1 scope (no ragdoll)

- Ball-joint-free platformer physics: player character has a single rigid body with a collision shape, platform collisions, paddle-like controls, tight jumping feel.
- Static character sprites or simple animations for idle / walk / jump / fall.
- Enemy collision without ragdoll (enemies respond to stomps / hits with static defeat animations or despawn).
- Goal: basic playable loop that proves the platformer genre works on the Cyrius game stack. Jump, run, stomp, pipe-traverse, level-complete.

### M2 scope (ragdoll introduction)

- Articulated character bodies with joint constraints
- Ragdoll-state transitions on impact / fall / death
- Enemy ragdoll responses to stomps and environmental hits
- Playtesting pass on ragdoll-for-feel — the "does the physics reaction make the game more fun?" question
- Any required impetus improvements (joint constraint solver, articulated collision, etc.) land as impetus PRs during this milestone

### Why split M1 / M2 rather than bundle ragdoll into M1

- **Basic platformer is the proof.** Shipping an M1 demo that proves Cyrius runs a platformer is more valuable than shipping a later fuller demo that proves Cyrius runs a platformer with ragdoll. M1 is the genre-demonstration; M2 is the feel-differentiator.
- **Ragdoll tuning is iterative.** Physics-reaction-for-feel requires real playtesting, multiple passes, impulse-tuning, joint-stiffness-tuning, damping-tuning. Rushing that compresses the quality; giving it its own milestone protects the register.
- **Port-feedback to impetus needs a real target.** Once M1 is a stable base, any impetus additions for M2 are grounded in concrete demo requirements, not speculative future-proofing.
- **Schedule flexibility.** If ragdoll M2 takes 4 weeks vs. 2, M1 still shipped. Segmenting the milestone makes the project's visible-progress story resilient to ragdoll complexity surprises.

## Consequences

- **Positive**
  - M1 ships cleaner and faster — basic platformer on Cyrius game stack.
  - M2 ragdoll gets its own attention budget; tuning-for-feel isn't compressed against basic-mechanics-work.
  - impetus port-feedback lands with real requirements (grounded, not speculative).
  - Schedule flexibility — M1 delivery independent of ragdoll complexity.
- **Negative**
  - Early playtesting doesn't see the ragdoll delight; the game feels flatter in M1 than it will post-M2.
  - Marketing beats (trailers, screenshots) before M2 can't showcase ragdoll; the *"ooh physics"* delight is a later asset.
- **Neutral**
  - Enemy defeat animations in M1 are static / simple; those will likely be redone in M2 to use ragdoll-aware responses. Some M1 animation work is disposable, which is acceptable given the milestone separation.

## Alternatives considered

- **Ragdoll from M1** (all physics from day one). Rejected — compresses the M1 timeline by 2–3 weeks for a delight-layer that's better tuned in isolation.
- **Ragdoll as post-v1.0 feature** (ship 1.0 without ragdoll, add later). Rejected — ragdoll is a core part of SPB's differentiator from other 2.5D platformers AND from Mario; it should land before 1.0. Deferring it past 1.0 dilutes the "why play SPB instead of a retro platformer" answer.
- **Hybrid**: partial ragdoll in M1 (death-only) + full ragdoll in M2 (all impacts). Considered. Deferred to implementation — M2 may absorb some M1-feasible ragdoll scope naturally, but the M1 commitment stays basic-platformer-only so the M1 ship date is never contingent on ragdoll.
