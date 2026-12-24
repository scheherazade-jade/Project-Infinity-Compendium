---
type: reference
title: Runes
summary: "Blood Runes around the altar: ten types plus reinforced versions, effects, stacking, recipes and the Tier-2 corner rule."
keywords:
  - blood rune
  - altar upgrade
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
> Blood Runes around the altar: ten types plus reinforced versions, effects, stacking, recipes and the Tier-2 corner rule.

Blood Magic uses the word **rune** for two unrelated things, and they are not interchangeable:

| | **Blood Runes** | **Ritual runes** |
|---|---|---|
| What they are | Blocks placed around the Blood Altar | Ritual Stones painted with a rune type |
| What they do | Upgrade the altar (capacity, speed, LP gain, …) | Define a ritual's pattern |
| Where this page covers them | The whole page below | The last section |

This page is about the **Blood Runes**, the altar-upgrade blocks. Botania's runes (Rune of Air, Rune of Spring, …) are a different mod's system and are not covered here.

## On this page

- [[#The ten Blood Runes]]
- [[#What each one does]]
- [[#Making them]]
- [[#Placing them: the altar tiers]]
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

## Placing them: the altar tiers

The altar's tier is a **structure check**, not a count in the altar's GUI. Runes go into the rune positions of that structure; the guide's tiers are:

| Tier | Total rune positions | Positions that count as upgrades | New runes vs previous tier |
|---|---:|---:|---:|
| 1 | 0 | 0 | — |
| 2 | **8** | **4** (the cardinals) | 8 |
| 3 | **28** | **28** | +20 |
| 4 | **56** | **56** | +28 |
| 5 | **108** | **108** | +52 |

Two rules follow:

- **At Tier 2, only the four cardinal runes do anything.** The four corner runes are required for the tier but are ignored as upgrades; the guide says they cannot act as upgrade runes until Tier 3. Do not put expensive runes in the corners of a Tier 2 altar.
- **Any Blood Rune satisfies a position.** The tier check only asks for a Blood Rune block; the **Blank Rune** is the cheap filler. A reinforced rune still occupies **one** position — it counts as two *levels* for the effect, not as two slots for the tier.

The guide documents **five** tiers. The code also contains an `AltarTier.SIX` with 184 rune positions, but the crystal capstone registration is commented out in [`BloodMagicCorePlugin.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/impl/BloodMagicCorePlugin.java#L81), so the sixth tier cannot be completed in 3.3.8. Treat **108** as the usable maximum.

### How many of each rune

Every one of the ten Blood Runes has the **same** maximum: there is no per-type cap. `AltarUtil.getUpgrades` reads every upgrade slot in the tier and `AltarUpgrade.upgrade` adds each block's level to its type's running total, so a single rune type can fill every counted slot.

| Tier | Rune positions (blocks) | Counted upgrade slots — the most of one rune type that counts | Max levels of one type (all Reinforced) |
|---|---:|---:|---:|
| 1 | 0 | **0** | 0 |
| 2 | 8 | **4** (the cardinals; the corners are placed but never count) | 8 |
| 3 | 28 | **28** | 56 |
| 4 | 56 | **56** | 112 |
| 5 | 108 | **108** | 216 |

- **The levels column is arithmetic (My inference):** a Reinforced rune counts as 2 levels in 1 slot, so the most levels one type can count is twice the tier's counted slots.
- **Only the Acceleration Rune has an effective ceiling below the slot count.** Its effect is `max(20 − Acceleration levels, 1)` ticks for the altar's transfer loop and the Charging/Displacement frequency, so **19 levels** already reach the 1-tick floor and levels past 19 do nothing. Every other type keeps scaling for every counted slot.
- **Mixed altars share the same slots.** The number of one type you place is that type's level count; the rest of the counted slots are free for other runes (or Blank Runes, which add 0 levels), as long as every rune position in the structure is filled.
- **The disabled Tier 6 (`AltarTier.SIX`) would have 184 counted slots** (184 blocks, 368 levels all Reinforced); it cannot be completed in 3.3.8.

> [!info] Sourced
> Tier structures and upgrade slots: [`AltarTier.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/AltarTier.java); counting: [`AltarUtil.getUpgrades`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/AltarUtil.java). Slot counts and the Tier-2 cardinal rule: the [Blood Altar guide](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_altar.json). Tier 6's disabled capstone: [`BloodMagicCorePlugin.java` L81](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/impl/BloodMagicCorePlugin.java#L81).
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

- **Tier 2 corners are dead weight.** The four corner runes are required for the tier but do not count as upgrades; use Blank Runes there.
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
| [`BloodAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java) | Every multiplier, the speed drain, sacrifice multipliers, displacement transfer, charging |
| [`AltarTier.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/AltarTier.java) · [`AltarUtil.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/AltarUtil.java) | Rune positions, upgrade slots, tier counting, the disabled Tier 6 capstone |
| The nine [guide entries](https://github.com/WayofTime/BloodMagic/tree/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_rune) | The mod's own per-rune descriptions and the Reinforced doubles |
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
