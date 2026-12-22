# CoreX-M3 — Candidates

> **M3 was scoped on 2026-12-14: see [CoreX-M3 — Nessa Moves and Speaks](M3-nessa-moves-and-speaks.md).**
> It takes the delivery pipeline, the first steps of Motion Matching and traversal, and the facial
> animation pipeline from this list. Everything else here is still a candidate for later.
>
> **M4 was scoped on 2026-12-19: see [CoreX-M4 — Nessa Dresses and Climbs](M4-nessa-dresses-and-climbs.md).** It takes the third
> override mechanism (animation), high mantles and ledge hangs, hair simulation, the clothing pipeline and
> the shoulder corrective bones from this list.
>
> **Status: a candidates list, not a committed milestone.** It exists because M3 items have been accumulating across
> [M1](M1-framework-and-ci.md), [M2](M2-delivery-girl-first-run.md), the GDD and the creative briefs,
> and were becoming hard to see as a set.

**What CoreX is for.** CoreX proves out the **risky technology that could kill the development
cycle** — de-risked before content is built on it. That is the filter for what belongs here. A thing
qualifies if getting it wrong late would invalidate a large amount of work, not merely because it is
unbuilt.

---

## X — The facial animation pipeline

**Added 2026-07-30. This is the clearest CoreX-shaped item on the list**, because MGA is a
story-heavy dialogue game and a large volume of content depends on the answer.

**The intended workflow** (Peter): take the dialogue WAV, solve it to facial animation offline,
ship the animation asset, play it alongside the sound at runtime. That shape is correct and is the
standard approach for authored dialogue.

**What needs proving, in order:**

0. **Author the ARKit 52 set on FemaleBase first** (moved here from M2 by Peter, 2026-11-19). The
   shipping body (FemaleBase, ARP rig) has **never** carried the Faceit set described in (1); that was
   the old `newbase53` MainBody. Run Faceit on `Face` (save a new Lesson first); the teeth and tongue are
   loose parts **inside** the Face mesh and the rig has **no jaw bone**, so `jawOpen`/`tongueOut` must
   carry them as blendshapes. The export script's Core/Spicy rules apply unchanged.

1. **Does the solver's output land on a CUSTOM character?** This is the gate, and everything else is
   downstream of it. Epic describes audio-driven animation as delivering *"animation for all MetaHuman
   facial controls"* — and the MetaHuman facial rig is **not** ARKit 52; it is a much larger control
   set. MGA's characters are custom Blender bodies carrying the **ARKit 52** blendshapes (Faceit
   output, verified present and canonically named). If the solver targets the MetaHuman rig, a
   **conversion layer** sits between it and our characters, and that is real work rather than a
   setting. Epic's documentation does not address custom-character compatibility.
   **Test, do not research:** solve one line, retarget onto the base body, see whether the face moves.
2. **Which tool.** Epic's in-engine audio-driven animation is already installed and is what the ARKit
   set was authored for. **NVIDIA Audio2Face** is the alternative and may fit better — it is
   explicitly blendshape-oriented where Epic's is rig-oriented. Decide after (1).
3. **Line-to-animation pairing.** Dialogue is **one `UDialogueWave` per line**; adding a facial
   animation makes it **two assets per line**, and something must know they belong together —
   a naming convention, a DataTable, or an extension to the dialogue asset. Decide before there are
   hundreds of lines, not after. This compounds an open concern already recorded against
   `UDialogueWave`: whether one-asset-per-line authoring holds at volume.
4. **Playback sync.** The animation and the audio need a single authority for when a line starts —
   an Animation Notify firing the sound, or both driven from one place. Playing them independently
   and hoping is the failure mode.
5. **The community-voice consequence.** MGA ships **en-CA only and the community translates,
   including voice**. If facial animation is solved at authoring time, community packs arrive with
   **no matching lip-sync**. Three routes: lip-sync stays keyed to the shipped en-CA solve and drifts
   for translations; community packs ship their own solved curves (needs editor access or a tool); or
   runtime lip-sync comes from outside MetaHuman.

**Settled already, so not in scope to rediscover:** on UE 5.8 the offline solver is **editor-only**
(`MetaHumanSpeech2Face` is an Editor module), and the "realtime" path is a Live Link **microphone
device** workflow rather than dialogue playback — note the offline solver's *"Realtime Audio Solver"*
option is an algorithm choice that Epic explicitly states is **still an offline process**. For
authored dialogue the offline path is the better fit regardless: deterministic, no runtime GPU cost,
no platform risk.

---

## X — The third override mechanism (animation)

M1 proved override on **C++ behaviour** (a polymorphic provider). M2 proves it on **assets** (a
skeletal mesh). **SuperSpicy needs it on animation** — linked anim layers, montage sets, or an
anim-BP override registered at activation. **None of the three share a code path**, and this is
recorded so it is not mistaken for free once the mesh swap works. See
[Content Architecture & DLC](../gdd/content-and-dlc.md).

Carries a matching CI item: the acceptance matrix needs an **animation-set assertion** so config 3
(SuperSpicy) is distinguishable from config 2 by something other than the content-advisory rank.

---

## Motion Matching and traversal — Epic's Game Animation Sample

**Added 2026-07-30. Explicitly not for M2.** Peter: look at Epic's demo where stride length adapts to
running speed, and the parkour-style movement demo.

**Already in the design, not new scope.** [CB — Traversal](../creative-briefs/CB-traversal.md)
specifies Motion Matching in three places: gait selection and blending as speed changes (UC1),
procedural hand/foot placement while climbing (UC2), and takeoff/airborne/landing selection on jumps
(UC3). It is also what the brief's "movement is analog, controlled by stick deflection, not by
toggling between walk and run" requires — Motion Matching picks poses matching current velocity
rather than blending fixed loops, so stride adapts continuously.

**Naming:** the system is **Motion Matching** (Epic's **Pose Search** plugin, with **Chooser**), not
"motion morphing". The two demos are most likely one download — Epic's **Game Animation Sample
Project** (free, UE 5.4+) carries both the motion-matched locomotion *and* the traversal set (vault,
mantle, hurdle, climb).

**The integration risk, and it splits unevenly against [GMC](M2-delivery-girl-first-run.md):**

- **Locomotion should port cheaply.** Motion Matching is an *animation* layer — it selects poses to
  match whatever the movement component already did. GMC moves the capsule, Motion Matching picks the
  pose. Different layers; they compose.
- **Traversal/parkour will not.** Epic's sample builds vaults and mantles on
  `CharacterMovementComponent` plus **Motion Warping**, and that coupling is the substance of it: the
  system has to *move* the character along a warped trajectory to meet a ledge, which is movement, not
  animation. Lifting it onto GMC means rewiring that.

**Do not assume the sample drops in whole.** Expect the gait half cheap and the parkour half a real
port. Unlike GMC, the plugins involved are all Epic's, so none of the precompiled-binary and
engine-version problems that GMC's marketplace packaging raised should apply — but pose databases add
package size and the search adds runtime cost, both worth measuring when it happens.

### Who does what — reconfirmed 2026-11-29

Peter's planned motion set: walk, run, sprint, crouch, crawl, belly (soldier) crawl, plus parkour —
grab and pull-up, jump, roll to recover. Motion Matching vs blend spaces is **not either/or**:

| Need | Tool | Why |
|---|---|---|
| Walk / run / sprint (analog speed) | **Motion Matching** | Stride follows speed continuously; blend spaces interpolate fixed loops (foot slide, "gear change" feel) |
| Crouch, crawl, belly crawl | **Motion Matching** — one pose database per stance, picked by a **Chooser** keyed on stance | Starts, stops, pivots and turn-in-place come from the search instead of hand-wired states |
| Stance changes (stand↔crouch↔prone) | Transition clips in the databases, or montages | The search only finds a transition the data contains |
| Mantle, vault, ledge grab, pull-up | **Montages + Motion Warping**, selected by Chooser (the GASP pattern) | Root-motion moves that must land on a specific ledge — a movement problem, not a pose search |
| Jump take-off/landing, roll-to-recover | Either: GASP matches landings; set-piece moves like the roll are montages | |
| Aim offsets, leans, additive layers | **Blend spaces** | They stay — just not as the locomotion layer |

**GMC findings (checked against the GMCv2 2.3.9 headers, 2026-11-29):**

- **Root-motion montages are first-class in GMC** — `FGMC_RootMotionExtractionSettings`,
  `FGMC_RootMotionVelocitySettings`, a GMC montage wrapper, server-auth prediction modes. Parkour
  montages driven through GMC are a supported path.
- **GMC has no trajectory / Pose Search integration.** Motion Matching needs a predicted trajectory;
  GASP builds it from `CharacterMovementComponent`. Needed: a small C++ adapter that turns GMC
  velocity + input history into the Pose Search trajectory. Bounded work.
- **Motion Warping is the real port.** Epic's warping assumes CMC's root-motion path. Under GMC,
  either feed warp targets into GMC's root-motion velocity (`PostProcessAnimRootMotionVelocity` is
  the hook) or write a custom warp.

**Data, not tech, is the cost.** The target skeleton is MetaHuman ([TB — Character
Skeleton](../technical-briefs/TB-character-skeleton.md)), which GASP supports, so its ~500 clips
should retarget cleanly. GASP covers stand and crouch locomotion plus vault/mantle/hurdle/climb. As far
as known it has **no prone or belly-crawl data**, and no swing or wall-kick either — those need mocap,
Cascadeur, or Fab packs.

**Feminine locomotion data BOUGHT 2026-11-29 (Black Friday):** Gamma Studio **Female Movement
(Unarmed)** (169 clips) + **Female Crouch (Unarmed)** (69 clips). Vicon optical, hand-cleaned, 120 fps,
on the UE5 Manny/Quinn skeleton (IK Rig → MetaHuman), root motion on locomotion/turns/transitions;
8-direction walk/jog/run with Start/Loop/Stop, turn-in-place, moving turns, "box" direction changes,
crouch↔stand. Same studio layout and naming across both, so stance switches stay one performer's gait.
**Check on import:** whether an unarmed sprint exists (the bundle copy only mentions a rifle sprint).
Rejected at the same time: Kubold Female Movement Animset Pro (2016, 3.4★), Digital Kinetics Female
Locomotion (right structure, only 54 clips), Gamma Ultimate bundle ($641, mostly firearm sets).
**Still missing: prone / belly crawl, rolls, ledge hang, swing, wall-kick** — prototype from Mixamo;
ship from Reallusion ActorCore (check its game-distribution licence), Cascadeur or own mocap.

**Suggested order:** (1) Motion Matching for stand/crouch/crawl on GMC + the trajectory adapter —
cheap, most visible; (2) one warped montage (mantle) through GMC root motion — proves the hard part;
(3) the rest of the parkour set.

**Added 2026-12-14 (Peter), for after M3: foot placement.** Stair climbing where each foot lands and
stays on its own step, and feet that follow the contour of the ground. One piece of work, built on
Motion Matching (Control Rig foot IK). M3's curb fix ([#44](https://github.com/Aridecan/mgaPub/issues/44))
only smooths her body height and doesn't place feet.

## X — The end-to-end delivery pipeline: submit → build → publish → distribute

**Added 2026-12-09 (Peter).** **Not optional for M3:** the Test Bench tier promises **weekly
untested builds from the end of M2** (`mga/stream/patreon-tiers.md`, locked 2026-12-08), so the
pipeline has to run unattended the week M2 closes. M1 already built the middle of it: CI cooks every
pak and DLC, the leak-audit gate, the 4-config acceptance matrix, SemVer pre-release versions, one 7z
per component, and the tester release-notes template. What's missing is both ends.

**Why it is CoreX-shaped:** two things can break the cycle late. First, a tier leak reaching a
patron download: SuperSpicy is never in one, and the leak-audit gate must be a hard stop **before**
anything leaves the build machine, not a report afterwards. Second, the baked data going stale on
everyone, which happened on 2026-12-09 (above).

1. **CI Mesh Partition bake and submit.** The authoritative whole-world bake runs on the build
   machine (planned June 2026: local preview only, bake on CI) and **submits the compiled-section
   packages**, so a sync gives up-to-date sections and PIE stops building placeholders. Constraints:
   - the same engine build as the editors, or `ClassHashChanged` stales the result on arrival;
   - RAM: a full rebuild needs ~128 GB+ to avoid thrashing, while routine nightlies rebuild only a
     few sections;
   - roads already need bake-and-strip, and CityBLD buildings do too (see the city section below).
2. **Shared DDC: Zen on the rebuilt Synology (SSDs).** It makes the nightly cheap (DDC hits on
   unchanged sections and shaders) and lets every machine reuse the CI build's payloads. Zen alone
   does **not** fix stale sections; the submit in (1) does.
3. **Publish.** Versioned 7z per component plus release notes from `manifest.txt`. Promote
   sprint, milestone and weekly builds by channel, per the A/B/C bug-bar release process.
4. **Distribute.** Patreon and SubscribeStar posts are the delivery vehicle (tier spec), so the files
   need a host. **Open: which** (MEGA or another). Also open: links per tier, upload automation from
   Jenkins, and where the Spicy archive goes, since it may only reach 18+ tiers.

**Done when:** a P4 submit produces, with no hands on it, a weekly build that has passed the audit,
been versioned and uploaded, and has a link ready to post, and a fresh sync of the editor shows
`690 UpToDate`.

## City layout and parkour-legal geometry

**Added 2026-12-02 (Peter).** M2 WS4 stays a bake; this is M3 prep that runs beside it. Decided:
build the **parkour measurements before the parkour moves**, so every building placed from now on is
legal for the moves when they arrive.

- **[TB - Parkour Metrics](../technical-briefs/TB-parkour-metrics.md)** — height bands, dead zones,
  gaps, drops, surfaces, sized for the shortest playable character (Nessa, 160 cm). Draft numbers,
  confirmed in a **grey-box gym** Peter builds (walkable with GMC today).
- **Height zoning rescaled** to the 4.9 × 6.1 km core (private world doc), so the NE megablock spans
  mid-ring corner → transition → low-rise edge.
- **NE megablock block plan** (private world doc): block-type catalogue, a type per block, **L1 lifts
  decided before any re-bake** (the roads are baked, CL 166), and 3–5 hand-placed hero routes.
- **Authoring = block kits + hero routes**: PCG dresses alleys with measurement-legal clutter only;
  shortcuts and blockers are hand-placed.
- **Buildings need bake-and-strip too.** CityBLD buildings are generator output like the roads and are
  dropped by a plugins-disabled cook; the M2 bake covers roads only.
- **The moves** stay in the order recorded in the Motion Matching section above.

## Carried forward from M2

| Item | Note |
|---|---|
| **Hair simulation** | Chaos Cloth or bone-based. M2 ships hair rigid with the bone chain authored as insurance, so this becomes "turn on a physics asset" rather than "redo the hair". Reconfirmed by Peter 2026-11-19: hair gravity stays M3; M2 only sets the hair origin to the `head` bone and authors the chain |
| **Clothing + the clothing pipeline** | Marvelous Designer → UE. M2 leaves an empty clothing step in the spawn order as the insertion point. **Put the `LayerReveal` hook in the master materials from day one** (a no-op by default), so the transformation sweep and holo scanner stay cheap later; see [FB — Layer-Reveal Effects](../feature-briefs/FB-layer-reveal-effects.md). **The clothing master must be two-sided** (Peter, 2026-12-02): MD garments are single-layer, and the Core underwear's gore vanished in game when the camera saw it from behind. Decide then whether that means a two-sided material, or real thickness (Solidify) on edges the camera can see |
| **The Spicy body override** | M2's stretch goal; falls here if not reached. Cheaper than it was — the fork in M2 Pillar A means the Spicy body already exists as an asset |
| **Corrective bones (knee + shoulder)** | Added 2026-11-19. The ARP base body deforms cleanly in a walk, but under linear blend skinning the **knee folds badly when kneeling** and the **shoulder collapses as the arm rises**, even with the clavicle lifted. Plan: add the MetaHuman correctives (`*_correctiveRoot_*` with `_bck/_fwd/_in/_out`, `calf_kneeBack`, `clavicle_pec/scap`, `upperarm_bicep/tricep`) on the hierarchy recorded in [TB - Character Skeleton](../technical-briefs/TB-character-skeleton.md), weight them, and drive them from a post-process Anim BP (pose driver or Control Rig). Male base body needs the same pass |
| **Breast jiggle physics** | Moved here by Peter 2026-11-19 (it was never M2 scope). AnimDynamics on the breast bones (ARP exports `c_breast_01/02_l/r`; decide whether those serve or dedicated `breast_l/r` are added), run **after** the spawn-time `Bust` bone offset, with mass/stiffness scaled by the bust value. Chaos Cloth collides with Physics Asset bodies, so chest bodies ride the breast bones. Pairs naturally with the correctives row above (same post-process Anim BP) |
| **Step smoothing / foot IK at curbs** ([#44](https://github.com/Aridecan/mgaPub/issues/44)) | Added 2026-12-09. Nessa snaps a full curb height in one frame — collision is fine, the AnimBP just has no step smoothing or foot placement. Peter: revisit **after Motion Matching works on GMC** and see what is still needed (mesh-offset interp and/or Control Rig foot IK) |
| **Footstep surfaces: block ground + PIE parity** | Added 2026-12-09 (Peter: "fix it in M3"). In PIE the green block strip is `CityBlockGeo`, whose ground material comes from the land-uses (`LandUse_MGA_GB_Park` → `/WorldBLD/Materials/GreyboxMat10`, Residential/ShopResidential → `GreyboxMat2`) — plugin materials, no physical material → `SurfaceType_Default` (plays Stone). The cook strips `CityBlockGeo`, so the package lands on Mesh Partition ground instead, whose PM comes from the definition `MPD_TestLevel` (`PM_Grass`, set 2026-12-09), not the render material. Fix: MGA-owned land-use material instances carrying PMs (same "MGA materials only" rule as the roads, CL 225–228), and decide whether lot surfaces should be converted into the package like the buildings. Also: the slow PIE start was **confirmed 2026-12-09** as stale compiled sections (0 of 1,035 reusable; every `MPD_TestLevel` edit or engine class change stales them all), so PIE spawned 690 placeholder sections per launch. Fixed for now by a full local bake; the lasting fix is the CI bake in the pipeline section below |
| **The drone, and the widget system it justifies** | M2 ships a plain third-person camera and does not render the drone. The drone lands with the HUD widget budget it exists to motivate — see [CB — Delivery Girl](../creative-briefs/CB-delivery-girl.md) |

## Carried forward from M1

| Item | Note |
|---|---|
| **#27 — M1/M2 input toggle behaviour** | Enhanced Input persists a key per mapping **name** and has no notion of a mapping changing context. Nothing consumes bindings until an action bar exists |

## Deferred here 2026-07-30

| Item | Note |
|---|---|
| **The almanac + day/night cycle** | Peter: *"go through all the code again there and convert it over UE and check to make sure it all works properly."* A **review-and-port**, not a drop-in. It is **not in Perforce** — the source lives in the `mga` meta repo, and nothing was lost. **ASCII-sweep it before it enters P4**: some source is already U+FFFD-corrupted, and filetype `unicode` corrupts on the build agent only. ~580 LOC of existing tests make the port verifiable. The real argument for care is not the visuals — the **time service** will be consumed by job schedules, the school calendar, CP fatigue, weather, lighting and NPC routines, and that many consumers make the interface expensive to change later |

## Added 2026-12-19, while scoping M4

None of these is in M4. They are listed so they are not lost.

| Item | Note |
|---|---|
| **Pipe and ladder climbing** | Left out of M4 (Peter, 2026-12-19). Aimed at [M5](M5-planning.md) |
| **The rest of the AI voice pipeline** | M4 covers one voice and about 20 lines. Left: the rest of the cast, other languages, the full script, conversations, subtitles |
| **Applying and escaping restraints** | M4 covers only how she moves in them. See [CB — Restraint Escape](../creative-briefs/CB-restraint-escape.md) |
| **Saves** | Not started |
| **NPCs and navigation** | Not started |
| **Combat** | Not started |
| **Linux build** | Now the pipeline goal of [CoreX-M5](M5-planning.md) (Peter, 2026-12-22) |

---

## Related

- [CoreX-M1 — Front-End Framework + DLC Load/Override + CI Pak Pipeline](M1-framework-and-ci.md)
- [CoreX-M2 — Delivery Girl: First Run](M2-delivery-girl-first-run.md)
- [CB — Delivery Girl](../creative-briefs/CB-delivery-girl.md) · [CB — Weather & Environment](../creative-briefs/CB-weather-environment.md)
- [Character Pipeline](../gdd/character-pipeline.md) · [Content Architecture & DLC](../gdd/content-and-dlc.md)
