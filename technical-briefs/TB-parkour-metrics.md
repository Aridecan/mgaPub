# TB - Parkour Metrics

## Overview

This brief fixes the **world measurements for parkour**: the heights, gaps, drops and surface sizes that buildings and obstacles are built to. The parkour *moves* are CoreX-M3 work (see [M3 candidates](../milestones/M3-candidates.md), Motion Matching and traversal). The *measurements* come first, because the dependency runs from moves to geometry. If every building placed from now on uses these numbers, the city is parkour-legal before the moves exist, and the M3 moves are tuned against geometry that already agrees with them.

> Status: **DRAFT numbers, 2026-12-02.** Derived from body proportions, not yet tested. They become authoritative once the grey-box gym (below) has been walked with GMC and, later, with the M3 moves. Change a number here first, then in the world.

**Where it sits:** M3 prep, beside CoreX-M2 WS4 (the megablock bake). It does not touch the cook, CI or GMC. The NE megablock block plan (`mgaPriv/world/ne-megablock-block-plan.md`) uses these bands.

---

## Decisions

| # | Decision | Rejected |
|---|----------|----------|
| D1 | **Measurements before moves.** Fix the numbers and a test gym now; build the moves in M3. | Building the moves now (M2 scope creep, and moves tuned to whatever boxes exist). |
| D2 | **One fixed set of world measurements, sized for the shortest playable character**: Nessa, 160 cm. Every playable body can do every obstacle; taller bodies do them more easily. | Sizing for Meghan (170 cm), which leaves Nessa failing top-of-band obstacles. Reach as a skill stat (needs the skill system before anything is testable). |
| D3 | **Skill gates moves, not reach.** The low bands are open to everyone; wall-kick and climbing need Parkour (or Athletics for climbing), per the [traversal GDD](../gdd/traversal.md). | Gating every band by skill (blocks basic navigation). |
| D4 | **Dead zones between bands.** Nothing is built in the 10 cm between bands. | Continuous ranges (obstacles on a band boundary make move detection flicker between two moves). |
| D5 | **Blockers block by height**, with nothing to climb. No invisible walls. | Invisible collision (the player can see a route and is refused it). |

---

## Body basis (Nessa, 160 cm)

Approximate, from standard proportions. The gym measures the real values.

| Measure | Value |
|---|---|
| Height | 160 cm |
| Hip (greater trochanter) | ~80 cm |
| Standing reach, arm up | ~205 cm |
| Jump reach | ~245 cm (GMC jump height still to be measured in the gym) |
| Capsule | radius per BP_NessaPawn, half-height 80 |

### Gym results, run 1 (2026-12-03, Peter, GMC walk/jog/jump only)

Built in `TestLevel` (colour per band, `MI_Gym_*` in `/Game/MGA/Maps/Gym`, labels in the `Gym Labels` folder). Movement settings at the time (`BPC_NessaMovement`): `MaxDesiredSpeed` 800, `MaxStepUpHeight` 50 (GMC default), `MaxStepDownHeight` 50, `WalkableFloorAngle` 45. No sprint: `IA_Sprint` is mapped in `IMC_OnFoot` but not bound on the pawn.

| Test | Result | Consequence |
|---|---|---|
| Stairs 15 / 30 / 45 cm risers | Walk up | Pass |
| Step-up | The 50 cm box walks up | GMC's default step-up (50) is above the Step band (<= 45). Set `MaxStepUpHeight` to 45, so 50 cm stays the first vault height |
| Jump, feet onto box | 70 and 90 yes, 110 no | Feet clear somewhere in 90 - 110 cm. Plain jumping covers most of the Vault band; everything from 110 up needs the M3 moves, as the bands assume |
| Ramps, ~20 degrees | Walkable | Pass |
| Gaps, running at full stick | 100 cm crossed **without jumping** (falls briefly, plays the land animation, step-up catches the far edge); every gap up to 350 cm cleared **with** a jump | Not a valid measurement yet: 800 cm/s is sprint speed, not a jog. Re-run once jog and sprint speeds are set |
| Drop tower, 2 - 6 m | Landings look correct | No fall damage exists yet |
| Blockers: 400 cm wall; 330 cm roof from the ground and from the 120 cm dumpster | Not reachable | Pass |

### Gym results, run 2 (2026-12-03, Peter)

Settings changed to an **average untrained 160 cm woman** (Peter: raise them later as Running and the other skills progress), P4 CL 206: walk 200 -> **135**, full-stick run 800 -> **330**, `MaxStepUpHeight` 50 -> **45**, `JumpVelocity` 450 -> **250** (about 32 cm of rise). Realistic sprint for later: about 600 (`IA_Sprint` still unbound).

**Open (Peter, 2026-12-06): the jump is a fixed standing jump.** `BPC_NessaMovement` applies the same `JumpVelocity` (250, about 32 cm of rise) whatever her speed, so a running jump rises no higher than a standing one. A real running jump gets more height (and reach) from the approach speed. Later: scale the vertical impulse with ground speed (or add a separate running-jump velocity), then re-measure the jump-height and jump-gap rows of the gym. Confirmed in the one-block bake test: she cannot jump the 1 m roof parapets, which is right for a standing jump.

| Test | Result | Consequence |
|---|---|---|
| Stairs 15 / 30 cm | Walk up | Pass |
| Stairs 45 cm | First step needs a jump, the rest walk | Gym error, not a GMC one: that staircase sat 0.5 cm above the floor surface (floor top is z -0.5), so its first step was 45.5 cm. Both staircases lowered 0.5 cm; **45 cm steps then walk up, confirmed in PIE**. Lesson: **build to the floor surface, and keep step heights a little under the limit** |
| 50 cm box | Cannot walk up | Pass: 50 is now the first vault height |
| Gaps at run speed | 250 cm cleared, 300 cm not (5 tries) | Longer than flat-ground physics (about 0.5 s in the air at 330 = ~165 cm) because **step-up catches the far edge while falling**: she can land up to 45 cm below the platform top and still step onto it, which adds air time. That stands in for a hands-and-knees catch until the M3 ledge grab exists. Record as: **running jump ~250 cm at run speed, step-up assisted** |
| Run animation | Does not kick in | `BS_Locomotion` puts Walk at 100 and Jog at 800 on a 0 - 800 axis, so at 330 the blend is mostly walk. Move the samples to the new speeds |

---

## Height bands

| Band | Height | Move | Who | Typical objects |
|---|---|---|---|---|
| Step | <= 45 cm | Walk up, no animation | Everyone | Kerbs, steps, low planters |
| Vault | 50 - 110 cm | Vault / hurdle | Everyone | Railings, low walls, car hoods, benches |
| Low mantle | 120 - 150 cm | Mantle | Everyone | Dumpsters, loading docks, crates |
| High mantle | 160 - 230 cm | Jump, grab, pull-up | Everyone | Garden walls, container tops, low roofs |
| Wall-kick | 240 - 330 cm | Run up the wall to a grab | Parkour skill | Alley walls, single-storey roofs |
| Climb only | >= 340 cm | Climb on climb features only | Parkour or Athletics | Pipes, ladders, fire escapes, chain-link |

**Dead zones (D4):** 46 - 49, 111 - 119, 151 - 159, 231 - 239, 331 - 339 cm. Nothing walkable-topped is built at these heights.

**Chain-link fences:** 180 - 230 cm, crossed by a climb-over move, not a vault. Above 230 cm a fence is a blocker unless something climbable stands next to it.

**Deliberate blockers:** >= 340 cm with no climb feature within reach. The fence-plus-dumpster combination (a dumpster next to a fence turns a blocker into a route) is the main tool for "block here, shortcut there".

---

## Gaps and drops

| Measure | Value | Note |
|---|---|---|
| Standing jump gap | <= 150 cm | Edge to edge, level |
| Running jump gap | <= 300 cm | Edge to edge, level; less when jumping up |
| Wall-kick slot | 150 - 250 cm | Two parallel walls; a deliberate slot between buildings, separate from the 4 - 6 m service alleys in the road doc |
| Drop, no damage | <= 3 m | |
| Drop with roll | <= 5 m | Roll-to-recover; damage if no roll |
| Drop, damaging | > 5 m | Fall-damage formula is open in [CB - Traversal](../creative-briefs/CB-traversal.md) |

---

## Surfaces

| Measure | Value |
|---|---|
| Landing ledge depth | >= 40 cm |
| Hang lip (grab edge) | >= 5 cm deep, <= 15 cm thick for a hand grip |
| Beam / pipe walk width | >= 15 cm |
| Climb-feature spacing (pipe brackets, ladder rungs) | 25 - 35 cm |
| Climb feature to wall | 10 - 25 cm clear (hands fit behind) |

---

## Grey-box gym

A test level Peter builds in UE. It is walkable and jumpable with GMC today, it is where the real jump height gets measured, and it is where the M3 moves are tuned.

- **One row per height band**, with a box at the band's minimum and maximum, each labelled with its height in cm.
- **Dead-zone boxes**: one in each dead zone, labelled as such, to watch detection behave.
- **Gap row**: level gaps at 100, 150, 200, 250, 300 and 350 cm.
- **Drop tower**: ledges at 2, 3, 4, 5 and 6 m.
- **Chains**: dumpster (low mantle) -> wall (high mantle) -> roof; and a fence with and without a dumpster next to it.
- **A chain-link fence** at 180 and 230 cm.
- **A wall-kick slot** at 150, 200 and 250 cm.

Grey materials with a grid texture so heights read at a glance. Lives under `/Game/MGA/Maps/Test/` (exact name when built).

**Done when:** the gym exists, Nessa's GMC jump height is measured and written into the body basis above, and every band in this brief is either confirmed or corrected from the gym.

---

## Other bodies: NPC traversal profiles

**Added 2026-12-03 (Peter).** Enemies and other NPCs traverse too ([CB - Enemy AI](../creative-briefs/CB-enemy-ai.md): chase replay, skill-gated NavLinks), and their bodies range far wider than the players'. **Capability = body x skill.** The world bands above stay player-sized (D2); each NPC archetype carries a **traversal profile** that is read against the same geometry. First pass, to be designed with enemy AI:

| Body | Height | Scale `s` (vs 160 cm) | High-mantle reach (230 x `s`) |
|---|---|---|---|
| ROH female / male | 145 / 152 cm | 0.91 / 0.95 | ~209 / ~219 cm |
| Normal female / male | ~165 / 179 cm | 1.03 / 1.12 | ~237 / ~257 cm |
| Heavy Worlder female / male | 195 / 210 cm | 1.22 / 1.31 | ~280 / ~301 cm |

A profile has three parts:

- **Reach** scales with `s`: the reach-limited bands (mantle, grab, wall-kick, jump gaps) scale by height. A Heavy Worlder steps over what Nessa must vault (a 105 cm railing is about his hip height) and mantles what she must wall-kick.
- **Clearance**: shoulder width and crouch/crawl height. Narrow gaps between buildings, crawl spaces, vents and tight wall-kick slots exclude big bodies. In UE this is a separate **NavMesh supported agent** (radius/height) per body class, so those routes drop out of their navigation automatically.
- **Load**: mass class against surfaces that carry a load limit (old fire escapes, corrugated or derelict roofs, skylights, rotten scaffolding). Light bodies cross them; heavy ones fall through or refuse them.

**Escape routes by body (the design use).** Every pursuer type should have routes it cannot follow, beyond the skill check:
- **Against Heavy Worlders**: narrow slots, crawl spaces, load-limited surfaces.
- **Against ROH**: top-of-band heights (210 - 230 cm) that Nessa mantles and they cannot reach.
- **Against Normals**: skill-gated moves (the existing CB design).

Hero routes in the block plan should name which pursuer types they shake.

**Implementation leaning (to prototype with enemy AI):** NavLinks carry the obstacle's **measured values** (height, gap, clearance, load), not a band label. Each profile evaluates them (reach x `s`, clearance, load, plus skill), so one link serves every body. Agent classes handle clearance; a query filter per profile handles the rest.

---

## Open items

- Confirm the band numbers in the gym (D2 basis is estimated).
- How the M3 move detection reads geometry: trace-based (GASP pattern) is the assumption; whether surfaces also carry tags (climbable, no-mantle) is decided with the moves.
- Slopes: maximum walkable angle and the slide threshold, with GMC's floor settings.
- Wall-run (horizontal) is not in the traversal GDD; add it there first if wanted.
- Fall-damage formula (CB - Traversal open item).
