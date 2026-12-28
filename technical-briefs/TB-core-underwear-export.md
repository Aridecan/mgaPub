# TB - Core Underwear Export

## Overview

This brief adds the **Core body underwear**: a garment that is part of the Core FemaleBase skeletal mesh, so that the base game's body is streamer-safe by construction. It covers four pieces: the asset, the Blender export, the export validator, and a Blender stream-safe switch for working on the character live.

> Status: **scripts built + tested 2026-12-01 on a stand-in garment** (`mga/tools/blender/`: `export_femalebase.py`, `validate_femalebase_fbx.py`, `stream_safe.py`). Waiting on the real `Underwear` + `StreamCover`. Sits between CoreX-M2 WS7 (done) and WS4 (megablock).

**Why now:** Peter wants to start streaming the game's creation. The rule that makes that safe already exists in [content-and-dlc](../gdd/content-and-dlc.md): **Base/Core meets the Twitch VTuber minimum-cover standard**, and the [Delivery Girl tier boundary](../creative-briefs/CB-delivery-girl.md) says the Core body is *featureless with the Twitch-safe areas covered*. Today the Core body is featureless but not covered. This closes that gap.

**How it relates to clothing damage:** in Core, damage never removes a garment ([Content & DLC](../gdd/content-and-dlc.md), 2026-12-27), but the player can undress her down to underwear in private places, so the underwear must meet the coverage standard. Because it's part of the body mesh, it can't be damaged or removed by construction, with no runtime rule needed. The consequence is on the Spicy side: Spicy overrides the whole body, so the Spicy body has no underwear, and damageable, removable underwear needs a **separate underwear garment authored for Spicy**, built when the clothing system is. Not in scope here.

---

## Decisions

| # | Decision | Rejected |
|---|----------|----------|
| D1 | Underwear is **its own Blender object**, added to the **Core export only**. UE imports it as a **separate material section of `SK_FemaleBase_Core`**. | Joining into the Body mesh (changes Body's vertex count, so Core and Spicy can't be compared vertex by vertex). Joining and deleting covered skin (Core and Spicy topology diverge, so weight and fit parity between tiers is lost). |
| D2 | The **export script derives** the underwear's skin weights and its `Bust` morph from the body, **every export**. Peter models only. | Hand-authored weights and bust shape (they drift whenever the body changes). A hand-override path (more logic for a case we don't have). |
| D3 | **One shared underwear set** for every female character, recoloured per character through the palette like the body. | Per-character underwear (it would turn into the clothing system). |
| D4 | Streamer safety is a **validator assertion** (`StreamCover`), not something eyeballed. | Relying on visual review. The leak-audit gate can't see this: it checks for tier content in base containers, not for what the base body looks like. |
| D5 | A Blender **Stream Safe switch** covers working on the .blend live, because the Basis of `Body` is the explicit body. | Handling it by hand before each stream. |

---

## 1. Asset (Peter)

In the FemaleBase .blend (`VisualArt/blender/characters/FemaleBase/LessonNN.blend`):

- **Object `Underwear`**: a mesh, no parent requirement (the export binds it to the rig). Model it **over the Core-state body**, with `CoreRemove` at 1.0 and `Bust` at 0. That is the rest shape the Core export folds into, so it's the shape the underwear is bound against. The garment must also clear the **explicit** body (`CoreRemove` 0) everywhere it covers. The real garment does this (authored in Marvelous Designer, shrinkwrapped in Blender 2026-12-02), so nothing shows even if `CoreRemove` slips in the .blend.
- **Coverage:** the [Twitch VTuber minimum-cover standard](../gdd/content-and-dlc.md): genitals, buttocks, hips, nipples, underbust. Fully opaque, no sheer or cut-out areas that read as implied nudity. Re-check against the live policy before ship and marketing claims (snapshot in `mga/reference/twitch-vtuber-coverage-policy.md`).
- **Material:** one slot, named `Underwear`, on the master character material's zone convention. It gives UE its own section and MI.
- **No shape keys, no vertex groups, no Armature modifier needed.** The export creates them. Any that exist are replaced.
- **Vertex group `StreamCover` on `Body`:** paint weight 1 on every Body vertex that must be covered (the Twitch areas, with a small margin). The validator reads it (section 3). It exists only to drive the check. The export removes it, and it's never a bone.

## 2. Export (`mga/tools/blender/export_femalebase.py`)

**Core variant**, after the existing steps (fold `CoreRemove` into Basis, re-base `Bust`, delete `CoreRemove`, reset custom normals). Steps 1-3 run with `rig` in **Rest Position**, so the Body that the weight transfer reads is the bind pose. Before step 1 the script moves the Underwear mesh into Body's object space and gives it Body's parenting, so it exports exactly like Body:

1. **Weights.** Add a Data Transfer modifier on `Underwear`, source `Body`, vertex groups, *Nearest Face Interpolated*, all source groups. Apply it. Then remove the `StreamCover` group and any group with no bone in `rig`, normalize all weights, and limit to 4 influences per vertex (UE's default; matches the body).
2. **Armature.** Add an Armature modifier to `rig`, with Preserve Volume off (same as the body).
3. **Bust morph.** Each Underwear vertex finds the **nearest point on Body's surface** (at `Bust` 0) and moves by that point's Bust delta, interpolated across the face (`poly_3d_calc`). The moved positions become the Underwear shape key `Bust` (relative to a new `Basis`). The key is named `Bust` like the body's, so UE's single `Bust` morph drives both sections. Nothing at spawn changes (see [character-pipeline](../gdd/character-pipeline.md) → Spawn-Time Pipeline, step 2). *Built 2026-12-01 instead of the Surface Deform first specified:* Surface Deform's bind refuses targets with concave polygons or edges shared by 3+ faces, and the Lesson60 Body has both (18 concave polygons, 1 three-face edge). For a garment that sits close to the skin, nearest-point transfer gives the same result with no topology requirements.
4. **Export set.** `Body`, `Face`, `Eyes`, `Underwear`, `rig`.

**Spicy variant:** unchanged. `Underwear` is never selected, so it can never reach the Spicy FBX (which doesn't need it), and Spicy content can never reach Core through it.

**Errors that stop the export** (fail loudly, no FBX written):
- no `Underwear` object, or it has no polygons;
- the Body has no `Bust` key, or the `Underwear` object isn't in the active view layer (excluded collection);
- after the weight transfer, any Underwear vertex weighs nothing;
- `Body` has no `StreamCover` group.

The report JSON gains `underwear_verts`, `underwear_keys` and `underwear_groups`.

## 3. Validation (`mga/tools/blender/validate_femalebase_fbx.py`)

The existing checks stay. Underwear is its own object, so the Core vs Spicy **Body** comparison is unaffected. Changes:

- **Mesh sets.** Core = `{Body, Face, Eyes, Underwear}`, Spicy = `{Body, Face, Eyes}`. Spicy carrying `Underwear` is a FAIL (it would mean the export set leaked).
- **Underwear.** Morphs exactly `[Basis, Bust]`, every vertex weighted, sums ~1, no orphan groups.
- **Coverage (the streamer-safety assertion).** This runs on the **Core FBX**. The check runs at `Bust` 0, 0.5 (Nessa) and 1. The `StreamCover` vertex ids come from the .blend (the FBX doesn't carry that group, and the vertex order is preserved). For each covered Body vertex, cast a ray outward along its normal against `Underwear`:
  - **hit within 1.5 cm** → covered;
  - **no hit** → FAIL: *uncovered*;
  - **hit beyond 1.5 cm** → FAIL: *gap* (the garment floats, and the skin would show at grazing angles).

  *Gap limit raised from 1.0 to 1.5 cm on 2026-12-02 (Peter).* The real garment's crotch is shaped over the **explicit** body, which keeps it covered in Blender even at `CoreRemove` 0 and removes the camel toe for Twitch. That leaves it standing about 1.1 cm off the flatter Core crotch on purpose. The skin in **bridged areas** (the cleft between the buttocks, the cleavage under the gore) is left out of `StreamCover`, because the fabric bridges it by design.

  Then cast inward along the normal, up to 0.5 cm: a hit means the garment sits **inside** the skin. That's a FAIL: *poke-through*, the skin renders over the garment.

  All three report counts plus the worst vertex ids, so Peter can select them in Blender. The distances are in Blender centimetres at Meghan's 170 cm scale. They're starting values to tune once there's a real garment, not decided numbers.
- **Orientation** (added 2026-12-02). Every Underwear face, and every custom normal, must point away from the nearest Body surface. The first real export shipped the bra with its faces flipped, and it rendered inside-out in UE. Inward faces or normals are a FAIL that lists the face ids.
- The validator **exits 1 on any FAIL**, as it does today.

**Bust range:** `Bust` 0 is the maximum (G) and 1 the reduction extreme (AA). The check samples both ends plus Nessa's 0.5 rather than assuming the ends bound the middle. **Ray directions** are vertex normals smoothed over the 1-ring (2 passes): inside the region `CoreRemove` collapses, the skin folds on itself, so single-vertex normals point anywhere (without smoothing, 3 midline crotch vertices false-flagged on the test garment).

## 4. Stream Safe switch (`mga/tools/blender/stream_safe.py`, an add-on)

Pure ASCII, like the other tools. Installed once in Peter's Blender user prefs.

- **An add-on preference `Stream Safe` (on/off).** It's stored in user prefs, not in any .blend, so it applies to **every file Blender opens**, including a freshly bumped LessonNN.
- **While on, it holds the following** at file load (`load_post`), after undo/redo, and on a 0.5 s timer, as a backstop for anything else that changes them:
  - `Body` → `CoreRemove` value = 1.0; `show_only_shape_key` off; the key isn't muted.
  - `Underwear` visible in the viewport and in renders, and its collection isn't excluded.
- **Mode guard:** entering **Edit or Sculpt mode on `Body`** is bounced back to Object mode, with a status-bar message. In those modes Blender shows the active key's cage, which is the explicit Basis, regardless of `CoreRemove`'s value. Body edits happen off stream. `Face`, `Eyes`, `Underwear` and hair are unaffected.
- **Indicator:** a red `STREAM SAFE` label in the 3D viewport header while it's on, and a red `NOT STREAM SAFE` label when `Body` shows the explicit state. Check it before going live.
- **Out of scope:** nothing outside the FemaleBase objects is touched. Texture-paint views of the explicit UV regions are not guarded. Don't paint those areas on stream.

The switch is a guard against accidents, not a lock. It can be turned off from the same panel. Turning it off isn't the risk; forgetting to turn it on is, which is what the header label is for.

## 5. UE (Peter)

1. Reimport `/Game/MGA/Characters/FemaleBase/SK_FemaleBase_Core` from the new Core FBX. Expect a **new material section** and the `Bust` morph covering it.
2. Make an underwear MI from the master character material and assign it to the section. Its colours are palette zones, so Nessa's `DA_Nessa` colour entries need an underwear colour (default: a neutral dark).
3. Check: PIE with Nessa at her bust value (0.5) shows no skin through the garment. The packaged acceptance matrix is unaffected (its body probe checks asset identity, not appearance).
4. **Spicy is not touched.** `SK_FemaleBase_Spicy` keeps its current import.

## How to run

```powershell
$blender = 'C:\Program Files\Blender Foundation\Blender 5.2\blender.exe'
& $blender -b <LessonNN.blend> --python D:\Aridecan\mga\tools\blender\export_femalebase.py -- --out D:/Aridecan/export
& $blender -b --factory-startup --python D:\Aridecan\mga\tools\blender\validate_femalebase_fbx.py -- D:/Aridecan/export/FemaleBase_Core.fbx D:/Aridecan/export/FemaleBase_Spicy.fbx <LessonNN.blend>
```

The export runs with user prefs (it needs Auto-Rig Pro); the validator runs with `--factory-startup`. The validator prints `VALIDATE_REPORT=` JSON and exits 1 on any FAIL; coverage failures list vertex ids to select on `Body`. Stream Safe: *Preferences → Add-ons → Install from Disk* → `stream_safe.py`, then the **Stream** tab in the 3D viewport sidebar.
## Done when

- [ ] `Underwear` modelled, `StreamCover` painted on `Body`.
- [ ] `export_femalebase.py` writes the Core FBX with Underwear, derived weights and `Bust`; the Spicy FBX is unchanged.
- [ ] `validate_femalebase_fbx.py` passes, including coverage at Bust 0, 0.5 and 1.
- [ ] Stream Safe add-on installed; opening the .blend with it on shows the covered body and refuses Body edit/sculpt.
- [ ] `SK_FemaleBase_Core` reimported with the underwear section + MI, submitted to P4 on a numbered CL.
- [ ] A packaged Core build (no tiers) shows Nessa in underwear.

## Open items

- Underwear **style and colour** (Peter's design call).
- The **Spicy-side removable underwear garment**: belongs with the clothing system, not this brief.
- **Backfaces** (seen in game 2026-12-02): the underwear is single-layer, so the gore disappears when the camera sees it from behind. The real fix is the two-sided clothing master (recorded in [M3 candidates](../milestones/M3-candidates.md) under Clothing). Until then, the underwear MI can switch on **Two Sided** under *Material Property Overrides*, without changing `M_Master_Character`.
- Whether the Core textures' explicit-region zones still need a neutral fill once the underwear covers them. They're still visible through any gap the coverage tolerance allows, so keep them neutral for now.
