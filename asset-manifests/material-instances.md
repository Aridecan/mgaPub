# Material Instances — Manifest

A list of authored material instances, grouped by their master from [TB-materials](../technical-briefs/TB-materials.md). The Status column tracks whether the instance exists in the engine yet. Palette indices are palette v3. Greybox, gym and debug instances are not listed.

Naming follows the patterns in TB-materials. New instances should be added here when they are first identified, and the status updated as they are authored.

---

## Material Functions (`MF_*`)

Shared material-function library that masters compose from. Live under `Content/MGA/Materials/Functions/`.

| Function | Inputs | Outputs | Purpose | Status |
|---|---|---|---|---|
| `MF_UVToParameters` | Primary, SARE, MOHW and Definition textures (the Definition pin is named **Inline Texture**), with flat-colour fallback textures; zone count (the pin is named **Index Range**, called `MaxIndex` in the docs, default 30) | Primary: Color 1 Index, Color 2 Index, Mix, Alpha (indices are `Round(channel × MaxIndex)`, clamped to `[1, MaxIndex]`); SARE: subsurface, AO, Roughness, Emission Boost; MOHW: Metallic, Outline Weight Modulator, Highlight band intensity, Wetness Mask; Definition: line value | The single texture-sampling function. Samples Primary / SARE / MOHW on UV0 and Definition on UV1, then exposes every channel as a named output. Simple masters can use a lower zone count (Ground = 2). | Built |
| `MF_SelectColorFromPalette` | Palette index (scalar, 1-indexed) | Selected colour (RGB) | Converts a palette index (1–144) into UV coordinates on the 16×9 palette texture and samples the colour. The grid size is read from the texture (Texture Size ÷ 100 px per swatch), and the index is clamped to it. | Built |
| `MF_ColorSelector` | Color index | Selected colour | Wraps `MF_SelectColorFromPalette`. Masters use it once each for Color 1 and Color 2, then blend the two results by Mix. | Built |
| `MF_EyeEllipseDistance`, `MF_EyeDisc` | See [TB-materials](../technical-briefs/TB-materials.md#m_master_eye--procedural-iris-spec-2026-11-28) | Ellipse distance / antialiased disc | Shapes for the procedural eye in `M_Master_Eye`. | Built |
| `MF_UVToParameters_UV` | Same as `MF_UVToParameters`, plus a `UV` (Vector2) override | Same as `MF_UVToParameters` | Variant with an explicit UV input, for cases such as tri-planar ground that don't sample on UV0. | Needed |

---

## Characters

Live next to their meshes, in `Content/MGA/Characters/FemaleBase/`. Texture sets and zones: [Art Direction](../gdd/art-direction.md#character-zone-allocation).

| Instance | Master | Use | Status |
|---|---|---|---|
| `MI_FemaleBase_Body` | `M_Master_Character` | Body skin | Built |
| `MI_FemaleBase_Body_Spicy` | `M_Master_Character` | Body skin, Spicy tier (lives in the Spicy plugin) | Built |
| `MI_FemaleBase_Face` | `M_Master_Character` | Face | Built |
| `MI_FemaleBase_EyeShadow` | `M_Master_CharacterTranslucent` | Translucent band over the eye | Built |
| `MI_FemaleBase_Eye` | `M_Master_Eye` | Eyes | Built |
| `MI_HairLong001` | `M_Master_Hair` | Long hair, front and back | Built |

---

## `M_Outline` — Inverse-hull outlines

Assigned as per-slot Overlay Materials. Live in `Content/MGA/Materials/`.

| Instance | Use | Width | Status |
|---|---|---|---|
| `MI_Outline_Character` | Body | 2 mm | Built |
| `MI_Outline_Face` | Face; masked off on the lips and mouth | 2 mm | Built |
| `MI_Outline_Hair` | Hair | 1 mm | Built |

---

## `M_Master_Ground` — Road and sidewalk surfaces

Non-cel, no inverse hull. Live in `Content/MGA/Materials/Instances/Road/`. All currently use a flat-colour Primary texture, so each is a single palette colour.

**Keep these names.** They predate the `MI_Ground_*` pattern in TB-materials, but the road bake uses them as material slot names, and renaming them would break re-imports.

| Instance | Use | Color 1 index | Status |
|---|---|---|---|
| `MI_Road` | Standard road surface | 103 | Built, flat colour |
| `MI_Road_Intersection` | Intersection surface (can diverge later: worn paint, oil stains) | 103 | Built, flat colour |
| `MI_Road_Greybox` | Greybox road surface | 102 | Built, flat colour |
| `MI_Curb` | Curb | 103 | Built, flat colour |
| `MI_Sidewalk` | Standard sidewalk slab | 101 | Built, flat colour |
| `MI_Sidewalk_Corner` | Sidewalk corner mesh | 101 | Built, flat colour |
| `MI_Sidewalk_Curb_Cut` | Curb-cut ramp (wheelchair / driveway access) | 101 | Built, flat colour |
| `MI_Road_Abuttment` | Road abutment: vertical retaining / end wall. On the Ground master for now; vertical surfaces belong on `M_Master_Architecture` once that is built | 101 | Built, flat colour |

---

## `M_MasterRoadLine` — Lane markings

A dedicated master for lane lines. The colour comes from the palette, through `LineColorIndex`. Live in `Content/MGA/Materials/Instances/Road/`.

| Instance | Use | Line colour index | Status |
|---|---|---|---|
| `MI_RoadLine_White` | Solid white lane line | 97 | Built |
| `MI_RoadLine_WhiteBroken` | Broken white lane line | 97 | Built |
| `MI_RoadLine_Yellow` | Solid yellow lane line | 20 | Built |
| Broken yellow | Broken yellow lane line | 20 | Needed |
| Double yellow | Double solid yellow lane line | 20 | Needed |

---

## Landscape

| Instance | Master | Use | Status |
|---|---|---|---|
| `MI_MeshLandscape` | `M_MeshLandscape` | City terrain: grass (38) and dirt (34) | Built |

---

## Related

- [TB-materials](../technical-briefs/TB-materials.md) — master materials, naming patterns, hierarchy rules
- [TB-content-directory](../technical-briefs/TB-content-directory.md) — directory layout for materials and instances
- [Art Direction](../gdd/art-direction.md) — palette, cel shader, double-index model
