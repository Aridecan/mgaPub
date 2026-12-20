# TB - Mantle

## Overview

This brief covers the one mantle in [M3 - Nessa Moves and Speaks](../milestones/M3-nessa-moves-and-speaks.md)
([#50](https://github.com/Aridecan/mgaPub/issues/50)): she climbs onto a ledge in the **low mantle** band
(120-150 cm, [TB - Parkour Metrics](TB-parkour-metrics.md)), and her hands land on the edge.

Its real purpose is to find out whether Epic's Motion Warping works on our movement plugin (GMC). All the
climbing in M4 depends on the answer.

> Status 2026-12-20: **design approved by Peter; ledge finder written and tested.** The rest is based on
> reading the source and hasn't run in game.

## Decisions

1. **Jump is the trigger.** Pressing jump on the ground, standing and facing a valid ledge, mantles.
   With no valid ledge she jumps as normal.
2. **Epic's Motion Warping does the warping**, through a small adapter for GMC. No warp of our own.
3. **Mantling is its own movement mode**, so GMC can't hold her to the floor or make her fall.
4. **Only checked ledges.** Everything is tested before the climb starts, so it never starts and then fails.
5. **Built on UE 5.8.4.** The 5.9 upgrade moves to after the 2026-12-28 weekly build. This replaces the
   2026-12-18 note that put the mantle after the upgrade.

**Out of scope:** high mantles, vaults, hanging, and mantling from a jump or a crouch.

## Finding the ledge

`FAridGLedgeFinder` (C++, no state) answers "is there a ledge here, and where?" It rejects a ledge unless:

| Check | Rule |
|---|---|
| Wall | Something solid within reach in front of her. Other characters don't count |
| Height | 120-150 cm above her feet, plus or minus 4 cm. GMC holds her about 2 cm off the floor, so a 150 cm box can measure 148. The dead zones (111-119, 151-159) keep other boxes out of range |
| Facing | Within 45 degrees of straight at the wall |
| Top | Walkable, and level for at least 40 cm back from the edge |
| Room | Her standing capsule fits all the way: up from where she is, then over the edge to where she will stand |

It returns the point on the edge, the wall's direction and where she will stand, or the reason it said no.

## The climb

1. On jump, `UAridGGmcMovementComponent` runs the ledge finder. On success it sets the warp targets
   (edge and standing point), switches to the mantling mode and plays the montage through GMC.
2. GMC reads the clip's root motion from the montage asset. An override of `PreProcessRootMotion` hands it
   to Motion Warping **before** it is converted to world space.
3. The mantling mode moves the capsule by that distance, with no gravity and no input.
4. When the montage ends she returns to walking. If it is interrupted, GMC's normal update takes over
   and she stands or falls, whichever fits.

### Traps

- **GMC applies root motion one frame late, as a velocity.** With an uneven frame rate the distance comes
  out wrong. The mantling mode carries over the exact distance instead.
- **GMC ignores vertical root motion by default.** Turn *Ignore Root Motion Z* off in the montage's GMC
  metadata.
- **Root motion stops during blend-out by default.** The climb has to be finished before blend-out starts.
- **GMC picks walking or falling every frame.** `UpdateMovementModeDynamic` must return true while mantling,
  or it overrides the mode.
- **Her mesh is scaled to 0.941**, which scales the clip's movement too. The warp has to make up the
  difference.
- `ABP_FemaleBase` can stay on *Ignore Root Motion*. It needs a full-body montage slot.

## Who does what

| Peter | Claude |
|---|---|
| Download the Game Animation Sample as a separate project | Ledge finder and its tests |
| Retarget one mantle clip to `FemaleBase` | Mantling mode, warp adapter |
| Montage with warp windows, body slot in `ABP_FemaleBase` | Enable `MotionWarping` in `OGMMGA.uproject` (approved 2026-12-20) |
| Jump input in `BP_NessaPawn` | Instructions for the editor steps |

Files shared with CL 340 and 342 are changed only after those are submitted (planned for 2026-12-21).

## Done when

- [x] Ledge finder tests pass (`AridG.Movement.LedgeFinder`, 2026-12-20, pending CL 354).
- [ ] She climbs the 120 and 150 cm gym boxes with her hands on the edge.
- [ ] The 110 and 160 cm boxes give a normal jump.
- [ ] It holds up at a low and an uneven frame rate.
- [ ] It works in a packaged build.
