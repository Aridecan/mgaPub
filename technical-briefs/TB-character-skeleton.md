# TB - Character Skeleton (MetaHuman-Compatible)

## Overview

This brief defines the skeleton MGA's characters rig to, and the bone-name checklist to follow at rig time. It exists because the choice of skeleton is a **one-time, project-wide commitment**: the skeleton is shared by every body variant, every garment, and every animation asset, so changing it later means re-skinning all of them.

**Decision: target the MetaHuman body skeleton, not Manny/Quinn.**

MetaHuman is a superset of Manny's deforming skeleton, so adopting it costs nothing in animation compatibility and buys per-toe articulation plus access to MetaHuman-targeted animation, Control Rig and Fab assets. The measured comparison is below.

> Status: **planned, not executed.** Recorded 2026-08-22, before the body mesh was rigged.

---

## The measured comparison

Bone-name sets extracted from the shipping UE 5.8 assets:

| Skeleton | Asset | Bones |
|---|---|---|
| Manny / Quinn | `Templates/TemplateResources/High/Characters/Content/Mannequins/Meshes/SK_Mannequin.uasset` | **159** |
| MetaHuman body | `Engine/Plugins/MetaHuman/MetaHumanCharacter/Content/Body/IdentityTemplate/SKM_Body.uasset` | **342** |

Breakdown of the two sets:

| Group | Count | In Manny | In MetaHuman |
|---|---|---|---|
| Core deforming skeleton | 80 | yes | yes |
| Body corrective / helper joints | 70 | yes | yes |
| IK + weapon + virtual bones | 11 | **yes** | **no** |
| Toe bones | 20 | no | **yes** |
| Finger corrective joints | 172 | no | **yes** |

**Two findings that matter:**

1. **MetaHuman is a superset of Manny's *deforming* skeleton, exactly.** All 150 of Manny's real joints - including the whole corrective set (`ankle_bck`, `calf_kneeBack`, `clavicle_scap`, `thigh_twistCor`, `upperarm_bicep`, `wrist_inner`, ...) - are present in MetaHuman under identical names. Epic aligned the UE5 mannequin to MetaHuman. Retargeting between them is therefore name-identical on every driven chain.

2. **MetaHuman has no IK bones at all.** `ik_foot_root`, `ik_foot_l/r`, `ik_hand_root`, `ik_hand_l/r`, `ik_hand_gun`, `weapon_l/r` exist on Manny and are absent from `SKM_Body`. So do two more virtual bones under `root`, **`center_of_mass` and `interaction`**. The name-grep filter below missed them; the 2026-11-12 hierarchy dump found them, making 11 Manny-only bones, not 9. These are non-deforming virtual bones, but a large amount of third-party animation and most standard UE locomotion / foot-IK setups reference them. **They must be added back.** This is the one place where "just use MetaHuman" silently loses something.

### Reproducing this comparison

    grep -aoE '[A-Za-z][A-Za-z0-9_]{2,40}' <asset>.uasset \
      | grep -E '_(l|r)$|^(root|pelvis|spine_[0-9]+|neck_[0-9]+|head|ik_.*)$' \
      | sort -u

Reads FName-table strings straight out of the `.uasset`. Adjacent table entries occasionally glue together, producing junk like `ssVfoot_l` - filter entries whose tail is itself a known bone, but whitelist `ik_*` or that filter eats `ik_foot_l`. **This yields names only, not hierarchy** - see *Dumping the authoritative hierarchy* below.

---

## Adoption tiers

Because MetaHuman is a superset of Manny, this is not a binary choice. Three coherent targets:

| Tier | Bones | What you get | What it costs |
|---|---|---|---|
| **A - Manny only** | 159 | Baseline compatibility | No toes. The original plan. |
| **B - Manny + MH toes + IK bones** (recommended) | 179 | Per-toe articulation, MetaHuman-compatible naming, IK bones retained | 20 extra bones |
| **C - Full MetaHuman + IK bones** | 353 | Tier B plus MetaHuman-grade hand deformation | 172 finger correctives that are **driven by the RBF pose-driver solver in `ABP_Body_PostProcess`, not by animation** - adopting them means adopting that solver and its DNA-driven pipeline |

**Recommended: Tier B.** It is a strict subset of MetaHuman, so it retargets from MetaHuman content unchanged (absent target bones are simply not driven), and a strict superset of Manny's deforming set. The 172 finger correctives are a deformation-quality system coupled to MetaHuman's DNA/body pipeline - MGA's characters are custom and stylised, and that coupling can be taken later without re-skinning, since adding non-deforming corrective joints does not invalidate existing weights.

> **Decision 2026-11-12 (Peter): Tier C, the full union of both skeletons (353 bones).** The first character is rigged **by hand in Blender** (no Auto-Rig Pro). The 172 finger correctives are included for exact MetaHuman name and hierarchy compatibility. They stay at rest until weighted and driven, because in MetaHuman an RBF pose-driver solver moves them, not keyframes.
>
> **Staged build (2026-11-12, refines the above):** Tier C is the target *name space*, but it is built in stages:
>
> | Stage | Bones | Count | When |
> |---|---|---|---|
> | 1 | Main + twist + IK/helper | **111** (84 + 16 + 11) | Now: the animation-compatible skeleton |
> | 2 | Body correctives | +70 | As creasing shows up, but **before clothing is skinned in volume** |
> | 3 | Finger correctives | +172 | Optional; may never be needed |
>
> Stage 1 alone is animation-compatible. Correctives are not keyed in Manny or MetaHuman animations (a post-process Anim BP drives them at runtime), so leaving them out breaks nothing. Correctives are **deforming** bones, though, so adding one later means a local re-weight on the body *and* on every garment already skinned there. That is why stage 2 should land before clothing production. Per-bone classification: `mga/reference/skeletons/bone_classes.md`.

---

## Bone checklist

### 1. Core deforming skeleton - 80 (shared by Manny and MetaHuman)

  `ball_l`  `ball_r`  `calf_l`  `calf_r`
  `calf_twist_01_l`  `calf_twist_01_r`  `calf_twist_02_l`  `calf_twist_02_r`
  `clavicle_l`  `clavicle_r`  `foot_l`  `foot_r`
  `hand_l`  `hand_r`  `head`  `index_01_l`
  `index_01_r`  `index_02_l`  `index_02_r`  `index_03_l`
  `index_03_r`  `index_metacarpal_l`  `index_metacarpal_r`  `lowerarm_l`
  `lowerarm_r`  `lowerarm_twist_01_l`  `lowerarm_twist_01_r`  `lowerarm_twist_02_l`
  `lowerarm_twist_02_r`  `middle_01_l`  `middle_01_r`  `middle_02_l`
  `middle_02_r`  `middle_03_l`  `middle_03_r`  `middle_metacarpal_l`
  `middle_metacarpal_r`  `neck_01`  `neck_02`  `pelvis`
  `pinky_01_l`  `pinky_01_r`  `pinky_02_l`  `pinky_02_r`
  `pinky_03_l`  `pinky_03_r`  `pinky_metacarpal_l`  `pinky_metacarpal_r`
  `ring_01_l`  `ring_01_r`  `ring_02_l`  `ring_02_r`
  `ring_03_l`  `ring_03_r`  `ring_metacarpal_l`  `ring_metacarpal_r`
  `root`  `spine_01`  `spine_02`  `spine_03`
  `spine_04`  `spine_05`  `thigh_l`  `thigh_r`
  `thigh_twist_01_l`  `thigh_twist_01_r`  `thigh_twist_02_l`  `thigh_twist_02_r`
  `thumb_01_l`  `thumb_01_r`  `thumb_02_l`  `thumb_02_r`
  `thumb_03_l`  `thumb_03_r`  `upperarm_l`  `upperarm_r`
  `upperarm_twist_01_l`  `upperarm_twist_01_r`  `upperarm_twist_02_l`  `upperarm_twist_02_r`

### 2. Body corrective joints - 70 (shared by Manny and MetaHuman)

  `ankle_bck_l`  `ankle_bck_r`  `ankle_fwd_l`  `ankle_fwd_r`
  `calf_correctiveRoot_l`  `calf_correctiveRoot_r`  `calf_kneeBack_l`  `calf_kneeBack_r`
  `calf_knee_l`  `calf_knee_r`  `calf_twistCor_02_l`  `calf_twistCor_02_r`
  `clavicle_out_l`  `clavicle_out_r`  `clavicle_pec_l`  `clavicle_pec_r`
  `clavicle_scap_l`  `clavicle_scap_r`  `lowerarm_bck_l`  `lowerarm_bck_r`
  `lowerarm_correctiveRoot_l`  `lowerarm_correctiveRoot_r`  `lowerarm_fwd_l`  `lowerarm_fwd_r`
  `lowerarm_in_l`  `lowerarm_in_r`  `lowerarm_out_l`  `lowerarm_out_r`
  `spine_04_latissimus_l`  `spine_04_latissimus_r`  `thigh_bck_l`  `thigh_bck_lwr_l`
  `thigh_bck_lwr_r`  `thigh_bck_r`  `thigh_correctiveRoot_l`  `thigh_correctiveRoot_r`
  `thigh_fwd_l`  `thigh_fwd_lwr_l`  `thigh_fwd_lwr_r`  `thigh_fwd_r`
  `thigh_in_l`  `thigh_in_r`  `thigh_out_l`  `thigh_out_r`
  `thigh_twistCor_01_l`  `thigh_twistCor_01_r`  `thigh_twistCor_02_l`  `thigh_twistCor_02_r`
  `upperarm_bck_l`  `upperarm_bck_r`  `upperarm_bicep_l`  `upperarm_bicep_r`
  `upperarm_correctiveRoot_l`  `upperarm_correctiveRoot_r`  `upperarm_fwd_l`  `upperarm_fwd_r`
  `upperarm_in_l`  `upperarm_in_r`  `upperarm_out_l`  `upperarm_out_r`
  `upperarm_tricep_l`  `upperarm_tricep_r`  `upperarm_twistCor_01_l`  `upperarm_twistCor_01_r`
  `upperarm_twistCor_02_l`  `upperarm_twistCor_02_r`  `wrist_inner_l`  `wrist_inner_r`
  `wrist_outer_l`  `wrist_outer_r`

### 3. IK + weapon + virtual bones - 11 (Manny only; **must be added manually**)

  `ik_foot_l`  `ik_foot_r`  `ik_foot_root`  `ik_hand_gun`  `ik_hand_l`
  `ik_hand_r`  `ik_hand_root`  `weapon_l`  `weapon_r`  `center_of_mass`  `interaction`

Hierarchy (from the dump):

    root
    +-- ik_foot_root  -> ik_foot_l, ik_foot_r
    +-- ik_hand_root  -> ik_hand_gun -> ik_hand_l, ik_hand_r
    +-- center_of_mass
    +-- interaction
    hand_l -> weapon_l        hand_r -> weapon_r

Note that `ik_hand_l` and `ik_hand_r` hang off **`ik_hand_gun`**, not directly off `ik_hand_root`.

### 4. Toe bones - 20 (MetaHuman only; the reason for this brief)

  `bigtoe_01_l`  `bigtoe_01_r`  `bigtoe_02_l`  `bigtoe_02_r`
  `indextoe_01_l`  `indextoe_01_r`  `indextoe_02_l`  `indextoe_02_r`
  `littletoe_01_l`  `littletoe_01_r`  `littletoe_02_l`  `littletoe_02_r`
  `middletoe_01_l`  `middletoe_01_r`  `middletoe_02_l`  `middletoe_02_r`
  `ringtoe_01_l`  `ringtoe_01_r`  `ringtoe_02_l`  `ringtoe_02_r`

Five toes per foot, **two joints each**, parented under `ball_l` / `ball_r`:

    foot_l
    +-- ball_l
        +-- bigtoe_01_l     -> bigtoe_02_l
        +-- indextoe_01_l   -> indextoe_02_l
        +-- middletoe_01_l  -> middletoe_02_l
        +-- ringtoe_01_l    -> ringtoe_02_l
        +-- littletoe_01_l  -> littletoe_02_l

Note the naming is `indextoe` / `littletoe`, **not** `index` / `pinky` as on the hand - the hand and foot use different vocabularies. Getting this wrong silently breaks MetaHuman asset compatibility.

### 5. Finger corrective joints - 172 (MetaHuman only; Tier C only)

By suffix family:

- `_bulge_` - 28 bones
- `_dip_` - 8 bones
- `_half_` - 28 bones
- `_in_` - 20 bones
- `_mcp_` - 10 bones
- `_palm_` - 8 bones
- `_palmMid_` - 8 bones
- `_pip_` - 10 bones
- `_side_inn_` - 22 bones
- `_side_out_` - 22 bones
- `_slide_` - 8 bones

<details><summary>Full list</summary>

  `index_01_bulge_l`  `index_01_bulge_r`  `index_01_half_l`  `index_01_half_r`
  `index_01_mcp_l`  `index_01_mcp_r`  `index_01_palmMid_l`  `index_01_palmMid_r`
  `index_01_palm_l`  `index_01_palm_r`  `index_01_side_inn_l`  `index_01_side_inn_r`
  `index_01_side_out_l`  `index_01_side_out_r`  `index_02_bulge_l`  `index_02_bulge_r`
  `index_02_dip_l`  `index_02_dip_r`  `index_02_half_l`  `index_02_half_r`
  `index_02_in_l`  `index_02_in_r`  `index_02_pip_l`  `index_02_pip_r`
  `index_02_side_inn_l`  `index_02_side_inn_r`  `index_02_side_out_l`  `index_02_side_out_r`
  `index_03_bulge_l`  `index_03_bulge_r`  `index_03_half_l`  `index_03_half_r`
  `index_03_in_l`  `index_03_in_r`  `index_metacarpal_slide_l`  `index_metacarpal_slide_r`
  `middle_01_bulge_l`  `middle_01_bulge_r`  `middle_01_half_l`  `middle_01_half_r`
  `middle_01_mcp_l`  `middle_01_mcp_r`  `middle_01_palmMid_l`  `middle_01_palmMid_r`
  `middle_01_palm_l`  `middle_01_palm_r`  `middle_01_side_inn_l`  `middle_01_side_inn_r`
  `middle_01_side_out_l`  `middle_01_side_out_r`  `middle_02_bulge_l`  `middle_02_bulge_r`
  `middle_02_dip_l`  `middle_02_dip_r`  `middle_02_half_l`  `middle_02_half_r`
  `middle_02_in_l`  `middle_02_in_r`  `middle_02_pip_l`  `middle_02_pip_r`
  `middle_02_side_inn_l`  `middle_02_side_inn_r`  `middle_02_side_out_l`  `middle_02_side_out_r`
  `middle_03_bulge_l`  `middle_03_bulge_r`  `middle_03_half_l`  `middle_03_half_r`
  `middle_03_in_l`  `middle_03_in_r`  `middle_metacarpal_slide_l`  `middle_metacarpal_slide_r`
  `pinky_01_bulge_l`  `pinky_01_bulge_r`  `pinky_01_half_l`  `pinky_01_half_r`
  `pinky_01_mcp_l`  `pinky_01_mcp_r`  `pinky_01_palmMid_l`  `pinky_01_palmMid_r`
  `pinky_01_palm_l`  `pinky_01_palm_r`  `pinky_01_side_inn_l`  `pinky_01_side_inn_r`
  `pinky_01_side_out_l`  `pinky_01_side_out_r`  `pinky_02_bulge_l`  `pinky_02_bulge_r`
  `pinky_02_dip_l`  `pinky_02_dip_r`  `pinky_02_half_l`  `pinky_02_half_r`
  `pinky_02_in_l`  `pinky_02_in_r`  `pinky_02_pip_l`  `pinky_02_pip_r`
  `pinky_02_side_inn_l`  `pinky_02_side_inn_r`  `pinky_02_side_out_l`  `pinky_02_side_out_r`
  `pinky_03_bulge_l`  `pinky_03_bulge_r`  `pinky_03_half_l`  `pinky_03_half_r`
  `pinky_03_in_l`  `pinky_03_in_r`  `pinky_metacarpal_slide_l`  `pinky_metacarpal_slide_r`
  `ring_01_bulge_l`  `ring_01_bulge_r`  `ring_01_half_l`  `ring_01_half_r`
  `ring_01_mcp_l`  `ring_01_mcp_r`  `ring_01_palmMid_l`  `ring_01_palmMid_r`
  `ring_01_palm_l`  `ring_01_palm_r`  `ring_01_side_inn_l`  `ring_01_side_inn_r`
  `ring_01_side_out_l`  `ring_01_side_out_r`  `ring_02_bulge_l`  `ring_02_bulge_r`
  `ring_02_dip_l`  `ring_02_dip_r`  `ring_02_half_l`  `ring_02_half_r`
  `ring_02_in_l`  `ring_02_in_r`  `ring_02_pip_l`  `ring_02_pip_r`
  `ring_02_side_inn_l`  `ring_02_side_inn_r`  `ring_02_side_out_l`  `ring_02_side_out_r`
  `ring_03_bulge_l`  `ring_03_bulge_r`  `ring_03_half_l`  `ring_03_half_r`
  `ring_03_in_l`  `ring_03_in_r`  `ring_metacarpal_slide_l`  `ring_metacarpal_slide_r`
  `thumb_01_side_inn_l`  `thumb_01_side_inn_r`  `thumb_01_side_out_l`  `thumb_01_side_out_r`
  `thumb_02_bulge_l`  `thumb_02_bulge_r`  `thumb_02_half_l`  `thumb_02_half_r`
  `thumb_02_in_l`  `thumb_02_in_r`  `thumb_02_mcp_l`  `thumb_02_mcp_r`
  `thumb_02_side_inn_l`  `thumb_02_side_inn_r`  `thumb_02_side_out_l`  `thumb_02_side_out_r`
  `thumb_03_bulge_l`  `thumb_03_bulge_r`  `thumb_03_half_l`  `thumb_03_half_r`
  `thumb_03_in_l`  `thumb_03_in_r`  `thumb_03_pip_l`  `thumb_03_pip_r`
  `thumb_03_side_inn_l`  `thumb_03_side_inn_r`  `thumb_03_side_out_l`  `thumb_03_side_out_r`

</details>

---

## Rig-time setup checklist

- [ ] **`ball_l` / `ball_r` sit at the mannequin's exact pivot and axis orientation** - the metatarsophalangeal joint. Do not move it to "make room" for the toes. A UE bone has no length; what the editor draws is the line to its children. Deformation comes from ref-pose pivot + orientation + skin weights.
- [ ] Toe vertices weighted off `ball` onto the toe joints, blended at the metatarsal.
- [ ] Toe joints left at **identity local transform** in every locomotion animation, so they inherit `ball`'s rotation rigidly and deform identically to being weighted to `ball`.
- [ ] Add back the 11 IK / weapon / virtual bones (section 3), with the hierarchy shown there.
- [ ] **Translation Retargeting = `Skeleton`** on every added bone, set on the USkeleton asset. The `Animation` default collapses added bones after a retarget.
- [ ] **IK Rig chains**: define one chain per toe, or none at all. An undefined target chain is left at ref pose - which is the wanted fallback when the source animation has no toes.
- [ ] **Compatible Skeletons**: register against the mannequin skeleton so Manny-targeted anim assets play without a retarget pass. Extra bones do not break compatibility; only the driven bone names must line up.
- [ ] **LOD bone reduction**: strip all 20 toe bones (and any Tier C correctives) at LOD1+ in the Skeletal Mesh LOD settings. This is explicit, not automatic.
- [ ] **Physics asset**: delete the auto-generated bodies for toe joints.
- [ ] **Post-process Anim BP** is the home for procedural toe motion (ground conform, curl). It runs after the main graph and cannot perturb locomotion.
- [ ] Shoe / boot meshes on this skeleton weight to `ball` and ignore the toe joints entirely - shoes need no rework.

---

## Auto-Rig Pro route - lessons from the FemaleBase POC (2026-11)

FemaleBase was rigged with Auto-Rig Pro (ARP) after Mesh to MetaHuman distorted the mesh (the weight-donor route is dead). This is the checklist to repeat for the male base body.

### Blender - before rigging

- [ ] **Lowest vertex at Z 0.** The sole sits flat on the floor; the hip, knee and ankle line up vertically in front view.
- [ ] **Ankle at the origin in Y.** FemaleBase stood about 11.5 cm behind Manny, with her ankle at Blender Y +11.5 (Blender front is -Y). Move the mesh and the reference bones; **never move the `rig` object**, which stays at 0,0,0.
- [ ] **Toe-out about 7.7 degrees** (MetaHuman reference; measured as the ankle-to-ball direction in plan view). FemaleBase started at **1.7 degrees toe-IN**, so her correction is a **+9.4 degree** rotation. That is the same 9.4 degrees that was needed in the UE Retarget Pose. Rotate the foot geometry and the foot/toe/heel/bank reference bones together, about Z, with the ankle as the pivot; left = +, right = -. Check: with a 12.8 cm ankle-to-ball length, the ball sits about +1.7 cm further out in X than the ankle.
- [ ] Optional: MetaHuman legs also splay about 2.6 degrees; FemaleBase's legs are vertical. Not corrected so far.
- [ ] Make sure the mesh has symmetry (X mirror) on before editing the legs; symmetrize the right side from the left.
- [ ] **Toes: 2 working bones plus a stub.** Bone 1 runs from the knuckle to the mesh's bend loop, bone 2 from the bend to the tip, and bone 3 is a 1 mm stub pointing -Y (it exists only to keep the MetaHuman `*_03` name). Put the joint where the **mesh's bend loop** is, not where the reference skeleton has it.
- [ ] Do every reference-bone change in **one pass, before weight painting**. Each change means Match to Rig and a rebind, and a rebind replaces painted weights.

### Blender - ARP export

- [ ] Humanoid export with **Rename Bones from File** = `mga/reference/skeletons/arp_rename_toes.txt` (ARP toe names to MetaHuman `bigtoe/indextoe/middletoe/ringtoe/littletoe`; misses are skipped silently).
- [ ] An empty or tiny FBX (about 240 KB with no mesh) means **the mesh is no longer bound** to the rig. Rebind.
- [ ] Exclude stray objects (`Body.001` and the like) and apply object locations (Eyes) before exporting.
- [ ] ARP's Humanoid export adds `c_thigh/calf/upperarm/lowerarm_l/r` (the knee- and elbow-adjacent skin bands) and `c_breast_01/02`. The main limb bones carry **0 weight**: the skin lives on the twist bones and the `c_` bones. The `c_` bones follow their parent, which is correct, and need no driving.

### UE - import and retarget

- [ ] **Reimport over the existing mesh and skeleton**, never import as new. That keeps the retargeter, Control Rig and post-process Anim BP wired up.
- [ ] IK Retargeter (5.6+): chain mapping lives in the **FK Chains** op (Auto-Map -> Map Exact Names); **both** IK Rigs need the chains. Rotation gizmos only appear in **Edit Retarget Pose** mode with the Target selected.
- [ ] If the foot splay was fixed in Blender, **reset the feet in the Retarget Pose**. Otherwise the corrections stack.
- [ ] Baked retargeted animations do not update; **re-export** after every retarget change.

### Blender - knee weights (the thigh bulge)

- [ ] **Bind with ARP's `Preserve Volume` OFF** (and untick it on each mesh's Armature modifier). With it on, Blender deforms with dual-quaternion skinning while UE uses linear blend skinning, so **Blender hides joint collapse that UE shows**. This was suspected for the FemaleBase knee, but turning it off changed the result only slightly; the main cause was the stale vertex groups below. Judge every weight in Blender with it off anyway.

- [ ] **Delete stale vertex groups before exporting.** The real cause of the FemaleBase knee bulge (found 2026-11-19): Body still carried `calf_twist_02_l` and `calf_twist_01_l` vertex groups from the earlier hand-made rig. Blender ignores a group with no matching bone, so the knee looked clean there. But ARP's export renames its bones to UE names, so the exported `calf_twist_02_l` bone **picked up the stale group's weights on top of the real ones**: calf weight up to about 20 cm above the knee, and per-vertex weight totals up to 2.0 in the FBX. Check: every vertex group on every mesh must match a deform bone in the ARP rig (Blender: compare `vertex_groups` against `rig.data.bones`). Any name that already looks like a UE bone name is a red flag.
- [ ] After that, judge the knee and elbow in Blender with Preserve Volume off. Only hand-paint if linear blending still collapses there.

### UE - twist bones

- [ ] **Do not retarget the twist chains** (set the source to None in FK Chains). ARP's twist pivots sit about 14 cm from their skin bands, so copying Manny's twist keys, which also carry swing, distorts the skin.
- [ ] If twist distribution is needed later, drive it at runtime: `CR_TwistFix` Control Rig (`DistributeTwist` function: swing-twist about local X), run from `ABP_PostProcess`, which is assigned as the mesh's **Post Process Anim Blueprint**. Weights: thigh/upperarm -0.66/-0.33 (cancel the twist at the hip/shoulder end), foot->calf and hand->lowerarm +0.66/+0.33 (parent frame). If a limb twists the wrong way, flip its signs. **Not built yet; on hold until the knee-weight fix has been tested.**

### Deferred cleanup (FemaleBase)

- [ ] Merge the `*toe_03` stub weights into `*_02`.
- [ ] Heel/bank reference bones to Z 0; heel reference back to the heel's rear edge.
- [ ] **Four bones still to add, in the same export as the shoulder bones** (Peter, 2026-12-23). None of them deforms the mesh. Parents match the mannequin:
  - `center_of_mass` and `interaction`, under **`root`**
  - `weapon_l` under `hand_l`, and `weapon_r` under `hand_r`
  - In Blender: `cc_center_of_mass` and `cc_interaction` with no parent, `cc_weapon.l/.r` under `hand.l/.r`, all with Deform off. The `cc_` prefix makes ARP export them. Export and rename tested on a scratch copy, 2026-12-23
- [x] The seven `ik_*` bones are already in the export (checked in `FemaleBase_Core.fbx`, 2026-12-23), with the mannequin's parents. ARP adds them at export, so they don't show in the .blend.
- [ ] **Shoulder half bones** ([#66](https://github.com/Aridecan/mgaPub/issues/66)): `cc_upperarm_half.l/.r` in Blender, under `shoulder.l/.r`, exported under `clavicle_l/r`. Each turns half as far as the arm. `arp_rename_toes.txt` renames them to `upperarm_half_l/r`. A post-process Anim Blueprint has to drive them in UE, so don't ship the new body without it.

---

## The authoritative hierarchy (dumped 2026-11-12)

The lists above are name sets. **The real parent-child tree and reference pose are in `mga/reference/skeletons/`**, dumped headless from UE 5.8:

| File | Contents |
|---|---|
| `union_skeleton_tree.txt` | **The rigging reference.** The indented 353-bone tree, tagged `[M]` Manny-only, `[T]` toe, `[C]` finger corrective |
| `union_skeleton.csv` | Per bone: parent, depth, group, local location/rotation, global location (UE cm) |
| `metahuman_SKM_Body.json` / `mannequin_SKM_Manny.json` | Raw dumps: local + global transform (location, rotator, quaternion, scale) |

Sources: `SKM_Body` (MetaHumanCharacter plugin, 342 bones), and `SKM_Manny` from the **MoverTests** plugin (161 bones, the full mannequin skeleton). Don't use the template `SKM_Quinn_Simple`: its mesh carries only 89 bones. Manny and Quinn share `SK_Mannequin`, so the names and hierarchy are identical; only the proportions differ.

**Findings:**
- **Zero parent conflicts.** All 150 shared bones have the same parent in both skeletons.
- **Non-obvious parents to copy exactly** (guessing them would break MetaHuman compatibility):
  - `upperarm_bicep_*` / `upperarm_tricep_*` sit under **`upperarm_twist_02_*`**, not `upperarm_*`.
  - `spine_04_latissimus_*` sits under **`spine_05`**, not `spine_04`.
  - `clavicle_pec_*` sits under **`spine_05`**, not `clavicle_*` (`clavicle_scap_*` and `clavicle_out_*` do sit under `clavicle_*`).
  - `*_twistCor_*` sits under the matching **twist** bone (`thigh_twistCor_01_l` under `thigh_twist_01_l`, and so on).
  - `thigh_*` / `calf_*` / `upperarm_*` / `lowerarm_*` directional correctives (`_bck`, `_fwd`, `_in`, `_out`) sit under the limb's **`*_correctiveRoot_*`** bone.
  - `wrist_inner/outer_*` sit under `hand_*`; `ankle_bck/fwd_*` under `foot_*`.
  - Finger correctives nest several levels deep (e.g. `pinky_02_dip_l` sits under `pinky_03_half_l`), so copy the tree file rather than inferring.
- **Axis convention:** UE bones extend along local **+X**. Right-side bones are mirrored (they point along -X: `lowerarm_r` local offset is -23.84 vs +23.84 on the left). The mesh faces **+Y**, Z is up, units are cm. Blender bones extend along +Y, so set the FBX export's primary/secondary bone axes to match, and **test-export one limb chain to UE before rigging the whole body**.

**Re-running the dump:** `mga/tools/dump_skeletons.py` (read-only; uses `unreal.SkeletonModifier` getters and never commits):

    UnrealEditor-Cmd OGMMGA.uproject -run=pythonscript -script=D:\Aridecan\mga\tools\dump_skeletons.py
      -EnablePlugins=PythonScriptPlugin,MetaHumanCharacter,MeshModelingToolset,MoverTests -unattended -nopause

---

## Related

- [TB - Content Directory](TB-content-directory.md) - `Content/MGA/Characters/Base/` holds the shared body mesh, skeleton and physics asset
- `mgaPub/gdd/character-pipeline.md` - body mesh, hair and clothing pipeline; the hair strand-bone chain follows the same "author the bones, defer the decision" logic as the toes
