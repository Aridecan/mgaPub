# MGA — Art Direction

---

## Visual Style

MGA uses an anime/manga aesthetic throughout. Meshes are authored to anime conventions — clean topology, stylised proportions, and geometry that reads well under cel shading. The rendering pipeline is built to reinforce this style at every layer: palette-controlled colour, banded lighting, and drawn outlines, all without relying on post-processing.

**Style reference:** Modern Anime Stylized — the visual sub-category occupied by Genshin Impact, Blue Protocol, and Honkai Star Rail. Smooth chunky hair clumps, rhythmic curves, clean silhouette shapes, soft but structured forms, medium detail, physics-friendly geometry.

**Guiding principle:** The look is achieved in the render pass, not after it. Post-processing is avoided where a geometry or shader solution exists. This keeps overhead low and the frame budget predictable.

*See [Character Pipeline](character-pipeline.md) for body mesh architecture, hair system, and clothing workflow.*

---

## Cel Shader — 2-Tone Banded Lighting

Lighting uses a 2-tone cel shader. Diffuse contribution from the primary light source is evaluated against each surface normal and quantised into two discrete bands rather than a smooth gradient.

| Band | Role |
|------|------|
| Lit | The character's intended read colour under primary light |
| Shadow | The cooler/darker step where the primary light fails to reach the surface |

The split is determined by the angle between the surface normal and the primary light direction, against a single threshold per material. The threshold is tunable per material to allow different materials (skin, fabric, metal) to respond differently to the same light, but the rendered output is always two tones — not three, not four.

**Why two and not four.** A 2-band shader makes the shadow shape the *only* meaningful sculpting variable, which is exactly the variable an artist wants to control deliberately. Adding additional bands introduces extra thresholds that compound across geometry in ways that don't always cooperate with the shape language. The 2-band model is the de facto standard for modern stylised cel-shaded titles (*Genshin Impact*, *Honkai*, *Persona*, *Guilty Gear Strive*) for exactly this reason; 3+ band approaches read closer to hand-painted 2D cel work, which doesn't fit a real-time PBR-meets-cel pipeline.

### Specular highlight — separate pass

Specular contribution is handled outside the diffuse banding as its own pass. A stepped specular evaluates the half-vector against the surface normal and emits a flat anime-style highlight — typically one bright zone, optionally a second falloff zone, with a hard edge. The specular intensity is driven by MOHW.B (highlight band intensity) per [material instance](#material-instance-parameters). Specular threshold is tunable per material.

This separation lets a character's diffuse shadow be sculpted independently of their highlight placement — the highlight follows the light direction; the shadow follows the surface curvature; they don't compete for the same threshold.

### Rim light — separate pass

A fresnel-based rim light is layered on as a third pass — a stepped anime-style rim that emphasises the silhouette against the background. Rim intensity, colour, and threshold are tunable per material. The rim and the inverse-hull outline serve different purposes: the outline is a hard silhouette read; the rim is a lighting cue that gives the form volume against its environment.

### Summary

The full lighting stack at a glance:

| Pass | Contribution | Threshold count | Tunable |
|------|--------------|-----------------|---------|
| Diffuse (2-tone band) | Lit / Shadow | 1 | Per material |
| Specular highlight | Stepped anime highlight | 1 (optionally 2 for falloff) | Per material |
| Rim light | Stepped fresnel rim | 1 | Per material |
| Inverse-hull outline | Silhouette stroke | n/a | Per master (Architecture / Character / etc.) |

### Implementation — UE 5.8 Toon BSDF (Substrate) *(target; migrating off the hand-built passes)*

The passes above define the **look**. As of **UE 5.8**, the **implementation** moves to native Substrate nodes, replacing the hand-built shading network. The material is structured **front-end / back-end**:

- **Front-end (unchanged) — base colour.** The palette / Primary-texture selection: `MF_UVsToParameters` + `MF_SelectColorFromPalette` resolve the zone selectors and mix into the surface base colour, and unpack the SARE / MOHW / Definition parameters. (See [Colour Palette](#colour-palette).)
- **Back-end → Toon BSDF.** The new **Substrate Toon BSDF** node replaces the custom cel network. The 2-tone diffuse band (and, pending confirmation, the stepped specular and rim) are configured by a **Toon Profile asset** bound to the BSDF, rather than three separate hand-built passes. The front-end base colour and channel params feed the BSDF's inputs.
- **Emission → Unlit BSDF.** The emission boost (SARE.A) is carried by a **Substrate Unlit BSDF** node.
- **Combine.** The Toon BSDF and the Unlit BSDF are summed via a **Substrate Add** node for the final output.
- **Outline unchanged.** The inverse-hull outline stays a separate **geometry** pass — not part of the BSDF back-end.
- **Scope.** Cel masters only (Character, Hair, Eye, Cloth, Architecture, Foliage, Decal-when-toggled). The **non-cel** masters — **Ground, Water, Glass** — keep their existing Substrate BSDFs and do **not** use the Toon BSDF.

**To confirm in-editor at 5.8 adoption:** whether the Toon Profile subsumes all of diffuse-band / specular / rim (likely) or only the diffuse band; the exact mapping of SARE (SSS/AO/Roughness) and MOHW (Metallic/Outline-weight/Highlight/Wetness) onto Toon BSDF inputs vs. Toon Profile settings; Toon Profile asset naming (proposal `TP_<Family>` — `TP_Character`, `TP_Cloth`, …); whether the Toon BSDF exposes a **Normal** input (normal maps are an open item — likely skipped on organic meshes, kept for cloth / hard-surface); and whether the Toon BSDF's lit/shadow decision can be **overridden or fed** by a face shadow map (SDF-style threshold map for face shadow shapes such as the Rembrandt triangle) — if the Toon Profile computes the band internally with no way in, faces may need their own material path.

---

## Exposure

**Project-wide Auto Exposure Bias = 0** (`r.DefaultFeature.AutoExposure.Bias`, Project Settings > Rendering > Default Settings; decided 2026-11-27). The engine's built-in default is **+1 EV**, which over-brightens cel-shaded surfaces: the flat palette colours wash out and the soft shading and Definition lines disappear. The emission boost is not involved (SARE.A is 0 on the character textures).

Auto-exposure stays **on**, so the image still adapts between bright streets and dark interiors. A map's Post Process Volume overrides this default; none is needed for exposure today. When the day/night cycle arrives, exposure should follow the time of day and will override the project default.

## Colour Palette

All colour in the game is drawn from the palette, stored as a 16×9 grid of **144 slots**. Indices run 1–144, left to right and top to bottom. No material uses colour values from outside the palette. The master file is `VisualArt/photoshop/Pallette_v3.psd` in Perforce (v2 stays as `Pallette.psd`), with one named shape layer per entry. It is generated by `mga/tools/photoshop/build_palette_v3.jsx` and then tuned by hand. The PNG used by Blender and UE is exported from it. Full values, generator settings and the v2 → v3 index map: [TB — Palette v3](../technical-briefs/TB-palette-v3.md).

![MGA Colour Palette](palette.png)

| Row | Indices | Category | Purpose |
|-----|---------|----------|---------|
| 1 | 1–16 | Base: light | Pastels: shirts, highlights, UI accents |
| 2 | 17–32 | Base: pure | Saturated hues. The six primaries (red, yellow, green, cyan, blue, magenta) sit at their exact hues, pulled back about 10 % in the anime style |
| 3 | 33–48 | Base: mid-dark | Strong everyday colours: clothing, hair, props |
| 4 | 49–64 | Base: deep | Jewel-toned darks: navy, maroon, forest, plum. Browns come from the vermilion, orange and amber columns |
| 5 | 65–80 | Muted / earth | The environment's grounded tones: olive, sage, moss, dry grass, sand, woods, bark, brick, rust, slate, warm and cool greys, asphalt charcoal |
| 6 | 81–96 | Reserved | Blank |
| 7 | 97–105 | Greyscale | White to black: shadows, metals, neutral elements, concrete and asphalt, UI |
| 7 | 106–111 | Signature colours | Reserved identity colours for key characters (see story spoiler below). 112 is reserved for a future one |
| 8 | 113–120 | Flesh: light | The light range where anime skin sits, with pink, peach and golden undertones. Women are mostly in the pink range |
| 8 | 121–126 | Flesh: darker and accents | Olive tan, warm bronze, deep, deepest, reddish bronze (anime male tan), porcelain |
| 8 | 127–128 | Blush | Pink (light skin), rose (bronze skin) |
| 9 | 129–137 | Mouth interior | Tongue, gums, cavity, inner lip |
| 9 | 138–140 | Areola | Light, mid and deep. 141–144 are reserved for a pinker set |

The base rows share 16 hue columns: red, vermilion, orange, amber, yellow, lime, green, emerald, cyan, azure, cobalt, blue, indigo, purple, magenta, pink. Blank slots are filled with debug magenta (`ff00ff`), so any material pointing at an unassigned index shows up immediately.

*Palette v3, 2026-12-15 (Peter).* v2's base block (1–64) was one 64-step hue ring at a single strength. It had no strong primaries, no darks, no pastels and no browns, and neighbouring entries were too close to separate under cel shading. v3 replaces it with a hue × value grid and adds an earth row for the environment. Every index after 64 moved, and all materials were remapped. *Palette v2, 2026-11-20:* rebalanced the flesh tones to the light anime range with pink undertones. `MF_SelectColorFromPalette` reads the grid size from the texture (Texture Size ÷ 100 px per swatch) and clamps the index to 1 … columns × rows.

<details>
<summary>⚠️ Story Spoiler — Signature Colours</summary>

The 6 signature colours are reserved for the five magical girls and Tierney. Only these characters use these colours.

</details>

**Palette intent:** The palette is intentionally bright and cheerful. This is a deliberate choice on two levels. Technically, saturated and well-separated colours are easier to work with under cel shading — banding reads cleanly, zones are distinct, and the two lighting tones produce legible results without muddy mid-values. With only two diffuse tones to do the visual work, each colour's lit and shadow values need to be well-separated; the saturated palette buys that separation for free. Thematically, the brightness creates an emotional counterbalance to the dystopian society operating on Terridyn. The world is corporate-controlled, half-empty, and quietly dangerous; the visual language refuses to reflect that darkness back at the player. The game looks like a place where good things can happen, because they can. This tonal balance is established from the first frame and holds consistently — so that when characters like Sir Gallopington arrive, they feel native to the world rather than tonally incongruous.

**Palette discipline:** The restricted palette enforces visual consistency across the game. Characters, environments, and UI all speak the same colour language. New assets that require a new colour require a palette discussion — the palette is not expanded casually.

**Blush** blends with flesh tones through the material B channel (see below), creating the anime blush effect as a material parameter rather than a separate render pass. Blush colours are 127 (pink, for light skin) and 128 (rose, for bronze skin). Blush strength varies the intensity.

**Signature colours** correspond to the key characters and factions whose colours appear repeatedly across costume, UI, and environmental storytelling.

---

## Material System — Double-Index Palette

Textures in MGA are not used as direct colour maps. Instead they act as a double index into the palette, with colour selection and blending controlled per material instance. This separates the authored mesh from its colour — a single asset can be recoloured entirely by changing material instance parameters, with no texture repaint required.

### Material Instance Parameters

Each material instance exposes two arrays of palette index slots:

| Parameter | Count | Maps to |
|-----------|-------|---------|
| Color 1 indexes | up to 30 | Palette entries (1–144) |
| Color 2 indexes | up to 30 | Palette entries (1–144) |

The 30 Color 1 slots and 30 Color 2 slots define the colour vocabulary available to that material instance. Which slot applies to any given pixel is determined by the primary texture. `M_Master_Character` currently has **17** cases wired (`Color 1 Index N` / `Color 2 Index N`, the face's zone count). A new zone needs a new Switch case and its two parameters, as well as the texture change.

**Blush Strength** scales the B mix on **zone 1 (Base) only**. Every other zone gets its full authored B, so turning the skin blush down does not also fade nail free edges or soft-zone feathering. *(2026-11-20.)*

**Soft zones.** A zone is normally hard: a texel belongs to it when the layer's alpha is ≥ 0.5, so a feathered edge is cut off. A *soft* zone instead takes every texel the layer touches (alpha ≥ 0.02) and writes the layer's alpha into B. The feathered edge then blends Colour 1 → Colour 2 inside the zone. Set the zone's Colour 1 to the surrounding colour (skin) so that the zone boundary itself is invisible. Used for the Spicy Explicit zone, where the nipple feathering was being lost. *(2026-11-20, Peter.)*

### Primary Texture — RGBA

| Channel | Role |
|---------|------|
| **R** | Selects which Color 1 slot (1–N) applies to this pixel region |
| **G** | Selects which Color 2 slot (1–N) applies to this pixel region |
| **B** | Mix ratio — lerp between the selected Color 1 and Color 2 |
| **A** | Alpha — **on `M_Master_Character`: signed soft shade** (see below) |

**Soft shade on character skin (Primary.A).** *Decided by Peter 2026-11-20.* Painted shadows and highlights are soft (feathered), and R/G zones cannot carry softness, so they ride Primary.A on the opaque character master: **0.5 = neutral**, values below lerp toward the instance's shadow colour by `(0.5 − A) × 2`, values above toward its highlight colour by `(A − 0.5) × 2`. It is kept apart from B so blush and shadow can overlap (they do, under the eyes). An instance switch ignores A entirely, so the painted shading can be turned off and the cel shader's own lighting decide where shadows fall.

The R and G channels divide the mesh surface into up to N independently addressable colour zones each, where **N is the master's `MaxIndex`** parameter (default 30, set per-master to match the texture's authored zone count). Selector math is `Round(channel × MaxIndex)` clamped to `[1, MaxIndex]`, so R and G must be authored in `1/N` steps — e.g. R ∈ {1/2, 2/2} for a 2-zone master, R ∈ {1/30, …, 30/30} for a 30-zone master. The B channel blends between the two selected palette entries, allowing two-tone materials: a fabric with warp and weft colours, skin with a blush layer, hair with a highlight band. Changing the look of any zone is a material instance parameter edit, not a texture repaint.

**Alpha and blend mode.** The A channel only does something under a translucent master. In UE, translucency is a property of the material's **blend mode**, not of the texture values: a Translucent material renders every pixel it covers in the translucent pass (depth sorting, no depth write, reduced AO / SSR / contact shadows) even where A = 1.0. An Opaque material ignores A, and a Masked material clips it to all-or-nothing. So a mesh that needs a partially transparent region keeps that region on **its own material slot**: the main surface uses the opaque master (A authored as 1.0 and ignored), and the region's faces use the translucent counterpart, which reads A from the **same Primary texture**. Example: the face's eye shadow — 28 faces over the eye, black at A = 0.5 — is a second slot on the face mesh, while the rest of the face stays opaque. See [TB-materials](../technical-briefs/TB-materials.md#opaque-and-translucent-pairs).

### SARE Texture — Surface Properties

A second texture carries surface property data in packed channels (acronym from its channel allocation):

| Channel | Role |
|---------|------|
| **R** | **S**ubsurface scattering mask / intensity |
| **G** | **A**mbient occlusion |
| **B** | **R**oughness |
| **A** | **E**mission boost |

This texture is authored once per mesh and does not change with colour variations. Subsurface scattering on the R channel is the primary driver of skin warmth and the soft look of flesh in lit areas.

**On the cel masters, R and G have no direct input.** The Substrate Toon BSDF has no subsurface or AO pin. Skin warmth comes instead from the warm diffuse ramp in the `TP_Character` Toon Profile and the instance's Shadow Color. AO goes to the material output's Ambient Occlusion pin if one is wired; the FemaleBase AO plane is flat 1.0 until a bake exists. Roughness and Emission (B, A) feed the BSDF directly. See [TB-materials](../technical-briefs/TB-materials.md).

### MOHW Texture — Extended Surface Properties

A third texture carries additional surface and rendering parameters that don't fit in the SARE's four channels (acronym from its channel allocation):

| Channel | Role |
|---------|------|
| **R** | **M**etallic |
| **G** | **O**utline weight modulator (per-pixel inverse-hull thickness multiplier) |
| **B** | **H**ighlight band intensity (anisotropic-style highlight strength on hair, metal, glossy surfaces) |
| **A** | **W**etness mask (drives wet-surface roughness blend for rain / puddle states) |

The MOHW is authored on the same UV layout as the Primary and SARE (UV0). Like the SARE, it does not change with colour variations.

**Channel authoring rules:**

- **R (Metallic):** Paint solid regions at exactly 0 (dielectric) or exactly 1 (pure metal). Intermediate values are permitted only at transition pixels — chipped paint over bare metal, tarnish/oxidation gradients, mipmap-filtered edges. Do not author large areas at intermediate values; the result is physically meaningless and reads muddy.
- **B (Highlight band intensity):** Continuous 0–1. This is the correct channel for stylised "shiny but not metal" effects (varnished wood, polished plastic, wet skin) — do not abuse Metallic for these.
- **G (Outline weight modulator):** Continuous 0–1, multiplied against the master's base outline weight.
- **A (Wetness mask):** Continuous 0–1, drives the wet-surface roughness blend.

### Definition Texture — In-Line Detail

A fourth texture is applied on the UV1 channel (beta UV), independent of the primary UV layout. Its role is interior line definition: the fold lines, anatomical detail, fabric seams, and crease marks that give the anime aesthetic its drawn quality.

Because beta UV is independent, definition lines can be positioned and scaled separately from the diffuse mapping. This texture does not interact with the palette system — it carries drawn line data directly.

**Interim (FemaleBase, 2026-11-20):** the body's lines are painted on UV0 and the mesh's second UV map (`Channel0`) is empty (all zeros). Until the lines are reworked, the export **copies UV0 into UV1**, so the Definition texture shares the Primary layout and the master's UV1 sampling stays correct.

### Character Zone Allocation

Characters are split into **two skeletal meshes — head and body** — on the one MetaHuman skeleton, the head following the body via Leader Pose. Each mesh has its own material and its own texture set, and so its own `MaxIndex` budget of up to 30 zones. The split keeps facial features (lips, eyes, brows) from competing with the body for zones.

A zone is one R value, which selects one Color 1 slot, and its paired G value, which selects one Color 2 slot. Each zone therefore costs one slot from **each** array, and gives two colours joined by the B mix.

**Head mesh**

| Zone | Use | Color 1 / Color 2 / B |
|------|-----|-----------------------|
| Base | Skin | C1 = skin, C2 = blush, B = blush (BlushCheek + BlushCorner) |
| Tongue · FrontTeeth · InnerTeeth · MouthBox | Mouth interior | One zone each |
| UpperLip · LowerLip | Lips | One zone each |
| EyeCrease · MouthLine | Drawn facial features (hard-edged, so zones, not Definition) | One zone each |
| EyebrowOutline · EyeBrowColor | Brows | One zone each |
| LowerLash · TopLashUpper · TopLashLower | Lashes | One zone each |
| EyeBack | Eye whites | One zone |
| HairSkullCap | Painted scalp under the hair | One zone; set to the hair colour |
| EyeShadow | The translucent eye-shadow slot's faces | A = 0.5 as opacity |

**Zone numbers (FemaleBase):** 1 Base, 2 Tongue, 3 FrontTeeth, 4 InnerTeeth, 5 MouthBox, 6 LowerLip, 7 UpperLip, 8 EyeCrease, 9 EyebrowOutline, 10 EyeBrowColor, 11 MouthLine, 12 LowerLash, 13 TopLashUpper, 14 TopLashLower, 15 EyeBack, 16 HairSkullCap, 17 EyeShadow. New zones are **appended**, so existing numbers, and every instance's settings for them, stay put. EyeBack and HairSkullCap were added 2026-11-20, which moved EyeShadow from 15 to 17. Before that, the eye whites had been painted with EyeBrowColor.

Soft shading on Primary.A: EyeCreaseShadow, UnderEyeShadow (shadow); NoseShine (highlight). **NoseTip is a line → Definition**, authored darker/heavier than the body lines (it is the face's most evident interior line); it is not the nose highlight. **The skull cap is a face zone, not a hair-material slot.** That supersedes the earlier plan for the cap to sit on `M_Master_Hair`. The hair strands themselves keep their own slot. The eye-shadow slot is the translucent pair. *(FemaleBase, 2026-11-20.)*

**Body mesh**

| Zone | Use | Color 1 / Color 2 / B |
|------|-----|-----------------------|
| Base | Skin | C1 = skin, C2 = blush, B = blush (BackBlush) |
| FingerNailBed · FingerNailLunula | All ten fingernails | One zone each; B free for the free edge |
| ToeNailBed · ToeNailLunula | All ten toenails | As fingernails |
| Explicit | ExplicitNipples + ExplicitVagina | **Spicy Primary only**; in Core those texels fall through to Base. A **soft zone**: C1 = the skin index, C2 = areola (97–99), B = the painted feathering. Set on the Spicy instance only |

Zone numbers: 1 Base, 2 ToeNailBed, 3 ToeNailLunula, 4 FingerNailBed, 5 FingerNailLunula, 6 Explicit. 5 zones in Core, 6 in Spicy. Soft shading on Primary.A: the ten `*Shadow` layers (shadow) and UpperBodyHighlights + KneeFrontHighlight (highlight). The `*Line` layers go to the **Definition** texture. *(FemaleBase, 2026-11-20.)*

**Nails.** There is one zone per nail *group*, not per nail. *Revised 2026-11-20 (Peter):* bed and lunula are separate zones, which leaves B free to ramp to the free edge. A bare nail uses the bed / free-edge pair. A painted nail sets C1 and C2 to the same polish index, so the B blend does nothing. A French manicure keeps C2 at free-edge white. The tip shape is authored once, in B. Per-nail colour is out of scope. If it is ever needed, the nails move to their own material slot with their own zone budget, so the nail faces stay in their own UV island to keep that split possible.

**`MaxIndex`.** Once a mesh's zone count is final, set its master's `MaxIndex` to that count, and author R and G in exact `1/N` steps for that N.

#### Head–Body Seam

The seam is at the neck. Under cel shading, any discontinuity at the seam steps the 2-tone band visibly, so the seam must be invisible in the bare-neck state, not just hidden under collars:

- **Geometry:** the seam vertices (about 20) are copies of each other on both meshes. They share the same position relative to the rig, the same normals, and the same skin weights.
- **Colour:** both material instances use identical palette indices for the skin zones, including the blush pairing. They are set from one per-character colour definition, not edited by hand on each instance.
- **Textures:** both sides of the seam have matching texel density, continuous SARE values (SSS and AO), and the same Definition-texture line weight across the boundary.

---

## Outlines

Character and object silhouettes use the **inverse hull** technique: a second render of the mesh at a slightly increased scale, with inverted normals, drawn in the outline colour. The front faces of the hull are culled; only the rim beyond the original silhouette is visible.

**Why inverse hull over post-process edge detection:**
Post-processing approaches for outlines (Sobel edge detection, depth/normal edge passes) introduce overhead that scales with resolution and scene complexity. Inverse hull is a geometry solution — its cost is proportional to mesh complexity, predictable, and keeps the outline entirely within the render pass. Post-processing is not used for outlines.

Interior lines — anatomy, clothing folds, seam detail — are handled by the definition texture and beta UV, not by any outline pass. The combination of inverse hull silhouette and definition texture interior lines produces the full anime line aesthetic without post-process cost.

**Outline colour and weight** are material parameters, allowing different outline treatments per character, costume, or environmental asset class.

---

## Asset Pipeline Summary

| Asset type | Textures | Notes |
|------------|----------|-------|
| Character mesh | Primary (RGBA) + SARE (RGBA) + MOHW (RGBA) + Definition (beta UV) | 4 textures per mesh; colour via material instance |
| Costume variant | Material instance only | No additional texture if zones match existing mesh |
| Environment asset | Primary + SARE + MOHW; Definition where needed | Same system; fewer colour zones typically required |

**The key efficiency:** colour variation is a material instance change. A costume in a different colour, an NPC skin tone variant, a faction-coloured prop — none of these require new textures. The palette and the double-index system make variation cheap.

---

## Asset Sourcing and Workflow

MGA does not model every asset from scratch. The practical workflow uses existing 3D assets as a starting point, replacing their materials and textures to bring them into the visual system.

### Asset Sources

- **Humble Bundle purchases** — commercial 3D assets acquired through bundle deals
- **Epic Games Store free assets** — assets distributed free through the Unreal Engine marketplace

These assets arrive with their own materials and textures, which are discarded. Only the geometry is retained.

### Conversion Process

1. **Import** — Asset imported into Unreal Engine with Nanite compatibility enabled as a standard step
2. **Material replacement** — Original materials stripped; custom double-index palette material applied
3. **Texture authoring** — Primary RGBA, SARE surface-properties RGBA, MOHW extended-properties RGBA, and Definition (where needed) authored for the mesh, with Definition on the UV1 beta layout
4. **Palette assignment** — Material instance parameters set to assign the appropriate Color 1 and Color 2 palette slots for the asset's role and context

The result is an asset that looks native to MGA's visual language despite not being modelled for it. The palette discipline enforces visual consistency: an asset is only finished when it speaks the same colour vocabulary as the rest of the game.

### Why This Works

The anime/manga aesthetic is achieved at the material and shader layer, not the modelling layer. A mesh with correct topology reads correctly under the cel shader and inverse hull outline regardless of where it originated. The primary constraint is that the geometry is clean enough to outline well — heavily triangulated or noisy meshes may require cleanup before the inverse hull solution reads cleanly.

---

## Related

- [TB-materials](../technical-briefs/TB-materials.md) — master material list, instance naming patterns, hierarchy rules
- [TB — UI Style Guide](../technical-briefs/TB-ui-style-guide.md) — UI colour/type/spacing/component standard; **binds all UI colour to this palette** (no off-palette UI colour) and encodes it as CommonUI style assets

## Open Items

- Inverse hull weight / scaling values — to be calibrated during shader development
- Whether the diffuse shadow-band, specular, and rim thresholds are globally uniform or exposed as per-material parameters (lean: per-material — the whole point of the separate-pass model is independent control)
- Signature colour assignments — partially established through character identity; to be formally locked into the palette
- ~~Environment palette usage~~ — RESOLVED: ground (`M_Master_Ground`) uses the full palette to enable debug-bounds visualisation; environmental discipline is editorial. See [TB-materials](../technical-briefs/TB-materials.md).
- Whether the definition texture uses a fixed line colour or samples from the palette
