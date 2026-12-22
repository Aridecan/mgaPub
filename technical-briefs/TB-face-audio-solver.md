# TB - Face Audio Solver (Voice Line to Face Animation)

## Overview

MGA is a dialogue game, so every voiced line needs a matching face animation. Our characters are
custom Blender bodies with the **ARKit 52** face shapes, not MetaHumans. This brief records which
tool turns a recorded line into face animation for those characters, and how each candidate was
tested.

It is the written answer for the CoreX-M3 face gate
([#51](https://github.com/Aridecan/mgaPub/issues/51),
[M3 - Nessa Moves and Speaks](../milestones/M3-nessa-moves-and-speaks.md)).

> Status 2026-12-18: **Tool chosen: Epic's solver plus our own remap to ARKit 52** (Test 1b). The
> remap is tuned on the real FemaleBase head (v3). Audio2Face is no longer needed for
> M3 and stays on file as the option for runtime lip-sync.

---

## What a fit means

A tool fits if, in UE 5.8, a recorded line plays on `newbase53` (the old body with the ARKit 52
shapes) and:

1. The output drives our **ARKit 52 morph targets by name**, or through a mapping we can write once
   and reuse for every character.
2. **Lips close** on p, b and m, and the jaw opens in time with the syllables.
3. There is **no drift** between voice and mouth over a 5-8 second line.
4. The result is **plain animation data** that ships in a packaged build with no tool at runtime.

Test line: `raid_3_final.wav` (7.6 s, mono, 48 kHz, 24-bit, Peter's own voice) from the stream voice
set. The finished files have light reverb; if a result looks mushy, retry with the raw take, which
has noise reduction only.

---

## Test 1 - Epic MetaHuman audio-driven animation (2026-12-14)

**Result: doesn't fit directly.**

A MetaHuman Performance asset solved the line, but its output targets **Epic's MetaHuman face rig**:
curves named `CTRL_expressions_*`, not the ARKit 52 names. Our characters have no MetaHuman face
rig, so nothing on `newbase53` responds to it.

What it would take to use it anyway:

- **A remap from `CTRL_expressions_*` to ARKit 52.** Epic supports ARKit to MetaHuman, but not the
  other way. Community mapping tables exist on the Unreal forums; none is official or verified.
  The MetaHuman rig has far more controls than ARKit 52, so a remap loses detail, and we would own
  the mapping.
- The solver is an **editor module** (`MetaHumanSpeech2Face`), so it can only bake lines ahead of
  time. That part was always the plan.

Peter chose to try the remap before Audio2Face, because it reuses a tool that already runs in 5.8.

---

## Test 1b - Epic's solver plus a remap to ARKit 52 (2026-12-14)

**Result: fits. Chosen.**

- **What the solve uses.** Of the 253 curves, **101 move** on a 7.6 s line. Ears, eyelashes, neck,
  teeth and sticky lips stay at zero. Eye direction stays at zero too, because audio doesn't drive it.
- **The remap.** One text file maps them onto the **51 ARKit shapes** `newbase53` has (it has no
  `tongueOut`). The file is in the Curve Expression plugin's `target = expression` form.
  - Shapes where MetaHuman uses four lip quarters (funnel, pucker, lips together) average them.
  - `mouthClose` is capped by `jawOpen`, so the lips can't pass through each other.
  - `browInnerUp` is shifted down, because the solver holds the inner brows near 0.45 at rest.
- **Baked, not remapped at runtime.** An editor script writes a new animation with only the ARKit
  curves, so nothing extra runs in the game. Epic's Remap Curves node does the same maths, but its
  Curve Expression plugin is **experimental** in 5.8 and would ship a runtime module.
- **First look on `newbase53`.** It worked straight away, but the mouth opened far too wide:
  `jawOpen`, the lower lip and the funnel added up.
- **v2 multipliers.** `jawOpen` × 0.6, `mouthLowerDown` × 0.5, `mouthUpperUp` × 0.6,
  `mouthFunnel` × 0.7, `mouthShrugUpper` × 0.6 and `eyeWide` × 0.4. Peter: "a lot better."
- **Tuning stops here.** The multipliers belong to one face. Tune again on the FemaleBase head.
- **Check first on the real head** (from Peter's v2 capture, `Imports/2026-12-14_22-05-00.mp4`):
  - The opening size now reads as speech, and the lips do close between syllables.
  - The corners sit pulled up for much of the line, close to a grin. The line was an over-the-top
    read (Peter), so some of that is the acting. Retest with a neutral line before touching
    `mouthSmile`, which adds `sharpcornerpull` and peaks at 1.0.
  - In one frame a dark dent shows at one mouth corner. That's probably `mouthDimple` (peak 0.76).
  - On the widest syllable, the dropped lower lip shows the still lower teeth (the jaw issue below).

**Lower teeth.** They didn't move. `newbase53`'s lower teeth and tongue follow the jaw bone of its
Auto-Rig Pro face rig, and its `jawOpen` shape only moves the chin and lips. For FemaleBase, the M3
scope already says the face shapes include the teeth and tongue. So **`jawOpen` must carry the lower
teeth and tongue**, and the face stays driven purely by morph targets.

**Where the baked animations live** (Peter, 2026-12-14). Each line's face animation sits next to its
voice file, in the same voice pack (`LocVoice_<Tier>_<Lang>`, see [TB - Voice Lines](TB-voice-lines.md)), so it
ships in that language's voice pak. The voice file points to its face animation, so the two always load
together. (Updated 2026-12-18: the first plan used `/Game/L10N` folders, which can't reach a separate pack.)
Community voice packs make their own with the published mapping file and bake script; they need the
editor, the MetaHuman plugin and our face skeleton. Size: roughly a tenth of the compressed audio
(about 1-2 KB per second after curve and pak compression, an estimate to check on the first real bake).

**v3, tuned on FemaleBase (2026-12-18, Peter: keep it).** The test was an 18-second clip of eight short
lines from the placeholder voice pack, with pauses between them.

- **Brows.** The solver holds them up for whole lines, pauses included. `browInnerUp` now tops out at
  0.35 and `browOuterUp` at 0.4, both from a floor of 0.45.
- **Lips together.** On M, B and P, shapes that part the lips were reopening them. `mouthClose` now
  follows the solver's upper "lips together" curves, and the lip-parting shapes fade out as it rises.
- The smile and funnel settings are unchanged from v2.
- **Left for the in-game setup:** the solve had no blinks, and the lips stay slightly parted in pauses.
  So the game adds blinking, and eases the mouth shut when a line ends.

**Known limits:**

- The solver is editor-only, so lines are baked ahead of time and community voice packs get no
  lip-sync. That is out of M3.
- We own the mapping, and it loses some of MetaHuman's lip detail.

**Tools** (meta repo, `tools/ue/`; to move into the project once the pipeline is settled):

- `dump_anim_curves.py`: lists every curve of the selected animation, with its min and max, as a CSV.
- `face_remap_mh_to_arkit.txt`: the mapping (v3).
- `bake_face_remap.py`: bakes the selected solve into `<name>_ARKit`. Use it alone to retune.
- `solve_voice_line.py`: the whole chain from one command: import the voice file, solve, export, bake,
  and add the voice as a sound notify for previewing.

---

## Test 2 - NVIDIA Audio2Face-3D (not needed for M3; kept for runtime lip-sync)

### What it is

NVIDIA open-sourced Audio2Face-3D in 2025:

- the C++/CUDA **SDK** (MIT licence), which runs natively on Windows 10/11;
- the **models**, on Hugging Face under the NVIDIA Open Model License, which allows commercial use;
- an **Unreal plugin**, v2.5, listed for **UE 5.5 and 5.6 only**;
- a Maya plugin, and a Linux/Docker service (NIM) aimed at servers.

The models resample all audio to 16 kHz, so our 48 kHz files are fine as they are. The output covers
skin, jaw, eyes **and tongue**. Emotion can be read from the audio or set by hand.

### The open question

The SDK's raw output is **vertex positions on NVIDIA's own template face**, not shape weights. To get
weights it runs a **blendshape solver against a set of shapes it is given**. NVIDIA's docs don't say
whether the downloaded model data includes an ARKit 52 set for the template face.

- **If it does,** the output is ARKit 52 weights by name. They drive `newbase53` the way Live Link Face
  data does. This is the cheap case.
- **If it doesn't,** we must give it our own shapes in the template face's topology. That means
  wrapping the template face onto ours, which is real work but done only once per base face.

The Unreal plugin is documented as driving "any character's facial rig" through ARKit-named curves.
That suggests the first case, but it's unconfirmed.

### Plan

**Step 0 - Peter (accounts and licences)**

- A Hugging Face account. Accept the licences of the Audio2Face-3D models and, if we use emotion,
  the Audio2Emotion models; the Audio2Emotion models may only be used with Audio2Face. Make a read
  token for the download script.
- Read the NVIDIA Open Model License and the Trustworthy AI terms it points to. Two things to look for:
  - **Adult content.** The summary we have doesn't mention it, and the game has adult DLC tiers.
  - **The guardrail clause.** Rights end if a safety limit is bypassed, so we shouldn't patch the
    models.

  NVIDIA claims no ownership of the output. The notice and licence-copy duty applies only if we ship
  the **model files** themselves, which baking lines ahead of time doesn't do.

**Step 1 - quick look: the Unreal plugin in a UE 5.6 scratch project**

The fastest way to see whether Audio2Face's ARKit output looks right on our face, with no code:

1. Install UE 5.6 from the launcher. Make a blank scratch project, outside Perforce.
2. Add the ACE plugin v2.5 and the Audio2Face-3D 3.0 models plugin.
3. Import `newbase53.fbx` with morph targets and `raid_3_final.wav`.
4. Drive the face from the sound wave and judge it against "What a fit means".
5. If it looks right, record it to an animation sequence (Take Recorder). Then check that the asset
   loads in 5.8 and plays on `newbase53` there.

If the recorded sequences carry over to 5.8, a small 5.6 "lip-sync bake" project is already a usable
pipeline. It would need no code, but it depends on the plugin staying alive.

**Step 2 - the pipeline route: the SDK on Odachi, independent of the plugin's engine version**

Only if Step 1 passes, or if Step 1 can't run.

1. Install CUDA 12.9 and TensorRT 10.13+ next to the existing CUDA 12.4 and 12.6. Visual Studio 2022
   is already present.
2. Build the SDK. Download the models and build the TensorRT engines with its scripts.
3. Run `sample-a2f-executor` on the test line. Check whether the model data has a blendshape set,
   which answers the open question.
4. Write a small converter, SDK output to animation curves on a `UAnimSequence`, run by an editor
   script in 5.8.
5. Judge it against "What a fit means".

The SDK delivers weights through callbacks, not files. The sample only writes a raw `.bin`, so step 4
is our own code either way.

### Why Audio2Face is worth testing before the remap

- It aims straight at ARKit-style shapes, so there's **no lossy remap** of a richer rig.
- It **animates the tongue**. Our tongue is a separate part inside the face mesh.
- It **runs at runtime too**. That is a possible answer, later, to community voice packs arriving
  without lip-sync, which Epic's editor-only solver can't help with.

---

## Decision record

| Date | Result |
|---|---|
| 2026-12-14 | Epic audio-driven animation: output is `CTRL_expressions_*` (MetaHuman face rig), not ARKit 52. No direct fit. Remap kept as fallback |
| 2026-12-14 | Remap of Epic's output to ARKit 52, baked in the editor: works on `newbase53` after one tuning pass (v2) |
| 2026-12-14 | **Tool chosen: Epic audio-driven animation plus the ARKit remap, baked.** Retune on the FemaleBase head. `jawOpen` must carry the lower teeth and tongue. Audio2Face not tested |
| 2026-12-18 | Remap v3 tuned on the FemaleBase head: calmer brows, and lips that shut on M, B and P |

## Related

- [M3 - Nessa Moves and Speaks](../milestones/M3-nessa-moves-and-speaks.md) (Goal 2, Face)
- [TB - Character Skeleton](TB-character-skeleton.md)
- [Character Pipeline](../gdd/character-pipeline.md)

Sources: [NVIDIA/Audio2Face-3D](https://github.com/NVIDIA/Audio2Face-3D) ·
[Audio2Face-3D SDK](https://github.com/NVIDIA/Audio2Face-3D-SDK) ·
[Audio2Face-3D v3.0 model card](https://huggingface.co/nvidia/Audio2Face-3D-v3.0) ·
[NVIDIA Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/) ·
[UE forum: MetaHuman to ARKit pipeline request](https://forums.unrealengine.com/t/feature-request-i-reverse-engineered-the-arkit-metahuman-pipeline-requesting-an-official-implementation-to-animate-custom-characters/2705740)
