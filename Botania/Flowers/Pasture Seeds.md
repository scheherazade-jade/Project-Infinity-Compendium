---
type: reference
title: Pasture Seeds
summary: "Botania's nine pasture-seed items: how to make them, the 4-second spread one use starts, the ground each makes, and their floating-flower and crafting uses."
keywords:
  - pasture seeds
  - grass seeds
  - botania
  - boreal seeds
  - podzol seeds
  - infestation spores
  - mycelium seeds
  - dry pasture seeds
  - golden pasture seeds
  - vivid pasture seeds
  - scorched pasture seeds
  - infused pasture seeds
  - mutated pasture seeds
  - dry grass
  - golden grass
  - vivid grass
  - scorched grass
  - infused grass
  - mutated grass
  - mana infusion
  - grass spread
item_id: botania:grass_seeds
mod: Botania
mod_version: 1.20.1-456-FORGE
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-27
tags:
  - mod/botania
  - flowers
  - items
---

# Pasture Seeds

> [!abstract] In one line
> Botania's nine pasture-seed items: how to make them, the 4-second spread one use starts, the ground each makes, and their floating-flower and crafting uses.

**Pasture Seeds** are Botania's seed-it-yourself grass. The name covers a family of **nine items** in the Botania guide's `grassSeeds` entry: each one turns a dirt-type block into a different grass-like ground and starts a short spread around the spot where it was used. Six of them make Botania's own textured grasses, and plain **Pasture Seeds** (`botania:grass_seeds`) are also an ingredient in all 16 decorative [[Floating flowers]] and in several Botania tools.

## On this page

- [[#At a glance]]
- [[#How to get them]]
- [[#What a seed does]]
- [[#The ground it makes]]
- [[#Seeds and floating flowers]]
- [[#In this pack]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Item | Id | Makes | How it is made |
|---|---|---|---|
| **Pasture Seeds** | `botania:grass_seeds` | Grass Block | tall grass, 2,500 mana |
| **Boreal Seeds** | `botania:podzol_seeds` | Podzol | dead bush, 2,500 mana |
| **Infestation Spores** | `botania:mycelium_seeds` | Mycelium | red or brown mushroom, 6,500 mana |
| **Dry Pasture Seeds** | `botania:dry_seeds` | Dry Grass | `grass_seeds` + dead bush |
| **Golden Pasture Seeds** | `botania:golden_seeds` | Golden Grass | `grass_seeds` + wheat |
| **Vivid Pasture Seeds** | `botania:vivid_seeds` | Vivid Grass | `grass_seeds` + green dye |
| **Scorched Pasture Seeds** | `botania:scorched_seeds` | Scorched Grass | `grass_seeds` + blaze powder |
| **Infused Pasture Seeds** | `botania:infused_seeds` | Infused Grass | `grass_seeds` + prismarine shard |
| **Mutated Pasture Seeds** | `botania:mutated_seeds` | Mutated Grass | `grass_seeds` + spider eye |

> [!info] Sourced
> Names: `item.botania.*` and `block.botania.*` in `assets/botania/lang/en_us.json` inside the shipped `Botania-1.20.1-456-FORGE.jar` (0.0.53.3 instance). The guide entry is `botania.entry.grassSeeds` = "Pasture Seeds", tagline *"Seeds to create Grass, Podzol and Mycelium"*. Recipes: the jar's `data/botania/recipes/mana_infusion/{grass_seeds,podzol_seeds,mycel_seeds}.json` and `data/botania/recipes/{dry,golden,vivid,scorched,infused,mutated}_seeds.json`.

## How to get them

Three come from **mana infusion** — the item is dropped into a Mana Pool while it holds mana, and the pool spends the recipe's mana. These three have no catalyst block:

| Input | Mana | Output |
|---|---:|---|
| Tall grass (`minecraft:grass`) | 2,500 | Pasture Seeds (`botania:grass_seeds`) |
| Dead bush (`minecraft:dead_bush`) | 2,500 | Boreal Seeds (`botania:podzol_seeds`) |
| Red or brown mushroom | 6,500 | Infestation Spores (`botania:mycelium_seeds`) |

The other six are **shapeless crafts** from Pasture Seeds and one item:

| `botania:grass_seeds` + ... | You get |
|---|---|
| Dead bush | Dry Pasture Seeds (`botania:dry_seeds`) |
| Wheat | Golden Pasture Seeds (`botania:golden_seeds`) |
| Green dye | Vivid Pasture Seeds (`botania:vivid_seeds`) |
| Blaze powder | Scorched Pasture Seeds (`botania:scorched_seeds`) |
| Prismarine shard | Infused Pasture Seeds (`botania:infused_seeds`) |
| Spider eye | Mutated Pasture Seeds (`botania:mutated_seeds`) |

**Other recipes that use the seeds.** Plain `botania:grass_seeds` is the one most recipes ask for; `botania:golden_seeds` is used once outside Botania, by MythicBotany:

| Recipe | Ingredients | Result |
|---|---|---|
| Floating Flower (16 colours) | Glimmering Flower / Pasture Seeds / Dirt, stacked vertically | `botania:<colour>_floating_flower` |
| Horn of the Wild | 5 Livingwood logs (`#botania:livingwood_logs`) + 1 `grass_seeds` | `botania:horn_grass` |
| Speed Up Belt | Travel Belt + Map + Sugar + 2 `grass_seeds` | `botania:speed_up_belt` |
| Terraform Rod | Dirt Rod + Terrasteel Ingot + Runes of Spring, Summer, Autumn and Winter + 1 `grass_seeds` | `botania:terraform_rod` |
| Mjöllnir rune ritual (MythicBotany) | Fimbultyr Tablet (centre) + Polished Andesite + Gold Ingot + 1 `golden_seeds` + Red String + Tiny Planet, with 20 runes around; 500,000 mana, 200 ticks | `mythicbotany:mjoellnir` |

- A MythicBotany **infuser** recipe for an **Overgrowth Seed** would also take Pasture Seeds (with terrasteel nuggets and a `botanicadds:gaia_shard`, 250,000 mana), but it is conditional on the `botanicadds` mod being loaded — **Botanic Additions is not installed** in this pack, so that recipe is disabled.
- The other seven alternate seeds appear in no other recipe in any installed mod.

> [!info] Sourced
> Botania jar: `mana_infusion/{grass_seeds,podzol_seeds,mycel_seeds}.json` (`mana` 2500 / 2500 / 6500; the mycelium recipe lists both mushrooms as alternative inputs; no `catalyst` on any of the three) and the six shapeless `*_seeds.json`; `horn_grass.json` (pattern `" W "`, `"WSW"`, `"WW "`, `W` = `#botania:livingwood_logs`), `speed_up_belt.json` (pattern `" M "`, `"PBP"`, `" S "`, two `botania:grass_seeds`), `terraform_rod.json` (pattern `" WT"`, `"ARS"`, `"GM "`), and the 16 `<colour>_floating_flower.json` (`"F"`, `"S"`, `"D"` = `botania:<colour>_shiny_flower` / `botania:grass_seeds` / `minecraft:dirt`). MythicBotany 1.20.1-4.0.4 jar: `data/mythicbotany/recipes/mythicbotany_rune_rituals/mjoellnir.json` and `mythicbotany_infusion/overgrowth_seed.json` (a `forge:conditional` recipe requiring `botanicadds`, with a `libx:empty` fallback); the 0.0.53.3 `mods/` folder has Botania, MythicBotany and Botanical Machinery but no Botanic Additions. Other mod jars and the pack's `kubejs/` were scanned for all nine seed ids: no further recipe uses.

## What a seed does

All nine items are **used on a block, like a tool** — they are not planted as crops. From `GrassSeedsItem.java`:

1. **Use it on a block.** The clicked block must be in the tag `botania:pasture_seed_replaceable` and must **not already be** the seed's target block. If it passes, the block becomes the target ground and **one seed is consumed** (a dispenser firing a seed does the same on the block it faces, and uses one seed on success).
2. **It starts a block swapper at the clicked spot.** The swapper runs for **80 ticks (4 s)** and makes a pass every **20 ticks (1 s)** — **four passes** in all. On each pass it collects every block of the target type within **3 blocks of the clicked spot** (`-3..+3` on all three axes) that can propagate, and each of those converts **one random valid neighbour** in the box **±1 horizontally and ±2 vertically** around it.
3. **A neighbour is valid** if it is in the same tag and passes the vanilla grass-spread rules (copied from vanilla's `SpreadingSnowyDirtBlock`): the space above must not be a full block of flowing water, and the light reaching it must be below the maximum — a single snow layer above is allowed.
4. On use the seed also throws 50 coloured wisp particles, one colour per seed type.

**Reach:** the swapper only scans around the clicked spot, so one seed's spread is small — the converting blocks are within 3 blocks of the click and the outermost block it can convert is one block further out horizontally (two vertically). Covering a field means seeding several spots, then letting the grass spread by its own random ticks. **My inference** from the loop bounds in the code.

> [!info] Sourced
> [`GrassSeedsItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/GrassSeedsItem.java) — `applySeeds` (tag test, `state != stateForType(type)`, `stack.shrink(1)`), the inner `BlockSwapper` (`RANGE = 3`; `tick()` acts when `++ticksExisted % 20 == 0` and returns `ticksExisted < 80`; `TICK_RANGE_HORIZONTAL = 1`; `TICK_RANGE_VERTICAL = 2`; one random valid position per block per pass), `canBeGrass` / `canPropagate`, `spawnParticles`. Dispenser: [`GrassSeedsBehavior.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/dispenser/GrassSeedsBehavior.java) calls `applySeeds` on the faced block. Tag: `data/botania/tags/blocks/pasture_seed_replaceable.json` in the shipped jar.

### What a seed can be used on

The jar's `#botania:pasture_seed_replaceable` tag holds **three blocks only**:

| Block | In the tag? |
|---|---|
| `minecraft:dirt` | Yes |
| `minecraft:grass_block` | Yes |
| `minecraft:mycelium` | Yes |
| Podzol, coarse dirt, rooted dirt, mud, the six Botania grasses, everything else | No |

So the seeds do nothing on **podzol**, **coarse dirt**, **rooted dirt**, **mud**, or a Botania grass block that has already been seeded. To reach another ground, click dirt, grass or mycelium — or break a seeded Botania grass without Silk Touch (it drops dirt) and seed the dirt again.

> [!info] Sourced
> `data/botania/tags/blocks/pasture_seed_replaceable.json` in the shipped `Botania-1.20.1-456-FORGE.jar` lists `minecraft:dirt`, `minecraft:grass_block` and `minecraft:mycelium`. `isValidSwapPosition` tests the same tag, and `applySeeds` tests it on the clicked block.

## The ground it makes

| Seed | Block made | Origin | Notes |
|---|---|---|---|
| Pasture Seeds | Grass Block `minecraft:grass_block` | Vanilla | Normal grass behaviour |
| Boreal Seeds | Podzol `minecraft:podzol` | Vanilla | Normal podzol behaviour |
| Infestation Spores | Mycelium `minecraft:mycelium` | Vanilla | Normal mycelium behaviour |
| Dry Pasture Seeds | Dry Grass `botania:dry_grass` | Botania | One of the six Botania grasses |
| Golden Pasture Seeds | Golden Grass `botania:golden_grass` | Botania | " |
| Vivid Pasture Seeds | Vivid Grass `botania:vivid_grass` | Botania | " |
| Scorched Pasture Seeds | Scorched Grass `botania:scorched_grass` | Botania | " |
| Infused Pasture Seeds | Infused Grass `botania:infused_grass` | Botania | " |
| Mutated Pasture Seeds | Mutated Grass `botania:mutated_grass` | Botania | " |

The six **Botania grasses** differ from vanilla grass in three ways, in the Botania guide's own words (`botania.page.grassSeeds4`):

- They **spread to dirt like normal** and **can sustain any plant a block of grass can**;
- they can be **picked up only with Silk Touch** — without it the block drops dirt;
- they **do not decay back into dirt** when covered.

In this pack they are in `#minecraft:dirt` and Botania's `BushBlockMixin` accepts them as a flower floor, so Botania flowers can be planted on them — see [[Flowers#Where Botania flowers can be planted]]. `BotaniaGrassBlock` has its own random-tick spread to nearby dirt (light 9 or higher above the grass) and no decay-to-dirt path.

> [!info] Sourced
> `stateForType` in `GrassSeedsItem.java` maps grass, podzol and mycelium to `Blocks.GRASS_BLOCK` / `Blocks.PODZOL` / `Blocks.MYCELIUM` and the six others to `BotaniaBlocks.{dry,golden,vivid,scorched,infused,mutated}Grass`. [`BotaniaGrassBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/BotaniaGrassBlock.java) holds the `Variant` enum (DRY, GOLDEN, VIVID, SCORCHED, INFUSED, MUTATED) and the dirt-spreading `tick`. Guide text: `botania.page.grassSeeds4` in `assets/botania/lang/en_us.json`. Loot: `data/botania/loot_tables/blocks/dry_grass.json` and the other five drop the grass block under a tool with Silk Touch, otherwise `minecraft:dirt`. Tag: `data/minecraft/tags/blocks/dirt.json` in the shipped jar lists the six Botania grasses.

## Seeds and floating flowers

Pasture Seeds connect to the [[Floating flowers|floating flower]] family in two ways:

- **Crafting:** `botania:grass_seeds` is the middle ingredient of all 16 decorative Floating Flowers — Glimmering Flower on top, Pasture Seeds in the middle, Dirt at the bottom.
- **Restyling:** right-clicking a floating flower with any of the **nine** seed items changes the island's top to that seed's ground — Pasture Seeds → grass, Boreal Seeds → podzol, Infestation Spores → mycelium, and the six alternates to their own grass. One seed is consumed unless you are in Creative; if the island already shows that type, nothing happens and the seed is not consumed. The full table is at [[Floating flowers#Island types and restyling]].

On a **functional or generating** floating flower the island type is not purely visual: a **podzol** island adds 5 ticks and a **mycelium** island adds 10 ticks to the flower's item-pickup delay — the same delay as planting the flower on Podzol or Mycelium.

> [!info] Sourced
> Recipes: the 16 `<colour>_floating_flower.json` in the shipped jar (`F` = `botania:<colour>_shiny_flower`, `S` = `botania:grass_seeds`, `D` = `minecraft:dirt`, pattern `"F"`, `"S"`, `"D"`). Restyle: [`FloatingFlowerBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/decor/FloatingFlowerBlock.java) `use`, and `GrassSeedsItem implements FloatingFlowerVariant` returning its `IslandType`. Pickup delay: [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) `getModulatedDelay()`.

## In this pack

- **No recipe changes.** The pack's `kubejs/` contains no recipe override, addition or removal for any of the nine seed items or the six Botania grasses. The `exdeorum:grass_seeds` in the KubeJS sieve script and the Welcome quest chapter is Ex Deorum's own item, not Botania's.
- **No ProjectE EMC.** `config/ProjectE/pregenerated_emc.json` has no entry for any of the nine seeds or the six grasses.
- **No quest.** No FTB Quests chapter names any of the nine seed items.

> [!info] Sourced
> 0.0.53.3 instance: `kubejs/`, `config/` and `config/ftbquests/quests/chapters/` searched for the nine item ids and `pasture_seed_replaceable` — the only hits are `kubejs/server_scripts/mods_recipes/exdeorum/exdeorum_sieve_dirt.js:17` and `config/ftbquests/quests/chapters/welcome.snbt:1303`, both the Ex Deorum item; `config/ProjectE/pregenerated_emc.json` searched for `seeds`, `floating` and the six grass ids (none).

## Pitfalls

- **Podzol is not in the replaceable tag.** Boreal Seeds make podzol from dirt or grass, but no seed converts podzol — or a Botania grass — back.
- **One seed covers a small patch.** Four spread passes from the one clicked spot only; for a field, seed several spots and let the grass spread on its own.
- **Hold the seeds where you mean them.** Clicking a floating flower with a seed restyles it and consumes the seed.
- **Restyling is lost on break.** Neither the decorative floating-flower loot tables nor the 52 special-flower ones copy the `floating` island-type tag onto the dropped item, so a restyled floating flower comes back with the default grass island after breaking and replacing it.

> [!info] Sourced
> Tag: `data/botania/tags/blocks/pasture_seed_replaceable.json`. Passes: `BlockSwapper.tick()`. Loot: `data/botania/loot_tables/blocks/red_floating_flower.json` (a plain drop) and the 52 `floating_*.json` (their `copy_nbt` lists flower state only — e.g. `lastFoods`, `lastFoodCount`, `streakLength` on `floating_gourmaryllis`); [`FloatingFlowerImpl.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block/FloatingFlowerImpl.java) defaults the island type to `GRASS`.

## Sources

- Botania tag `release-1.20.1-456`: [`GrassSeedsItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/GrassSeedsItem.java), [`GrassSeedsBehavior.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/dispenser/GrassSeedsBehavior.java), [`BotaniaGrassBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/BotaniaGrassBlock.java), [`FloatingFlowerBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/decor/FloatingFlowerBlock.java), [`FloatingFlower.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block/FloatingFlower.java), [`FloatingFlowerImpl.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block/FloatingFlowerImpl.java), [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java).
- Shipped `Botania-1.20.1-456-FORGE.jar` (0.0.53.3 instance): the recipes, tags, loot tables and lang strings named in the Sourced callouts above; `MythicBotany-1.20.1-4.0.4.jar` for the Mjöllnir ritual and the disabled Overgrowth Seed recipe.
- Vault: [[Flowers#Where Botania flowers can be planted]] (the six Botania grasses in the flower-floor rules); [[Blocks by colour]] (floating flower light level).
- Full evidence list: [[Sources]] — the *Files read for Pasture Seeds and Floating flowers* block.

## Related

- [[Floating flowers]] — the blocks these seeds craft and restyle
- [[Flowers]] — the flower index and where planted flowers can go
- [[Mana generation]] — how mana is made and moved into the pool the infusions need
- [[Home]]

Back to [[Home]].
