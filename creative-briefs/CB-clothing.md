# Creative Brief — Clothing System

---

## Overview

Clothing in MGA is a physically modelled system where every garment has real material properties, takes real damage, and participates in the inventory and combat systems. Clothing is not cosmetic — it is equipment with defensive value, container capacity, and a finite lifespan.

Every piece of clothing has a cloth type (cotton, leather, latex, etc.), a durability pool, a hardness value, a damage absorption percentage, and zero or more pockets that register as containers with the inventory system. Clothing layers on the body in an ordered stack. Damage cascades through layers from outermost to innermost, with each layer intercepting and absorbing a fraction before passing the remainder down.

Clothing degrades through two independent tracks: combat damage (partially repairable) and laundering wear (permanent). Both tracks ratchet the garment toward eventual replacement, creating a recurring economic cost.

**Related documents:**

- [Inventory Creative Brief](CB-inventory.md) — hand costs, container rules, item drop on destruction
- [Inventory System (GDD)](../gdd/inventory.md) — storage resolution, reservations, quick actions
- [Magical Girl Uniform](../../mgaPriv/mechanics/magical-girl-uniform.md) — separate defensive system for transformed state
- [Art Direction](../gdd/art-direction.md) — material system, cel shader, palette
- [Character Pipeline](../gdd/character-pipeline.md) — Marvelous Designer → UE5 clothing workflow

---

## Clothing Item Properties

Every piece of clothing carries the following data:

| Property | Description |
|----------|-------------|
| **Cloth type** | Material category: cotton, wool, leather, latex, kevlar-weave, etc. Determines interaction with damage types and chemical attacks |
| **Absorption %** | What fraction of incoming damage this garment intercepts from the cascade |
| **Hardness** | Flat damage reduction applied to intercepted damage. Effectiveness varies by damage type (see Damage Resolution) |
| **Max durability** | Starting durability ceiling. Reduced permanently by laundering (~1% per wash). Never recoverable |
| **Current durability** | Current HP. Reduced by combat damage. Partially repairable (see Repair) |
| **Permanent combat loss** | Accumulated irreparable damage from repairs. Tracked per repair event in the repair ledger |
| **Wearability threshold** | Durability percentage below which the garment can no longer stay on the body (typically ~10%). Garment drops but still exists as a repairable object |
| **Body regions** | Which body regions this garment covers. Regions are granular enough to support asymmetric clothing and partial-coverage garments (see Body Region Segmentation below) |
| **Min and max layer** | The layer it's modelled for, and the furthest out it can be worn (see Layers below) |
| **Thickness** | How many layers it takes up, normally 1 |
| **Hides skin** | The regions it covers completely, where the skin underneath can be hidden |
| **Goes over arms / legs** | How it's put on. Restraints use this |
| **Pockets** | Zero or more declared pockets, each with its own dimensions, volume, weight capacity, and viability threshold |
| **Open/closed state** | Whether the garment is fastened. Affects pocket accessibility of layers underneath |

---

## Body Region Segmentation

Damage is localised — a hit to the torso only cascades through layers covering the torso, not the skirt on the hips. This means the body region model must be granular enough to support:

- **Asymmetric clothing:** A thigh-high stocking on one leg and a sock on the other — left and right must be independent
- **Partial coverage:** A belly shirt covers the upper torso but not the lower torso. A halter top covers less than a full T-shirt
- **Multi-region garments:** Coveralls cover torso + arms + legs. A short-sleeve shirt covers torso + upper arms. A coat covers torso + hips
- **Front/back distinction:** An open coat removes itself from front hit zones while remaining in back hit zones (see UC3)

**Approach: skeleton-based regions (28 regions, approved 2026-12-30)**

Regions come from the bones of the character skeleton, which follows MetaHuman's (see [TB — Character Skeleton](../technical-briefs/TB-character-skeleton.md)). A **bone-to-region lookup table** maps each bone to a region, so nobody lists twist or helper bones per garment. It's data: regions can be split or merged without code, though garments covering them need re-checking.

| Skeleton bone(s) | Clothing region | Count |
|------------------|-----------------|-------|
| `head` | head | 1 |
| `neck_01`, `neck_02` | neck | 1 |
| `spine_05` | spine_05 (upper chest / shoulders) | 1 |
| `spine_04`, `c_breast_*` | spine_04 (chest) | 1 |
| `spine_03` | spine_03 (mid torso / ribcage) | 1 |
| `spine_02` | spine_02 (upper belly) | 1 |
| `spine_01` | spine_01 (lower belly) | 1 |
| `pelvis` | pelvis | 1 |
| `clavicle_l/r` | clavicle | 2 (L/R) |
| `upperarm_l/r` and its twist and helper bones | upper_arm_top, upper_arm_bottom | 4 (L/R, halves) |
| `lowerarm_l/r` and its twist bones | lower_arm | 2 (L/R) |
| `hand_l/r`, all finger bones | hand | 2 (L/R) |
| `thigh_l/r` and its twist and helper bones | thigh_top, thigh_middle, thigh_bottom | 6 (L/R, thirds) |
| `calf_l/r` and its twist bones | lower_leg | 2 (L/R) |
| `foot_l/r`, `ball_l/r`, toes | foot | 2 (L/R) |
| IK and virtual bones | Unmapped (use the nearest parent's region) | - |

The upper arm and thigh are split because short sleeves and shorts stop partway. The belly already has its own regions, so a crop top leaves it bare.

**Garment coverage examples:**

| Garment | Regions covered |
|---------|-----------------|
| Panties | pelvis |
| Bra | spine_04, spine_05 |
| Short shorts | pelvis, thigh_top L/R |
| Knee-length shorts or skirt | pelvis, all thigh regions L/R |
| Jeans | pelvis, all thigh regions L/R, lower_leg L/R |
| Halter top | spine_04, spine_05 |
| Crop top (belly shirt) | spine_03, spine_04, spine_05 |
| T-shirt | spine_01–05, clavicle L/R, upper_arm_top L/R |
| Long-sleeve shirt | spine_01–05, clavicle L/R, both upper_arm regions L/R, lower_arm L/R |
| Coveralls | Long-sleeve shirt + jeans |
| Left thigh-high stocking | foot L, lower_leg L, thigh_bottom L |
| Right ankle sock | foot R |
| Coat | Long-sleeve shirt + pelvis. When open, the front no longer counts (see UC3) |

Short shorts with thigh-high stockings leave thigh_middle bare, and a hit there counts as bare skin.

**Finding the region that was hit.** A hit reports a bone (`FHitResult.BoneName`) and an exact position (`ImpactPoint`). The bone picks the limb and the position picks how far along it, so the splits need no extra physics bodies:

- **Upper arm and thigh:** project the position onto the bone, from its start to the next joint. 0 is the top and 1 is the bottom. The split points are data
- **Torso:** use the nearest segment along the chain from the pelvis to spine_05
- **Front or back:** compare the hit position with that region's own bone, not with the way the character faces, which is wrong while she crouches, twists or crawls

Bones are read in their current pose. The trace must hit the body mesh, not the movement capsule. If there's no bone name, use the mapped bone nearest to `ImpactPoint`. Physics shapes are rough, so expect errors of a few centimetres near a hem; add bodies only if play shows that's a problem.

---

## Layers

*Approved 2026-12-30. This replaces the four fixed layers (underwear, base, mid, outer).*

Each region holds an ordered list of what's worn there, innermost first. A garment has **one layer number for its whole coverage**.

**Putting something on:**

1. In each region it covers, find the outermost layer in use, counting thickness
2. Take the highest of those plus 1, or the garment's min layer if that's higher
3. If the result is above its max layer, refuse, and name the garment in the way
4. Otherwise add it to the end of the list in each region

A garment always goes on top. A gap underneath is never filled, so a bra can't slip under a T-shirt.

**Taking something off:** it must be the last entry in every region it covers. An open jacket still counts as on top.

**Starting values** (to be tuned on the first garments):

| Garment | Min–max layer | Thickness | Note |
|---|---|---|---|
| Skin jewellery | 0–0 | 1 | Never blocks clothes |
| Bra, panties, Core underwear | 1–1 | 1 | |
| Fitted top | 2–3 | 1 | |
| Skirt | 3–3 | 1 | Goes on after a tucked-in top |
| Open jacket | 4–4 | 1 | |
| Puffy jacket | 5–5 | 2 | |
| Armour guard worn under a sleeve | 2–2 | 2 | |
| Armour plate worn outside | 4–4 | 2 | |
| Power armour | 7–7 | 4 | Fits over anything up to a puffy jacket |

**A layer is also a real distance,** so clothes that fit by the rules also fit on screen. Simulated and rigid garments can't be pushed outward, so their min and max are equal. See [Character Pipeline](../gdd/character-pipeline.md#garment-fit-and-layers).

**Core underwear** is part of the Core body, so it's a permanent layer 1 entry. The Spicy body doesn't have it. Layer numbers are the same in every tier.

**Restraints** go on top and are locked: only the restraint system removes them. Cuffed wrists block changing anything that goes over the arms, and chained ankles block anything that goes over the legs.

**Hidden skin.** Skin in a region is hidden only while a garment that lists it under Hides skin is worn, closed and free of holes, and no transformation sweep or scan is running. Core underwear is always drawn.

**Saving:** store the worn garments with their layer numbers, in order, and rebuild the lists on load. If a garment's tier isn't installed, skip it and leave the gap.

---

## Use Cases

### UC1 — Dressing

**Actor:** The player
**Goal:** Put clothing onto Meghan's body
**Flow:** With clothing in hand or accessible in a world container → equip action → garment goes onto the body in the correct region and layer

**Rules:**

- Dressing requires the garment to be in hand first (follows UC1 of the Inventory Creative Brief — items always go to hands before anywhere else)
- Each garment declares which **body regions** it covers and its min and max **layer** (see Body Region Segmentation and Layers above)
- Several garments can cover the same region on different layers. Panties (1), tights (2), a skirt (3) and a coat (4) can all be worn at the hips
- **Layer conflicts:** a garment that would land above its max layer is refused, and the player is told which garment is in the way
- Dressing takes real time. The world does not pause. Dressing actions have a time cost proportional to the garment's complexity (pulling on a coat is faster than lacing up boots)
- Dressing requires free hands — the number varies by garment. A simple pull-on garment needs 1 free hand; a garment with buttons, zips, or lacing may need 2
- **Layer order enforcement:** a garment always goes on top of what's already there. To put on a bra, the player takes off the T-shirt first, then puts the T-shirt back on

**On equip:**

- The garment's pockets register with the inventory system as containers (see UC4)
- The garment enters the damage cascade for its covered regions (see UC5)
- The garment's layer position is recorded for damage cascade ordering (outermost first)

**Success:** Garment is worn, pockets are registered, layer stack is updated
**Failure:** Layer conflict, not enough free hands, garment is unwearable (below wearability threshold)

---

### UC2 — Undressing

**Actor:** The player
**Goal:** Remove a worn garment from Meghan's body
**Flow:** Select garment to remove → undress action → garment goes to hand

**Rules:**

- Undressing puts the garment into a hand slot. The player then decides what to do with it — stow it, drop it, place it in a world container
- Undressing requires free hands (same hand cost as dressing that garment)
- **Layer order enforcement:** a garment comes off only if nothing is worn over it in any region it covers
- Undressing takes real time with the same complexity-based time cost as dressing
- **Core (2026-12-27):** undressing down to underwear needs a **private location**, and isn't possible while restrained or captured. Elsewhere, the wardrobe swaps one outfit for another. Spicy can lift the location limit
- **Forced undressing (combat, Spicy):** Enemies with the Rending skill or equivalent can forcibly remove clothing. Forced removal bypasses normal time cost but is contested against Wardrobe Warding. See [Wardrobe Warding](../../mgaPriv/mechanics/skills/wardrobe-warding.md) and [Rending](../../mgaPriv/mechanics/skills/rending.md)
- When a garment is removed, its pockets deregister from the inventory system. Any items in those pockets remain inside the garment — they travel with the garment, not with Meghan. If the garment is dropped, the pocket contents go with it

**Success:** Garment is in hand, pockets deregistered, layer stack updated
**Failure:** Outer layer blocking removal, not enough free hands, or (Core) the location isn't private

---

### UC3 — Open/Closed State

**Actor:** The player
**Goal:** Fasten or unfasten an outer garment to control pocket accessibility of inner layers

**Rules:**

- Any garment above layer 1 can have an **open/closed state** if it has a fastening (buttons, zip, belt buckle, clasp). One without a fastening counts as closed
- **Closed outer garment:** Blocks pocket access to all garments on lower layers in the same body region. A zipped coat over a skirt means the skirt's pockets are inaccessible
- **Open outer garment:** Does not block pocket access. An open coat allows reaching the skirt pockets underneath
- Toggling open/closed is a quick action — significantly faster than dressing or undressing. One hand required
- **Multiple blocking layers:** If several garments cover the skirt pocket, *any* closed one blocks it. All layers above the target pocket must be open for access
- **Default state on equip:** Garments equip in their closed state by default. The player opens them explicitly

**Front/back hit zone interaction:**

Opening a garment does not simply toggle a boolean — it changes which body zones the garment participates in for the damage cascade:

- **Closed coat:** Covers upper torso front, upper torso back, lower torso front, lower torso back, hips, upper arm L/R — full protection
- **Open coat:** Removes itself from all front zones. Still covers upper torso back, lower torso back, upper arm L/R — back and arms remain protected, front is exposed

A hit to the front torso while the coat is open skips the coat entirely and cascades starting from the next layer. A hit to the back still passes through the coat first. This makes opening a coat a genuine tactical decision: front pocket access at the cost of front protection.

- **Combat implication:** Opening a coat to access an inner pocket mid-fight costs time AND removes front-zone protection. The player chooses between keeping the outer layer's protection sealed or opening it for inventory access. This is a real tactical trade-off

**Inventory integration:** When a pocket is blocked by a closed outer layer, it appears greyed out in the inventory screen — visible but not interactive. The player can see what is in it but cannot retrieve or store items until the blocking layer is opened.

**Success:** Garment state toggled, pocket accessibility updated across all affected layers
**Failure:** Garment has no fastening (no open/closed state), not enough free hands

---

### UC4 — Clothing as Containers

**Actor:** The inventory system
**Goal:** Register clothing pockets as inventory containers when worn, manage their lifecycle

**Rules:**

- When a garment is equipped, each of its declared pockets registers with the inventory system as a container. Each pocket has:
  - **Dimensions** (max X, Y, Z) — the largest item that can physically enter
  - **Volume** — total space available
  - **Weight capacity** — how much weight the pocket can hold
  - **Viability threshold** — the garment durability percentage below which this pocket fails and dumps its contents
  - **Hands required** — how many free hands are needed to access this pocket (typically 1)
- Registered pockets appear in the unified inventory screen alongside all other containers (body containers, hand slots, world containers in reach)
- **Pocket viability:** When the garment's current durability drops below a pocket's viability threshold, that pocket fails:
  - All items in the pocket drop to the ground at Meghan's position
  - The pocket deregisters from the inventory system
  - Item reservations for that pocket are preserved (not cleared) — the pocket is non-functional, not forgotten. After repair above the threshold, the pocket comes back online and reservations are still valid
- **Pocket quality axis:** A reinforced inner pocket with a viability threshold of 5% holds its contents almost until the garment drops. A cheap exterior pocket at 40% dumps early. Pocket quality is a meaningful equipment property — players will care about it
- Different pockets on the same garment can have different viability thresholds. A coat's reinforced breast pocket might survive at 10% durability while its flimsy side pockets fail at 30%
- **Open/closed interaction:** Pockets on inner layers blocked by a closed outer garment are inaccessible (see UC3). They still exist and hold their contents — they just cannot be interacted with until the blocking layer is opened
- **Auto-storage iteration order:** Pockets from clothing follow the same rule as the inventory system — first worn, first checked. If Meghan puts on pants before the jacket, pants pockets are checked before jacket pockets during auto-storage. See [Inventory System (GDD)](../gdd/inventory.md)
- **On garment removal (undressing):** Pockets deregister. Items stay inside the garment. If the garment is dropped or placed in a world container, the pocket contents remain with it — accessible by opening the garment as a world container
- **On garment destruction (0% durability):** Pockets are destroyed. All remaining contents drop. Reservations are cleared. The garment no longer exists

**Success:** Pockets registered and functional; items stored and retrievable; viability thresholds enforced
**Failure:** Pocket below viability threshold (contents drop), pocket blocked by closed outer layer, garment destroyed (Spicy)

---

### UC5 — Damage Resolution

**Actor:** The combat system
**Goal:** Resolve incoming damage against clothing layers before it reaches CP

**Attack properties (required on every damage source):**

| Property | Description |
|----------|-------------|
| **Damage amount** | Raw damage value |
| **Damage type** | Blunt, slashing, piercing, chemical, fire, etc. |
| **Clothing modifier** | Multiplier on damage dealt to clothing specifically (default 1.0) |

**Damage is localised by body zone.** A hit to the torso only cascades through layers covering that torso zone. A hit to the left leg only cascades through layers covering the left leg. A garment that covers the hips but not the legs is not involved when the left shin is struck. The combat system must determine which body zone is hit for every damage event.

**The cascade — one hit, all layers on the struck zone, same tick:**

Damage enters at the outermost layer covering the struck zone and cascades inward. Each layer processes the damage independently.

**Per-layer resolution:**

```
Step 1 — Intercept
  intercepted = incoming_damage × layer_absorption%
  passthrough = incoming_damage - intercepted
  → passthrough goes to next layer (or to shield if this is the innermost)

Step 2 — Clothing modifier
  modified = intercepted × attack_clothing_modifier

Step 3 — Hardness bypass (lookup: damage_type × cloth_type → bypass%)
  effective_hardness = hardness × (1 - bypass%)

Step 4 — Durability damage
  durability_damage = max(0, modified - effective_hardness)
  → applied to the garment's current durability
```

**Hardness bypass matrix — damage type vs. cloth type:**

Each combination of attack damage type and garment cloth type defines how much of the garment's hardness is bypassed. This is a data table lookup.

| | Cotton | Wool | Leather | Latex | Kevlar-weave | ... |
|---|---|---|---|---|---|---|
| **Blunt** | 0% | 0% | 0% | 0% | 0% | |
| **Slash** | 70% | 60% | 30% | 80% | 10% | |
| **Pierce** | 80% | 70% | 40% | 90% | 15% | |

*(Values are illustrative — exact numbers are a balance pass.)*

**Blunt is always 0% bypass** — fabric does not tear from blunt force; it transmits through. Slashing and piercing bypass hardness to varying degrees depending on cloth type. Leather resists cutting better than cotton. Kevlar-weave resists both.

**Overflow at zero durability:** If a layer reaches 0 mid-hit (worn out in Core, destroyed in Spicy), any durability damage that exceeded the remaining durability is added to the passthrough for the next layer. Finishing off a layer is not cheaper for the attacker.

```
Example — coat has 3 durability remaining, takes 7.5 durability damage:
  Coat reaches 0. Overflow = 7.5 - 3 = 4.5
  Passthrough to next layer = original passthrough + 4.5
```

**Chemical attacks — DOT against specific cloth types:**

- Chemical damage sources (gas fields, liquid splashes) target specific cloth types
- While in a chemical field, the attack reapplies every tick (~0.5 seconds)
- Each tick runs through the same pipeline with a small damage amount
- A "cotton dissolvent" gas has near-100% hardness bypass against cotton, minimal bypass against leather — the leather coat protects while the cotton shirt underneath is ruined if exposed (it wears out in Core and dissolves in Spicy)
- Chemical DOT continues as long as the character remains in the field

**Clothing modifier examples:**

| Modifier | Interpretation |
|----------|---------------|
| 0.5 | Clothing-gentle — rubber baton, restraint tool |
| 1.0 | Default — no special effect on clothing |
| 1.25 | Slightly clothing-aggressive |
| 2.0+ | Clothing-destroying **(Spicy)** — designed to strip defences; connects to Rending skill and curse weapon systems |

**Cascade example — full walkthrough:**

```
100 blunt damage, clothing modifier 1.25, striking hips region

Layer 4 (coat, outer): cotton, 15% absorption, hardness 10
  Intercept: 100 × 0.15 = 15       Passthrough: 85
  Modifier:  15 × 1.25 = 18.75
  Bypass:    blunt × cotton = 0%    Effective hardness: 10
  Durability damage: 18.75 - 10 = 8.75

Layer 3 (skirt, mid): wool, 10% absorption, hardness 5
  Intercept: 85 × 0.10 = 8.5       Passthrough: 76.5
  Modifier:  8.5 × 1.25 = 10.625
  Bypass:    blunt × wool = 0%      Effective hardness: 5
  Durability damage: 10.625 - 5 = 5.625

Layer 2 (nylons, base): latex, 5% absorption, hardness 2
  Intercept: 76.5 × 0.05 = 3.825   Passthrough: 72.675
  Modifier:  3.825 × 1.25 = 4.78
  Bypass:    blunt × latex = 0%     Effective hardness: 2
  Durability damage: 4.78 - 2 = 2.78

Layer 1 (panties, underwear): cotton, 3% absorption, hardness 1
  Intercept: 72.675 × 0.03 = 2.18  Passthrough: 70.495
  Modifier:  2.18 × 1.25 = 2.725
  Bypass:    blunt × cotton = 0%    Effective hardness: 1
  Durability damage: 2.725 - 1 = 1.725

→ 70.495 reaches CP
```

**Same hit but slashing (cotton bypass 70%, wool 60%, latex 80%):**

```
Layer 4 (coat, cotton): effective hardness = 10 × 0.30 = 3
  Durability damage: 18.75 - 3 = 15.75

Layer 3 (skirt, wool): effective hardness = 5 × 0.40 = 2
  Durability damage: 10.625 - 2 = 8.625

Layer 2 (nylons, latex): effective hardness = 2 × 0.20 = 0.4
  Durability damage: 4.78 - 0.4 = 4.38

Layer 1 (panties, cotton): effective hardness = 1 × 0.30 = 0.3
  Durability damage: 2.725 - 0.3 = 2.425
```

Slashing shreds clothing far faster than blunt. The passthrough to CP is the same, but the garments are chewed up.

**Relationship to the magical girl uniform:** The uniform and civilian clothing are completely separate defensive systems. They do not stack or interact.

- **Civilian form:** Damage cascades through clothing layers (this system) → CP (the personal shield is the narrative wrapper for CP loss from physical damage — crystal nanites absorbing impact — not a separate pool)
- **Transformed form:** Civilian clothes enter the pocket dimension. The magical girl is treated as effectively naked under an opaque magical shield. Damage passes through the uniform's own absorption model (the 75% threshold system in magical-girl-uniform.md) → CP. The uniform covers the entire body — including areas that appear visually uncovered — as a single defensive layer with a durability pool roughly 10× that of civilian clothing (~1000 vs. ~100 for a leather jacket)

The uniform's 75% threshold means it must take 250% of its full durability in damage before any reaches CP — a level of protection civilian clothing cannot approach. This is the mechanical expression of the difference between mundane fabric and a magical construct.

**Wardrobe Warding interaction (civilian clothing only):** The Wardrobe Warding skill magically reinforces civilian clothing, increasing both hardness and absorption % on enchanted garments. This makes mundane clothing meaningfully more protective without approaching the uniform's scale. Wardrobe Warding does not apply to the magical girl uniform — the uniform has its own defensive mechanics.

---

### UC5b — Area-of-Effect Damage Distribution

**Actor:** The combat system
**Goal:** Resolve damage from area attacks (explosions, gas fields, shockwaves) that strike multiple body zones simultaneously

UC5 handles a targeted hit to a single zone. Area-of-effect (AoE) damage strikes the entire body — or a large portion of it — and must be distributed, then resolved **per garment** from outermost layer down.

**Zone surface area percentages:**

Every body region has a declared **share of the body's surface**. The code divides each share by the total, so the numbers don't have to add up to exactly 100. Split regions divide their row evenly to start with.

| Region | Share | Notes |
|--------|-----------|-------|
| head | 4% | |
| neck | 2% | |
| spine_05 (upper chest/shoulders) | 6% | Largest spine segment — broad shoulder area |
| spine_04 (chest) | 6% | |
| spine_03 (mid torso/ribcage) | 5% | |
| spine_02 (upper abdomen) | 5% | |
| spine_01 (lower abdomen) | 4% | |
| pelvis | 5% | |
| clavicle L/R | 2% each (4%) | |
| upper_arm L/R | 4% each (8%) | 2% per half |
| lower_arm L/R | 3% each (6%) | |
| hand L/R | 2% each (4%) | |
| thigh L/R | 8% each (16%) | Split evenly between the thirds |
| lower_leg L/R | 5% each (10%) | |
| foot L/R | 2.5% each (5%) | |
| **Total** | **90%** | Divided out in code, so no damage is lost |

*(Values are illustrative — exact calibration is a balance pass. The relative proportions should roughly reflect real human body surface area distribution.)*

**AoE damage resolution — per-garment model:**

AoE damage does NOT resolve per-zone independently. Instead it resolves **per garment**, top layer down. Each garment collects all zone damage hitting its covered area, resolves once as a single combined hit, then redistributes its passthrough back out to its zones for the next layer to collect.

```
Step 1 — Distribute to zones
  For each zone: zone_damage = total_aoe_damage × zone_surface%

Step 2 — Collect into outermost garment
  Sum the zone_damage for all zones this garment covers
  Resolve the garment ONCE (absorption, clothing modifier, hardness, durability)
  The garment's total passthrough is redistributed to its covered zones
  proportional to each zone's surface area (not evenly)

Step 3 — Collect into next garment down
  Each garment at the next layer collects the redistributed zone damage
  for the zones IT covers (which may be a subset of the previous garment's zones)
  Resolve that garment ONCE, redistribute proportionally again

Step 4 — Repeat until no more layers
  Bare zones (no clothing at any layer) pass their original zone_damage
  straight through

Step 5 — Sum all zone passthroughs → total damage to CP
```

**Why per-garment, not per-zone:** If each zone ran its own cascade independently, hardness would be applied once per zone — a coat covering 5 zones would get 5 hardness subtractions from a single explosion. That over-rewards coverage breadth. Resolving per garment means the coat gets one hardness subtraction against the combined damage, which is correct — it's one garment taking one hit.

**Proportional redistribution:** When a garment redistributes passthrough to its covered zones, it does so in proportion to each zone's surface area — NOT evenly. A garment covering zones of 5%, 4%, 6%, 3%, 7% (total coverage = 25%) redistributes as:

```
zone_share = zone_surface% / garment_total_coverage%
zone_passthrough = garment_passthrough × zone_share
```

This means larger zones receive a larger share of the passthrough, which is physically correct — more surface area exposed means more damage received.

**Worked example — 1000 AoE damage, zones with different sizes:**

```
Clothing:
  Coat (outer):    covers zones 1–5
  T-shirt (base):  covers zones 2–4

Zone surface areas:
  Zone 1: 5%   Zone 2: 4%   Zone 3: 6%   Zone 4: 3%   Zone 5: 7%
  Coat total coverage: 5+4+6+3+7 = 25%
  Zones 6–20: remaining 75% (bare)

Coat: absorption 15%, hardness 10 (blunt, 0% bypass), clothing_mod 1.0
T-shirt: absorption 10%, hardness 5 (blunt, 0% bypass), clothing_mod 1.0

Step 1 — Distribute to zones
  Zone 1: 1000 × 0.05 = 50      Zone 2: 1000 × 0.04 = 40
  Zone 3: 1000 × 0.06 = 60      Zone 4: 1000 × 0.03 = 30
  Zone 5: 1000 × 0.07 = 70

Step 2 — Coat (outermost, zones 1–5)
  Coat collects: 50+40+60+30+70 = 250 total
  Intercepted: 250 × 0.15 = 37.5
  Passthrough: 250 - 37.5 = 212.5
  Coat durability: (37.5 × 1.0) - 10 hardness = 27.5 durability damage

  Redistribute 212.5 proportionally:
    Zone 1: 212.5 × (5/25) = 42.5
    Zone 2: 212.5 × (4/25) = 34.0
    Zone 3: 212.5 × (6/25) = 51.0
    Zone 4: 212.5 × (3/25) = 25.5
    Zone 5: 212.5 × (7/25) = 59.5

Step 3 — T-shirt (next layer, zones 2–4)
  T-shirt total coverage: 4+6+3 = 13%
  T-shirt collects: 34.0+51.0+25.5 = 110.5 total
  Intercepted: 110.5 × 0.10 = 11.05
  Passthrough: 110.5 - 11.05 = 99.45
  T-shirt durability: (11.05 × 1.0) - 5 hardness = 6.05 durability damage

  Redistribute 99.45 proportionally:
    Zone 2: 99.45 × (4/13) = 30.6
    Zone 3: 99.45 × (6/13) = 45.9
    Zone 4: 99.45 × (3/13) = 22.95

Step 4 — Final per-zone damage to CP
  Zone 1:    42.5    (coat only — no shirt)
  Zone 2:    30.6    (coat + shirt)
  Zone 3:    45.9    (coat + shirt)
  Zone 4:    22.95   (coat + shirt)
  Zone 5:    59.5    (coat only — no shirt)
  Zones 6–20: full zone_damage each (bare — 750 total)

  Total: 42.5 + 30.6 + 45.9 + 22.95 + 59.5 + 750 = 951.45
```

Note that zone 3 (6% surface) receives more passthrough than zone 4 (3% surface) after both the coat and the shirt — proportional redistribution at every layer preserves the physical relationship between zone size and damage exposure.

**Key design properties:**

- **Each garment resolves once per AoE event.** The coat does one absorption/hardness calculation against its combined collected damage, not one per zone. This is simpler and makes hardness scale correctly — one big hit minus one hardness value, not many small hits each minus hardness
- **Redistribution is proportional.** After a garment resolves, its passthrough splits to its covered zones proportional to each zone's surface area. Larger zones receive more passthrough. The coat does not know or care which zones underneath have another layer — it just passes damage back out and the next garment collects what it covers
- **Exposed zones are punished.** Any zone with no clothing passes its full share straight to CP. Full-body coverage is a genuine defensive investment for AoE encounters
- **Layer stacking is most valuable against AoE.** A targeted hit enters one zone and one cascade. An AoE hits everything. Zones where two garments overlap get two rounds of mitigation; zones with one get one; bare zones get none
- **Chemical AoE fields** follow the same per-garment model. Each tick of a gas field distributes by zone surface area, collects into garments, and resolves per garment. Cloth type resistance applies at the garment level

**Partial AoE — directional blasts:**

Not all AoE strikes the whole body equally. A directional explosion (blast from the front) only affects front-facing zones. The front/back dot product (see Body Region Segmentation) determines which zones are struck. A front blast applies damage to front zones only — the coat's back coverage provides no benefit. An open coat (front zones removed, see UC3) provides no protection against a frontal blast.

For directional AoE, zone surface percentages are recalculated across only the affected zones to maintain correct proportional distribution. The affected zones' percentages are normalised to sum to 100% of the total AoE damage.

---

### UC6 — Degradation

**Actor:** The game systems (passive)
**Goal:** Model the natural wear and aging of clothing over time

**Two independent degradation tracks:**

**Track 1 — Laundering wear (permanent, unrepairable):**

- Each time a garment is washed/laundered, its **max durability** drops by approximately 1%
- This is permanent. No repair, no skill, no NPC can restore lost max durability from laundering
- A garment washed 20 times has a max durability of ~80%. Even at full repair, it shows 20% wear visually
- Eventually, laundering alone finishes a garment — after 90+ washes it barely protects, and no repair can fix it, so it's time to buy a new one. This is why clothes still need replacing in Core
- This is the baseline economic driver: clothing wears out through normal life, independent of combat

**Track 2 — Combat damage (partially repairable):**

- Damage from hits reduces current durability (see UC5)
- Combat damage is partially repairable through the Tailoring skill or NPC tailors (see UC10)
- Each repair leaves some permanent loss. Accumulated permanent combat loss is tracked in the repair ledger

**Effective ceiling:** The highest durability a garment can ever reach is:

```
effective_max = max_durability - permanent_combat_loss
```

Both tracks ratchet independently. An old, frequently-repaired shirt has low max durability from washing AND accumulated permanent combat loss from repairs.

**Visual representation — one damage mask, two looks (2026-12-27):**

- **Core:** the mask blends the fabric to a dark **dirt or soot palette colour**. The garment keeps its full shape. The colour must not be close to a skin tone, so a patch can't be mistaken for a hole
- **Spicy:** the same mask cuts the fabric away (the dissolve)
- **Each garment has two materials, built from one master.** They differ in two ways, so a Core garment can't show a hole even if one of them is set wrong:

| | Core | Spicy |
|---|---|---|
| **Blend mode** | **Opaque**: ignores alpha completely | **Masked**: can cut pixels away |
| **`DamageCutsAlpha`** (static switch) | Off | On |

- The Spicy material is a child instance that overrides both settings. [Resolve Asset Override](../gdd/content-and-dlc.md#asset-overrides-tier-substitution) swaps it in, so the version that cuts holes ships only with Spicy
- Opaque is also slightly cheaper to draw. It means Core garments can't use alpha for lace, mesh or cut-outs; those have to be modelled or painted
- **One exception in Core:** the transformation sweep and the scanner hide clothes pixel by pixel, which Opaque can't do. While one of them runs, the garment switches to a Masked reveal instance with `DamageCutsAlpha` still off, then switches back

**How the mask works:**

- Each clothing material includes a **Perlin noise texture** (or procedural noise node in the material graph)
- Each garment can also have hand-drawn **damage lines**, which decide where damage starts (see below)
- `DamageState` drives a threshold against the lines and noise combined. At 0 nothing is damaged; at 1 everything is
- Pixels past the threshold are damaged: dirt-coloured in Core, alpha 0 in Spicy, which gives a torn, dissolved appearance
- The Spicy cut is a binary on/off per pixel, so Spicy clothing uses the **Masked** blend mode (Opacity Mask + clip), **not Translucent**. Translucent would give up depth writes, correct sorting and AO/SSR, and would ghost under TSR. The transformation sweep and scanner use an Opacity Mask too, in both tiers; see [FB — Layer-Reveal Effects](../feature-briefs/FB-layer-reveal-effects.md)
- The inverse-hull outline shell must use the **same** switch and mask (same damage lines, same noise seed, same UVs), or in Spicy torn regions leave floating outlines. Holes also expose the garment's inner face, so cloth is two-sided or has an inner shell
- `DamageState` is derived from the garment's current condition: `DamageState = 1.0 - (current_durability / 100)`
- The noise is per-object instance — different instances of the same shirt get dirty, or tear, in different patterns
- In Spicy, the dissolve integrates with the existing material system: the Perlin noise result multiplies against the primary texture's alpha channel. The cel shader, definition texture, and inverse hull outlines all respond naturally to the remaining mesh

**Damage lines — drawing where a garment wears first (Peter, 2026-12-27):**

1. **Draw** simple lines on the garment's normal UVs (UV0), wherever it should wear first: seams, knees, elbows, hems. A brighter line fails sooner than a grey one, so one drawing can hold several stages
2. **Pack:** the texture packing script measures each pixel's distance to the nearest line and writes a falloff: full value on the line, fading to 0 further away. The result goes in **SARE.R**, which cloth doesn't otherwise use, so there's no extra texture. The falloff width is a setting per garment
3. **Break up:** the material roughens the falloff with the noise, so damage spreads from the lines with ragged edges instead of as a smooth tube:

```
order   = LineField + (Noise - 0.5) * Breakup
damaged = order > threshold      // threshold drops as DamageState rises
```

- **Both tiers use the same lines:** dirt and scuffs follow them in Core, tears in Spicy
- **A garment with no lines leaves SARE.R at 0** and wears by noise alone
- **UV seams:** the falloff stops at the edge of a UV island, so a line along a seam is drawn on both sides. If that gets tedious, the script can measure distance across the mesh instead
- **Mirrored UVs** repeat the lines on both sides, such as both sleeves. Noise based on position on the body keeps the two from matching exactly
- **Pacing:** 50% damage won't automatically cover 50% of the cloth, so the threshold needs tuning

**Visual stages:**

| Durability | Core | Spicy |
|------------|------|-------|
| 100–80% | Near pristine; minimal visible wear | Same |
| 80–50% | Scuffs, dust, frayed edges | Visible fraying, small holes, worn edges |
| 50–30% | Large dirt and scorch patches | Significant dissolution; large torn sections |
| 30–10% | Mostly filthy and dull | Barely holding together; mostly dissolved |
| Below wearability threshold | Stays on | Drops from body |
| 0% | Worn out: stays on, no protection until repaired | Destroyed — object ceases to exist |

---

### UC7 — Worn-Out and Destroyed Clothing

**Actor:** The combat system / damage cascade
**Goal:** Handle the consequences when a garment reaches its durability limits

**Core: worn out, not destroyed (2026-12-27).** At zero durability the garment stops absorbing damage, and hits pass to
the next layer. It stays on, can't be removed by damage, and works again after repair. Pockets fail at the same
thresholds in every tier. Damage shows as dirt, soot and scorch marks (see UC6). The two stages below are added by Spicy.

**Two destruction stages (Spicy):**

**Stage 1 — Unwearable (durability drops below wearability threshold):**

- The garment can no longer stay on the body
- The garment drops to the ground at Meghan's position
- **If a closed garment covers it, it can't fall (2026-12-30).** It's **ruined**: it stays in place with no protection, and falls when everything covering it is opened or removed
- Any pockets that haven't already failed (their viability threshold hadn't been reached yet) dump their contents at this point
- The garment still exists as a world object — it can be picked up, stored, and repaired
- After repair above the wearability threshold, the garment can be re-equipped
- Pockets that were still viable at the time of drop retain their viability status; they just need the garment repaired and re-equipped to come back online
- Item reservations are preserved

**Stage 2 — Destroyed (durability reaches 0%):**

- The garment ceases to exist
- All remaining contents drop to the ground
- All item reservations for this garment's pockets are cleared
- The garment cannot be repaired, recovered, or reconstructed
- Nothing worn above it moves; its layer stays empty until those clothes come off. Damage skips the gap and goes to the next garment down

**Pocket failure sequence (staged warnings; pockets in every tier, garment stages in Spicy):**

Pockets fail independently as durability drops through their viability thresholds. This gives the player staged feedback before the garment itself drops:

```
Coat: 100 durability
  Side pocket:  viable until 30%
  Inner pocket: viable until 15%
  Wearability:  10%

At 28 durability — side pocket fails, contents drop
  → Player sees items fall; knows the coat is in trouble

At 12 durability — inner pocket fails, contents drop
  → Escalating warning

At 8 durability — (Spicy) coat unwearable, drops to ground
  → Coat exists as a world object; repairable

At 0 durability — Core: coat worn out, stays on, no protection until repaired
                  Spicy: coat destroyed, gone permanently
```

**Layer cascade:** When a garment is worn out (Core), or is destroyed or drops (Spicy) mid-combat, the damage cascade for subsequent hits skips that layer. If the coat is out of action, the next hit starts at the skirt.

**Overflow on the destroying hit:** Any durability damage that exceeded the garment's remaining durability is added to the passthrough for the next layer on the same hit (see UC5).

**Content tiers:** this replaces the Core damage floor of 2026-10-30. Every Core underwear garment must still meet the Twitch VTuber minimum-cover standard, because players can undress her in private places. See [Content & DLC](../gdd/content-and-dlc.md) → Content Tiers.

---

### UC8 — Unworn Clothing in the World

**Actor:** The rendering system
**Goal:** Represent clothing that is not being worn as a physical object in the world

**Investigation — cloth simulation freeze:**

The proposed approach uses Unreal Engine's cloth simulation to generate the unworn mesh procedurally:

1. The garment's worn mesh is placed in a simulation context (on a surface, in a container)
2. The cloth simulation runs briefly — the fabric settles under gravity
3. The simulation is frozen at a specific frame — the settled state becomes the unworn mesh
4. The engine determines how the mesh lays based on physics rather than hand-modelled folding

**Advantages:**

- No per-garment unworn mesh modelling required
- Different surfaces produce different settled shapes (draped over a chair vs. crumpled on the floor vs. folded on a shelf)
- Consistent with the existing Chaos Cloth pipeline — same simulation tech used for worn and unworn states
- Colour and material come from the material instance (double-index palette system) — no additional texturing

**Open questions for investigation:**

- Performance cost of running a brief cloth sim every time clothing is dropped or placed
- Whether the settled state can be cached per surface type to avoid re-simulation
- Whether a small library of pre-baked settled states per garment category (shirt, pants, coat, etc.) is more practical than live simulation
- How the damage mask reads on a settled/crumpled mesh — does the Perlin noise still produce convincing dirt and tear patterns on irregular geometry?

**Fallback:** If live cloth sim proves too expensive, generic settled shapes by garment category (folded shirt, folded pants, crumpled coat, etc.) with material instance colouring provide visual variety at fixed asset cost.

---

### UC9 — Buying and Selling Clothing

**Actor:** The player
**Goal:** Acquire new clothing and sell worn clothing

**Buying:**

- Clothing is purchased from shops, market stalls, and online retailers (via phone)
- New clothing has max durability at 100%, zero permanent combat loss, and full pocket functionality
- Price is determined by cloth type, absorption %, hardness, pocket count and quality, and brand/style
- Higher-quality clothing (better cloth type, higher hardness, reinforced pockets with low viability thresholds) costs more
- Some clothing is only available from specific retailers or requires reputation access

**Selling:**

- Clothing can be sold to second-hand shops, consignment, or directly to NPCs
- Sale price is determined by the garment's current condition:
  - Max durability (laundering wear reduces resale value)
  - Current durability (combat damage reduces resale value)
  - Permanent combat loss (repair history reduces resale value — visible wear)
  - Pocket viability status
- A pristine garment sells for a significant fraction of its purchase price. A heavily worn, repeatedly repaired garment sells for very little
- Worn-out clothing (0% durability, Core) can be sold only for scraps or repaired first. Destroyed clothing (Spicy) cannot be sold — it no longer exists

**Economic pressure:** Clothing is a recurring cost (documented in [Core Loop](../gdd/core-loop.md)). Combat damages garments; laundering degrades them over time. The player must budget for wardrobe replacement alongside rent, food, and tuition. Higher-quality clothing lasts longer and absorbs more damage, but costs more upfront — a genuine investment decision.

---

### UC10 — Repairing Clothing

**Actor:** The player or an NPC tailor
**Goal:** Restore combat-damaged durability to a garment

**The Tailoring skill:**

| Field | Value |
|-------|-------|
| **Primary attribute** | Agility (AGI) |
| **Secondary attribute** | Wisdom (WIS) |
| **Overview** | Stitching, cutting, and fabric work is dexterous hand work (AGI). Knowing how to approach a repair and what is salvageable is judgment (WIS) |

**Repair quality:** A tailor (player or NPC) has a **repair quality percentage** derived from their Tailoring skill level. This determines how much of the combat damage can be restored. No tailor can achieve 100% — every repair leaves some permanent loss.

**The repair ledger:**

Every garment tracks a **repair ledger** — a record of each repair event:

```
{
  repair_id: 1,
  damage_repaired: 10,      // damage that was addressed
  tailor_quality: 0.80,      // 80% quality
  amount_restored: 8,        // 10 × 0.80
  permanent_loss: 2           // 10 - 8
}
```

**Repair flow:**

1. Garment has taken combat damage (current durability is below effective max)
2. Tailor examines the garment — the repairable amount is the difference between current durability and effective max
3. Tailor applies their quality percentage: `restored = repairable × tailor_quality`
4. Remainder becomes permanent combat loss: `new_permanent = repairable - restored`
5. Current durability increases by `restored`
6. Repair event is recorded in the ledger

**Retroactive improvement:**

When Meghan finds a better tailor, that tailor can review the repair ledger and improve previous repairs:

```
Original: 80% tailor repaired 10 damage → restored 8, permanent 2
Better:   90% tailor reviews → should have restored 9, permanent 1
Result:   1 point of permanent loss recovered; current durability +1
```

The better tailor reruns every ledger entry at their quality level. Any entry where their quality exceeds the original tailor's quality yields recovered durability. Entries already at or above the new tailor's quality are unchanged.

**Constraints:**

- **Laundering wear is unrepairable.** Tailoring addresses combat damage only. Max durability lost to washing cannot be restored by any means
- **Never 100%.** Even a near-perfect tailor leaves some permanent loss per repair. The minimum permanent loss per repair event is always > 0
- **Core:** a worn-out garment at 0% can be repaired, but it **costs the same as buying that garment new**, and it still never comes back to 100%: laundering wear and the permanent loss from each repair both apply. Buying new is usually the better deal, so repairing from 0% is for something Meghan is fond of or can't replace. Doing it herself costs the same in materials
- **Spicy: the garment must be above 0% durability.** Destroyed clothing cannot be repaired — it no longer exists. Clothing below the wearability threshold but above 0% can be repaired
- **Repair takes time.** Complexity and damage severity determine repair duration. The world does not pause during NPC repairs — Meghan drops off the garment and picks it up later, or waits
- **NPC tailors vary.** Tailors around the city have different quality levels. Finding a 90% tailor is a meaningful discovery. The best tailors may require reputation, referrals, or higher prices
- **Self-repair:** Meghan can invest in the Tailoring skill to repair her own clothing. This saves money but costs time and skill investment. Most players will hire NPCs for routine repairs

**Example — full lifecycle:**

```
New shirt: max_durability = 100, current = 100, permanent_combat_loss = 0

Takes 10 combat damage → current = 90
Repaired by 80% tailor → restored 8, permanent 2 → current = 98
  Effective max = 100 - 2 = 98

Washed 5 times → max_durability = 95
  Effective max = 95 - 2 = 93
  Current capped at 93 (if it was at 98, it drops to 93)

Takes 10 more damage → current = 83
Repaired by 80% tailor → restored 8, permanent 2 → current = 91
  Effective max = 95 - 4 = 91

Meghan finds a 90% tailor who reviews the ledger:
  Repair 1: was 80% (8/10), now 90% (9/10) → recovers 1
  Repair 2: was 80% (8/10), now 90% (9/10) → recovers 1
  Permanent combat loss: 4 → 2
  Effective max = 95 - 2 = 93
  Current = 91 + 2 = 93

Washed 10 more times → max_durability = 85
  Effective max = 85 - 2 = 83
```

The shirt is aging through both tracks. Eventually it will be replaced.

---

## Open Items

- Cloth type list — full enumeration of material categories and their properties
- Hardness bypass matrix — exact values per damage type × cloth type combination
- Absorption % ranges — what values are reasonable for different garment types (underwear vs. armoured jacket)
- Hardness ranges — what values are reasonable for different cloth types
- Wearability threshold — is ~10% universal, or does it vary by garment?
- Pocket viability threshold ranges — calibration pass per pocket type
- Dressing/undressing time costs — per garment complexity category
- Chemical attack types — enumeration of chemical damage sources and which cloth types they target
- Tailoring skill — full skill article (progression levels, training methods, NPC tailor quality distribution)
- Clothing modifier values — calibration pass for all weapon and attack types
- Clothing shop inventory and pricing — economic balance pass
- NPC tailor locations and quality levels — world design pass
- Damage mask — Perlin noise parameters, line falloff width and `Breakup` strength, Core dirt colours, visual threshold tuning, interaction with definition texture
- Cloth sim freeze for unworn mesh — technical investigation (performance, caching, fallback)
- ~~Whether clothing damage from a hit is localised to a body region or distributed across all worn regions~~ — **confirmed: localised per body zone**
- ~~Whether the open/closed state of a garment affects its absorption % or hardness~~ — **confirmed: opening removes the garment from front hit zones entirely; back zones remain protected**
- ~~Wardrobe Warding interaction~~ — **confirmed: magical reinforcement increases both hardness and absorption % on the enchanted garment**
- ~~Magical girl uniform interaction~~ — **confirmed: civilian clothes enter the pocket dimension on transformation and stop participating. The uniform is treated as a single opaque shield covering the entire body (even visually uncovered areas) with its own durability pool (~1000 vs. ~100 for a leather jacket) and its own absorption model (the 75% threshold system). The two systems are completely separate**
- ~~Skeleton hit detection verification~~ — **confirmed: `FHitResult.BoneName` returns the nearest bone on `SkeletalMeshComponent` collision. Distance-based fallback available if needed for specific collision types**
- Body region grouping refinement — the 28-region model may need merging (if some regions are never independently relevant) or splitting (if finer granularity is needed). Playtest-driven
- How to hide skin: body material sections or an area mask in the material. Measured on the first test garments
- Whether the clavicle region is independently useful or should be merged with spine_05 or upper_arm
- Region surface shares — calibration pass to ensure they reflect reasonable body surface distribution and produce balanced AoE results
- Whether partial AoE (directional blasts) uses a binary front/back split or a gradient (zones at oblique angles receive reduced damage)
