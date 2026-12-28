# TB — Master Materials and Instance Naming

## Overview

This brief locks down the master material set, the features each master exposes, and the naming pattern for material instances built on them. It is the implementation map for the system described in [Art Direction](../gdd/art-direction.md) — the cel shader, the 144-slot palette, the double-index Color 1 / Color 2 model, and the four-texture (Primary / SARE / MOHW / Definition) stack.

Once this brief is followed for every authored asset, recolouring, costume variants, faction palettes, weather states, and DLC overrides are all material-instance edits. Masters are added only when a new shading model or pipeline feature is required.

All masters live under `Content/MGA/Materials/Master/`. All instances live next to the asset they belong to (per [TB-content-directory](TB-content-directory.md)) or in `Content/MGA/Materials/Shared/` if reused across asset categories.

---

## Master Materials

**Build status (2026-12-20).** Built: Character, CharacterTranslucent, Hair, Eye, Ground. **Empty placeholder assets:** Cloth, Architecture, Foliage, Water, Decal. **No asset yet:** Glass. The table below is the spec for all of them.

| Master | Cel | Outline | Palette | Textures | Special features | Used for |
|--------|:---:|:---:|:---:|:---:|---|---|
| `M_Master_Character` | ✓ | ✓ | ✓ | Pri+SARE+MOHW+Def | Subsurface scattering on SARE.R; blush via Primary B-mix; soft shadow/highlight via signed Primary.A (shadow + highlight colours are instance parameters, with a switch to ignore A so UE lighting alone decides); preview-only debug colour switch | Female body skin, NPC skin |
| `M_Master_CharacterTranslucent` | ✓ | — | ✓ | Pri (shared with the opaque slot) | Translucent counterpart of `M_Master_Character`: same front-end, Opacity = Primary.A; no inverse hull (the host mesh already draws the silhouette) | Partial-alpha regions on character meshes, e.g. the eye shadow over the eye |
| `M_Master_Hair` | ✓ | ✓ | ✓ | Pri+SARE+MOHW+Def | Anisotropic highlight band driven by MOHW.B (highlight intensity); two-sided; dithered alpha for hair-card transitions | Front and back hair |
| `M_Master_Eye` | ✓ | ✓ | ✓ (indices) | **none — procedural** | Ellipse masks on `EyeUV` (sclera, rings, iris bands, pupil, 2 catch-light flares), every size/offset an instance param; emissive flares + iris emissive boost; see [`M_Master_Eye` — procedural iris](#m_master_eye--procedural-iris-spec-2026-11-28) *(changed from Pri+SARE, Peter 2026-11-28)* | Eyeballs (sphere eyes) |
| `M_Master_Cloth` | ✓ | ✓ | ✓ | Pri+SARE+MOHW+Def | No SSS; warp/weft Color 1 / Color 2 blend; MOHW.A drives wet-fabric darkening; physics-friendly (Chaos Cloth compatible); **Opaque** in Core, **Masked** in Spicy child instances (blend mode overridden per instance). When Masked, Opacity Mask = Primary.A × LayerReveal (FB — Layer-Reveal Effects); Core uses a Masked reveal instance only while a sweep or scan runs. **SARE.R carries the damage lines** on cloth, since there's no SSS. Damage (lines + Perlin vs `DamageState`, CB — Clothing UC6) blends to a dark dirt or soot palette index in Core; the static switch `DamageCutsAlpha`, on only in Spicy child instances, multiplies it into the Opacity Mask instead. Per-instance parameters sit in Custom Primitive Data; the inverse hull uses the same mask and switch | Costumes, magical girl uniforms, vehicle interior fabric |
| `M_Master_Architecture` | ✓ | ✓ | ✓ | Pri+SARE+MOHW, Def optional | Tri-planar fallback for large slabs; outline weight reduced vs character; MOHW.A drives rain-wet surface state; works for vertical surfaces only — horizontal slabs use `M_Master_Ground` | Buildings, props, mech panels, kerbs |
| `M_Master_Foliage` | ✓ | ✓ | ✓ | Pri+SARE+MOHW | Two-sided; WPO wind animation; optional translucency for thin leaves; MOHW.A drives wet-leaf darkening | Trees, plants, mountain vegetation |
| `M_Master_Water` | — | — | ✓ (limited) | custom | Translucent + refractive; scrolling normals; foam mask; depth fade; surface domain only — does not use the standard texture stack | River, lakes, puddles |
| `M_Master_Glass` | — | ✓ silhouette only | ✓ | Pri+SARE | Translucent + fresnel rim; outline drawn from the host mesh, not the glass shell; two-sided (compiled in); MOHW skipped — glass surface props are model-driven | Windows, vehicle canopies |
| `M_Master_Decal` | ✓ instance toggle | — | ✓ | Pri only | Deferred decal domain; palette-aware; cel banding is a per-instance switch (anime panel sticker = on; dirt smear = off) | Graffiti, signage, posters, dirt, blood, lane markings |
| `M_Master_Ground` | **—** | **—** | ✓ (full palette) | Pri+SARE+MOHW | Multi-layer vertex blend; tri-planar for slopes; MOHW.A is the puddle/wet mask driving roughness blend; **no cel banding, no inverse hull** | Roads, sidewalks, plazas, alleys, courtyards |

### Opaque and translucent pairs

Blend mode is fixed per master, so translucency is a master-level feature (see [Adding a New Master](#adding-a-new-master)). A mesh that is mostly opaque but has a partially transparent region does **not** switch to a translucent master: the region goes on its own material slot. The opaque slot uses the opaque master and ignores Primary.A (authored 1.0) — **except `M_Master_Character`, which reads Primary.A as the signed soft shade** (see [Art Direction](../gdd/art-direction.md#primary-texture--rgba)); the translucent slot's faces sit on their own UV island, so the two meanings never share a texel. The translucent slot uses the `…Translucent` counterpart and reads Primary.A from the same texture. Only the faces that need it pay the translucent-pass costs (sorting, no depth write, reduced AO / SSR / contact shadows).

Current pair: `M_Master_Character` + `M_Master_CharacterTranslucent` (the face eye-shadow slot).

**`M_Master_CharacterTranslucent` built 2026-11-28 (Peter).** It is a duplicate of the opaque master with these changes:
- **Blend mode** is Translucent with **Grey Transmittance**. Colored Transmittance is not needed for a grey band.
- **The Substrate Toon BSDF works in a Translucent material** (confirmed in 5.8), so the band keeps cel lighting.
- **Opacity:** under Substrate, the output node's Opacity pin is disabled, and neither the Toon BSDF nor the Slab has an opacity input. Opacity comes from a **Substrate Coverage Weight** node instead: Toon BSDF → A, `Primary.A × OpacityScale` → Weight, Coverage Weight → Front Material. `OpacityScale` is an instance parameter (default 1.0), so alpha can be tuned without repacking the texture.
- **The soft-shade lerps are disabled.** Their Alpha pins are unwired, with Const Alpha = 0, because here Primary.A means opacity, not shade. An unwired Lerp Alpha defaults to 0.5, not 0, so the 0 is required.

**Changed to unlit 2026-12-18.** The lit Toon BSDF made the band glow (highlights and bounced light were added over the eye, even with a black base colour). The Coverage Weight now takes a **Substrate Unlit BSDF**: palette colour into `TransmittanceColor`, `EmissiveColor` unwired. The band can only darken what is behind it. The Toon BSDF is still in the graph, unwired.

Instance: `MI_FemaleBase_EyeShadow` (face textures, zone 17 = slot 105, black; `OpacityScale` 0.5), on the eye-shadow slot of both FemaleBase meshes.

**Open (Peter, 2026-12-18):** the band stands in for the eyelash shadow. It is hard to see at play distance, and realtime shadows may make it unnecessary. Revisit when the camera can focus on the face; removing it is an option.

### Why `M_Master_Ground` skips cel and outline

A flat ground surface has near-constant N·L across its area, so the light bands collapse to a single tone — the cel pass does zero visible work for non-zero shader cost. Inverse hull on co-planar ground meshes produces no useful silhouette (the rim faces lie in the same plane). Continuous PBR shading also reads cleaner under wetness, puddle, and decal-layered conditions, which roads need.

Vertical kerbs and the median curb-face still want cel banding — those use `MI_*` instances on `M_Master_Architecture`, not `M_Master_Ground`.

### Ground palette discipline

`M_Master_Ground` instances may draw from the **full 144-slot palette**, not a constrained environment subset. The discipline is editorial — environment artists should stay within the natural greys/browns/asphalt range — but the master does not enforce a subset.

**Why the master allows the full palette:** debug visualisation. Bright unnatural colours on otherwise-realistic ground meshes are a useful tool for marking a mesh's bounds during development (the river dams currently render bright red for exactly this purpose). Locking the master to a subset would force a per-asset master swap to enable debug colours, which defeats the purpose.

---

## Shading Backend — UE 5.9 Toon BSDF

Each cel master splits into a **front-end** (base-colour selection) and a **back-end** (shading). Since **UE 5.8** the back-end is native Substrate nodes, replacing the hand-built cel network described in [Art Direction](../gdd/art-direction.md#cel-shader--banded-lighting).

- **Front-end (unchanged):** `MF_UVToParameters` + `MF_SelectColorFromPalette` + the 144-slot palette resolve the Primary zone selectors into base colour and unpack the SARE / MOHW / Definition params.
- **Back-end:** the **Substrate Toon BSDF** node, with cel banding (and likely specular + rim) configured by a **Toon Profile asset**. Replaces the separate diffuse-band / specular / rim passes.
- **Emission boost (SARE.A):** straight into the Toon BSDF's own **EmissiveColor** pin. The planned Unlit BSDF + Substrate Add is not needed. *(Built 2026-11-20.)*
- **Output:** the Toon BSDF → the material output's **Front Material**.
- **Outlines:** inverse hull, drawn by `M_Outline` as a per-slot Overlay Material, not part of the BSDF graph. See [Art Direction](../gdd/art-direction.md#outlines).
- **Scope:** the **cel** masters in the table above. The **non-cel** masters (`M_Master_Ground`, `M_Master_Water`, `M_Master_Glass`) keep their existing Substrate BSDFs and do **not** adopt the Toon BSDF.

**Asset type — Toon Profile** (prefix `TP_`, e.g. `TP_Character`, `TP_Cloth`): since UE 5.9 it goes into a **pin** on the Toon BSDF. Each cel master feeds that pin from a Toon Profile parameter named `ToonProfile`, so the master sets the default and a material instance can override it. Skin does: the FemaleBase body and face instances use the three-band `TP_Character_3B_WarmLight` (see [Art Direction](../gdd/art-direction.md#cel-shader--banded-lighting)). Dynamic instances have no setter for it. The profile carries a colour **Diffuse Ramp**, a **Specular Ramp**, shadow extinction and hatching, and GI scales. Because the diffuse ramp is a *colour* curve, it can tint the shadow side warm, which is how skin warmth is recovered without an SSS pin.

**Upgrade trap (5.8 → 5.9).** The stored profile reference changed type and has no upgrade path, so toon materials saved in 5.8 load with no profile. Every cel master needs its `ToonProfile` parameter wired by hand and saved again. To check, `ShowFlag.VisualizeToonProfileAtlas 1` should list more than the default profile.

### Channel → Toon BSDF mapping (`M_Master_Character`, built 2026-11-20)

The Toon BSDF pins are BaseColor, Metallic, Specular, Roughness, Normal, EmissiveColor, PatternUVs, Anisotropy and Tangent. There is **no subsurface and no AO pin**.

| Channel | Destination |
|---------|-------------|
| Primary R/G → palette, B → mix | Colour 1 / Colour 2 per zone (17-case Switch → `MF_ColorSelector`), blended by B × Blush Strength (zone 1 only) |
| Primary.A (soft shade) | Lerp toward `Shadow Color` below 0.5, toward `Highlight Color` above 0.5 |
| Definition.R (lines, UV1) | Lerp toward `Line Color`, applied last, after the shade → **BaseColor** |
| SARE.R subsurface | **No pin.** Warmth comes from the skin profile's diffuse ramp (`TP_Character_3B_WarmLight`) and `Shadow Color` |
| SARE.G AO | Material output **Ambient Occlusion** pin if wired (not through Front Material); flat 1.0 until a bake exists |
| SARE.B roughness | **Roughness** |
| SARE.A emission boost | shaded colour (before lines) × boost × `Emissive Strength` → **EmissiveColor** |
| MOHW.R metallic | **Metallic** |
| MOHW.G outline mask | `M_Outline` opacity mask (1 = line, 0 = none), not the BSDF |
| MOHW.B highlight band | **Specular** |
| MOHW.A wetness | Not wired yet |

The look target in [Art Direction](../gdd/art-direction.md) still applies. The specular/rim passes it describes are partly covered by the profile's specular ramp; rim is not implemented yet.

### `M_Master_Eye` — procedural iris (spec 2026-11-28)

*Decided by Peter 2026-11-28:* the eye is **procedural, not textured**, ported from his Blender `EyeMaterial` (`FemaleBase/Lesson60.blend`, originally from `Meghan/newbase56.blend`). Every shape is an ellipse mask on the eyeball's `EyeUV`, so it stays sharp at any size and every size and offset is an instance parameter. **Colours still come from the palette** (indices, through `MF_ColorSelector`). It is **lit**: the same Toon BSDF back-end and `TP_Character` profile as `M_Master_Character`, so lid and head shadows fall on the eye. The catch-light flares are emissive, so they never darken.

**UV contract.** `EyeUV` is equirectangular, with the front of the eye at the centre of the tile and both front circles concentric at UV (0.5, 0.5). The second eye's U is mirrored (Mirror modifier, Mirror U), so the flares land on the same side of both eyes. Blender's V axis runs up and UE's runs down. The graph therefore flips V once at the start (`UV' = (U, 1 − V)`), which lets every offset below keep its Blender sign.

**Core function `MF_EyeEllipseDistance`.** Inputs: UV (V2), Center (V2), DefaultScale (V2), Offset (V2), Size (V2). Output: `D = length((UV + Center + Offset) × DefaultScale × Size)`.
- **Disc** of radius R: `AA(R − D)`.
- **Ring:** `Disc(D_out, R_out) × (1 − Disc(D_in, R_in))`.
- `AA(x) = saturate(x / max(fwidth(D), 1e-5))`, where `fwidth = abs(DDX) + abs(DDY)`. This gives a one-pixel antialiased edge. Blender used hard `>`/`<` tests, which shimmer at game distances.

**Layering** (linear colour, in this order, matching Blender):

1. `C = Sclera`
2. `C = lerp(C, Line, OuterRing)`
3. `C = lerp(C, IrisShade, IrisDisc)`
4. `C = lerp(C, Pupil, PupilDisc)`
5. `C = lerp(C, Line, InnerRing)`
6. `F = max(Flare1, Flare2)`
7. **BaseColor** = `C × (1 − F)`
8. **EmissiveColor** = `F × FlareColor × FlareIntensity + IrisDisc × (1 − PupilDisc) × IrisShade × IrisEmissiveBoost`

**Iris shading.** A second distance `D2` uses the iris Offset plus `IrisColorOffset`, with the iris Size. It splits the iris into three bands:
- `D2 < IrisBrightRadius`: the bright band.
- Between that and `IrisNormalRadius`: the base colour.
- Outside `IrisNormalRadius`: the dark band. With the default offset this band sits at the top, under the lid, and the light spot sits low.

This is done in HSV, changing only V, exactly as Blender does it. The `RGBToHSV` / `HSVToRGB` expressions are built in (5.8). Both work on linear colour, as Blender's do.
- `RGBToHSV(Base)`, then split out V (the third channel).
- Bright V = `V + (1 − V) × IrisBrighten`
- Dark V = `V × (1 − IrisDarken)`
- `Append(HS, new V)` → `HSVToRGB`

(The same result in RGB: `Base × V′ / max(R, G, B)`, because hue and saturation are held fixed.)

**Parameters and defaults.** UE values are in real UV units. Blender divided most inputs by 10 (or 100) inside its groups, and the UE column already includes that division.

| Group | Parameter | UE default | Blender source |
|---|---|---|---|
| Global | Center | (−0.5, −0.5) | Center |
| | DefaultScale | (1.29, 1.15) | DefaultScaling |
| Palette | ScleraIndex / LineIndex / PupilIndex / IrisIndex / FlareIndex | 97 / 105 / 105 / 35 / 97 | White / Black / Black / Base Color (v2 entry 6; nearest v3 is 35, mid-dark orange) / White. Palette v3 indices (2026-12-15) |
| Outer ring | Offset, Size, Radius | (0, 0), (1, 1), 0.11 | OR*, Outer Ring Radius 1.1 |
| Iris | Offset, Size, Radius | (0, 0), (1, 1), 0.106 | IrisOffset, IrisSize, IrisRadius 1.06 |
| Iris shade | IrisColorOffset | (0.02, 0.09) | (0.2, 0.9) |
| | IrisBrightRadius / IrisNormalRadius | 0.051 / 0.111 | 5.1 / 11.1 (÷100) |
| | IrisBrighten / IrisDarken | 1.0 / 0.8315 | 100 / 83.1475 (%) |
| Pupil | Offset, Size, Radius | (0, 0), (1.23, 1.0), 0.04 | PupilSize (12.3, 10), Pupil Radius 0.4 |
| Inner ring | OuterOffset, OuterSize, OuterRadius | (0, 0), (1.079, 1.0), **0.072** | IROuter*, IROuterRadius 0.18 |
| | InnerOffset, InnerSize, InnerRadius | (0, 0.005), (1.136, 0.979), **0.068** | IRInner*, IRInnerRadius 0.17 |
| Flare 1 | Offset, Size, Radius | (−0.056, −0.03), (1.499, 3.66), 0.05 | Flare1* |
| Flare 2 | Offset, Size, Radius | (0.026, 0.055), (0.935, 3.792), 0.031 | Flare2* |
| Emission | FlareIntensity / IrisEmissiveBoost | 1.0 / 0.0 | (Blender was all-emission) |

**Inner-ring radius trap.** Blender's inner-ring group divides the radius by the vector (10, 10, 1), then feeds the result to a float compare. Blender converts a vector to a float by averaging its components, so 0.18 becomes (0.018 + 0.018 + 0.18) / 3 = 0.072, not 0.018. Peter tuned the ring by eye against that value, so the UE defaults use it. At 0.018 the ring would sit inside the pupil and vanish.

**Back-end.** Toon BSDF → Front Material, with `TP_Character` bound and Metallic 0. Specular and Roughness are constants; tune them in the test level. There is no Normal input, no MOHW and no Definition texture. The outline is the eyes' own Overlay Material (see the outline decision), not part of this graph.

**Instances.** FemaleBase has one eye slot (`EyeMaterial_001`) covering both spheres, so it takes one instance, `MI_FemaleBase_Eye`. Different colours per eye (heterochromia) would need the two spheres on separate slots, which is what the `MI_<Owner>_Eye_L` pattern below allows.

---

## Instance Naming Patterns

Three patterns by master family. The prefix is always `MI_`.

| Master family | Pattern | Examples |
|---|---|---|
| Character / Hair / Eye / Cloth | `MI_<Owner>_<Slot>` | `MI_Meghan_Skin`, `MI_Meghan_Hair_Front`, `MI_Meghan_Eye_L`, `MI_Tierney_Coat` |
| Architecture / Foliage / Glass / Decal / Water | `MI_<Set>_<Element>[_<Variant>]` | `MI_Downtown_Wall_Brick`, `MI_Downtown_Wall_Brick_Wet`, `MI_Foliage_Maple_Summer`, `MI_River_Surface_Default` |
| Ground | `MI_Ground_<Surface>[_<Tier>]` | `MI_Ground_Asphalt_L2`, `MI_Ground_Asphalt_L3`, `MI_Ground_Sidewalk_Concrete`, `MI_Ground_Plaza_Tile` |

---

## Hierarchy Depth

**Two levels only**: `M_Master_*` → `MI_*`. No intermediate `MI_Type_Base` → `MI_Asset_Specific` chains.

UE's parameter override chain already lets a single instance's parameters propagate to its dependents at runtime via dynamic material instances or per-component overrides. An extra static-asset tier mostly creates confusion about which instance carries the source-of-truth values for a parameter and complicates the DLC same-path override mechanism (see TB-content-directory).

If a parameter set is genuinely shared across many assets — for example, a faction colour scheme used by several costume instances — author it as a **Material Parameter Collection** (UE asset, prefix `MPC_`) and reference it from each instance, rather than introducing an intermediate material instance.

---

## UV Channel Convention

Every authored mesh in MGA reserves UV channels by purpose. Material functions and master materials hardcode these indices so that miswiring is impossible at the call site.

| UV channel | Purpose | Sampled by |
|---|---|---|
| **UV0** | Primary, SARE, and MOHW textures | `MF_UVToParameters` Primary/SARE/MOHW samples, all standard PBR-style channels |
| **UV1** | Definition (inline detail) texture | `MF_UVToParameters` Definition sample |
| UV2–UV7 | Reserved — special-purpose only (tri-planar overlays, lightmap bakes, custom mesh data) | Variant functions only (e.g. `MF_UVToParameters_UV` taking an explicit Vector2) |

The 0/1 split exists because the Definition texture is authored on a layout independent of the diffuse mapping (the inlines need to be positioned and scaled per-line, not per-zone). Every other texture in the stack — Primary palette mask, SARE surface props, MOHW extended props — is sampled on UV0, sharing the same authoring layout.

### Channel allocation

The full per-texture channel layout (canonical reference is [Art Direction](../gdd/art-direction.md)):

| Texture | UV | R | G | B | A |
|---|---|---|---|---|---|
| Primary | 0 | Color 1 zone selector (`Round(R × MaxIndex)`, clamped 1..MaxIndex) | Color 2 zone selector (same math on G) | Mix factor (blush on skin) | Alpha — **except `M_Master_Character`: signed soft shade** (0.5 neutral, below = shadow, above = highlight) |
| SARE | 0 | Subsurface scattering (cloth: damage lines) | Ambient occlusion | Roughness | Emission boost |
| MOHW | 0 | Metallic | Outline mask (1 = line, 0 = none) | Highlight band intensity | Wetness mask |
| Definition | 1 | Inline line data (channel use TBD) | — | — | — |

`MaxIndex` is a `MF_UVToParameters` input that defaults to 30. Character textures stay at 30 whatever their zone count; simple masters such as Ground can use a lower number. Primary R/G must be authored in `1/N` steps to land cleanly on zones — see [Art Direction](../gdd/art-direction.md#primary-texture--rgba) for the full encoding rule.

---

## Adding a New Master

A new master is justified only when at least one of the following is true:

- New shading model needed (e.g. cloth-shading model, hair-shading model)
- New rendering domain (decal, post-process, UI, light function)
- New pipeline feature compiled into the shader (translucency, two-sided, WPO, dithered alpha)
- A material change that cannot be expressed as parameter values on an existing master

Colour, palette assignment, zone selectors, mix ratios, blush amount, outline weight, emission boost — none of these justify a new master; they are instance parameters.

---

## Open Items (deferred from `art-direction.md`)

These remain unresolved but do not block the master list above:

- ~~Diffuse and specular thresholds: global vs per master~~ — RESOLVED: in the Toon Profile, set per master and overridable per material instance (UE 5.9)
- Rim light: not built yet
- Signature colour palette assignments (partial)
- ~~Definition-texture line colour~~ — RESOLVED: the `Line Color` instance parameter
- Outline widths for costumes and environment assets (character: 2 mm, hair: 1 mm)

---

## Related

- [Art Direction](../gdd/art-direction.md) — palette, cel shader, double-index model, Primary/SARE/MOHW/Definition texture roles
- [TB-content-directory](TB-content-directory.md) — directory structure, asset prefix conventions, texture suffixes
- [Character Pipeline](../gdd/character-pipeline.md) — body mesh, hair, clothing pipeline that feeds these masters
