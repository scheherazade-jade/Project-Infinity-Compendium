---
type: block
subtype: producing-flower
title: Marimorphosis
summary: "Marimorphosis: Botania producing flower that turns stone into the eight metamorphic stones, 12 mana per block every 2 ticks, with the biome choosing which stone is favoured."
keywords:
  - marimorphosis
  - marimorphosis petite
  - metamorphic stone
  - rosy talc
  - solite
  - fuchsite
  - mycelite
  - gneiss
  - talc
  - cataclasite
  - lunite
  - metamorphic mesa stone
  - stone
  - producing flower
  - botania
mod: Botania
mod_version: 1.20.1-456-FORGE
block_id: botania:marimorphosis
block_ids:
  - botania:marimorphosis
  - botania:floating_marimorphosis
  - botania:marimorphosis_chibi
  - botania:floating_marimorphosis_chibi
world: Overworld
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-26
tags:
  - mod/botania
  - producing-flower
---

# Marimorphosis

> [!abstract] In one line
> Marimorphosis: Botania producing flower that turns stone into the eight metamorphic stones, 12 mana per block every 2 ticks, with the biome choosing which stone is favoured.

The **Marimorphosis** is Botania's stone-changing producing flower: a **producing (functional) flower** that spends mana to turn ordinary stone — plus deepslate, granite, diorite, andesite and tuff — into one of the **eight Metamorphic Stones**. It spends **12 mana per block**, holds **1,000 mana**, tries once every **2 ticks**, and works on a **17×11×17 box** around itself (±8 blocks horizontally, ±5 vertically). Which stone comes out is a weighted roll, and the **biome at the block being converted** adds weight to that biome's stone.

It is the flower [[Producing Flowers]] lists as *"Creates new stone types"* — with Botania alone it is the only way to make Rosy Talc and its seven siblings. Its chibi form, the **Marimorphosis Petite** (`botania:marimorphosis_chibi`), keeps the same cost and cycle over a **5×5×3** box.

## On this page

- [[#At a glance]]
- [[#Getting one]]
- [[#How it converts]]
- [[#The eight metamorphic stones]]
- [[#Odds by biome]]
- [[#Using the stone]]
- [[#In this pack]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block / item ids | `botania:marimorphosis` · floating: `botania:floating_marimorphosis` · Petite: `botania:marimorphosis_chibi` · floating Petite: `botania:floating_marimorphosis_chibi` |
| Kind | Producing (functional) flower — spends mana |
| Mana buffer | **1,000** |
| Mana per conversion | **12** |
| Cycle | one attempt every **2 ticks** — at most **10 conversions/s**, **120 mana/s** |
| Range | **8 blocks** horizontally, **5** vertically: a **17×11×17** box around the flower |
| Petite range | **2** blocks horizontally, **1** vertically: a **5×5×3** box |
| Blocks it converts | `stone`, `deepslate`, `granite`, `diorite`, `andesite`, `tuff` (`#botania:marimorphosis_convertable`) |
| Output | one of the **8** metamorphic stones, rolled by weight: **1** each, **+11** for the stone whose biome tag matches the biome at the converted block |
| Mana source | a **Mana Pool** within **10 blocks** (binds to the nearest pool when placed) |
| Off switch | any **redstone signal** pauses conversions; the flower keeps filling its buffer |
| Soil | **Enchanted Soil** doubles the clock — two `tickFlower()` calls per game tick, so an attempt every tick |
| Stew effect | suspicious stew brewed with one gives **Mining Fatigue** for 60 s |
| Sound | **none** — the Marimorphosis overrides the Orechid's conversion sound with a no-op |

**My inference** from those constants: 20 game ticks per second ÷ 2 = 10 conversion attempts per second, × 12 mana = 120 mana/s, and a full 1,000 buffer pays for 83 conversions (1,000 ÷ 12 = 83.3).

> [!info] Sourced
> [`MarimorphosisBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/MarimorphosisBlockEntity.java): `COST = 12`, `RANGE = 8`, `RANGE_Y = 5`, `RANGE_MINI = 2`, `RANGE_Y_MINI = 1`, `getDelay() = 2`, `getMaxMana() = 1000`, `getColor() = 0x769897`, the `Mini` inner class overriding only the two ranges, and an empty `playSound()`. Inherited loop: [`OrechidBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/OrechidBlockEntity.java) — the gate `ticksExisted % getDelay() == 0` with `getMana() >= getCost()`, `redstoneSignal > 0`, `getCoordsToPut()` (box ±range from `getEffectivePos()`, `getRangeY()` vertically), `findMatchingRecipe()` (weight from `recipe.getWeight(getLevel(), coords)`), `trySetRecipe()` (`addMana(-getCost())`, destroy-block particles, `GameEvent.BLOCK_CHANGE`), `acceptsRedstone() = true`, `getRadius()` = `RadiusDescriptor.Rectangle.square(getEffectivePos(), getRange())`. Weight: [`MarimorphosisRecipe.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/crafting/MarimorphosisRecipe.java) `getWeight(level, pos)` returns `getWeight() + weightBonus` when `level.getBiome(pos).is(biomes)`. Shipped jar `mods/Botania-1.20.1-456-FORGE.jar`: `data/botania/recipes/marimorphosis/*.json` (eight recipes, each `weight: 1`, `biome_bonus: 11`), `data/botania/tags/blocks/marimorphosis_convertable.json` (the six block ids), `data/botania/tags/worldgen/biome/marimorphosis_*_bonus.json` (eight tags); the class constants match the jar bytecode. Mana pool: [`FunctionalFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/FunctionalFlowerBlockEntity.java) (`LINK_RANGE = 10`, `drawManaFromPool()` every tick, 1,000 clamp), [`BindableSpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/BindableSpecialFlowerBlockEntity.java) (nearest-pool auto-bind when `ticksExisted == 1`). Enchanted Soil and the spoofer: [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) `commonTick()`. Stew effect and block registration: [`BotaniaFlowerBlocks.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/BotaniaFlowerBlocks.java) (`marimorphosis` and `marimorphosisChibi` built with `MobEffects.DIG_SLOWDOWN, 60`, plus floating and potted forms).

## Getting one

### The recipe

**Petal Apothecary** — water, any seed reagent, and:

| Ingredient | Count |
|---|---|
| Any **gray** petal | 1 |
| Any **yellow** petal | 1 |
| Any **green** petal | 1 |
| Any **red** petal | 1 |
| **Rune of Earth** | 1 |
| **Rune of Fire** | 1 |
| **Redstone Root** | 1 |
| Any **seed reagent** | 1 |

- Each colour's "any petal" tag also accepts that colour's **Shimmering Mushroom** (`botania:gray_mushroom`, `botania:yellow_mushroom`, `botania:green_mushroom`, `botania:red_mushroom`).
- The seed reagent tag holds `minecraft:wheat_seeds`, `minecraft:beetroot_seeds`, `minecraft:melon_seeds`, `minecraft:pumpkin_seeds` and anything in `#forge:seeds`.
- Petals come from plucking Botania's 16 **Mystical Flowers**; the apothecary process itself is on [[Flowers]].
- **No Alfheim materials** — nothing here needs the Elven Gateway.

The **Floating Marimorphosis** is the usual Botania shapeless craft: a Marimorphosis plus any floating flower, and the Petite has the matching floating craft. This pack also adds the reverse (floating → normal) for both forms.

> [!info] Sourced
> Recipe: [`petal_apothecary/marimorphosis.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/marimorphosis.json). Petal tags: [`tags/items/petals/gray.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/tags/items/petals/gray.json), [`yellow.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/tags/items/petals/yellow.json), [`green.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/tags/items/petals/green.json), [`red.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/tags/items/petals/red.json). Seed reagents: [`tags/items/seed_apothecary_reagent.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/tags/items/seed_apothecary_reagent.json). Floating recipes: [`floating_marimorphosis.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/floating_marimorphosis.json), [`floating_marimorphosis_chibi.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/floating_marimorphosis_chibi.json). ForgeBase's [Marimorphosis page](https://forgebase.johnhalls.com/projectinfinity/items/botania/marimorphosis) (0.0.53.3 dump; verified 13 Dec 2026) shows the Petal Apothecary recipe as a **Mod recipe** (`botania:petal_apothecary/marimorphosis`) and the floating recipe as pack-added (`minecraft:kjs/botania_marimorphosis`), from `overrides/kubejs/server_scripts/mods_recipes/botania/reverse_floating.js`. The Lexica's [Marimorphosis entry](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/functional_flowers/marimorphosis.json) names the petal recipe.

### What the ingredients need

Both runes are **Runic Altar** recipes; the Redstone Root is an ordinary shapeless craft:

| Ingredient | How to make it | Mana* | Output |
|---|---|---:|---:|
| **Rune of Fire** | Runic Altar: any mana dust, any manasteel ingot, nether brick, gunpowder, nether wart | 5,200 | **2** |
| **Rune of Earth** | Runic Altar: any mana dust, any manasteel ingot, stone, coal block, one brown **or** red mushroom | 5,200 | **2** |
| **Redstone Root** | Crafting (shapeless): redstone + a fern **or** grass | — | 1 |

*Mana figures are the mod recipe's.*

The rest of the chain in one place:

| Item | How to get it |
|---|---|
| **Mana Powder** (mana dust) | **Mana Infusion**: gunpowder, redstone, glowstone dust or sugar → Mana Powder (mod recipe, 500 mana) |
| **Manasteel Ingot** | **Mana Infusion**: any iron ingot → Manasteel Ingot (mod recipe, 3,000 mana); or **Mystical Agriculture**: 8 Manasteel Essence → 5 Manasteel Ingot |
| **Runic Altar + mana** | Runes are made on a **Runic Altar** and need mana fed in by a **Mana Spreader** — see [[Mana generation]] |

> [!info] Sourced
> Runes: generated [`runic_altar/earth.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/runic_altar/earth.json) and [`runic_altar/fire.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/runic_altar/fire.json); Redstone Root: [`redstone_root.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/redstone_root.json); Mana Infusion: [`mana_powder_dust.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/mana_infusion/mana_powder_dust.json) (500), [`manasteel.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/mana_infusion/manasteel.json) (3,000); tag inputs `botania:mana_dusts` and `botania:manasteel_ingots`. Pack dump at 0.0.53.3: ForgeBase [Rune of Earth](https://forgebase.johnhalls.com/projectinfinity/items/botania/rune_earth), [Rune of Fire](https://forgebase.johnhalls.com/projectinfinity/items/botania/rune_fire), [Redstone Root](https://forgebase.johnhalls.com/projectinfinity/items/botania/redstone_root); the [Botania recipe-changes list](https://forgebase.johnhalls.com/projectinfinity/tweaks/botania) also flags Rune of Earth, Mana Diamond and Manasteel Ingot as changed by the pack — [[Pollidisiac#What the ingredients need]] explains why the dump's wording there is probably tag unification rather than a different recipe.

### Marimorphosis Petite

The **Marimorphosis Petite** (`botania:marimorphosis_chibi`) is the chibi variant of the flower. It is a **Mana Infusion** of a Marimorphosis, 2,500 mana, on an **Alchemy Catalyst**. It keeps the full flower's 12-mana cost, 2-tick cycle and 1,000 buffer and shrinks the box to **±2** horizontally and **±1** vertically (5×5×3).

> [!info] Sourced
> [`mana_infusion/marimorphosis_chibi.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/mana_infusion/marimorphosis_chibi.json) (`mana: 2500`, catalyst `botania:alchemy_catalyst`, group `botania:flower_shrinking`); [`MarimorphosisBlockEntity.Mini`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/MarimorphosisBlockEntity.java) overrides only `getRange()` (2) and `getRangeY()` (1); the lang name is `Marimorphosis Petite` (`block.botania.marimorphosis_chibi`).

## How it converts

Every game tick, `SpecialFlowerBlockEntity.commonTick()` calls the flower's `tickFlower()`. In order, one call does this:

1. **Clock, mana top-up, redstone.** `SpecialFlowerBlockEntity.tickFlower()` increments `ticksExisted`. Then `FunctionalFlowerBlockEntity.tickFlower()` runs `drawManaFromPool()` — moving mana from the bound Mana Pool into the flower's buffer up to the 1,000 cap — reads the strongest redstone signal from the six sides (the Orechid family returns `acceptsRedstone() = true`), and on the client draws sparkle particles.
2. **The gate.** The inherited `OrechidBlockEntity.tickFlower()` now stops if there is a redstone signal, if `canOperate()` is false (it always returns true here), if the flower holds less than **12 mana**, or if `ticksExisted % getDelay()` is not zero — `getDelay()` is **2**, so the flower works on every second tick.
3. **Pick a block.** `getCoordsToPut()` lists every block from `getEffectivePos()` − (8, 5, 8) to +(8, 5, 8) whose block state matches a marimorphosis recipe's input — the convertable tag, six block ids — and picks one **uniformly at random**. If nothing in the box qualifies, the attempt ends and **no mana is spent**.
4. **Roll the stone.** `findMatchingRecipe(coords)` collects every marimorphosis recipe matching that block (all eight) and weights each by `recipe.getWeight(level, coords)`: the recipe's `weight` of **1**, plus **11** when `level.getBiome(coords).is(biomes)` — the biome at the **converted block's** position. `WeightedRandom.getRandomItem` draws one recipe in proportion to weight.
5. **Write the block and pay.** `trySetRecipe()` replaces the block with the rolled stone (`setBlockAndUpdate`), plays destroy-block particles when `blockBreakParticles` is on, fires `GameEvent.BLOCK_CHANGE`, and subtracts **12 mana**. The Marimorphosis overrides `playSound()` with an empty method, so the conversion is **silent**. If the block update is refused, no mana is deducted.

Points that follow from that order:

- **The biome is tested per converted block.** The check is `level.getBiome(coords)`, not the flower's own biome, so a flower on a biome border uses each block's own biome — and a Red Stringed Spoofer can move the whole box while the biome test still reads each block.
- **Enchanted Soil.** When the block below the flower is `botania:enchanted_soil` and `isOvergrowthAffected()` is true (the default), `commonTick()` calls `tickFlower()` an extra time each game tick. Both calls increment `ticksExisted`, so the `% 2` gate passes once per game tick instead of once per two. **My inference:** 20 conversions/s, 240 mana/s.
- **Red Stringed Spoofer.** A bound `botania:red_string_relay` directly below the flower makes `commonTick()` set `positionOverride` to the spoofer's bound position for the tick and call `tickFlower()` once (returning before the soil logic). The search box is then centred on that target (`getEffectivePos()`).
- **Redstone.** Any signal on any side sets `redstoneSignal > 0`, which stops conversions but not the pool draw — the buffer keeps filling while the flower is switched off.
- **It replaces, it does not create.** The output is written over an existing qualifying block; the flower makes no new stone on its own. Metamorphic stones are not in the convertable tag, so a converted block is not a candidate again.

> [!info] Sourced
> [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java): `commonTick()` (spoofer override with `return`, `isOnSpecialSoil()` → extra `tickFlower()` when `isOvergrowthAffected()`, then the normal `tickFlower()`), `tickFlower()` increments `ticksExisted`, `getEffectivePos()`. [`FunctionalFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/FunctionalFlowerBlockEntity.java): `tickFlower()` calls `super.tickFlower()`, `drawManaFromPool()`, the `redstoneSignal` scan when `acceptsRedstone()`, then client particles. [`OrechidBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/OrechidBlockEntity.java): the tick gate, `getCoordsToPut()` (box around `getEffectivePos()`, uniform `nextInt`), `findMatchingRecipe()` (`WeightedRandom.getRandomItem`), `trySetRecipe()` (`setBlockAndUpdate`, `blockBreakParticles`, `addMana(-getCost())`, `GameEvent.BLOCK_CHANGE`). [`MarimorphosisRecipe.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/crafting/MarimorphosisRecipe.java) `getWeight(Level, BlockPos)`. Shipped jar `mods/Botania-1.20.1-456-FORGE.jar`: `data/botania/tags/blocks/marimorphosis_convertable.json` = `minecraft:stone`, `minecraft:deepslate`, `minecraft:granite`, `minecraft:diorite`, `minecraft:andesite`, `minecraft:tuff`; `data/botania/recipes/marimorphosis/` holds the eight recipes.

## The eight metamorphic stones

All eight recipe files have the same shape: the same `input` tag, `weight: 1`, `biome_bonus: 11`, and a different `output` and `biome_bonus_tag`. So **all eight are always in the roll**; only the weights move.

| Stone | Block id | Bonus tag(s) | Lexica's line |
|---|---|---|---|
| **Solite** | `botania:metamorphic_desert_stone` | `#forge:is_desert`, `#minecraft:is_savanna` | deserts and savannas |
| **Fuchsite** | `botania:metamorphic_forest_stone` | `#minecraft:is_forest` | forest biomes (including taigas) |
| **Mycelite** | `botania:metamorphic_fungal_stone` | `#forge:is_mushroom`, `#forge:is_underground` | mushroom fields and underground biomes |
| **Rosy Talc** | `botania:metamorphic_mesa_stone` | `#minecraft:is_badlands`, `#minecraft:is_savanna` | badlands and savannas |
| **Gneiss** | `botania:metamorphic_mountain_stone` | `#minecraft:is_mountain` | mountainous biomes |
| **Talc** | `botania:metamorphic_plains_stone` | `#forge:is_plains`, `#minecraft:is_beach` | plains and beaches |
| **Cataclasite** | `botania:metamorphic_swamp_stone` | `#forge:is_swamp`, `#minecraft:is_jungle` | swamps and jungles |
| **Lunite** | `botania:metamorphic_taiga_stone` | `#forge:is_coniferous`, `#forge:is_cold`, `#forge:is_snowy` | cold biomes and taigas |

> [!warning] Source conflict — Fuchsite and taigas
> The Lexica page says Fuchsite *"appears in forest biomes (including taigas)"*. The shipped recipe's bonus tag is `#minecraft:is_forest`, whose 1.20.1 values are `forest`, `flower_forest`, `birch_forest`, `old_growth_birch_forest`, `dark_forest` and `grove` — no taiga. Taiga sits in `#forge:is_coniferous`, which belongs to Lunite, Fuchsite's taiga-side sibling. The recipe JSON and the biome tags are the authority; the Lexica sentence does not match the data in this version.

> [!info] Sourced
> The eight stone names are the `block.botania.metamorphic_*` strings in [`en_us.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/lang/en_us.json); the Lexica lines are `botania.page.marimorphosis05` in the same file. The bonus tags are the eight [`data/botania/tags/worldgen/biome/marimorphosis_*_bonus.json`](https://github.com/VazkiiMods/Botania/tree/release-1.20.1-456/Forge/src/generated/resources/data/botania/tags/worldgen/biome) files, e.g. [`marimorphosis_mesa_bonus.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Forge/src/generated/resources/data/botania/tags/worldgen/biome/marimorphosis_mesa_bonus.json) (`#minecraft:is_badlands`, `#minecraft:is_savanna`). The weights are the eight recipe files under [`data/botania/recipes/marimorphosis/`](https://github.com/VazkiiMods/Botania/tree/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/marimorphosis), e.g. [`metamorphic_mesa_stone.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/marimorphosis/metamorphic_mesa_stone.json) (`"weight": 1`, `"biome_bonus": 11`). The `#minecraft:is_forest` values are from the vanilla 1.20.1 client data (`data/minecraft/tags/worldgen/biome/is_forest.json` in the instance's 1.20.1 jar); the Forge tags are from the Forge 47.4.29 jar. Every one of the eight tags and every weight is the same in the shipped `Botania-1.20.1-456-FORGE.jar` (read directly).

## Odds by biome

Each conversion rolls one of the eight recipes with replacement. The weight of a recipe is **1**, or **12** if the biome at the converted block's position is in that recipe's bonus tag. So the total weight is `8 + 11 × (number of boosted stones in that biome)`, and the chance of each stone is its weight divided by that total:

| Boosted stones in the biome | Total weight | Each boosted stone | Each of the others |
|---|---:|---:|---:|
| **none** | 8 | — | **1/8 = 12.5%** each |
| **one** | 19 | **12/19 ≈ 63.2%** | **1/19 ≈ 5.3%** each |
| **two** | 30 | **12/30 = 40%** each | **1/30 ≈ 3.3%** each |

The percentages are **My inference** (arithmetic on the Sourced weights). Which vanilla Overworld biomes fall into each group, from the vanilla 1.20.1 biome tags and the Forge 47.4.29 tags:

| Boosted stone(s) | Total | Boosted | Other stones | Vanilla Overworld biomes (53) |
|---|---:|---:|---:|---|
| **Rosy Talc** | 19 | 63.2% | 5.3% | badlands, eroded_badlands, wooded_badlands |
| **Solite + Rosy Talc** | 30 | 40% | 3.3% | savanna, savanna_plateau, windswept_savanna |
| **Solite** | 19 | 63.2% | 5.3% | desert |
| **Fuchsite** | 19 | 63.2% | 5.3% | forest, flower_forest, birch_forest, old_growth_birch_forest, dark_forest |
| **Fuchsite + Lunite** | 30 | 40% | 3.3% | grove |
| **Mycelite** | 19 | 63.2% | 5.3% | mushroom_fields, lush_caves, dripstone_caves, deep_dark |
| **Gneiss** | 19 | 63.2% | 5.3% | cherry_grove, stony_peaks |
| **Gneiss + Lunite** | 30 | 40% | 3.3% | frozen_peaks, jagged_peaks, snowy_slopes |
| **Gneiss + Talc** | 30 | 40% | 3.3% | meadow |
| **Talc** | 19 | 63.2% | 5.3% | plains, sunflower_plains, beach |
| **Talc + Lunite** | 30 | 40% | 3.3% | snowy_plains, snowy_beach |
| **Cataclasite** | 19 | 63.2% | 5.3% | swamp, mangrove_swamp, jungle, bamboo_jungle, sparse_jungle |
| **Lunite** | 19 | 63.2% | 5.3% | taiga, snowy_taiga, old_growth_pine_taiga, frozen_ocean, deep_frozen_ocean, cold_ocean, deep_cold_ocean, frozen_river, ice_spikes |
| **None** | 8 | 12.5% each | — | deep_lukewarm_ocean, deep_ocean, lukewarm_ocean, ocean, warm_ocean, river, stony_shore, old_growth_spruce_taiga, windswept_forest, windswept_hills, windswept_gravelly_hills |

- **The End:** all five End biomes are in `#forge:is_cold` (through `#forge:is_cold/end`), so Lunite is boosted there — 12/19 ≈ 63.2%, the other seven 5.3% each.
- **The Nether:** the five vanilla Nether biomes match none of the eight bonus tags → flat 1/8 each.
- **Modded biomes:** the test is tag membership (`level.getBiome(pos).is(tag)`), so any modded biome carrying one of these vanilla or Forge biome tags is boosted the same way; check the mod's biome tags in its datapack.
- **Rosy Talc in short:** any badlands gives **12/19 ≈ 63.2%**; vanilla savanna gives **12/30 = 40%** (Solite is boosted too); outside those it is **1/19 ≈ 5.3%** in a one-boost biome, **1/30 ≈ 3.3%** in a two-boost biome, or **1/8 = 12.5%** in the eleven no-boost biomes.

> [!info] Sourced
> The weight arithmetic is the recipe data quoted above. The biome lists were computed from the vanilla 1.20.1 client data jar (`client-1.20.1-20230612.114412-extra.jar`: `data/minecraft/tags/worldgen/biome/{is_badlands,is_savanna,is_forest,is_mountain,is_beach,is_jungle,is_overworld}.json`) and the Forge 47.4.29 jar (`forge-1.20.1-47.4.29-universal.jar`: `data/forge/tags/worldgen/biome/{is_desert,is_plains,is_swamp,is_mushroom,is_underground,is_coniferous,is_cold,is_snowy}.json` and the sub-tags they reference: `is_cold/overworld`, `is_cold/end`, `is_cave`, `is_peak`, `is_slope`), matching them against the eight Botania bonus tags from the shipped Botania jar. The counts and percentages are **My inference** from those sets. The End and Nether results are the same check on the five End and five Nether biome ids.

## Using the stone

Each of the eight metamorphic stones comes as the same family of blocks — stone, cobbled, bricks, chiseled bricks, slab, stairs and wall — plus its own **Petal Apothecary** variant built from the cobbled form:

- **Mining and recovery.** The stone needs a pickaxe (`requiresCorrectToolForDrops`, hardness 1.5, blast resistance 10; Rosy Talc's sound is `CALCITE` and its map colour `TERRACOTTA_WHITE`). With **Silk Touch** it drops the stone itself; without Silk Touch it drops the **cobbled** form (Rosy Talc → `botania:metamorphic_mesa_cobblestone`), which smelts back to the stone: 200 ticks of furnace cooking, 0.1 XP.
- **Building blocks.** 2×2 stone → 4 bricks; 2 brick slabs → 1 chiseled bricks; slabs, stairs and walls come from the stone or the bricks by crafting or stonecutter; the cobbled form has its own slab, stairs and wall. The Lexica's summary is *"All varieties can be used for bricks, chiseled bricks, slabs, stairs, and Petal Apothecary variants."*
- **Petal Apothecary variant.** 6 cobbled stone + 1 any petal in the usual bowl pattern (`CPC` / ` C ` / `CCC`, `C` = cobbled stone, `P` = `#botania:petals`), e.g. `botania:apothecary_mesa` = **Rosy Talc Petal Apothecary**.

> [!info] Sourced
> [`BotaniaBlocks.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/BotaniaBlocks.java): `biomeStoneForest` properties `strength(1.5F, 10)`, `requiresCorrectToolForDrops()`, `SoundType.TUFF`, `NoteBlockInstrument.BASEDRUM`; `biomeStoneMesa` copies them with `SoundType.CALCITE` and `MapColor.TERRACOTTA_WHITE`; the stone, cobbled, bricks, chiseled-bricks, slab, stairs and wall registrations for each of the eight. Shipped jar: [`loot_tables/blocks/metamorphic_mesa_stone.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/loot_tables/blocks/metamorphic_mesa_stone.json) (Silk Touch → stone, otherwise `metamorphic_mesa_cobblestone`, `survives_explosion`), [`smelting/metamorphic_mesa_stone.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/smelting/metamorphic_mesa_stone.json) (cobbled → stone, 200 ticks, 0.1 XP), [`metamorphic_mesa_bricks.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/metamorphic_mesa_bricks.json) (2×2 → 4), [`chiseled_metamorphic_mesa_bricks.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/chiseled_metamorphic_mesa_bricks.json) (2 slabs → 1), [`apothecary_mesa.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/apothecary_mesa.json), and the `stonecutting/` recipes. Lexica `botania.page.marimorphosis0`.

## In this pack

- **Recipe: the mod's own.** No KubeJS override touches the Marimorphosis petal recipe in 0.0.53.3. The only pack scripts naming `marimorphosis` are `kubejs/server_scripts/mods_recipes/botania/reverse_floating.js` (floating → normal for `marimorphosis` and `marimorphosis_chibi`) and `kubejs/server_scripts/mods_recipes/botania/add_pedestal_craft.js`, which puts one Marimorphosis into the pack's **Wither Aconite** petal-apothecary recipe (`mythicbotany:wither_aconite`, one of 15 flowers in that recipe). ForgeBase's 0.0.53.3 dump confirms the petal recipe as the mod's own and the floating craft as pack-added; it also lists an EnderIO Alloy Smelter recipe for the Rosy Talc smelt (`enderio:smelting/botania/smelting/metamorphic_mesa_stone`, Cobbled Rosy Talc → Rosy Talc, labelled pack-added).
- **ProjectE EMC 16** for `botania:marimorphosis` and `botania:marimorphosis_chibi` (`config/ProjectE/pregenerated_emc.json`); there is no EMC entry for any `metamorphic` block.
- **No quest asks for it** — no `marimorphosis` or `metamorphic` task in any of the 43 quest chapter files or `kubejs/assets/ftbquestlocalizer/lang/en_us.json`.
- **Rosy Talc also generates in Alfheim.** MythicBotany's Alfheim dimension (`mods/MythicBotany-1.20.1-4.0.4.jar`) builds its ground from `botania:livingrock` and all five Alfheim biomes list `mythicbotany:metamorphic_mesa_stone` among their features: a size-27 blob that replaces livingrock, anywhere from the bottom to the top of the dimension. Seven of the eight metamorphic stones generate this way in Alfheim — **Rosy Talc included; Talc (plains) is the one missing**. So Rosy Talc can be mined there without a Marimorphosis. `config/mythicbotany.json5` has `enableAlfheim: true`.
- **Not duplicated by Blood Magic's Mark of the Falling Tower.** The ritual fires a meteor whose block list is fixed by the meteor recipe it matched; it never turns the offered item into output blocks. None of the meteor recipes in this instance names a Botania block: the pack's three (`kubejs/data/bloodmagic/recipes/meteor/{demonite,draconium,hellforged}.json`) fill with `bloodmagic:dungeon_stone`, `bloodmagic:dungeon_ore`, `bloodmagic:rawdemoniteblock`, the rune blocks, `minecraft:diamond_ore` and the Draconium ores/blocks, and Blood Magic's own files in `BloodMagic-1.18-1.20.1-3.3.8-50.jar` (`data/bloodmagic/recipes/meteor/`, eleven files) list no Botania block either. `data/minecraft/tags/blocks/stone_unpolished.json` in the Blood Magic jar is stone, andesite, diorite and granite only; no `cobblestone` tag carries any Botania metamorphic block in this pack. **So the Falling Tower cannot make Rosy Talc** — see [[Blood Magic#Meteors]].

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-26):** `mods/Botania-1.20.1-456-FORGE.jar` recipes, tags and classes as cited above; `kubejs/server_scripts/mods_recipes/botania/reverse_floating.js` (lines listing `marimorphosis` and `marimorphosis_chibi`); `kubejs/server_scripts/mods_recipes/botania/add_pedestal_craft.js` (Wither Aconite recipe, `mythicbotany:wither_aconite`); `config/ProjectE/pregenerated_emc.json` (16 for both Marimorphosis ids; searched for `metamorphic` — no hit); `config/ftbquests/quests/chapters/` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (searched for `marimorphosis` and `metamorphic` — no hit); `mods/MythicBotany-1.20.1-4.0.4.jar` — `data/mythicbotany/worldgen/noise_settings/alfheim.json` (`default_block` = `botania:livingrock`), `worldgen/configured_feature/metamorphic_mesa_stone.json` (ore blob, `size` 27, target `botania:livingrock` → `botania:metamorphic_mesa_stone`), `worldgen/placed_feature/metamorphic_mesa_stone.json`, and the five `worldgen/biome/{alfheim_hills,alfheim_lakes,alfheim_plains,dreamwood_forest,golden_fields}.json` (all list it; seven `metamorphic_*_stone` features exist, no plains one); `config/mythicbotany.json5` (`enableAlfheim: true`); `kubejs/data/bloodmagic/recipes/meteor/{demonite,draconium,hellforged}.json`; `mods/BloodMagic-1.18-1.20.1-3.3.8-50.jar` — `data/bloodmagic/recipes/meteor/*.json` (11 files; searched every layer for `botania` — none) and `data/minecraft/tags/blocks/stone_unpolished.json`; every mod jar's `tags/*/cobblestone*` and the Forge 47.4.29 `forge:cobblestone*` tags (no Botania block). ForgeBase 0.0.53.3 pages: [Marimorphosis](https://forgebase.johnhalls.com/projectinfinity/items/botania/marimorphosis), [Rosy Talc](https://forgebase.johnhalls.com/projectinfinity/items/botania/metamorphic_mesa_stone).

## Pitfalls

- **It needs a Mana Pool, not a Spreader.** Functional flowers bind to a Mana Pool within **10 blocks** and draw from it every tick; a lone Mana Spreader does not fill the flower's buffer. With no pool in range the buffer stays empty and the flower does nothing.
- **1,000 mana is 83 conversions.** A full buffer pays for 83 conversions (1,000 ÷ 12 = 83.3); a supplied pool refunds the buffer every tick.
- **Redstone turns it off.** Any signal on any side pauses conversions — the flower still pulls mana from its pool into its buffer while it is off.
- **Six blocks only.** `stone`, `deepslate`, `granite`, `diorite`, `andesite` and `tuff` convert; cobblestone, cobbled deepslate, metamorphic stones and their bricks/slabs, livingrock, netherrack and end stone do not. Player-placed blocks of the six kinds do convert.
- **The biome is read at the converted block.** A flower across a biome border gives each side its own odds; place the flower (or the block) in the biome whose stone you want.
- **The odds are per roll, not per batch.** Each conversion is an independent weighted draw — a badlands flower still has a 1/19 chance of each other stone, and even a Rosy Talc roll replaces a block you may have wanted kept.
- **No sound.** The flower is silent when it converts (destroy-block particles only, and those follow the `blockBreakParticles` config).
- **Silk Touch or a furnace.** Without Silk Touch the stone drops its cobbled form; smelt it back. With Silk Touch you keep the stone as placed.
- **Don't plant it on farmland or mud in this pack.** Rechiseled's top-face mixin rejects farmland and mud as a floor — the full floor list is on [[Flowers#Where Botania flowers can be planted]]. Dirt or grass works.
- **The stew is not a utility.** Suspicious stew brewed with a Marimorphosis gives **Mining Fatigue** for 60 s.

## Sources

| Source | Supports |
|---|---|
| Lexica: [Marimorphosis](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/functional_flowers/marimorphosis.json) | `botania.page.marimorphosis0` / `05`: turns nearby Stone into one of 8 metamorphic stones; all 8 generate everywhere but biomes favour some; the eight biome lines; the petal recipe |
| [`MarimorphosisBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/MarimorphosisBlockEntity.java) | `COST = 12`, `RANGE = 8`, `RANGE_Y = 5`, `getDelay() = 2`, `getMaxMana() = 1000`, `Mini` ranges 2 / 1, silent `playSound`, `getColor()` |
| [`OrechidBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/OrechidBlockEntity.java) | the tick gate (`redstoneSignal`, `canOperate`, `getMana() >= getCost()`, `ticksExisted % getDelay() == 0`), the box around `getEffectivePos()`, uniform position pick, weighted recipe pick, `trySetRecipe()` and −12 mana |
| [`MarimorphosisRecipe.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/crafting/MarimorphosisRecipe.java) | `getWeight(level, pos)` = weight + `weightBonus` when `level.getBiome(pos).is(biomes)` |
| [`FunctionalFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/FunctionalFlowerBlockEntity.java) · [`BindableSpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/BindableSpecialFlowerBlockEntity.java) · [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) | `LINK_RANGE = 10`, per-tick pool draw, nearest-pool bind on tick 1, `ticksExisted` increment, Enchanted Soil extra `tickFlower()`, Red Stringed Spoofer position override |
| [`BotaniaFlowerBlocks.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/BotaniaFlowerBlocks.java) · [`BotaniaBlocks.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/BotaniaBlocks.java) · [`ForgeSpecialFlowerBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Forge/src/main/java/vazkii/botania/forge/block/ForgeSpecialFlowerBlock.java) | registration incl. `_chibi`, floating and potted forms; `MobEffects.DIG_SLOWDOWN, 60` stew effect; metamorphic block properties (`strength(1.5F, 10)`, `requiresCorrectToolForDrops`, mesa `CALCITE` / `TERRACOTTA_WHITE`); the `FlowerBlock` superclass |
| Generated JSONs in the shipped jar | `recipes/marimorphosis/*.json` (weight 1, bonus 11 each), `tags/blocks/marimorphosis_convertable.json`, the eight `tags/worldgen/biome/marimorphosis_*_bonus.json`, `recipes/petal_apothecary/marimorphosis.json`, `recipes/floating_marimorphosis*.json`, `recipes/mana_infusion/marimorphosis_chibi.json`, `recipes/smelting/metamorphic_mesa_stone.json`, `loot_tables/blocks/metamorphic_mesa_stone.json` |
| Vanilla 1.20.1 client data + Forge 47.4.29 jar | the biome tag values behind the odds-by-biome table; `forge:cobblestone` contents |
| [ForgeBase — Marimorphosis](https://forgebase.johnhalls.com/projectinfinity/items/botania/marimorphosis) · [ForgeBase — Rosy Talc](https://forgebase.johnhalls.com/projectinfinity/items/botania/metamorphic_mesa_stone) · [ForgeBase — Botania](https://forgebase.johnhalls.com/projectinfinity/mods/botania) | 0.0.53.3 dump: petal recipe the mod's own; floating and the EnderIO alloy-smelt recipe pack-added; Marimorphosis is an ingredient in 1 pack recipe; Rosy Talc recipes and uses |
| Pack 0.0.53.3 instance + `MythicBotany-1.20.1-4.0.4.jar` + `BloodMagic-1.18-1.20.1-3.3.8-50.jar` | `reverse_floating.js`, `add_pedestal_craft.js`, `pregenerated_emc.json`, quest chapters (none), meteor recipe files (no Botania block), Alfheim `worldgen` features and biomes, `config/mythicbotany.json5` |

## Related

- [[Producing Flowers]] — the family it belongs to, with every sibling's one-liner
- [[Flowers]] — how flowers are made and where they can be planted
- [[Generating Flowers]] — the mana side
- [[Mana generation]] — the pools and spreaders that feed it
- [[Pollidisiac]] — the other producing flower written up in full
- [[Elven Gateway Core]] — the Alfheim portal
- [[Blood Magic]] — the Mark of the Falling Tower meteors (none makes Rosy Talc)
- [[Home]] — the rest of the compendium

Back to [[Home]].
