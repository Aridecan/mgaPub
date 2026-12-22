# TB — Palette v3 (16 × 9, 144 slots)

**Status:** design agreed with Peter 2026-12-15 (M3). **Built 2026-12-15:** `Pallette_v3.psd` (a new P4 file; v2 stays as `Pallette.psd`) (via `mga/tools/photoshop/build_palette_v3.jsx`), the PNG, `T_Pallette` (1600 × 900) and `MF_SelectColorFromPalette` (grid read from Texture Size / 100). **Remapped 2026-12-15** through the MCP, using the fixed map and these picks: iris 6 → 35; face brow, upper lash and skull cap 9 → 36; hair 9 / 14 → 36 / 38; road yellow 9 → 20; grass 17 → 38; dirt 4 → 34; Spicy Explicit C2 stays 137. `DA_Nessa` was set by Peter. **Master default values updated by Peter (verified 2026-12-15):** `M_Master_Eye` Sclera / Flare 79 → 97, Line / Pupil 87 → 105, Iris 6 → 35; `M_MasterRoadLine` LineColorIndex 79 → 97; `M_MeshLandscape` GrassColor 17 → 38, DirtColor 4 → 34. The character, translucent, hair and ground masters default every index to 1, which works as an "unset" value and needs no change. Docs (art-direction, TB-materials, TB-ui-style-guide) updated 2026-12-15.

Supersedes the v2 layout in [Art Direction — Colour Palette](../gdd/art-direction.md#colour-palette). The palette intent and discipline rules there are unchanged: **bright and cheerful, as a counterweight to the dystopian setting**, and no material uses colour from outside the palette.

## Why v3

The v2 base block (1–64) was one hue ring at 64 steps, about 5.6° apart. Every entry sat at 43–62 % lightness and 45–75 % saturation. That gave:

- **No strong primaries:** red, yellow, green, cyan, blue and magenta were all somewhat washed out.
- **No darks and no pastels:** navy, maroon, forest green, chocolate brown and pastel shirts could not be made.
- **No browns,** apart from two darker oranges.
- **Near-duplicate neighbours** that two-tone cel shading cannot tell apart.

v3 replaces the hue strip with a hue × value grid, and adds a muted earth row for the environment.

## Layout

Indices run 1–144, left to right and top to bottom, 16 per row.

| Row | Indices | Contents |
|-----|---------|----------|
| 1 | 1–16 | Base: **light** (pastel) |
| 2 | 17–32 | Base: **pure** (the six primaries) |
| 3 | 33–48 | Base: **mid-dark** |
| 4 | 49–64 | Base: **deep** |
| 5 | 65–80 | **Muted / earth** (environment) |
| 6 | 81–96 | **Reserved**, blank |
| 7 | 97–112 | Greyscale 97–105 · signature 106–111 · 112 reserved for a future signature colour |
| 8 | 113–128 | Skin: light 113–120 · darker 121–124 · reddish bronze 125 · porcelain 126 · blush 127–128 |
| 9 | 129–144 | Mouth interior 129–137 · areola 138–140 · 141–144 reserved (pinker areola set) |

## Rows 1–4: base hue × value

Each base row uses the same 16 hue columns. The six primaries sit at their exact hues (0°, 60°, 120°, 180°, 240°, 300°). The extra columns are weighted toward red → yellow, where clothing and props need the most choice.

The values are generated in HSV:

| Row | Saturation | Value | Note |
|-----|-----------|-------|------|
| Light | 0.30 | 1.00 | |
| Pure | 0.88 | 1.00 | Anime-style pull-back from 100 % (Peter 2026-12-15). Cobalt, blue, indigo and purple (210°–290°) use **0.76** so they don't read darker than the warm side. |
| Mid-dark | 0.80 | 0.80 | Raised from 0.72 (Peter 2026-12-15): the v2 colours in use sit about here, so the matches are closer. |
| Deep | 0.85 | 0.45 | Jewel-toned darks, not muddy ones. Browns come from the vermilion, orange and amber columns. |

These are **generated starting values**, to be tuned by eye in `Pallette_v3.psd` as v2's flesh row was.

| Col | Hue | Light (1+) | Pure (17+) | Mid-dark (33+) | Deep (49+) |
|-----|-----|-----------|-----------|---------------|-----------|
| Red | 0° | 1 `ffb2b2` | 17 `ff1f1f` | 33 `cc2929` | 49 `731111` |
| Vermilion | 20° | 2 `ffccb2` | 18 `ff691f` | 34 `cc5f29` | 50 `733211` |
| Orange | 35° | 3 `ffdfb2` | 19 `ffa21f` | 35 `cc8829` | 51 `734a11` |
| Amber | 48° | 4 `fff0b2` | 20 `ffd21f` | 36 `ccab29` | 52 `735f11` |
| Yellow | 60° | 5 `ffffb2` | 21 `ffff1f` | 37 `cccc29` | 53 `737311` |
| Lime | 85° | 6 `dfffb2` | 22 `a2ff1f` | 38 `88cc29` | 54 `4a7311` |
| Green | 120° | 7 `b2ffb2` | 23 `1fff1f` | 39 `29cc29` | 55 `117311` |
| Emerald | 150° | 8 `b2ffd9` | 24 `1fff8f` | 40 `29cc7a` | 56 `117342` |
| Cyan | 180° | 9 `b2ffff` | 25 `1fffff` | 41 `29cccc` | 57 `117373` |
| Azure | 200° | 10 `b2e5ff` | 26 `1fb4ff` | 42 `2996cc` | 58 `115273` |
| Cobalt | 220° | 11 `b2ccff` | 27 `3d7eff` | 43 `295fcc` | 59 `113273` |
| Blue | 240° | 12 `b2b2ff` | 28 `3d3dff` | 44 `2929cc` | 60 `111173` |
| Indigo | 265° | 13 `d2b2ff` | 29 `8e3dff` | 45 `6d29cc` | 61 `3a1173` |
| Purple | 285° | 14 `ecb2ff` | 30 `cf3dff` | 46 `a329cc` | 62 `5a1173` |
| Magenta | 300° | 15 `ffb2ff` | 31 `ff1fff` | 47 `cc29cc` | 63 `731173` |
| Pink | 330° | 16 `ffb2d9` | 32 `ff1f8f` | 48 `cc297a` | 64 `731142` |

Typical uses: grass = lime and green mid-dark (38, 39); foliage = lime, green and emerald deep (54–56); storybook wood = vermilion and orange deep (50, 51), with orange mid-dark (35) for light wood or tan.

## Row 5: muted / earth (65–80)

These are the environment's grounded tones. The bright base rows stay for characters, clothing and props, and the world gets its realistic tones here without darkening the base palette. Values are hand-picked starting points.

| # | Hex | Name | # | Hex | Name |
|---|-----|------|---|-----|------|
| 65 | `7a7a3a` | Olive | 73 | `a8553a` | Terracotta brick |
| 66 | `8fa37a` | Sage | 74 | `9a4a26` | Rust |
| 67 | `5a6b2e` | Moss | 75 | `b58a8a` | Dusty rose |
| 68 | `c2b25e` | Dry grass | 76 | `5a6f87` | Slate blue |
| 69 | `d9c49a` | Sand | 77 | `5f8a85` | Dusty teal |
| 70 | `c9a26b` | Pale wood | 78 | `9a928a` | Warm grey |
| 71 | `8a7a66` | Weathered grey-brown | 79 | `868d96` | Cool grey |
| 72 | `4a3324` | Dark bark | 80 | `3a3f47` | Asphalt charcoal |

The neutral greyscale (97–105) still covers concrete (about 99–100) and asphalt (about 102–103). The warm grey, cool grey and charcoal here keep large surfaces from looking flat and lifeless.

## Rows 7–9: predefined colours, re-indexed

The hex values are **unchanged from v2**; only the indices move.

| v2 | v3 | Contents |
|----|----|----------|
| 79–87 | 97–105 | Greyscale, white → black (white 79 → 97, black 87 → 105) |
| 65–70 | 106–111 | Signature colours (story spoiler: see the art-direction note) |
| — | 112 | Reserved: future signature colour |
| 71–78 | 113–120 | Flesh, light (pink, peach and golden undertones; most of the female cast sits in the pink range) |
| 104–107 | 121–124 | Flesh, darker: olive tan, warm bronze, deep, deepest |
| — | 125 | **New:** reddish bronze `d0946a` (anime male tan) |
| — | 126 | **New:** porcelain `fff0ee` (cool, near-white pink) |
| 100–103 (empty) | 127–128 | **New:** blush pink `f29aa6` (light skin), blush rose `d9786f` (bronze skin) |
| 88–96 | 129–137 | Mouth interior (the v2 blush stand-ins 88 → 129 and 96 → 137) |
| 97–99 | 138–140 | Areola |
| 108–112 (empty) | — | Gone; their role moves to rows 6 and 9 |
| — | 141–144 | Reserved: pinker areola set (Peter's 2026-11-20 request) |

The cheek-blush set drops from the four slots earmarked in v2 to two. Blush strength is already a material parameter, so two colours cover the cast.

## Implementation checklist

1. **`Pallette_v3.psd`** (new file beside v2's `Pallette.psd`): the canvas grows to 16 × 9 swatches. Rebuild rows 1–5 from the tables above, move the v2 named shape layers to their new indices, and add 125–128. Export over `Meghan/textures/Pallette.png`, then reimport `T_Pallette`.
2. **`MF_SelectColorFromPalette`:** change the grid constants 16 × 7 → 16 × 9 and the index clamp 112 → 144. Optionally read the grid size with a **TextureProperty (Texture Size)** node divided by a fixed swatch size, so the function never needs editing again.
3. **Re-index every palette-indexed material instance** using the map above. Known users:
   - `M_Master_Eye` defaults and `MI_FemaleBase_Eye`: sclera / flare 79 → 97, line / pupil 87 → 105. The master's default iris is 6 (`de8c43`), and **Nessa's eyes use 62** (mgaPub#54). Neither has an exact v3 match, so pick each by eye.
   - `MI_FemaleBase_Body` / `Face` / `Body_Spicy` and `MI_FemaleBase_EyeShadow`: skin, blush, lips, mouth zones, areola (the Spicy zone 6 C2).
   - `M_Master_Ground` instances, including the bright-red river-dam debug colour.
   - The UI style guide's CommonUI style assets, if they store palette indices rather than hex.
   - Old 1–64 users have no automatic mapping: match each one by eye to rows 1–5.
4. **Blender:** any material still reading the v2 PNG by index gets the same remap.
5. **Docs:** update the art-direction palette table and image, and the TB-materials "112-slot" references and eye defaults.

## Remap inventory (read from the editor 2026-12-15)

Every asset that references `MF_SelectColorFromPalette`, read through the Unreal MCP. "Pick" means an old 1–64 colour with no exact v3 match. The suggestion is the nearest v3 entry by CIELAB distance (ΔE); choose by eye.

| Asset | Parameter (zone) | v2 | v3 |
|-------|------------------|----|----|
| `MI_Road`, `MI_Road_Intersection`, `MI_Curb` | Color 1 Index 1 | 85 | 103 |
| `MI_Road_Greybox` | Color 1 Index 1 | 84 | 102 |
| `MI_Road_Abuttment`, `MI_Sidewalk`, `MI_Sidewalk_Corner`, `MI_Sidewalk_Curb_Cut` | Color 1 Index 1 | 83 | 101 |
| `MI_RoadLine_White`, `MI_RoadLine_WhiteBroken` | LineColorIndex | 79 | 97 |
| `MI_RoadLine_Yellow` | LineColorIndex | 9 | pick: 20 pure amber (road paint), nearest 36 |
| `MI_FemaleBase_Eye` | Sclera / Flare | 79 | 97 |
| | Line / Pupil | 87 | 105 |
| | Iris (template default) | 6 | pick: nearest 35 (ΔE 10) |
| `MI_FemaleBase_EyeShadow` | C1 zone 17 | 83 | 101 (105 since 2026-12-18) |
| `MI_FemaleBase_Body` | C1 zones 1, 2, 3, 4, 5 | 73, 74, 71, 74, 71 | 115, 116, 113, 116, 113 |
| `MI_FemaleBase_Face` | C1 zones 1, 6, 7, 8, 17 (skin) | 73 | 115 |
| | C1 zone 2 (tongue) | 89 | 130 |
| | C1 zones 3, 4, 15 (teeth, eye back) | 79 | 97 |
| | C1 zones 9, 11, 12, 14 (lines, lashes) | 87 | 105 |
| | C1 zones 10, 13, 16 (brow, upper lash, skull cap) | 9 | pick: nearest 36 (ΔE 8) |
| | C1 zone 5 (mouth box) | 1 | check: it may just be the unset default |
| | C2 zone 1 (blush) | 89 | 130 as is, or the new **127 blush pink** |
| `MI_HairLong001` | C1 / C2 zone 1 | 9 / 14 | pick: nearest 36 / 38 |
| `MI_MeshLandscape` | GrassColor / DirtColor | 17 / 4 | pick: 38 (ΔE 16) or tune / pick: 34 or 73 brick |
| `DA_Nessa` (applied at runtime) | skin / IrisIndex / hair C1 | 71 / 62 / 80 | 113 / pick: 48 or 32 (ΔE 20–23) / 98 |
| `MI_FemaleBase_Body_Spicy` (Spicy plugin) | C1 zones 1–5 (as Core Body) | 73, 74, 71, 74, 71 | 115, 116, 113, 116, 113 |
| | C1 zone 6 (Explicit, skin) | 73 | 115 |
| | C2 zone 6 (Explicit colour) | 96 | 137 (inner-lip pink, a mouth entry, not the areola set), or an areola entry 138–140 or the pinker set 141–144 |

Checked with the DLCs loaded: nothing in SuperSpicy or the LocText packs references the palette. `T_Pallette` is imported from `D:/Aridecan/export/Pallette.png` at 1600 × 900, Nearest, UI group, Never Stream, no mips, sRGB, uncompressed.

**Hard-coded constants (found 2026-12-15, after the city showed pink):** `M_MeshLandscape` and `M_Landscape` each feed two **Constant** nodes straight into `MF_ColorSelector`: **15** (v2 green, flat-top branch) and **71** (v2 light flesh, other branch). Parameter scans can't see these. Fix: 15 → 38; 71 → 113 (the same colour) or an earth entry. Peter is editing them. No other palette material has constant indices; checked the six masters. Better long-term: promote them to parameters (for example `FlatColor` / `SlopeColor`).

Unused zones carry the default index 1. Remap them to 1 or leave them; nothing renders them.

**Mid-dark value:** most of the v2 colours in use landed between the pure row and a 0.72 mid-dark row, about ΔE 12 from either. Raising mid-dark to 0.80 brought red, orange, gold and amber within ΔE 8–11. The greens (old 14 and 17) moved further away (ΔE 16–17), so tune grass by eye.

## Open items

- **Blank-slot colour:** decide what row 6 and the reserved slots render as. A colour that is clearly not in the palette makes an accidental use obvious on screen.
- **Tune by eye:** the pure row, the earth row's greys and dusty rose, and the iris replacement.
- **Future signature colour** for 112, decided when needed.
