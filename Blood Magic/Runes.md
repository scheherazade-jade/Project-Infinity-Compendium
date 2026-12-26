---
type: reference
title: Runes
summary: "Blood Runes in the Blood Altar: what they do, the tier-by-tier placement patterns, ten types plus reinforced versions, effects, stacking and recipes."
keywords:
  - blood rune
  - altar upgrade
  - rune placement
  - altar structure
  - tier layout
  - capacity
  - speed
  - sacrifice
  - orb
  - charging
  - reinforced
  - corner
mod: Blood Magic
mod_version: 3.3.8-50
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/blood-magic
  - altar
  - runes
---

# Runes

> [!abstract] In one line
> Blood Runes in the Blood Altar: what they do, the tier-by-tier placement patterns, ten types plus reinforced versions, effects, stacking and recipes.

Blood Magic uses the word **rune** for two unrelated things, and they are not interchangeable:

| | **Blood Runes** | **Ritual runes** |
|---|---|---|
| What they are | Blocks placed in the Blood Altar's tier structure — not items in the altar's slot | Ritual Stones painted with a rune type |
| What they do | Two jobs: fill the altar's tier structure, and upgrade the altar's stats in the counted upgrade slots (capacity, speed, LP gain, …) | Define a ritual's pattern |
| Where this page covers them | The whole page below | The last section |

This page is about the **Blood Runes**, the altar-upgrade blocks. Botania's runes (Rune of Air, Rune of Spring, …) are a different mod's system and are not covered here.

## On this page

- [[#The ten Blood Runes]]
- [[#What each one does]]
- [[#Making them]]
- [[#Using runes in a Blood Altar]]
- [[#Stacking and caps]]
- [[#In this pack]]
- [[#Ritual runes (the other thing)]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## The ten Blood Runes

Every Blood Rune is a block. Nine of the ten also have a **Reinforced** version, which counts as **two** runes for the effect (the block is one slot in the altar, but `getRuneCount()` returns 2).

| Rune | Block id | Effect | Per rune | Reinforced |
|---|---|---|---|---|
| **Blank Rune** | `bloodmagic:blankrune` | None — it only fills a rune position for the altar tier | — | none |
| **Speed Rune** | `bloodmagic:speedrune` | Faster altar crafting; the altar also drains LP faster and loses progress faster when empty | **+20%** additive | +40% |
| **Rune of Capacity** | `bloodmagic:altarcapacityrune` | Altar tank capacity, additive on the 10,000 LP base | **+20%** (+2,000 LP) | +40% |
| **Rune of Augmented Capacity** | `bloodmagic:bettercapacityrune` | Altar tank capacity, multiplicative and applied **after** Capacity runes | **×1.075** (+7.5%) | ×1.075² (guide rounds to +15%) |
| **Rune of Sacrifice** | `bloodmagic:sacrificerune` | LP from **non-player** sacrifices (Dagger of Sacrifice and similar) | **+10%** additive | +20% |
| **Rune of Self Sacrifice** | `bloodmagic:selfsacrificerune` | LP from **player health** (Sacrificial Knife, Feathered Knife) | **+10%** additive | +20% |
| **Displacement Rune** | `bloodmagic:dislocationrune` | LP flow rate into and out of the altar when pumping to/from an external tank | **×1.2** (+20%) | ×1.2² (guide rounds to +40%) |
| **Rune of the Orb** | `bloodmagic:orbcapacityrune` | Capacity of the Blood Orb **while it is inside the altar** | **+2%** additive | +4% |
| **Acceleration Rune** | `bloodmagic:accelerationrune` | Speeds the Charging and Displacement ticks: 20 ticks minus 1 per level, minimum 1 | **−1 tick** | −2 ticks |
| **Charging Rune** | `bloodmagic:chargingrune` | Stores LP while the altar is idle, then spends it 1:1 on the next craft | 10 LP × runes × (1 + Speed/10) per charge tick | doubles rate and cap |

The Reinforced blocks are separate block ids: `...rune2` — for example `bloodmagic:speedrune2`, `bloodmagic:altarcapacityrune2`, `bloodmagic:chargingrune2`.

> [!info] Sourced
> Types and block ids: [`BloodRuneType.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/block/enums/BloodRuneType.java) and the rune registrations in [`BloodMagicBlocks.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BloodMagicBlocks.java#L42-L61). Effects and the Reinforced "double" wording: the nine guide entries under [`entries/altar/blood_rune/`](https://github.com/WayofTime/BloodMagic/tree/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_rune). The formulas are in [`BloodAltar.java` L476-L489](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L476-L489); the reinforced count is `getRuneCount()` in [`BlockBloodRune.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BlockBloodRune.java).

> [!warning] A rune that does not exist
> `BloodRuneType` also names **EFFICIENCY**, and the altar still computes `efficiencyMultiplier = 0.85^level` (it would slow the progress lost when the altar runs dry). But **no Efficiency Rune block is registered**, no guide entry exists and no recipe produces one in 3.3.8. Treat it as legacy code; you cannot build it. (**My inference** that it is leftover.)

## What each one does

### Capacity and Augmented Capacity

The altar's tank is **10,000 LP** at Tier 1. The two capacity runes combine as:

```
capacity = 10,000 × (1 + 0.20 × Capacity) × 1.075^AugmentedCapacity
```

- **Capacity** is additive: each rune adds 20% of the 10,000 base — **+2,000 LP**.
- **Augmented Capacity** multiplies what the Capacity runes produced — **+7.5% each, compounding**.
- A Reinforced rune counts as two levels: +40% for Capacity, and 1.075² (+15.56%, which the guide rounds to +15%) for Augmented Capacity.

Example: 10 Capacity Runes and 5 Augmented Capacity Runes give `10,000 × 3.0 × 1.075^5 ≈ 43,069 LP`.

### Speed

Speed Runes raise the altar's **LP throughput**: the altar consumes `consumptionRate × (1 + 0.20 × Speed)` LP per tick and adds the same amount to the craft's progress. The total LP a recipe needs does not change; it just spends it faster. The same multiplier also speeds filling a Blood Orb in the altar, and makes the altar lose progress faster when it has no LP.

Speed Runes also feed the Charging Rune formula: every Speed Rune adds **10%** to the charge rate (`1 + Speed/10`).

### Sacrifice and Self Sacrifice

Both multiply the LP paid per point of health:

- **Sacrifice** applies when the health comes from a **non-player** entity — the Dagger of Sacrifice, and any other non-player sacrifice.
- **Self Sacrifice** applies when the health comes from a **player** — the Sacrificial Knife, and the Feathered Knife ritual.

Each is additive at **+10% per rune**; a Reinforced rune gives +20%.

### Displacement

The Displacement Rune does **not** speed crafting. It multiplies the amount of Life Essence moved per transfer tick between the altar and an **external tank** by **1.2 per level**, compounding. The transfer itself happens on the same 20-tick counter as the Charging Rune, which is why the Acceleration Rune affects it.

### Rune of the Orb

While a Blood Orb is inside the altar, its fill capacity is multiplied by `1 + 0.02 × OrbRunes`. The bonus is **additive**: five runes take a 150,000 Magician's orb to 165,000. The bonus applies only while the orb is in **that** altar; it does not change the orb or the network permanently.

### Acceleration

The altar's Charging and Displacement operations normally run every **20 ticks**. Each Acceleration Rune removes **1 tick**, down to a minimum of **1 tick per operation**; a Reinforced rune removes **2 ticks** (it counts as two levels). It does **not** make crafting faster — Speed Runes do that.

### Charging

A Charging Rune turns idle time into a head start. When the altar is **not** crafting and **not** filling an orb, it syphons LP into an internal charge buffer. The next item placed in the altar consumes that buffer **1:1** before touching the altar's tank.

- **Rate:** `10 LP × Charging Runes × (1 + Speed Runes/10)` per charging tick.
- **Cap:** `1,000 LP × Charging Runes × max(altar tank / 20,000, 1)`.
- **Frequency:** every 20 ticks, reduced by Acceleration Runes, minimum 1.
- A Reinforced Charging Rune counts as two levels and doubles both rate and cap.

> [!info] Sourced
> Capacity formula and all multipliers: [`BloodAltar.java` L476-L489](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L476-L489). Speed's per-tick LP drain and progress: L347-L356. Sacrifice/self-sacrifice: `sacrificialDaggerCall`, L515-L527. Displacement transfer: L269-L278. Charging: L283-L292 and `getChargingFrequency()`. The guide's own descriptions are in the [Speed](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_rune/speed_rune.json), [Capacity](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_rune/capacity_rune.json), [Augmented Capacity](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_rune/aug_capacity_rune.json), [Sacrifice](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_rune/sacrifice_rune.json), [Self Sacrifice](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_rune/self_sacrifice_rune.json), [Displacement](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_rune/dislocation_rune.json), [Orb](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_rune/orb_rune.json), [Acceleration](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_rune/acceleration_rune.json) and [Charging](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_rune/charging_rune.json) entries.

## Making them

Blood Runes are **shaped crafting** recipes, not altar crafts. A Blood Orb in the recipe is a **tier gate**, and it is returned: [`ItemBloodOrb.getCraftingRemainingItem`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemBloodOrb.java#L94-L105) returns a copy of the orb, so the recipe costs the other ingredients, not the orb.

### Base runes

| Rune | Orb gate | Other ingredients |
|---|---|---|
| Blank Rune | **Tier 1** | 7 stone, 1 Blank Slate |
| Speed Rune | none | 4 stone, 2 Blank Slates, 2 sugar, 1 Blank Rune |
| Rune of Capacity | none | 4 stone, 3 buckets, 1 Infused Slate, 1 Blank Rune |
| Displacement Rune | none | 4 stone, 3 water buckets, 1 Infused Slate, 1 Blank Rune |
| Rune of Sacrifice | **Tier 2** | 4 stone, 1 Reinforced Slate, 2 gold ingots, 1 Blank Rune |
| Rune of Self Sacrifice | **Tier 2** | 4 stone, 1 Reinforced Slate, 2 glowstone dust, 1 Blank Rune |
| Rune of Augmented Capacity | **Tier 4** | 4 obsidian, 2 buckets, 1 Demonic Slate, 1 Capacity Rune |
| Rune of the Orb | **Tier 1 + Tier 4** | 4 stone, 2 Blank Runes, 2 Tier-1 orbs, 1 Tier-4 orb |
| Acceleration Rune | **Tier 4** | 4 buckets, 2 gold ingots, 1 Demonic Slate, 1 Speed Rune |
| Charging Rune | **Tier 4** | 4 redstone dust, 2 glowstone dust, 1 Demonic Slate, 1 Blank Rune |

The orb tier in the recipe is a **minimum**: a higher orb works in place of a lower one.

### Reinforced runes

Each of the nine functional base runes has a reinforced version with the same shaped pattern:

| | |
|---|---|
| 4 × Netherite Scrap | corners |
| 2 × Large Bloodstone Brick | middle left and right |
| 1 × Intricate Hellforged Parts | top middle |
| 1 × Ethereal Slate | bottom middle |
| 1 × the base rune | centre |

The result is the `...rune2` block. The base rune **is** consumed here; the four Netherite Scrap and the Hellforged Parts are the late-game cost.

> [!info] Sourced
> All base and reinforced recipes: the generated files [`blood_rune_*.json`](https://github.com/WayofTime/BloodMagic/tree/1.20.1/src/generated/resources/data/bloodmagic/recipes) — for example [`blood_rune_speed.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/blood_rune_speed.json), [`blood_rune_charging.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/blood_rune_charging.json) and [`blood_rune_speed_2.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/blood_rune_speed_2.json). The orb remainder is [`ItemBloodOrb.java` L94-L105](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemBloodOrb.java#L94-L105).

## Using runes in a Blood Altar

> [!abstract] The short version
> Blood Runes are **blocks in the altar's structure**, not items put in the altar's slot. Every rune position of a tier pattern must hold any Blood Rune block — that is what sets the altar's **tier** — and in the positions that tier counts as **upgrade slots**, the altar adds up each rune's levels by type and uses the totals for its multipliers. There is no GUI, no right-click and no binding: place the blocks and the altar reads them on its next structure check.

### What the altar does with runes

- **They build the tier.** The altar's tier is a **structure check** (`AltarUtil.getTier`), not a count in a GUI. For each tier from I upward the altar tests that every required block is in place, and it reports the **highest tier that passes**. Each tier's pass also re-tests every lower tier, so a Tier IV altar must still have all the Tier II and Tier III blocks. Every rune position accepts **any** Blood Rune block — any of the ten types or a Reinforced version — because the structure only asks for a `BLOODRUNE` component; that is why Blank Runes work as cheap fillers.
- **They upgrade the altar.** Only positions the current tier marks as **upgrade slots** count. For each rune block in one of them, the altar adds that rune's type and level (1, or 2 for a Reinforced rune) to its type's running total, then recomputes its multipliers from those totals — capacity, speed, sacrifice gain, orb capacity, displacement, acceleration and charging ([[#What each one does]]). There is no per-type limit; one position holds one rune block.
- **A rune outside the current structure does nothing.** Runes on a layer the altar has not reached are ignored: the altar counts only the upgrade slots of its **current highest complete tier**.

### How to use them

1. **Craft the runes** — shaped crafting, not altar crafts ([[#Making them]]).
2. **Place them as blocks** around the altar at the offsets of the tier pattern you want ([[#The tier patterns]]). The altar itself is the block at the centre.
3. **Fill the tier's other components too** — pillars, light caps, Bloodstone caps, Hellforged Blocks. A missing pillar or cap fails the tier just like a missing rune.
4. **Let the altar re-check.** The altar runs the structure check at least every **5 seconds (100 ticks)**, and immediately when you right-click an item into it (a knife sacrifice triggers it too). There is nothing to switch on; the check reads the blocks as they stand.
5. **Read the result.** Aim the **Divination Sigil** or **Seer's Sigil** at the altar for the tier line (chat: `Current Tier: <roman>`), or hold one while looking at the altar for the HUD panel ([[Divination sigil]]). The chat readout captures the numbers *before* the structure check it triggers, so a just-finished change can take one more click (or up to 5 s) to appear.
6. **Change a rune by breaking it and placing another.** The next check recomputes tier and upgrades — see the warning first.

> [!warning] Empty the altar before breaking its structure
> If a check finds the structure incomplete, the altar drops to the highest tier that still passes and recomputes its upgrades from scratch (`BloodAltar.checkTier`). At **Tier I** every rune effect switches off, the capacity multiplier returns to 1, **stored LP is clamped to the 10,000 LP base tank**, and the **Charging Rune buffer is cleared**. Dropping from Tier V to Tier IV likewise clamps the tank to the smaller Tier IV capacity. Spend or move the LP before pulling a rune out of a large altar.

### The tier patterns

Offsets are relative to the **Blood Altar at (0, 0, 0)**: `y = −1` is the layer the altar sits on (the block directly under the altar is `(0, −1, 0)` and is never a rune).

| Tier | Rune positions | Counted upgrade slots | What the tier adds |
|---|---:|---:|---|
| 1 | 0 | 0 | — (the altar alone) |
| 2 | **8** | **4** | 8 Blood Runes in the 3×3 ring at `y = −1` |
| 3 | **28** | **28** | +20 runes at `y = −2`, 4 corner pillars with light-block caps |
| 4 | **56** | **56** | +28 runes at `y = −3`, 4 more corner pillars with Bloodstone caps |
| 5 | **108** | **108** | +52 runes at `y = −4`, 4 Hellforged Blocks at the ring corners |

**Tier 2 — 8 runes, 4 of which count.** One layer of runes at `y = −1`: every `(x, z)` in the 3×3 square `x, z ∈ {−1, 0, 1}` except `(0, 0)`.

- **Upgrade slots: the four cardinal runes** — `(0, −1, −1)`, `(0, −1, 1)`, `(−1, −1, 0)` and `(1, −1, 0)`.
- **The four corner runes** — `(±1, −1, ±1)` — are required for the tier but do not count: the guide says the corner runes "cannot act as upgrade runes until Tier 3". Put Blank Runes there.

**Tier 3 — adds 20 runes and four lit pillars.** Everything above stays and is re-tested; add:

- **20 Blood Runes at `y = −2`**: 5 per side on the lines `x = ±3` and `z = ±3`, the other coordinate ranging from `−2` to `2`. The four cells `(±3, −2, ±3)` are **not** runes — the pillars stand there.
- **Four corner pillars at `(±3, ±3)`**: at each corner two blocks, at `y = −1` and `y = 0` (any non-air, non-liquid block; the guide shows Stone Bricks), capped at `y = +1` with a **light block**: Glowstone, Sea Lantern, Shroomlight, or an Ochre, Pearlescent or Verdant Froglight.
- **All 28 runes now count**: the 8 of the Tier 2 ring (the corners count from this tier on) plus the 20 new ones.

**Tier 4 — adds 28 runes and four Bloodstone-capped pillars.** Add:

- **28 Blood Runes at `y = −3`**: 7 per side on the lines `x = ±5` and `z = ±5`, the other coordinate from `−3` to `3`; the four corners `(±5, −3, ±5)` are not runes.
- **Four corner pillars at `(±5, ±5)`**: four blocks at each corner, `y = −2` to `y = 1` (any non-air, non-liquid block), capped at `y = +2` with a **Bloodstone Brick** or **Large Bloodstone Brick**.
- All 28 new runes are upgrade slots — **56** counted in total.

**Tier 5 — adds 52 runes and four Hellforged Blocks.** Add:

- **52 Blood Runes at `y = −4`**: 13 per side on the lines `x = ±8` and `z = ±8`, the other coordinate from `−6` to `6` — a one-block gap at each end toward the corner.
- **Four Hellforged Blocks at `(±8, −4, ±8)`**, level with the new rune ring: a plain **Hellforged Block**, or a **Corrosive**, **Destructive**, **Steadfast** or **Vengeful Hellforged Block**. The code's internal name for this component is `BEACON`, but a vanilla Beacon does not satisfy it.
- All 52 new runes are upgrade slots — **108** counted in total.

**Tier 6 — cannot be completed in 3.3.8.** `AltarTier.SIX` would add 76 more runes at `y = −5` (19 per side at `x = ±11` and `z = ±11`, other coordinate `−9` to `9`), corner pillars at `(±11, ±11)` from `y = −4` to `2`, and a `CRYSTAL` capstone at `(±11, 3, ±11)`. No block is registered for the `CRYSTAL` component — the registration is commented out in [`BloodMagicCorePlugin.java` L81](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/impl/BloodMagicCorePlugin.java#L81) — so the check can never pass. Treat **108** as the usable maximum.

> [!info] In the guide's words
> Tier 3: *"place 5 Blood Runes one block down and two blocks away from the previous set of runes along each edge. Then place two blocks … in each corner, starting above the new ring of runes, and then cap each pillar with Glowstone Blocks."* Tier 4: *"place 7 Blood Runes one block down and two blocks away from the previous set of runes along each edge … four solid blocks in each corner … cap each pillar with Bloodstone Bricks and/or Large Bloodstone Bricks."* Tier 5: *"place 13 Blood Runes one block down and three blocks away from the previous set of runes along each edge. Leave a one-block gap on either end, then place a Hellforged Block at each corner."* The guide also notes that any non-air block can be used for the pillars below the Glowstone.

### How many of each rune

Every one of the ten Blood Runes has the **same** maximum: there is no per-type cap. `AltarUtil.getUpgrades` reads every upgrade slot in the tier and `AltarUpgrade.upgrade` adds each block's level to its type's running total, so a single rune type can fill every counted slot.

| Tier | Rune positions (blocks) | Counted upgrade slots — the most of one rune type that counts | Max levels of one type (all Reinforced) |
|---|---:|---:|---:|
| 1 | 0 | **0** | 0 |
| 2 | 8 | **4** (the cardinals; the corners are placed but do not count until Tier 3) | 8 |
| 3 | 28 | **28** | 56 |
| 4 | 56 | **56** | 112 |
| 5 | 108 | **108** | 216 |

- **The levels column is arithmetic (My inference):** a Reinforced rune counts as 2 levels in 1 slot, so the most levels one type can count is twice the tier's counted slots.
- **Only the Acceleration Rune has an effective ceiling below the slot count.** Its effect is `max(20 − Acceleration levels, 1)` ticks for the altar's transfer loop and the Charging/Displacement frequency, so **19 levels** already reach the 1-tick floor and levels past 19 do nothing. Every other type keeps scaling for every counted slot.
- **Mixed altars share the same slots.** The number of one type you place is that type's level count; the rest of the counted slots are free for other runes (or Blank Runes, which add 0 levels), as long as every rune position in the structure is filled.
- **The disabled Tier 6 (`AltarTier.SIX`) would have 184 counted slots** (184 blocks, 368 levels all Reinforced); it cannot be completed in 3.3.8.

> [!info] Sourced
> Tier structures, the exact offsets and the upgrade slots: [`AltarTier.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/AltarTier.java). The cumulative check (every tier is tested in order, and the last one that passes is the tier) and the per-slot reading: [`AltarUtil.getTier` / `getUpgrades`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/AltarUtil.java). Which blocks satisfy each component — the glowstone family, Bloodstone Brick and Large Bloodstone Brick, the five Hellforged blocks, all ten rune blocks and the nine Reinforced ones — and the disabled Tier 6 capstone: [`BloodMagicCorePlugin.java` L64-L102](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/impl/BloodMagicCorePlugin.java#L64-L102). When the altar re-checks and what breaking the structure does: [`BloodAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java) — `startCycle()` (L183-L188), `update()` (L229, every-100-tick call at L294), `checkTier()` with the Tier 1 reset and the LP clamp at L446-L497; [`BlockAltar.java` L123-L124](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BlockAltar.java#L123-L124); the sigil read: [`ItemSigilDivination.java` L78-L92](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/sigil/ItemSigilDivination.java#L78-L92). The layouts in the mod's own words, the slot counts and the Tier-2 cardinal rule: [Blood Altar guide](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_altar.json).

> [!info] Sourced
> Per-type totals and the Acceleration floor: [`AltarUpgrade.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/AltarUpgrade.java) sums levels per type with no cap; [`BloodAltar.java` L476-L489](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L476-L489) sets the multipliers and `Math.max(20 - accelerationUpgrades, 1)` at L487 (the same formula gates the transfer loop at [L269](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L269)).

## Stacking and caps

- **Additive:** Capacity, Speed, Sacrifice, Self Sacrifice, Orb, and the Charging Rune's count. Their effects add linearly.
- **Multiplicative:** Augmented Capacity (`1.075^level`) and Displacement (`1.2^level`), compounding.
- **Hard limits:** Acceleration bottoms out at **1 tick**; the Charging buffer is capped by the formula above. The other effects have no cap besides the number of rune positions (108 at Tier 5).
- **Reinforced = two levels** for every effect, including the multiplicative ones. The guide rounds 1.075² to +15% and 1.2² to +40%; the code's exact values are +15.56% and +44%.
- **Speed does not reduce the LP per recipe.** It raises the LP spent per tick and the progress per tick together; the recipe's total LP requirement is unchanged.

## In this pack

- **Version 3.3.8-50.** The mod's rune recipes are intact — no Blood Rune recipe is removed or rewritten by the pack.
- **Rune recycling is added.** `kubejs/server_scripts/mods_recipes/blood_magic/add.js` adds shapeless recipes that turn a rune back into slate(s):

  | Rune | Gives back |
  |---|---|
  | Blank Rune | 1 Blank Slate |
  | Speed Rune | 2 Blank Slates |
  | Rune of Sacrifice | 1 Reinforced Slate |
  | Rune of Self Sacrifice | 1 Reinforced Slate |
  | Displacement Rune | 1 Infused Slate |
  | Rune of Capacity | 1 Infused Slate |
  | Rune of Augmented Capacity | 1 Demonic Slate |
  | Acceleration Rune | 1 Demonic Slate |
  | Charging Rune | 1 Demonic Slate |
  | Rune of the Orb | 2 Blank Runes |

  The orb gate is not part of these recipes (it was already returned when the rune was made), and the reinforced metals are not recovered. This is a slate recovery, not a full refund.
- **Quest book:** *Blood Altar Tier 2* asks for **8 Blank Runes**; *Blood Altar Tier 3* rewards a choice of **20 runes** from the ten base types. That is the pack's cheapest path to a functioning Tier 2 and a stocked Tier 3.
- **Meteors:** the pack's Demonite and Hellforged meteor recipes also use runes (the Hellforged one uses reinforced runes) — see [[Blood Magic]] for the meteor table.

> [!info] Sourced
> Recycling and quests: `overrides/kubejs/server_scripts/mods_recipes/blood_magic/add.js` and `config/ftbquests/quests/chapters/blood_magic.snbt` in the [0.0.53.2 pack](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip); the quest text is in `kubejs/assets/ftbquestlocalizer/lang/en_us.json`. Recipe changes: [ForgeBase — Blood Magic recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/blood-magic).

## Ritual runes (the other thing)

Ritual runes are not altar upgrades. They are **Ritual Stones** painted with one of seven types, and a ritual's pattern is defined by which type sits where:

| Rune | Ritual Stone block | Used for |
|---|---|---|
| Blank | `bloodmagic:ritualstone` | The default stone; patterns use it as filler |
| Air | `bloodmagic:airritualstone` | Ritual patterns |
| Earth | `bloodmagic:earthritualstone` | Ritual patterns |
| Fire | `bloodmagic:fireritualstone` | Ritual patterns |
| Water | `bloodmagic:waterritualstone` | Ritual patterns |
| Dusk | `bloodmagic:duskritualstone` | Higher-tier rituals |
| Dawn | `bloodmagic:lightritualstone` | Defined, but no ritual uses it in this build |

The **Ritual Diviner** paints them: the base Diviner places Blank, Air, Earth, Fire and Water; the **Ritual Diviner [Dusk]** adds Dusk. Nothing in 3.3.8 paints Dawn — the Diviner tier it would need does not exist — but no ritual needs Dawn either. The full procedure is on [[Building and activating rituals]]; the 32 ritual patterns are on [[Rituals]].

> [!info] Sourced
> Types and stone ids: [`EnumRuneType.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/EnumRuneType.java) and [`BloodMagicBlocks.java` L66-L72](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BloodMagicBlocks.java#L66-L72). Diviner restriction: [`ItemRitualDiviner.canPlaceRitualStone`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemRitualDiviner.java#L582-L600).

## Pitfalls

- **Tier 2 corners are dead weight — until Tier 3.** The four corner runes are required for Tier 2 but do not count as upgrades there; use Blank Runes. From Tier 3 on, all eight positions of that ring count.
- **A rune only works inside the highest complete tier.** A rune on a layer above the tier the altar currently reaches — or one left behind after the structure breaks — is ignored until the whole tier is complete (all runes, pillars and caps).
- **Breaking a rune, pillar or cap can cost LP.** The altar drops to the highest tier that still passes; at Tier 1 its stored LP is clamped to the 10,000 LP base tank, the Charging buffer is cleared and every rune effect switches off.
- **A Reinforced rune is not two slots.** It counts as two levels for the effect; the altar tier still needs the full 8 / 28 / 56 / 108 positions.
- **Speed Runes do not save LP.** They spend the same LP faster; the recipe's total cost is unchanged. They also make the altar lose progress faster when it runs dry.
- **Acceleration is not crafting speed.** It only speeds the Charging and Displacement ticks.
- **Displacement is not crafting speed.** It only changes how fast LP moves to and from an external tank.
- **The Orb Rune only works while the orb is in the altar**, and only for the altar's filling, not for the network cap elsewhere.
- **Charging Runes need idle time.** They do nothing while the altar is crafting or filling an orb.
- **Sacrifice and Self Sacrifice are different.** Sacrifice is non-player health; Self Sacrifice is player health.
- **Reinforced Augmented Capacity and Displacement are not exactly +15% / +40%.** The code squares the base multiplier (1.075² = +15.56%, 1.2² = +44%); the guide rounds.
- **The Efficiency Rune cannot be built.** The enum and the multiplier exist, but no block or recipe does.

## Sources

| Source | Supports |
|---|---|
| [`BloodRuneType.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/block/enums/BloodRuneType.java) · [`BlockBloodRune.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BlockBloodRune.java) · [`BloodMagicBlocks.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BloodMagicBlocks.java#L42-L61) | The ten types, their block ids, and the reinforced count |
| [`BloodAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java) | Every multiplier, the speed drain, sacrifice multipliers, displacement transfer, charging; when the structure is re-checked and what a broken structure resets |
| [`AltarTier.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/AltarTier.java) · [`AltarUtil.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/AltarUtil.java) · [`BloodMagicCorePlugin.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/impl/BloodMagicCorePlugin.java#L64-L102) | The exact tier layouts, rune positions, upgrade slots, which blocks satisfy each component, the cumulative tier check, the disabled Tier 6 capstone |
| [`TileAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAltar.java) · [`BlockAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BlockAltar.java#L123-L124) · [`ItemSigilDivination.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/sigil/ItemSigilDivination.java#L78-L92) | When the altar re-checks its structure, and what the sigil readout checks |
| The nine [guide entries](https://github.com/WayofTime/BloodMagic/tree/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_rune) · [Blood Altar guide entry](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_altar.json) | The mod's own per-rune descriptions, the Reinforced doubles, the tier layout wording and the Tier-2 cardinal rule |
| Generated recipes [`blood_rune_*.json`](https://github.com/WayofTime/BloodMagic/tree/1.20.1/src/generated/resources/data/bloodmagic/recipes) · [`ItemBloodOrb.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemBloodOrb.java#L94-L105) | Every base and reinforced recipe, and the orb remainder |
| [`EnumRuneType.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/EnumRuneType.java) · [`ItemRitualDiviner.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemRitualDiviner.java#L582-L600) | The seven ritual runes and what the Diviner can paint |
| [0.0.53.2 pack zip](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip) | Rune recycling, the quest requirements and rewards, the meteor uses |
| [ForgeBase — Blood Magic guide](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic) · [recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/blood-magic) | Pack version 3.3.8-50 and the recipe-change list |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** the recycling recipes match lines 2–12 of `kubejs/server_scripts/mods_recipes/blood_magic/add.js` (blank → blank slate, speed → 2 blank, sacrifice/self-sacrifice → reinforced, dislocation/capacity → infused, augmented capacity/acceleration/charging → demonic, orb → 2 blank runes); `config/ftbquests/quests/chapters/blood_magic.snbt` quest11 asks for 8 `bloodmagic:blankrune` and quest13 offers a choice of 20 across the ten base rune ids; `remove_recipes.js` does not mention `rune`.

## Related

- [[Blood Magic]] — the mod's systems and the altar tiers
- [[Generating blood]] — the LP sources that feed the altar
- [[Soul network]] — where the LP goes and how orbs fill
- [[Rituals]] — the 32 rituals and their patterns
- [[Building and activating rituals]] — the Diviner and the rune cycle
- [[Demon Will crystals]] — the crystal blocks behind the disabled Tier 6 capstone
- [[Home]]

Back to [[Blood Magic]] · [[Home]].
