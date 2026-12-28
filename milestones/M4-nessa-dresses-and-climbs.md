# CoreX-M4 — Nessa Dresses and Climbs

> **Status 2026-12-28: CURRENT.** [M3](M3-nessa-moves-and-speaks.md) closed today, and the UE 5.9 upgrade
> ([#60](https://github.com/Aridecan/mgaPub/issues/60)) is done. Scope agreed with Peter 2026-12-19.
>
> Three goals: **one code-heavy, one art, one pipeline** (Peter, 2026-12-19, reworded 2026-12-22). M4's code-heavy goal is
> movement, plus the camera (added 2026-12-28).
>
> This is a living tracking doc: check items off as they land.

## One-line goal

**In a packaged build, Nessa changes her clothes, pulls herself up onto a ledge, walks believably in
restraints, and speaks lines that came out of our own voice pipeline.**

## The X's this proves

| X | Why it could hurt the project if it's wrong late |
|---|---|
| **Clothing, from Marvelous Designer to the game** | Every character and outfit depends on it. It has to survive body scale, the bust shape, Motion Matching and the content tiers |
| **A hair base that can be copied** | Every hairstyle for the whole cast is built from it. A flaw found later means redoing all of them |
| **Restraints on top of Motion Matching** | They change stride length and upper-body animation. If the movement system can't take that, it has to change before more moves are built on it |
| **Animation that comes from a content tier** | The third tier mechanism, after behaviour and meshes, and the only one never tested. SuperSpicy depends on it |
| **Hanging and climbing on GMC** | M3's mantle is one short move. A ledge hang is a state she stays in, with its own movement rules |
| **Voice lines generated in bulk** | The script is large and will keep changing. Recording has to be a command, not a craft |

---

## Goal 1 — Movement: ledges, restraints and the camera

### Ledges: Definition of Done

Builds on M3's low mantle ([#50](https://github.com/Aridecan/mgaPub/issues/50)), using the heights in
[TB — Parkour Metrics](../technical-briefs/TB-parkour-metrics.md).

- [ ] **High mantle** (160–230 cm): jump, grab, pull up.
- [ ] **Ledge hang:** she can hold on, then climb up or drop.
- [ ] **Sideways movement** along a ledge while hanging.
- [ ] **Skirt and hair behave** while she hangs and climbs.

### Restraints: Definition of Done

**A restraint is a piece of clothing** (Peter, 2026-12-19). The base game has the code, the rules and the basic
animations. Each specific restraint is a clothing item in whichever tier suits it: Core, Spicy or SuperSpicy.

They're put on and taken off from a test menu. How they get applied or escaped in play is later work.

- [ ] **Wrists cuffed behind her back.**
- [ ] **Wrists cuffed in front.**
- [ ] **Ankles on a short chain**, with a shorter stride and lower speed, and no foot sliding.
- [ ] **Wrists and ankles together.**
- [ ] **Wrists stay the right distance apart** while she walks, turns and crouches.
- [ ] **Each restraint item names its type**, such as wrists behind or ankles chained. The type decides the
      rules and the basic animation, so a new restraint needs a mesh and settings, not code.
- [ ] **Core items: plain handcuffs and ankle cuffs**, safe to show on stream.
- [ ] **One SuperSpicy item that brings its own animation set.** It lives entirely in that tier's pack, and the
      base game never refers to it.
- [ ] **The wardrobe menu can't take a restraint off.** Only the test menu can.
- [ ] **The acceptance matrix checks the tier animation:** each configuration has the right items and sets, and
      the leak audit finds no SuperSpicy animation in the base game.

### Rules

These belong to the restraint type, so they're the same in every tier.

| Restraint | Effect |
|---|---|
| **Wrists cuffed**, front or back | No climbing or grabbing. No changing garments with sleeves |
| **Ankles on a chain** | Short steps. No running or jumping |
| **Feet tied together** | No walking at all. Not built in M4 |

### How it's built

- **Upper body:** a cuffed pose layered over Motion Matching, with the wrists held a fixed distance
  apart. The legs keep using the normal databases.
- **Chained ankles:** try lower speed plus stride warping first. If that looks wrong, use short-step
  clips in their own pose database.

### Camera: Definition of Done

Added by Peter, 2026-12-28: **all three on-foot modes**. The camera only orbits and zooms today, and any other framing
means editing the Blueprint. The design is in
[TB — Control State Machine](../technical-briefs/TB-control-state-machine.md).

- [ ] **First Person:** the view from her eyes, with nothing of her own head or hair in the way.
- [ ] **Third Person Direct:** the camera can be moved off centre, up, down and sideways, while the camera-adjust
      control is held (`Alt` + mouse, LB + right stick). It then stays there relative to her as she turns.
- [ ] **Third Person Pointer:** free cursor, right-drag to orbit, and WASD relative to the camera. The camera holds its
      direction while she turns.
- [ ] **Two separate switches:** First Person ↔ Direct, and Pointer on or off. Each mode has its own control set, and all
      of it can be rebound.
- [ ] **Movement looks right in every mode**, including Motion Matching when she moves sideways or backwards.
- [ ] **Core stays covered in First Person**, looking straight down.
- [ ] **No Blueprint edit is needed** to frame a dev-report shot, including her face up close.

**Click to move and click to interact are not in M4** (Peter, 2026-12-28). Finding a path to the clicked spot needs
navigation, which is out of M4 too.

**Done when**, in a packaged build, she climbs a high ledge, hangs from it and drops, and walks and turns
in each restraint without her feet sliding or her wrists drifting apart. The player can switch between all three camera
modes while she moves.

---

## Goal 2 — Art: clothes and hair

### Clothes: Definition of Done

Made in Marvelous Designer and fitted to Nessa's scale (0.941) and bust setting.

- [ ] **Fitted top.**
- [ ] **Loose skirt**, with cloth simulation.
- [ ] **Open jacket**, worn over the top.
- [ ] **Runners.** Each shoe stores its sole height, so she stands on the ground and not in it. It also
      stores a heel angle, fixed at 0 for now.
- [ ] **Wardrobe menu:** each piece goes on or off instantly. The menu enforces layer order and the tier
      rules.
- [ ] **No skin poking through** while she walks, runs, crouches or climbs. Skin under a garment is hidden.
- [ ] **Shoulder corrective bones**, done before the jacket is fitted.
- [ ] **Two-sided clothing material**, with a hook for showing the layer beneath. The hook does nothing yet.
      Core garments use it Opaque. The master also carries the `DamageCutsAlpha` switch, off
      ([CB — Clothing](../creative-briefs/CB-clothing.md) UC6).
- [ ] **Damage look on the fitted top** (Peter, 2026-12-27). Lines drawn at the seams and hem get a falloff when the
      textures are packed, and the material breaks it up with noise. A test slider runs `DamageState` from 0 to 1. The
      Core material spreads dirt from the lines, and a Spicy material on the same top cuts holes, with no floating
      outlines. Looks only: nothing in the game damages clothes yet.
- [ ] **Core can't show nudity.** Core underwear is part of the body and can't be removed. The leak audit
      confirms the Core build contains no nude option. Removing underwear needs the existing Spicy body.
- [ ] **Core undresses to underwear only in private.** The test level has one spot marked private. Elsewhere the
      menu won't take off the last outer layer, and it never does while she's restrained (Peter, 2026-12-27).

### Breast jiggle and strap dents: Definition of Done

Added by Peter, 2026-12-20. It was listed as out of scope the day before. How it works is in
[Character Pipeline](../gdd/character-pipeline.md#breast-jiggle-and-clothing).

- [ ] **Her breasts move with her** when she walks, runs, lands and climbs, and settle naturally.
- [ ] **Each garment stores a support value**, and what she's wearing sets how much movement there is. It also
      sets where they rest: the modelled shape with full support, lower without (Peter, 2026-12-23).
      Changing clothes changes it smoothly, with no pop.
- [ ] **Fitted clothes move with the body.** The fitted top follows the same bones, so nothing pokes through.
- [ ] **Simulated clothes react to the body.** The open jacket rests on her chest and moves with it, without
      jitter or cutting in.
- [ ] **It works across the bust range:** 0, Nessa's 0.5, and 1.
- [ ] **Core stays covered at the furthest the jiggle can reach.** The export check that proves her underwear
      covers her also runs at that limit.
- [x] **Extra edge loops on the body** at the nine agreed
      [dent positions](../gdd/character-pipeline.md#dent-positions), done in one pass before any garment is fitted.
- [ ] **Tight straps press into her skin.** The Core underwear's straps and hip band leave a slight dent, made
      offline as a shape, not simulated in the game. See
      [Strap Dents](../gdd/character-pipeline.md#strap-dents).

### Hair base: Definition of Done

The current hair is a good prototype, and this replaces it. It improves the
[2AM method](../gdd/character-pipeline.md#modelling-technique-2am-method) (Peter, 2026-12-19).

The base is a sphere around the head with three edge loops:

| Loop | What it is |
|---|---|
| **1** | The lower edge, against the skin. This is the skullcap |
| **2** | Extruded out from loop 1. The strands start here |
| **3** | The top of the hair |

This removes the old piece that ran from the skull out to the hair.

- [ ] **Base mesh built and saved as a template**, split into a front and a back.
- [ ] **The weld points never move.** The vertices along the split stay where the template puts them, so any
      front fits any back. They also keep matching normals and follow the head bone only, so the seam doesn't
      show or open when the hair moves.
- [ ] **An export check** compares every hair mesh with the template and refuses one whose weld points moved.
- [ ] **Template carries the rest of the hair rules:** shared origins, strand bones, and the sections that
      [hats hide](../gdd/character-pipeline.md).
- [ ] **Two hairstyles from the one base:** a new long style for Nessa and a clearly different short one. The
      two fronts and two backs all fit each other.
- [ ] **The long back hair moves.** Chaos Cloth or the strand bones: choose one and write down why. M3
      didn't reach this decision.

**Done when**, in a packaged build, she puts on and takes off all four garments in any allowed order, and
swaps between hairstyles with no visible seam. She can run and land in each outfit, and the jiggle suits what
she's wearing without disturbing it.

---

## Goal 3 — Pipeline: the start of AI voices

M3 built the back half: a line's recording gets a face animation, and both go into a voice pack
([TB — Voice Lines](../technical-briefs/TB-voice-lines.md)). M4 adds the front half, which turns a line's
text into the recording. Voice is the one exception to the human-made content rule
([Audio Direction](../gdd/audio-direction.md)).

### Definition of Done

- [ ] **Licences cleared in writing** before anything is built on a tool. See the table below.
- [x] **Nessa's voice designed** from a written description (Peter, 2026-12-19). No real person's voice is
      copied. The description, settings and sample clip are kept, so the voice can be made again.
- [x] **Tool chosen** by generating the same few lines in each candidate. Peter judges the acting.
- [ ] **One command generates takes** from the text and acting direction already stored on each
      `UDialogueWave`.
- [ ] **The chosen take goes through M3's solve and bake** into `LocVoice_Base_EN`.
- [ ] **About 20 lines** covering several emotions.
- [ ] **Changing a line's text marks its recording as out of date**, and only that line is regenerated.

**Done when** the 20 lines play in a packaged build with her mouth in sync, and changing one needs no hand
work except picking the take.

### Tools and licences

How it all works, with exact versions and an install guide: `//mga/AudioArt/Voice/README.md` in Perforce.

Checked 2026-12-19 from the projects' own pages. This is our reading, not legal advice.

| Tool | Use | Licence | Open question |
|---|---|---|---|
| **[Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)** | Designs the voice and speaks the lines. **Chosen** | Apache 2.0 | None |

- **IndexTTS 2.5 was tested and isn't needed** (2026-12-22). In a blind test of 84 clips, Qwen3-TTS had the most
  usable takes (9 of 12; the best IndexTTS method had 7 of 12) and sounded the most like Nessa.
- **Happy lines were Qwen's weak spot, now fixed** (2026-12-22). A second blind test picked two new samples: one for
  excited lines (all 6 usable) and one for warm, happy lines (5 of 6).
- **Ruled out: Mozilla Common Voice.** Its terms forbid cloning or imitating any speaker's voice.
- **Not to be used as a sample: the Ovani voice pack** from M3. Its terms forbid AI training.

---

## Explicit non-goals (out of M4)

- **Movement:** pipe and ladder climbing (M5), vaults, wall-kicks, rolls, swinging, sprint, foot placement on
  stairs and slopes.
- **Camera:** the drone's battery, damage and widgets, vehicle cameras, click to move and click to interact.
- **Restraints:** applying, escaping or struggling, grappling, feet tied together, a Spicy restraint item (it
  would work the same way as the SuperSpicy one).
- **Clothes:** high heels, hats, animated dressing, taking damage in play (durability, hits, repair; the look on the fitted top is in), pockets, extra Spicy garments, clothes that press
  or lift the breasts into a different shape, strap dents beyond the Core underwear, and
  Chaos Flesh running in the game. Knee
  corrective bones wait unless a crouch looks bad in the skirt.
- **Voice:** the rest of the cast, other languages, the full script, conversations, subtitles.
- **Everything else:** saves, the almanac and day/night cycle, NPCs and navigation, combat, the Linux build ([M5](M5-planning.md)),
  and the teaser as a deliverable.

---

## Workstreams

| # | Workstream | Owner | Depends on |
|---|---|---|---|
| **1** | First-week tests ([#63](https://github.com/Aridecan/mgaPub/issues/63)) | Split | M3 closed, UE 5.9 |
| **2** | Hair base, then the two hairstyles ([#64](https://github.com/Aridecan/mgaPub/issues/64), [#65](https://github.com/Aridecan/mgaPub/issues/65)) | Peter models, Claude writes the export check | — |
| **3** | Shoulder corrective bones ([#66](https://github.com/Aridecan/mgaPub/issues/66)) | Peter | — |
| **4** | Garments ([#67](https://github.com/Aridecan/mgaPub/issues/67)) | Peter | 1, the body's extra edge loops, and 3 for the jacket |
| **4b** | Breast jiggle, support values per garment, then strap dents ([#72](https://github.com/Aridecan/mgaPub/issues/72)) | Split: Claude writes the C++ and the export check, Peter the Anim Blueprint and the tuning | The bare setup needs nothing; support values need one garment from 4 |
| **5** | Wardrobe menu and layer rules ([#68](https://github.com/Aridecan/mgaPub/issues/68)) | Split: Claude writes the C++, Peter the widget | One garment from 4 |
| **6** | High mantle and ledge hang ([#69](https://github.com/Aridecan/mgaPub/issues/69)) | Split: Claude writes the C++, Peter the editor work | 1 |
| **7** | Voice pipeline ([#70](https://github.com/Aridecan/mgaPub/issues/70)) | Claude drives, Peter picks the voice and the takes | 1 |
| **8** | Restraints and the tier animation set ([#71](https://github.com/Aridecan/mgaPub/issues/71)) | Split | 1 and 6; 4 and 5, because restraints are clothing |
| **9** | Camera modes and their control sets ([#78](https://github.com/Aridecan/mgaPub/issues/78)) | Split: Claude writes the C++, Peter the Blueprint and input assets | Nothing. Direct first, then First Person, then Pointer |

### First-week tests

Each answers a question that could change the plan:

1. **Can one simple garment get from Marvelous Designer into a packaged build?** Use a fitted top, and run it
   with a rough jiggle, because that shows early whether the two get along. If the body's extra edge loops aren't in
   yet, treat this top as a throwaway.
2. **Are there ledge clips we can use?** Check Epic's Game Animation Sample (owned, not downloaded).
3. **Does stride warping look right** at a chained step length?
4. **Can we use the voice tools?** Answered 2026-12-22: Qwen3-TTS does both jobs and is Apache 2.0, so
   IndexTTS's licence no longer matters.

### Sequencing

1. **The tests come first.**
2. **The hair base, the body's extra edge loops and the shoulder bones come next.** The loops go in before any
   garment is fitted, and the shoulder bones before the jacket.
3. **Garments and hairstyles run beside climbing and the voice pipeline.** The first two are mostly Peter's
   time and the other two mostly Claude's.
4. **Restraints come last**, because they touch both movement and clothes.
5. **Each weekly build carries whatever has landed.**

### If it's too big

M4 is bigger than M3. Cut in this order:

1. The strap dents. Nothing else waits for them. Keep the extra edge loops, because adding them later means
   redoing finished garments.
2. The damage look. Keep SARE.R set aside for the lines, so finished garments don't need repacking.
3. Sideways movement on a ledge.
4. The second hairstyle. The base is then less well proven.
5. Wrists cuffed in front. Behind the back is the harder case, so keep that one.
6. Pointer mode (place in this order proposed, not agreed). Nothing else in M4 needs it.

### Risks

| Risk | What we do |
|---|---|
| **No usable ledge clips** | Buy or hand-animate them, or ship the high mantle alone |
| **Stride warping looks wrong on a chain** | Make short-step clips with their own pose database |
| **The skirt misbehaves while climbing** | Limit or pause its simulation during the climb |
| **The jiggle upsets the simulated jacket** | Limit how far the jiggle can travel, or raise the jacket's support value. Last resort: pin the jacket's chest panel to the body |
| **Neither voice tool is good enough, or allowed** | Close the goal with a written answer. The other two don't wait for it |
| **UE 5.9 breaks something** | M4 doesn't start until a weekly build has passed on 5.9 |

## Milestone close

CoreX milestones prove technology, so M4 **doesn't get the staged bug pass** in
[Release Process](release-process.md). M4 closes when all three goals' "done when" statements are true in a
published build.

## Related

- [CoreX-M3 — Nessa Moves and Speaks](M3-nessa-moves-and-speaks.md) · [M3 candidates](M3-candidates.md)
- [CB — Clothing](../creative-briefs/CB-clothing.md) · [CB — Restraint Escape](../creative-briefs/CB-restraint-escape.md) · [CB — Traversal](../creative-briefs/CB-traversal.md)
- [TB — Parkour Metrics](../technical-briefs/TB-parkour-metrics.md) · [TB — Voice Lines](../technical-briefs/TB-voice-lines.md)
- [Character Pipeline](../gdd/character-pipeline.md) · [Traversal](../gdd/traversal.md) · [Content Architecture & DLC](../gdd/content-and-dlc.md)
