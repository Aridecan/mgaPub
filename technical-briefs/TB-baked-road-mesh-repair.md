# TB — Baked Road Mesh Repair (Blender)

## Overview

RoadBLD sometimes generates bad road geometry, and the bake copies it into the static mesh. When a
rebuild in the editor does not help, we repair the baked mesh in Blender.

`tools/blender/fix_baked_roads.py` (in the `mga` repo) finds three known faults and helps fix them:

| Fault | What you see | What the script does |
|---|---|---|
| **Extra sidewalk** | Sidewalk covers the parking lane on one side of a street | **Selects** the extra faces. You look, then delete. |
| **Seam gap** | A thin dark slit across the road at a crossing, up to 2 cm wide | Moves the road edge onto the crossing edge and **welds** them |
| **Inward walls** | Slab edges you can see through from outside | **Turns** them to face outward |

It also clears sharp marks that have no effect on the shading, and makes two improvements to the outer edge
of the sidewalks: it **lowers** the edge to close the gap to the ground, and makes a **ramp** where you ask.

> **Status (2026-12-12):** used on two meshes, both walked in the packaged game (build #112). On `RoadsMB4-1SB2-1`
> it gives the same mesh, face for face, as the repair done and checked by hand that day. `RoadsMB4-1SB2-2`
> had no extra sidewalk and no seam gaps; it only needed the outer edge lowered and 896 curb joins smoothed.
> It has not been run on the SB3-1 or SB3-2 road meshes.

**A road bake replaces the mesh, so it undoes these repairs.** Bake first, repair last, and repair again
after every bake of that superblock.

---

## How to use it

1. **Unreal:** export the road mesh (for example `RoadsMB4-1SB2-1`) as FBX.
2. **Blender:** import it into an empty file and save the `.blend`. Leave the object's **0.01 scale** alone.
3. Open `fix_baked_roads.py` in the Text Editor and press **Run Script**. A **MGA Roads** tab appears in
   the 3D viewport sidebar (**N**).
4. With the road mesh selected, press the buttons in order:

| Button | Changes the mesh? | Notes |
|---|---|---|
| **1. Check** | No | Lists the faults and where they are (Blender X and Y, in metres) |
| **2. Select extra sidewalk** | No | Unhides everything and selects the extra faces. Look them over, then **X > Faces**. |
| **3. Weld seam gaps** | Yes | One undo step |
| **4. Turn walls outward** | Face direction only | One button press. Do not use **Recalculate Outside**; it gives wrong results here. |
| **5. Clear useless sharps** | Marks only | One undo step |
| **6. Lower outer sidewalk edge** | Yes | 15 cm, all the way round. Pressing it twice does nothing more. |
| **7. Ramp the selected edge** | Yes | Select the **bottom** edge of the outer wall first (Alt+click). One press per selection. |
| **8. Smooth curb joins** | Shading only | One undo step. Moves no points. Can be run at any time after step 4 |

5. Press **1. Check** again. It should report 0 extra faces, 0 seam gaps and 0 walls facing
   inwards. The line about walls that touch nothing is normal.
6. Save. Export the FBX from Object Mode with **Scale 1.00** in the export dialog. That is a different
   setting from the object's own 0.01 scale, which stays as it is.
7. Put the fixed mesh over the old one. **Reimport** is greyed out for baked meshes (they have no source file),
   so name the FBX exactly like the asset, keep it in its own folder (`D:\Aridecan\Exports\fixed`), and
   **Import** it into the asset's folder. Unreal replaces the mesh without asking anything.
8. Check the settings in the next section. Then save only the mesh, and submit it in a numbered changelist.

**Delete the selection before you click anything else.** Stay in face mode, too: in the first repair,
hiding and unhiding the faces while in edge mode came back with 181 of them missing. If the count
changes, press button 2 again.

**`CHECK BY HAND` in the report** means the script found something that does not fit the pattern below,
and left it alone.

### Settings to check after the import

A test import as a new asset (2026-12-12) got the size and position right, but these were wrong:

| Setting | Baked road meshes use | A plain import gave |
|---|---|---|
| Materials | `/Game/MGA/Materials/Instances/Road/MI_*` | New blank materials with the same names, next to the mesh |
| Collision Complexity | **Use Complex Collision As Simple**, no simple shapes | Project Default, plus one convex hull around the whole mesh |
| Nanite | Off | On |
| Lightmap resolution | 256 | 4 |

Importing **over** the real mesh (2026-12-12) kept its materials, Nanite, lightmap and Collision Complexity. It
only added the one convex hull, which the complexity setting ignores. Clear it with **Collision > Remove
Collision** in the mesh editor. The rest of this list matters when you import as a new asset:

- **Turn material import off.** The six slot names and their order already match.
- **Do not let the importer search the whole project for materials.** WorldBLD's assets have their own
  `MI_Curb` and `MI_Sidewalk`, so it could pick the wrong ones.
- **Nanite must be off.** The `MI_RoadLine_*` materials are translucent, which Nanite does not support. With it
  on, Unreal draws a stand-in of about 670 triangles: grass shows through the road, and curbs and ramps vanish.
- **Collision matters most.** One hull over the superblock would act like an invisible lid on the streets.

### Without opening Blender

```
blender.exe -b --factory-startup --python fix_baked_roads.py -- --fbx Roads.fbx
blender.exe -b --factory-startup --python fix_baked_roads.py -- --fbx Roads.fbx --fix --out new.blend
```

The first only reports. The second does every step, **including the delete**, and saves a new file. It
refuses to overwrite an existing one. For a `.blend`, put its path before `--python` and leave out `--fbx`.

---

## Fault 1 — extra sidewalk

**Cause.** A street normally has one junction per crossing. On some streets RoadBLD merges them into a
single junction that runs the whole length, and that junction brings its own sidewalk and curb. On one
side the sidewalk starts about 3 m from the centre line instead of 6 m. Why RoadBLD merges them is not
known. A forced rebuild and a 1 cm nudge of the road both failed to fix it.

**Find it in the editor before baking:** `RoadBLDDiscoveryToolset.ListJunctions` shows a junction with
more than two roads. Six streets had it on 2026-12-11:

| Network | Street |
|---|---|
| 16th E & 20th N | 23n (SB2-1, repaired in Blender) |
| 16th E & 20th S | 17s |
| 8th E & 12th N | 15n |
| 16th E & 12th N | 15n |
| 12th E & 8th N | 14e |
| 20th E & 8th N | 22e |

**What is in the mesh, per block:**

| Piece | Keep? |
|---|---|
| The street's own sidewalk and curb | **Keep** |
| Strip over the parking lane, joined to that sidewalk but in the other sidewalk material slot | Delete |
| Spare curb, a separate piece set 10 cm further back | Delete |
| Second sidewalk and curb layer between the corners, joined to the corner pieces | Delete between the corners only |
| Corner sidewalks and curbs | **Keep** |

**How the script decides**
1. It looks for sidewalk with road or road lines directly underneath. At least 5 m² counts as the fault.
2. It uses that piece to work out the block's length, the line of the curb and the back of the sidewalk.
3. It picks up the strip, the spare curb and the second layer inside that area. Anything behind the
   sidewalk stays, which protects the corners.
4. It imagines the faces gone. Any walkable face with nothing left underneath is kept.

**Left over on purpose:** block 3 of SB2-1 (the one nearest the avenue) keeps a 50 cm strip behind the
sidewalk, with a step of up to 2.5 cm. It is probably extra, but nothing in the road mesh lies under it.

## Fault 2 — seam gap

**Cause.** The road edge and the crossing edge start at the same point but run at very slightly different
angles, so they drift apart: 0 cm at one end, 1.8–1.9 cm after 12 m. SB2-1 had six, on the south side of the
crossings on 21n and 23n.

**How the script fixes it**
1. Finds places where the road surface stops and starts again within 4 cm.
2. Moves the road edge's points onto the crossing edge. Nothing moves further than the width of the gap.
3. Adds points so both edges match, and welds them, top and underside.
4. Deletes the two walls that were inside the gap.

Each seam is tried on a hidden copy first. If it does not close cleanly, the real mesh is not touched.

**Why not a filler strip?** We tried one, 5 mm below the surface. It showed as a groove, and the edges
still did not line up. Welding gives one continuous surface.

## Fault 3 — inward walls

**Cause.** This one comes from Blender, not RoadBLD. Its FBX import drops any second triangle on the same
three points. Unreal has 260,166 triangles for SB2-1 and Blender gets 205,960. Of the 54,206 dropped, 33,376
are exact copies (harmless). The other 20,830 are the second side of two-sided slab edges, and Blender often
keeps the side facing inwards. It happens on every import, so this step is always needed.

**Why not Recalculate Outside?** The mesh is made of open sheets lying on each other, so it has no clear
inside and outside.

**How the script fixes it.** The tops and undersides of the slabs already face the right way. A wall that
shares an edge with one must match it, and walls that touch neither copy the wall next to them. The shading
is put back afterwards, so other faces do not change. The missing second sides are not restored.

**Left alone:** 296 walls in SB2-1 that touch nothing to compare with. None of them was found facing inwards.

**To see it:** turn on **Face Orientation** in the viewport overlays. Red means you are looking at the back of a
face. The front may have no colour at all, depending on the theme.

## Outer sidewalk edge

**Cause.** The ground is set 10 cm below the bottom of the sidewalk, so the sidewalk floats wherever there is
no lot beside it. The step up from open ground is 40-44 cm, and 48 cm in places. `MaxStepUpHeight` was set to
45 in the [parkour gym](TB-parkour-metrics.md), so she has to jump at the worst spots.

**Step 6 lowers the bottom edge 15 cm:** 10 to reach the ground, 5 to bury it. Baked sidewalks have no
underside, so this only makes the side walls taller. Beside a lot it is hidden.

**Step 7 pushes the bottom edge out 80 cm** to make a slope of about 30 degrees (up to about 34). Nessa can walk
up 45. Where two edges meet in a tight inside corner, the ramps are trimmed to meet in a clean valley. A ramp
that stops partway along a wall tapers off over the last piece.

**Where to ramp:** only beside open ground. The script cannot see the ground, so you choose. In SB2-1 that was
the south and west sides, 1,178 m in 11 runs, picked by tracing the ground in Unreal (a drop of 25 cm or more).
Lots built there later should cover the ramps. Walk test in
the editor, 2026-12-12 (Peter): Nessa climbs the ramp, slowly, as intended. The headless `--fix` does step 6 but never step 7. It does do step 8.

## Curb joins

Where two curb pieces meet end to end, the curb looks cut: the curb face and the flat strip below it both change
brightness at one line. The surface is flat there and the points are already merged. Only the **shading** differs,
by 15 to 18 degrees, and the join is marked sharp. It is in RoadBLD's own bake, not caused by the repair. Peter
saw it in package #111 because each welded seam gap ends within 9 cm of such a join.

So marking edges sharp or merging points does not help. **Step 8** gives both sides the average of their two
shading directions and clears the sharp mark. Away from 1 cm slivers, the average is within 3 degrees of the normal
curb shading next to it (before: up to 12). In SB2-1: 847 edges at about 280 places. No points move, UVs stay the
same and only curb shading changes. Edges that bend 12 degrees or more are real corners and stay sharp.

## Useless sharp marks

A mark is cleared only when the two faces are flat to each other **and** the shading already matches on
both sides, so nothing changes visually. In SB2-1 that was 3,054 marks with step 4 done first. Some flat edges stay sharp
because the shading really does change there.

---

## Limits

- **Straight streets only** for the extra sidewalk. Curved ones are reported, not selected.
- The materials must be named `MI_Road`, `MI_Sidewalk`, `MI_Curb` and `MI_RoadLine_*`. The slot numbers
  do not matter, but the extra and real sidewalk must be in different slots.
- It looks only at the open road mesh. It cannot see gaps against a neighbouring road mesh or the lots.
- It does not tidy the general topology. Overlapping triangles elsewhere are normal for RoadBLD, and the
  mesh is replaced at every bake.
- Blender shows 8 material slots because `MI_Road` and `MI_Sidewalk` appear twice. Unreal has 6, before
  and after. That is expected.

The distances used by the tests are named constants at the top of the script.

## Reference result

Use this to check the script after changing it. Input: the original export of `RoadsMB4-1SB2-1`
(`D:\Aridecan\Exports\RoadsMB4-1SB2-1_unreal-original.FBX`, 205,960 faces). That copy is not in
version control, so it exists only on Odachi.

| Step | Expected |
|---|---|
| Extra faces | 9,058 (3,378 over the lane + 1,638 spare curb + 4,042 second layer) |
| Faces after the delete | 196,902 |
| Seams welded | 6 |
| Faces after the weld | 196,890 |
| Walls turned outward | 10,438 (296 left alone) |
| Sharp marks cleared | 3,054 |
| Points lowered | 5,288 |
| Second run | 0 for every step |
| Faces after the SB2-1 ramps | 196,840 |

## Related

- [TB — BLD Bake-and-Strip](TB-BLD-bake-and-strip.md): how the road meshes are baked
