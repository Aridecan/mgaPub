# CoreX-M3 — Nessa Moves and Speaks

> **Status: COMPLETE 2026-12-28.** Closing build `0.1.0-cxm3.136`: the second scheduled weekly release in a row with no
> hands on it, after `0.1.0-cxm3.130` on 12-21. Peter confirmed no foot sliding in the packaged build and no stale
> terrain sections in a fresh sync. Stride warping moved to [M4](M4-nessa-dresses-and-climbs.md)'s first week. Next is
> M4. Scope agreed 2026-12-14.
>
> Two goals: the **weekly build pipeline**, all the way to posted download links, and **character
> animation**, body and face. Items that didn't make it stay in [M3 candidates](M3-candidates.md).
>
> Kept as a record.

## One-line goal

**Every week a build goes from a Perforce submit to a download link with nobody touching it, and in
that build Nessa moves like a person and speaks one line.**

## The X's this proves

| X | Why it could hurt the project if it's wrong late |
|---|---|
| **Unattended delivery** | Weekly builds are promised to supporters from the end of M2. A content-tier leak or stale baked data has to be stopped by the pipeline, not by someone noticing |
| **Motion Matching on GMC** | All later movement and parkour sits on it. GMC has no Pose Search support of its own |
| **A warped move on GMC** | Epic's Motion Warping assumes `CharacterMovementComponent`. If one mantle works under GMC, the rest of the parkour set is mostly animation clips |
| **Voice line to face, on a custom character** | MGA is a dialogue game. Every line depends on this, and it is unproven that Epic's solver can drive a face that isn't a MetaHuman |

---

## Goal 1 — The weekly pipeline

Submit → bake → build → check → upload → post.

### Definition of Done

- [x] **Nightly terrain bake and submit** on Katana: the Mesh Partition compiled sections, in a
      numbered changelist, with watchdog restarts ([#45](https://github.com/Aridecan/mgaPub/issues/45)).
      Every scheduled night since 12-19 has passed.
- [x] **The weekly schedule makes a release.** Cron runs `SCOPE=Release` with `PUBLISH` on. It used to
      run `Quick`, which produces nothing installable
      ([#23](https://github.com/Aridecan/mgaPub/issues/23)). It starts only after that night's bake
      has finished. **2026-12-21:** the first scheduled run (0.1.0-cxm3.130) released with no hands on it.
- [x] **Version phase set to `cxm3`** in the Jenkinsfile. The first build after the change still uses
      the old default, so pass `PHASE=cxm3` by hand once.
- [x] **Upload to the file host:** the base, Spicy and language archives. Keep the last four weeks and
      delete older uploads. The releases share stays the master copy.
- [x] **SuperSpicy is refused by the upload script itself**, including its language packs. The script
      stops if one is ever handed to it.
- [x] **SuperSpicy gets its own weekly list**, posted only to the free `#superspicy-builds-weekly`
      channel (SuperSpicy role) and tagged with the build it needs. Never linked or mentioned from the
      paid channels or the Patreon and SubscribeStar text (Peter, 2026-12-15).
- [x] **Release notes are generated** from `manifest.txt` and the release-notes template. Changelist
      text is included **only** from lines marked `[notes]`, so story spoilers can't leak through a
      submit description. With no marked lines, the notes say so in one generic line.
- [x] **CI posts the link and notes** to Discord `#tester-builds` and `#og-tester-releases`, and
      writes the Patreon and SubscribeStar text for Peter to paste. **2026-12-28:** notes now count from the last
      announced build (P4 CL 382), after #136 listed 2 of 8 changes.
- [x] **Failure posts nothing.** If the bake, the audit, the acceptance matrix or the upload fails,
      supporters see nothing and Peter gets a private alert naming the step. Seen working on
      failed builds #123 and #128.

**Done when:** two weekly builds in a row go from submit to a working link with no hands on them, and
a fresh sync of the editor shows no stale terrain sections.

### Decisions

| Decision | Why |
|---|---|
| **Pixeldrain Pro is the main host, Gofile the backup** (Peter, 2026-12-14) | Flat price. A host that bills per download was ruled out, because a busy week or a leaked link would run up a bill. Never use either host's metered plan |
| **One link per week**, with the backup host tested but not posted | Fewer uploads, and one place to clean up if a link leaks |
| **Weekly links go straight to Discord** (Peter, 2026-12-13) | The channels are already limited by role, and the platform posts look like they can't be automated. Sprint and milestone builds stay platform posts |
| **The host sits behind one script interface** | Changing hosts should be a setting, not a rewrite |

### Needs Peter

- The Pixeldrain account, Pro plan and API key; a Gofile account later, for the backup test.
- The two Discord webhooks, and somewhere private for the failure alert. Done 2026-12-15: `#ci-alerts`.
- `#superspicy-builds-weekly` with its webhook, in Jenkins as `discord-webhook-superspicy-builds-weekly`.
  Done, confirmed 2026-12-18.
- All keys go into Jenkins credentials, never into Perforce.

### Check early

- A real 5 GB upload from Katana, then a download by someone with no Pixeldrain account.
- Pixeldrain reports being blocked in Italy, India, Egypt and the Philippines. Testers there need the
  Gofile link.

---

## Goal 2 — Character animation

### Body: Definition of Done

- [x] **Female movement set imported** and retargeted to `FemaleBase_Core_Skeleton`: the Gamma Studio
      movement and crouch packs ([#35](https://github.com/Aridecan/mgaPub/issues/35)). **2026-12-15:**
      155 stand + 61 crouch clips, root motion enabled; the blend space uses the Gamma idle, walk and
      run, with no foot sliding. The pack has no sprint and no jump; the jump is still Manny's.
- [x] **Trajectory adapter**: a small C++ piece that turns GMC velocity and input history into the
      predicted path Motion Matching needs. **2026-12-16 (P4 CL 316):** `UAridGGmcTrajectoryPredictor`
      implements Pose Search's trajectory-predictor interface by re-running GMC's grounded movement
      maths forward; `ABP_FemaleBase` generates and draws the path, checked in PIE. Trap: the GMC
      component isn't findable at Initialize Animation, so the predictor finds it itself on first use.
- [x] **Walk, run and crouch run on Motion Matching**, with a pose database per stance. Crouch
      includes the GMC side: input, lower capsule, speed, and a check for headroom before standing.
      **2026-12-16:** walk and jog on Motion Matching (P4 CL 317; the clips needed Force Root Lock),
      crouch done (CL 318: `UAridGGmcMovementComponent`, `E_Postures` on Posture Up/Down, a second
      database), footstep notifies on every clip (CL 319). The run gait got its input
      in CL 328.
- [ ] **Motion Matching polish:** play-rate range on the Motion Matching node; Nessa's 0.941 scale
      against the clips' speeds; snap a half-pushed stick to walk or jog (speeds read from the
      movement component, never hard-coded, so a run skill can raise them); a key for the run gait;
      clip flurries on sharp reversals. **Investigate stride warping** (and orientation warping), from
      the engine's Animation Warping plugin: it changes the stride to fit the speed, so faster running
      from the planned run skill doesn't slide. It works on the pose only, so unlike Motion Warping
      below it shouldn't depend on `CharacterMovementComponent`. Past about +30% speed, sprint clips
      are needed instead. **Moved to M4's first week** (Peter, 2026-12-19), on UE 5.9.
      **2026-12-17:** scale decided (Peter): gait speed = clip speed x the mesh scale x a multiplier for
      the run skill (Nessa: walk 118, jog 194, run 360), in `UAridGGmcMovementComponent` (`SetGait`,
      `GetGaitSpeed`); play rate is left for transitions.
      Stick snap (P4 CL 325): under half tilt she walks, above it she moves at the chosen gait, never
      in between. Seen for the flurry work: turn clips used as straight filler (WalkTurn_180L for ~3 s).
      Run gait (P4 CL 328): Shift held or L3 latched (clears when she stops); crouch blocks it. Pose
      Search ignores mesh scale, so Pose History's Trajectory Speed Multiplier = 1 / her scale puts the
      query in clip units; without it Run_F_End beat the run loop every stride.
- [x] **One mantle** onto a low-mantle ledge (120–150 cm in
      [TB — Parkour Metrics](../technical-briefs/TB-parkour-metrics.md)), moved by GMC root motion and
      warped to land on the edge. **Check first:** `ABP_FemaleBase` is set to *Ignore Root Motion*
      (2026-12-15, so the Gamma clips stay on the capsule), which also drops montage root motion in
      the AnimBP. Find out how GMC reads a montage's root motion before building the mantle.
      **Checked 2026-12-18 (source read, not yet tried):** GMC takes root motion straight from the montage
      asset, so *Ignore Root Motion* can stay. Epic's Motion Warping works through an owner adapter, so a
      small GMC adapter should do, called from a `PreProcessRootMotion` override; no custom warp expected.
      Also needed: a custom movement mode for the climb (grounded movement would hold her to the floor),
      *Ignore Root Motion Z* off in the montage's GMC metadata (it is on by default), a full-body montage
      slot in `ABP_FemaleBase`, ledge detection, and a mantle clip (Epic's Game Animation Sample: owned, not
      downloaded). Watch her 0.941 mesh scale, which also scales the root motion.
      **2026-12-20:** design approved by Peter, built on 5.8.4 before the 5.9 upgrade:
      [TB - Mantle](../technical-briefs/TB-mantle.md). Jump is the trigger.
      **Done 2026-12-21** (CL 363), passed in packaged build 0.1.0-cxm3.133.
- [x] **No slide on landing** from a running jump ([#40](https://github.com/Aridecan/mgaPub/issues/40)).
      **2026-12-18:** holding a direction on landing skips the standing landing clip (`bMoveHeld` in
      `ABP_FemaleBase`, CL 359). Accepted by Peter in the editor, then in packaged build 133 (2026-12-21).
- [x] **No snap at curbs** ([#44](https://github.com/Aridecan/mgaPub/issues/44)): her body eases to
      the new height over a fraction of a second. **Smoothing only.** Placing each foot is later work.
      **2026-12-18:** body and camera ease over 0.15 s (`FAridGStepSmoother`, CL 361).
      Accepted by Peter for CoreX in the editor, then in packaged build 133 (2026-12-21); the log shows steps up to 18 cm smoothed.
      Climbing stairs needs more work later, with foot placement.

### Face: Definition of Done

- [x] **Gate test, first week.** Solve one recorded line with Epic's tool and play it on the old
      `newbase53` body, which already has the ARKit 52 shapes. It answers one question: can the
      solver's output drive our characters? **2026-12-14: no, not directly.** Epic's output drives
      its own MetaHuman face rig (`CTRL_expressions_*` curves), not ARKit 52. See
      [TB - Face Audio Solver](../technical-briefs/TB-face-audio-solver.md).
- [x] **Tool chosen** from that result and written down. If Epic's output doesn't fit, test NVIDIA
      Audio2Face before authoring anything. **2026-12-14: Epic's solver plus our own remap to ARKit
      52, baked in the editor** (Peter chose to try the remap before Audio2Face). It works on
      `newbase53`; tuning waits for the FemaleBase head. Audio2Face wasn't needed.
- [x] **Face shapes authored on FemaleBase**, including the teeth and tongue, which are loose parts
      inside the face mesh. **`jawOpen` must move the lower teeth and tongue**; on `newbase53` they
      follow a jaw bone and stayed put. Then retune the remap on this head. The Core/Spicy export
      rules apply unchanged. **2026-12-18: done.** 52 shapes on Core and Spicy (P4 CL 337), and the
      remap is tuned on this head (v3).
- [x] **Nessa speaks one line in game**, with voice and face started from one place so they can't
      drift apart ([#53](https://github.com/Aridecan/mgaPub/issues/53)). **2026-12-21:** passed in
      packaged build 131 (CL 359).
- [x] **Line-to-animation pairing decided** and recorded: how a `UDialogueWave` and its face animation
      are kept together once there are hundreds of them. See
      [TB - Voice Lines](../technical-briefs/TB-voice-lines.md).
- [x] **She blinks**, talking or not. **2026-12-21:** CL 360, accepted in packaged build 133. See
      [TB - Blinking](../technical-briefs/TB-blinking.md).

**Goal 2 is done when**, in a packaged build:

1. Nessa's stride follows her speed without her feet sliding.
2. She goes in and out of a crouch cleanly.
3. She climbs one ledge in the parkour test level.
4. She speaks one line with her mouth in sync.

---

## Side task — Colour palette review

Added 2026-12-14 (Peter). Small, and best done early, while few materials depend on the palette. The
palette is defined in [Art Direction](../gdd/art-direction.md#colour-palette).

**What's lacking.** The 64 base colours (slots 1–64) step around the hue wheel at nearly one strength:
saturation 61–79 % and brightness 71–89 %. So there are:

- **No darks:** navy, maroon, forest green, dark brown.
- **No pastels:** pale blue, mint, lavender, cream.
- **No muted colours:** khaki, dusty rose, slate.
- **No true primaries and no real yellow** (Peter, 2026-12-07). The base set jumps from gold (slot 9)
  to olive-yellow (slots 10–13).
- **Too many near-identical greens:** 18 slots (14–31).

The nine free slots (100–103, 108–112) are not enough to fix this on their own; 100–103 are also
earmarked for blush, and pinker areola tones are wanted too.

**Design agreed 2026-12-15 (Peter): palette v3**, a 16 × 9 grid of 144 slots. Spec:
[TB — Palette v3](../technical-briefs/TB-palette-v3.md); tracking issue mgaPub#54. This **replaces the
2026-12-14 plan** (replace colours inside their slots and don't renumber). v3 renumbers everything:

- Rows 1–4 are hue × value: the six primaries at exact hues, with the pure row pulled back 10 %.
- Row 5 holds muted earth tones and row 6 is reserved.
- Greys, signature, flesh, mouth and areola keep their colours but move to rows 7–9.

**Definition of Done**

- [x] Agree the new base set with Peter (2026-12-15).
- [x] List every material instance, data asset and UI token that uses palette indices. Nessa's eyes (62)
      are one.
- [x] Rebuild the palette at 16 × 9 (`Pallette_v3.psd`), export the PNG, reimport `T_Pallette`. Change
      `MF_SelectColorFromPalette` to 16 × 9 and clamp at 144.
- [x] Remap every user with the spec's old → new table. Update the tables and image in Art Direction and
      the TB-materials references.
- [x] Check Nessa and the road materials in game afterwards (2026-12-15).

---

## Rides along

Small items to take if they're in the way or come free. None of them holds up the milestone.

- **Dark eyes** ([#36](https://github.com/Aridecan/mgaPub/issues/36)): worth fixing once the camera is
  on her face.
- **Footsteps on block ground**, which play the default stone sound today.
- **Stretch: prefab facades on one block** ([#46](https://github.com/Aridecan/mgaPub/issues/46)).

## Explicit non-goals (out of M3)

**Movement, later:**

- **Stair climbing** where each foot lands and stays on its own step (Peter, 2026-12-14).
- **Feet that follow the contour of the ground**, on slopes and uneven surfaces (Peter, 2026-12-14).
  Both are foot placement and belong together as one piece of work, built on Motion Matching.
- Vaults, rolls, ledge hangs, high mantles, wall-kicks, prone and belly crawl.
- Sprint, and a running jump that rises higher than a standing one.

**Face, later:** emotions, winks, eyes that follow things, detailed tongue movement, lip-sync for
community voice packs.

**Characters, later:** clothing and its pipeline, hair simulation, corrective bones, jiggle, the
animation override for SuperSpicy.

**Everything else:** the drone and widgets, the almanac and day/night cycle, the input-layer toggle
([#27](https://github.com/Aridecan/mgaPub/issues/27)), a shared Zen cache on the NAS, the SuperSpicy
download channel, automated sprint and milestone posts.

---

## Workstreams

| # | Workstream | Owner | Depends on |
|---|---|---|---|
| **1** | CI: nightly bake, weekly release trigger | Claude drives | — |
| **2** | CI: upload, notes, Discord posts, alerts | Claude drives, Peter creates accounts and keys | 1 for the unattended run; can be built beside it |
| **3** | Face gate test and tool choice | Split | — |
| **4** | Movement clips: import and retarget | Peter drives | — |
| **5** | Trajectory adapter and Motion Matching on GMC | Split: Claude writes the C++, Peter the editor work | 4 |
| **6** | Mantle, landing and curb fixes | Split | 5 |
| **7** | Face shapes on FemaleBase | Peter drives | 3 |
| **8** | One spoken line in game, pairing rule, blink | Split | 7 |
| **9** | Colour palette review | Peter picks the colours, Claude does the usage list and tables | — |

### Sequencing

1. **Workstreams 1 and 3 start first.** Weekly builds are already owed, and the face test decides how
   big workstream 7 is.
2. **Body before face.** Workstreams 4 to 6 don't wait for the face result.
3. **Each weekly build carries whatever has landed**, so testers see movement improve week by week.

### Risks

| Risk | What we do |
|---|---|
| **Neither face tool fits our characters** | M3 closes the face with a written answer on what it needs, and the building moves to M4. The body and the pipeline don't wait for it |
| **Motion Warping won't work under GMC** | Feed the warp target into GMC's root-motion velocity hook. If that fails too, write a custom warp for the one mantle |
| **The bake doesn't finish before the weekly build** | The build waits for it or fails with an alert. It never cooks stale terrain quietly |
| **The host removes a file or an account** | Switch the script to the backup host. The releases share still has every archive |
| **Katana's failing disk** | The workspace is already on the SSD. Nothing new goes on the old drive |

## Milestone close

CoreX milestones prove technology, so M3 **doesn't get the staged bug pass** in
[Release Process](release-process.md); that starts with production milestones. M3 closes when both
goals' "done when" lists are met in a published build.

## Related

- [CoreX-M2 — Delivery Girl: First Run](M2-delivery-girl-first-run.md) · [M3 candidates](M3-candidates.md)
- [TB — Face Audio Solver](../technical-briefs/TB-face-audio-solver.md) · [TB — Parkour Metrics](../technical-briefs/TB-parkour-metrics.md) · [TB — Character Skeleton](../technical-briefs/TB-character-skeleton.md) · [CB — Traversal](../creative-briefs/CB-traversal.md)
- [Character Pipeline](../gdd/character-pipeline.md) · [Content Architecture & DLC](../gdd/content-and-dlc.md)
