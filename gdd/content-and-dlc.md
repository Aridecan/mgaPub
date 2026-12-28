# MGA — Content Architecture & DLC

## Overview

MGA is an adult game dealing with adult subject matter. It is designed to be modular so that it can be distributed across different platforms and regions without compromising the full experience for players who want it. The base game is suitable for Steam distribution; additional content is delivered through a structured DLC stack.

---

## Content Tiers

| Tier | Contents |
|------|----------|
| **Base Game** (aka **Core**) | Full story, full systems, Steam-ready. **All outfits meet the Twitch VTuber minimum-cover standard, so Core is safe to stream and record by design** (this is exactly what **Streamer Mode** enforces). Clothes wear out and need repair, but are never torn open or removed by damage. Restraints are limited to what police and bounty hunters use. |
| **Spicy DLC** | **Spicier outfit designs, full clothing removal** and nudity. Adds **clothing destruction**, the Rending and Wardrobe Warding skills, rope and tape restraints, and Hojōjutsu. |
| **Super Spicy DLC** | Explicit content beyond nudity, including suggestive and sexual scenes. Adds leather, gag, collar and posed restraints, cursed outfits, intimate combat and the playable auction. Full intended experience. |

**Outfit-coverage line (2026-07-15, art direction):** now fixed — **Base/Core = Twitch VTuber
minimum-cover standard; Spicy = spicier outfits + full clothing removal.** This is *why*
**Streamer Mode = the Base/Core preset**, and why the boot **B6 advisory** steers streamers/recorders
to the **Sensitive Content** settings tab to disable bannable (Spicy/Super Spicy) content — see
[TB — Settings Menu](../technical-briefs/TB-settings-menu.md) and
[TB — Boot Loader](../technical-briefs/TB-boot-loader.md). The explicit **Spicy ↔ Super Spicy**
boundary is still being refined; details in the clothing feature briefs.

**Clothing damage by tier (2026-12-27, replaces the 2026-10-30 damage floor):** wear is a Core mechanic and works the
same in every tier: garments absorb damage, lose durability and need repair. At zero durability a Core garment stops
protecting but **stays on**, showing dirt, soot and scorch marks, never holes. Spicy adds destruction on top: garments
tear, drop and can be lost. This follows the rule that **a tier may add mechanics but never changes how Core plays**.
See [CB-clothing](../creative-briefs/CB-clothing.md) → UC7.

**Undressing in Core:** down to underwear only in a private place, and never while restrained or captured. Elsewhere the
wardrobe swaps one outfit for another.

**Same story state:** when a scene differs by tier, every version ends in the same state. Later content never asks which
version played, and saves work with or without a tier.

**No trace in Core:** Core contains no tier assets, text, icons, skill names or menu rows.

---

## Localization Architecture

Localization is delivered as DLC in two separate packages per language:

| Package | Contents |
|---------|----------|
| **Text Translation** | All in-game text, UI strings, and subtitles |
| **Vocals / Voice-Over** | Dubbed audio for the target language |

Separating text and audio allows fan translators to contribute at whatever level they are able — text only, audio only, or both. Official localizations will use the same structure.

Text and voice packages are **fully independent** — they do not depend on each other and can be mixed across languages. A player can select English text with Japanese vocals, or any other installed combination. The two are selected via separate dropdowns in the settings menu. See [UI/UX — Localization Settings](ui-ux.md#localization-settings).

**Planned launch languages:** English (primary), Japanese (secondary, machine-translated initially).

---

## Region Overrides

Different regions have different content sensibilities, platform requirements, and cultural expectations. Region override packages allow tailoring of the experience for a specific market without altering the base packages.

**Planned regions:**
- Americas (North and South)
- Oceania (Australia, New Zealand)
- Japan
- Korea
- Europe

---

## Load Stack

Packages are applied in the following order. Each layer builds on the one beneath it; region overrides have final authority over everything below.

```
Base Game
  └── Base Localization
        └── Spicy DLC
              └── Spicy Localization
                    └── Super Spicy DLC
                          └── Super Spicy Localization
                                └── Region Override
```

Official content packages (Base, Spicy, Super Spicy, localization, region overrides) are loaded during the **boot lifecycle** — all must reach a stable initialized state before the main menu becomes available. Mods are loaded separately during the **session lifecycle** when a new game is started or a save is loaded. See [Manifesto — Boot Lifecycle](manifesto.md#10-the-boot-lifecycle-is-supported) for the two-phase model.

---

## Asset Overrides (tier substitution)

*Built 2026-11-29 for the CoreX-M2 stretch goal (the Spicy body override).* This is how a content tier swaps **assets**: a body, a material, later clothing, headwear and animation sets. It works alongside the M1 content-advisory override, which swaps **behaviour** through a provider subclass. Both use the same registration pattern: a reusable `UGameFeatureAction` in the tier's GameFeatureData registers on activation and unregisters on deactivation.

| Piece (`Source/OGMMGA/.../AssetOverride/`) | Role |
|---|---|
| `UAridGAssetOverrideTable` (data asset) | One tier's substitutions: a `Rank` (base 0, Spicy 1, Super Spicy 2) and a map **base asset → tier asset**. Both sides are soft references, so nothing loads until it is resolved. |
| `UAridGAssetOverrideAction` (GameFeatureAction) | Holds a **hard** reference to the tier's table, so the table cooks into the tier's own container. Registers the table on activation and unregisters it on deactivation. |
| `UAridGAssetOverrideSubsystem` (engine subsystem) | Keeps the registered tables sorted by rank, highest first. The first table that maps an asset supplies its substitute; if none does, the original asset is used. |
| **Resolve Asset Override** (Blueprint node) | Returns the active substitute, loaded, with the same type as the input. A base-only install returns the input unchanged. |

**Rules**

- **The table lives in the tier's plugin content** (Spicy: `/Spicy/Characters/FemaleBase/DA_SpicyAssetOverrides`). Its keys point at base assets, which is the allowed direction (tier → base). Base content never references tier content, so the leak-audit gate needs no change.
- **Lookups are single-hop.** If a higher tier replaces a lower tier's substitute, it maps the **base** asset at its higher rank; it does not chain through the lower tier's entry. Two tables of the same rank that map the same asset are a content error, and a warning is logged.
- **Ask, don't name.** Any code that picks an asset a tier might replace runs it through Resolve. Today that's `BPC_CharacterAssembly`, in two places:
  - the body mesh from the character definition, before **Set Skeletal Mesh Asset**;
  - each slot's material, before **Create Dynamic Material Instance**. The material has to be resolved too, because the Spicy body material is what points at the Spicy textures.
- **Tag every entry when you author it.** Each override entry is `{Asset, ContentTags}`: a gameplay-tag container limited to `Content.*` (`Content.Nudity`, `Content.Explicit`; the vocabulary lives in base config `Config/Tags/AridGContentTags.ini`). An untagged entry is a content error. *(2026-12-27: the tag names move out of base config, because Core carries no trace of the tiers.)* *Decided 2026-11-30:* nothing reads the tags yet. They're recorded now so that the future Sensitive Content filter (Streamer Mode etc.) never needs anything retro-tagged. When that filter is built, a disabled entry falls through to the next lower-rank table, not straight to base.
- **Tier-only colour zones** (the Spicy body's zone 6) are ordinary entries in the character's colour maps, such as `Color 1/2 Index 6` in `DA_Nessa.BodyColors`. They are palette numbers, not assets, and do nothing on the base body, which has no pixels in that zone.

**Trap:** actions run only when a tier **activates**. After you edit a tier's GameFeatureData or its table, restart the editor, or deactivate and reactivate the tier, before testing.

**Spicy today:** `SK_FemaleBase_Core` → `SK_FemaleBase_Spicy`, and `MI_FemaleBase_Body` → `MI_FemaleBase_Body_Spicy`. Verified in the editor 2026-11-29 in both directions: Spicy active gives the Spicy body, and Spicy deactivated gives the Core body. The packaged-build check (the M2 acceptance-matrix body-identity assertion) waits until the character is in the cook (M2 WS6 and WS7).

---

## Related

- [Manifesto — Boot Lifecycle](manifesto.md#10-the-boot-lifecycle-is-supported)
- [Boot Manager](boot-manager.md) — ABM/MBM phased lifecycle, pak registration names, dependency resolution, search order
- Feature Brief: Clothing Destruction System *(forthcoming)*
- Feature Brief: Localization Pipeline *(forthcoming)*
