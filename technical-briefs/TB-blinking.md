# TB - Blinking

## Overview

This brief covers how a character blinks in game. It answers "She blinks, talking or not" in
[M3 - Nessa Moves and Speaks](../milestones/M3-nessa-moves-and-speaks.md).

The face solve never closes the eyes: on Nessa's first line, both blink curves are zero from start to
end. So the game does all the blinking.

> Status 2026-12-21: **Done.** Peter approved the look in the editor on 2026-12-18 and in packaged build
> 0.1.0-cxm3.133. C++ is in P4 CL 360, the Blueprint parts in CL 359. Not yet checked by eye: two
> characters together, and a low frame rate in play.

## Decisions

1. **The game blinks, not the animations.** A component on the character decides when. Blinks are
   never baked into a spoken line.
2. **The component outputs one number**, the blink amount: 0 is open (or whatever the face animation is
   doing), 1 is fully closed.
3. **`ABP_FemaleBase` applies that number after the `Face` slot**, so it works on top of a spoken line.
   The body pose is untouched.
4. **As the lids close, widen and squint fade out.** They return as the lids open.

### Why widen and squint have to fade

Tested on Nessa's head in Blender (`Lesson70_baked`, 2026-12-18), with a full blink added on top:

- **Widen has to fade.** From 0.5 upwards it leaves the eye showing along the whole lid line.
- **Squint doesn't have to.** Even at 1 the lids close cleanly. It fades anyway, so every blink ends in
  the same closed shape.
- **Nessa's first line closes either way**, because its widen only reaches 0.29. The fade is there for
  stronger expressions, such as surprise.

### Why not the other options

| Option | Problem |
|---|---|
| Bake blinks into each line | No blinks when silent, and every replay blinks at the same moments |
| Set the morph targets straight from the component | Can't fade out the widen and squint that come from the animation |
| A custom animation node | Needs a new editor module for the same result |

## Parts

| Part | Job |
|---|---|
| `FAridGBlinkTimer` (C++ struct, OGMMGA module) | The timing only. Takes the time passed and whether she is speaking, and gives the blink amount. Needs no character, so it can be tested alone |
| `UAridGBlinkComponent` (C++, shown as "AridG Blink") | On the character. Holds the settings, runs the timer every frame and listens to the speech component |
| `UpdateBlink` function in `ABP_FemaleBase` | Finds the blink component and copies its number into `BlinkAmount` every frame |
| One Modify Curve node in `ABP_FemaleBase` | Applies `BlinkAmount` to the six eye curves |

### The component

| Member | Job |
|---|---|
| `GetBlinkAmount()` | The number the Anim Blueprint reads |
| `BlinkNow()` | Blinks at once, for a reaction. Does nothing if a blink is already under way |
| `SetBlinkingPaused(bool)` | Stops automatic blinks, for a stare or for an animation that moves the eyelids itself. A blink under way finishes first. `BlinkNow()` still works. Unpausing starts a fresh gap |

It finds `UAridGSpeechComponent` on the same character. A character without one blinks at the quiet rate.

### The Anim Blueprint node

The node sits between the `Face` slot and the output pose. It uses the **Blend** apply mode, with the
blink amount as its **Alpha**:

| Curve | Blends towards |
|---|---|
| `eyeBlinkLeft`, `eyeBlinkRight` | 1 |
| `eyeWideLeft`, `eyeWideRight` | 0 |
| `eyeSquintLeft`, `eyeSquintRight` | 0 |

At 0 the face animation passes through unchanged. At 1 the lids are exactly closed. Because this blends
rather than adds, an animation that already half-closes the eyes can't push the lids past closed.

## Timing

All of these are settings on the component, tuned by eye. They are starting values, not measurements.

| Setting | Starting value |
|---|---|
| Gap between blinks, quiet | Random, 2.5 to 6 s |
| Gap between blinks, talking | Random, 2 to 4.5 s |
| Closing | 0.08 s |
| Shut | 0.04 s |
| Opening | 0.16 s |
| Chance of a double blink | 1 in 8 |
| Pause inside a double blink | 0.1 s |
| Chance of a blink at the end of a line | 3 in 4 |
| Longest wait for that blink | 0.3 s |
| No end-of-line blink if she blinked within | 1.5 s |

Rules:

- **A gap runs from the end of one blink to the start of the next.** It is chosen when a blink ends,
  from the quiet or talking range as it applies at that moment. Starting a line doesn't change a gap
  already running, so a short line can pass without a blink.
- **The first blink** comes at a random time between 0 and the longest quiet gap. Each character has
  its own random numbers, so a group doesn't blink together.
- **A double blink** is one extra blink. It never leads to a third.
- **A line's end restarts the timer, with one blink there at most** (Peter, 2026-12-18: she sometimes
  seemed to double blink after a phrase). Either one blink follows within 0.3 s, never a double, or a
  fresh gap starts. The fresh gap is used when she blinked in the last 1.5 s or when chance says no blink.
  A blink already under way counts as the one blink. The blink is also skipped if another line has
  started, and nothing changes while blinking is paused.
- **At least one frame is fully closed.** If a slow frame would jump past the shut part of a blink,
  that frame shows the lids shut and the blink carries on from there.
- **It runs on game time**, so it stops when the game is paused and slows down in slow motion.

## Build notes

- A new component class needs a full editor build, with the editor closed.
- The C++ is in its own changelist (P4 CL 360). The Blueprint changes are in the voice line changelist
  (CL 359), because `ABP_FemaleBase` and `BP_NessaPawn` were already open there.

## Testing

| Where | Check |
|---|---|
| Blender, **before any code** | A full blink on Nessa's head, alone and from the widest and most squinted points of her line: no gap, no lid poking through, no eyeball showing. If the blink shape fails, fix the shape first |
| Automated test on the timer | Gaps stay in range; every blink has a fully closed frame at 60, 30 and 5 fps; a pause stops automatic blinks but not `BlinkNow()`; doubles never become triples; never two blinks close together at a line's end |
| Editor | Blinks while standing, walking, crouching and speaking, with no change to the body animation |
| Editor | Her mouth stays in sync when she blinks during a line |
| Editor | Two Nessas side by side don't blink together |
| Packaged build | She blinks, quiet and during her line. Done together with the voice line's packaged checks |

**Blender result, 2026-12-18: the blink shape passes, so the code can start.**

- With the fade applied, no eye shows from the front on any of her line's 75 frames, checked every
  0.6 mm. The widest, most squinted and most cheek-raised frames also pass from the sides, above and
  below.
- The blink alone leaves a speck of eye at the inner corners, about 1 mm across (1.3 mm2 at most, from
  the side). Seen from the sides and from above and below, nothing larger shows.
- Cheek raise at full strength doesn't open the lids.

## Not included

- Winks, and eyes that follow something.
- Sleepy, half-closed or closed eyes as a lasting expression.
- Emotions changing the blink rate by themselves. The settings allow it later.
- Muscle movement around the eye beyond what the blink shape already does.

## Related

- [TB - Voice Lines](TB-voice-lines.md): the speech component and the `Face` slot
- [TB - Face Audio Solver](TB-face-audio-solver.md): where the face curves come from
