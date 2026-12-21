# TB - Mantle

## Overview

This brief covers the one mantle in [M3 - Nessa Moves and Speaks](../milestones/M3-nessa-moves-and-speaks.md)
([#50](https://github.com/Aridecan/mgaPub/issues/50)): she climbs onto a ledge in the **low mantle** band
(120-150 cm, [TB - Parkour Metrics](TB-parkour-metrics.md)), and her hand lands on the edge.

Its real purpose is to find out whether Epic's Motion Warping works on our movement plugin (GMC). All the
climbing in M4 depends on the answer.

> Status 2026-12-21: **done** (CL 363). Motion Warping works on GMC. In packaged build 0.1.0-cxm3.133 she climbs
> the 120, 135 and 150 cm gym boxes and refuses 110 and 160.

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

1. The jump input calls `TryMantle` on `UAridGGmcMovementComponent`. It runs the ledge finder, sets the three
   warp targets and switches to the mantling mode. It returns false when there is nothing to climb.
2. GMC plays the montage and reads its root motion. An override of `PreProcessRootMotion` hands that motion to
   Motion Warping through `UAridGMotionWarpingAdapter`.
3. The capsule makes the warped move at once, in the same update, with no gravity and no input. GMC is left
   with a velocity of zero.
4. She goes back to walking when the montage starts to blend out (1.75 s), or from 1.42 s if the player is
   holding a direction. If something else takes over the montage, GMC's normal update decides whether she
   stands or falls.

### The clip

`M_Neutral_Traversal_Mantle_1_0_stand_F_Lfoot`, from Epic's Game Animation Sample (chosen by Peter,
2026-12-20). Epic uses it for ledges up to 150 cm. Measured on Epic's mannequin; multiply distances by
0.941 for Nessa:

| Time | What happens |
|---|---|
| 0.27 s | **Left** hand plants on the edge, about 105 cm up. The right hand never touches it |
| 0.43 s | Left foot leaves the ground and the root starts to rise |
| 0.70 s | Root reaches the top: 100 cm up, about level with the edge |
| 0.70 - 1.37 s | Root moves about 56 cm forward onto the ledge |
| 1.42 s | Epic lets movement blend back in. The clip is 2.0 s long |

**Retargeted 2026-12-20** to `Mantle_Low_Stand_FB` (`FemaleBase/Anim/Traversal`) through `RTG_UEFN_To_FemaleBase`. The source pose was matched to Nessa's: arms within 0.5 degrees, and every finger segment matched by `tools/ue/match_retarget_fingers.py` in the meta repo. On her skeleton the clip climbs 102 cm and moves 121 cm forward. Her left hand sits about 5 cm higher than the mannequin's and slides 6 cm while planted; the hand IK below removes both.

The hand plants while she still stands on the ground, so warping the height that early would lift her off
her feet by 25 - 55 cm. Instead:

1. **0.14 - 0.36 s:** warp distance and facing only, not height.
2. **0.27 - 0.70 s:** hand IK holds her left hand on the real edge.
3. **0.36 - 0.70 s:** warp the height, while the clip is lifting her anyway.
4. **0.70 - 1.37 s:** warp the forward move to the standing point, or she overshoots a 40 cm deep ledge.

### Traps

- **GMC applies root motion one frame late, as a velocity.** Motion Warping works out what is left from where
  she is now, so it can't live with that. The mantle moves the capsule itself, in the same update.
- **GMC pushes the capsule out of anything it overlaps** on every floor check, and she has to pass through the
  corner of the ledge. `ShouldDoFloorUpdateAdjust` returns false while mantling.
- **Below 20 fps GMC slows her down** (`MaxMoveDeltaTime`), but the mesh still plays the montage in real time.
  After one hitch her body would stay ahead of her capsule. The mantle keeps the two together.
- **GMC holds her about 2 cm off the floor.** The targets include that gap, or she pops up at the end.
- **GMC ignores vertical root motion by default.** Turn *Ignore Root Motion Z* off in the montage's GMC
  metadata.
- **Root motion stops during blend-out by default.** The climb has to be finished before blend-out starts.
- **GMC picks walking or falling every frame.** `UpdateMovementModeDynamic` must return true while mantling,
  or it overrides the mode.
- **Her mesh is scaled to 0.941**, which scales the clip's movement too. Epic's own adapter then stops short
  of each target (3.5 cm at 10 fps). Ours scales the clip first, and lands exactly.
- `ABP_FemaleBase` can stay on *Ignore Root Motion*. It needs a full-body montage slot.

## Who does what

| Peter | Claude |
|---|---|
| Download the Game Animation Sample as a separate project | Ledge finder and its tests |
| Retarget one mantle clip to `FemaleBase` | Mantling mode, warp adapter |
| Montage with warp windows, body slot and left-hand IK in `ABP_FemaleBase` | Enable `MotionWarping` in `OGMMGA.uproject` (approved 2026-12-20, done 2026-12-21) |
| Jump input in `BP_NessaPawn` | Instructions for the editor steps |

## Editor steps

**1. Warp windows**, in `AM_Mantle_Low_Stand_FB`. Add three *Motion Warping* notify states. Each one uses the
*Skew Warp* modifier with *Warp Translation* and *Warp Rotation* on:

| Start | End | Warp Target Name | Ignore Z Axis |
|---|---|---|---|
| 0.14 | 0.36 | `MantleApproach` | on |
| 0.36 | 0.70 | `MantleTop` | **off** |
| 0.70 | 1.37 | `MantleStand` | **off** |

**2. `ABP_FemaleBase`.** The montage uses `DefaultSlot`. Put a *Slot 'DefaultSlot'* node just before the
`Face` slot, so a spoken line and blinks still work while she climbs (the two slots are in different groups, so
neither stops the other). Between the two slots, add a *Two Bone IK*:

| Setting | Value |
|---|---|
| IK Bone | `hand_l` |
| Effector Location Space | **World Space** (the default is Component Space, which sends the hand far off) |
| Effector Location | an Anim Blueprint variable, see below |
| Joint Target Location Space | Bone Space, target `lowerarm_l`, location 0, 0, 0 |
| Alpha | an Anim Blueprint variable, see below |

Don't read the movement component from the anim graph. The graph runs once at spawn before the event graph has set
`MoveCmp`, which gives an *Accessed None* error. Copy `MantleHandLocation` and `MantleHandWeight` to two variables
at the end of the event graph's update, next to *Stride Scale*, and use those.

**3. `BP_NessaPawn`.** On the movement component, set *Mantle Montage* to `AM_Mantle_Low_Stand_FB`. In the jump
input, call *Try Mantle* first and branch on it: true does nothing, false carries on to the jump that is there now.

`AridG.Movement.MantleInGame` uses the montage's own windows once they exist, so run it again after step 1.
To see why she didn't climb, use the console: `log LogAridGMovement verbose`.

If the hand is off the edge, change *Mantle Clip* on the movement component. The offsets are in there and need no
code. **Her wrist goes 4 cm past the edge, onto the top** (*Hand Back* -4, chosen by Peter 2026-12-21). The clip has
it 4.4 cm outside the edge, but on a real box that bends her wrist to 100-145 degrees as she leans over it. Much
further in than -6 and her forearm sinks into the box.

## Done when

- [x] Ledge finder tests pass (`AridG.Movement.LedgeFinder`, 2026-12-20, CL 363).
- [x] The warp lands exactly at 10 to 120 fps and at an uneven rate (`AridG.Movement.MantleWarp`, 2026-12-21).
- [x] `BP_NessaPawn` climbs 120 and 150 cm boxes and refuses 110 and 160 in a test world, at 10, 30 and 60 fps
      and with 0.3 s hitches (`AridG.Movement.MantleInGame`, 2026-12-21).
- [x] She climbs the gym boxes with her left hand on the edge (135 and 150 cm, 2026-12-21).
- [x] The 110 and 160 cm boxes are refused (build 133, 2026-12-21).
- [x] It holds up at a low and an uneven frame rate (`MantleInGame`: 10 to 60 fps and 0.3 s hitches).
- [x] It works in a packaged build (build 133, 2026-12-21).
