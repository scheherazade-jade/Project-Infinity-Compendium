---
type: mod
title: Allthemodium
summary: "Allthemodium 2.5.8 overview: the three metals and their ores, the smithing ladder and Alloy gear, the Teleport Pad and its three dimensions, the Ancient Trees (no sapling exists) and the Piglich."
keywords:
  - allthemodium
  - allthemodium ore
  - allthemodium slate ore
  - vibranium
  - vibranium ore
  - other vibranium ore
  - unobtainium
  - unobtainium ore
  - allthemodium alloy
  - alloy gear
  - alloy blade
  - allthemodium gear
  - teleport pad
  - the other
  - the beyond
  - allthemodium mining dimension
  - piglich
  - ancient logs
  - ancient log
  - ancient sapling
  - ancient tree
  - ancient leaves
  - demonic log
  - soul log
  - allthemodium upgrade smithing template
  - vibranium upgrade smithing template
  - unobtainium upgrade smithing template
  - allthemodium apple
  - allthemodium carrot
  - soul lava
mod: Allthemodium
mod_version: 2.5.8
mod_id: allthemodium
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-27
tags:
  - mod/allthemodium
---

# Allthemodium

> [!abstract] In one line
> Allthemodium 2.5.8 overview: the three metals and their ores, the smithing ladder and Alloy gear, the Teleport Pad and its three dimensions, the Ancient Trees (no sapling exists) and the Piglich.

**Allthemodium** (`allthemodium`, **2.5.8**, by thevortex and whatthedrunk) is the AllTheMods team's own mod — the pack's namesake. It adds three metals in a smithing ladder — **Allthemodium → Vibranium → Unobtainium** — plus a fourth, **Allthemodium Alloy**, three dimensions reached with a **Teleport Pad**, a Patchouli guide book, and the **Piglich**. This page is the folder's overview: identity, where each ore generates, the dimensions, the Ancient Trees and the missing sapling, and what the pack changes.

## On this page

- [[#At a glance]]
- [[#The material ladder]]
- [[#Where the ores generate]]
- [[#Dimensions and the Teleport Pad]]
- [[#Ancient trees and Ancient Logs]]
- [[#The Piglich and the structures]]
- [[#Smithing templates, food and other blocks]]
- [[#Project Infinity changes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Mod | **Allthemodium 2.5.8** (`allthemodium`), by thevortex and whatthedrunk, for Minecraft 1.20.1 Forge; jar `allthemodium-1.20.1-47.1.25-2.5.8.jar`; licence All Rights Reserved |
| Dependencies | `alltheores` ≥ 2.2.0 (pack has 2.2.4) and `geckolib` ≥ 4.2 (pack has 4.8.6) — from the jar's `mods.toml` |
| Pack version | Project Infinity 0.1 **0.0.53.3** |
| In-game guide | Patchouli book **Allthemodium** (`allthemodium:allthemodium_book`), crafted shapeless from **two books**; entries for the dimensions, the three ores, armour, food and tools |
| Quest chapter | **AllTheModium** (`allthemodium.snbt`): **50 quests**, `order_index` 10, chapter group **Production** |
| Config | None — no Allthemodium config file in `config/` or `defaultconfigs/` |
| Dimensions | `allthemodium:mining`, `allthemodium:the_other` ([[The Other]]), `allthemodium:the_beyond` |
| Ores | Allthemodium Ore + Allthemodium Slate Ore, Vibranium Ore, Other Vibranium Ore, Unobtainium Ore |
| Entity | **Piglich** (`allthemodium:piglich`) — the mod's only registered entity, and it has no spawn egg |
| Where else in this vault | [[The Other]] · [[Armor and weapon upgrades#Allthemodium]] · [[Tools#The categories]] · [[Spawn eggs#Which mobs it covers — and the exceptions]] · [[Ether Gas#Lenses and recipes]] · [[Hostile Neural Networks#Data models]] · [[Porcelain Crucible]] · [[Flowers#AllTheModium — 2]] |

> [!info] Sourced — identity, guide, quest chapter, dependencies
> `allthemodium-1.20.1-47.1.25-2.5.8.jar` → `META-INF/mods.toml` (`modId="allthemodium"`, `version="2.5.8"`, `authors="thevortex, whatthedrunk"`, `license="All Rights Reserved"`, dependencies `forge [47,)`, `minecraft [1.20,1.21)`, `alltheores [2.2.0,)`, `geckolib [4.2,)`). Jar `data/allthemodium/recipes/main/atm_book.json` (two `minecraft:book` → `patchouli:guide_book` with `patchouli:book = allthemodium:allthemodium_book`); `data/allthemodium/patchouli_books/allthemodium_book/book.json`; `assets/allthemodium/patchouli_books/allthemodium_book/en_us/entries/**`. Pack → `config/ftbquests/quests/chapters/allthemodium.snbt` (`filename: "allthemodium"`, `group: "29543B666C58207C"`, `order_index: 10`, **50 quest objects**), `config/ftbquests/quests/chapter_groups.snbt` (group 4), and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.allthemodium.title = "AllTheModium"`, `ftbquests.chapter_groups_2978070564689158268.title = "Production"`); `mods/alltheores-1.20.1-47.1.3-2.2.4.jar` and `mods/geckolib-forge-1.20.1-4.8.6.jar` `META-INF/mods.toml`. No `config/*allthemodium*` file exists (only `config/exdeorum/compost_colors/allthemodium.txt`, `config/mysticalcustomization/crops/allthemodium.json` and quest/singularity files, which are other mods' configs).

## The material ladder

Four tiers: three metals joined by smithing, then an Alloy tier built by combination crafts.

| Tier | Equipment | How you get it |
|---|---|---|
| **Allthemodium** | Helmet, Chestplate, Leggings, Boots; Sword, Axe, Pickaxe, Shovel, Hoe | **Netherite → Allthemodium** at a smithing table: the piece + **Allthemodium Ingot** + **Allthemodium Upgrade Smithing Template** |
| **Vibranium** | same nine pieces | **Allthemodium → Vibranium**: the piece + **Vibranium Ingot** + **Vibranium Upgrade Smithing Template** |
| **Unobtainium** | same nine pieces | **Vibranium → Unobtainium**: the piece + **Unobtainium Ingot** + **Unobtainium Upgrade Smithing Template** |
| **Allthemodium Alloy** | Alloy Blade (`alloy_sword`), Alloy Axe, Alloy Pick, Alloy Shovel, Alloy Paxel | Pack shapeless **combination crafts**: Alloy Blade = the three tiers' swords; Alloy Axe / Pick / Shovel = the three matching tools; Alloy Paxel = Alloy Sword + Alloy Axe + Alloy Pick + Alloy Shovel |

- Tools keep their stats per tier; the tables are on [[Pickaxes#Allthemodium]], [[Axes#Allthemodium]], [[Shovels#Allthemodium]], [[Hoes#Allthemodium]], [[Swords#Allthemodium]] and [[Paxels and multi-tools#Allthemodium Alloy Paxel]].
- Armour: the mod's guide promises Water Breathing, no crash damage when flying with an Elytra, fire immunity, no fall damage and keeping the **enchantments** when a Netherite piece is smithed up; the pack's gear tables are on [[Armor and weapon upgrades#Allthemodium]].
- **Gears** — Allthemodium / Vibranium / Unobtainium Gear — are **8 ingots + the previous tier's gear** (the Allthemodium Gear takes 8 Allthemodium Ingots + a Netherite Ingot), each a pack `create3x3` recipe.
- 9 nuggets ↔ 1 ingot and 9 ingots ↔ 1 block are the jar's own recipes (`allthemodium_ingot.json`, `allthemodium_nugget_from_ingot.json`, `allthemodium_ingot_from_block.json`).

> [!info] Sourced — tier chain, gears and alloy weapons
> Jar `data/allthemodium/recipes/smithing/*_smithing.json` (31 recipes: 9 each for Allthemodium, Vibranium and Unobtainium plus one template-duplication recipe each); `assets/allthemodium/lang/en_us.json` (smithing-template descriptions name the applies-to and ingredient per tier). Pack `kubejs/server_scripts/mods_recipes/allthemodium/allthemodium_and_alloys.js` (gear `create3x3` recipes and the alloy tool combination crafts); `kubejs/server_scripts/recipe_change/remove_recipes.js` removes the mod's own `allthemodium:allthemodium_gear`, `allthemodium:vibranium_gear` and `allthemodium:unobtainium_gear` recipes. Gear, alloy and armour tables: [[Armor and weapon upgrades]] and the [[Tools]] pages.

## Where the ores generate

Allthemodium adds four ore blocks (the Allthemodium Ore has a deepslate variant). Each is an ore feature in the jar's worldgen; the pack overrides their loot tables.

| Ore | Where it generates | Placement in the jar |
|---|---|---|
| **Allthemodium Ore** (`allthemodium:allthemodium_ore`) and **Allthemodium Slate Ore** (`allthemodium:allthemodium_slate_ore`) | Overworld: **`minecraft:deep_dark`** only. The Other's six biomes (`#allthemodium:mining_features/other_features`). The `allthemodium:mining` dimension | `allthemodium:allthemodium_ore` — **10 per chunk**, Y **−64 to 10**, an `environment_scan` upward onto cave ceilings; vein size 4, replacing stone with the ore and deepslate with the slate ore. `allthemodium:allthemodium_mining` — **1 per chunk**, Y **65–129** (trapezoid), the same vein, added to `#allthemodium:mining_features/mining_biomes` (the `allthemodium:mining` biome and The Other's six biomes) |
| **Vibranium Ore** (`allthemodium:vibranium_ore`) | Nether: `#minecraft:is_nether` | `allthemodium:vibranium_ore` — **10 per chunk**, Y **64–127**, upward ceiling scan; vein size 5, replacing netherrack |
| **Other Vibranium Ore** (`allthemodium:other_vibranium_ore`) | The Other: `#allthemodium:mining_features/other_features` — `allthemodium:soul_sand_valley`, `the_other`, `desert`, `desert_hills`, `warped_forest`, `crimson_forest` | `allthemodium:other_vibranium_ore` — **10 per chunk**, Y **0–40**, upward ceiling scan; vein size 5, replacing `allthemodium:ancient_stone` |
| **Unobtainium Ore** (`allthemodium:unobtainium_ore`) | The End: **`minecraft:end_highlands`** only | `allthemodium:unobtainium_ore` — **3 per chunk**, Y **0–128**, downward scan onto floors; vein size 5, replacing end stone |

- **Drops:** in this pack each ore drops **1 Raw Allthemodium / Raw Vibranium / Raw Unobtainium**, with **Silk Touch** taking the ore block itself and **no Fortune bonus**. The three Raw blocks drop one raw item too, not nine. Smelting or blasting a raw item gives its ingot (Allthemodium's recipe is 200 ticks, 0.15 XP); dusts also smelt and blast to ingots; 9 raw items pack into 1 Raw block and unpack to 9.
- The pack's overrides are the eight files in `kubejs/data/allthemodium/loot_tables/blocks/` (`allthemodium_ore`, `allthemodium_slate_ore`, `vibranium_ore`, `other_vibranium_ore`, `unobtainium_ore` and the three raw blocks): the jar's own tables carry a `minecraft:apply_bonus` Fortune function (`minecraft:ore_drops`), and the pack's versions have removed it. The jar's raw-block tables also carry the same Fortune function; the pack's drop a single raw item.
- The Y ranges are read off the jar's placement JSON on each dimension's own `min_y` (Overworld **−64**, Nether **0**, End **0**, The Other **−64**). The **Mining Dimension**'s flat generator puts its deepslate layer at Y **65–128**, which is why the `allthemodium_mining` feature is a 65–129 trapezoid.

> [!warning] Guide text vs the worldgen files
> The Patchouli guide's ore entries disagree with the jar's own placement files in each case below:
>
> | The guide says | The jar's worldgen files say |
> |---|---|
> | Allthemodium Ore is "a common spawn very high in the Mountains above 170Y" | No Overworld biome modifier targets mountains — the only one is `allthemodium:allthemodium.json` → `minecraft:deep_dark`, Y −64 to 10 |
> | Allthemodium Ore is "everywhere in the mining dimension between Y -59 and Y 20" | `allthemodium:allthemodium_mining` is Y **65–129** |
> | Vibranium Ore is "found in The Other dimension, deep underground in caves" | The Other's feature (`other_vibranium_ore`) is Y **0–40** |
> | Unobtainium Ore "spawns under Y 78" in `end_highlands` | The feature is Y **0–128** |
>
> The guide also lists the Deep Dark cave walls/ceilings, which the `environment_scan` placement does match. Where the two conflict, the worldgen JSON is what the game reads.

> [!info] Sourced — ore worldgen and loot
> `allthemodium-1.20.1-47.1.25-2.5.8.jar`: `data/allthemodium/worldgen/configured_feature/{allthemodium_ore,vibranium_ore,other_vibranium_ore,unobtainium_ore}.json` (size 4 / 5 / 5 / 5, block targets); `worldgen/placed_feature/{allthemodium_ore,allthemodium_mining,vibranium_ore,other_vibranium_ore,unobtainium_ore}.json`; `forge/biome_modifier/allthemodium/{allthemodium,vibranium,unobtainium,dim_ores/ore_allthemodium,the_other/{allthemodium,vibranium}}.json`; `tags/worldgen/biome/mining_features/{mining_biomes,other_features}.json`; `dimension/mining.json` (flat layers) and `dimension_type/{mining,the_other}.json` (`min_y`); `loot_tables/blocks/{allthemodium_ore,vibranium_ore,raw_*_block}.json`. Guide text: `assets/allthemodium/patchouli_books/allthemodium_book/en_us/entries/ore/{allthemodium,vibranium,unobtainium}.json`. Pack: the eight `kubejs/data/allthemodium/loot_tables/blocks/*.json` overrides; `kubejs/server_scripts/recipe_change/remove_recipes.js` removes two `allthemodium:mek_processing/allthemodium/ore/*` records. **The dimension `min_y` → Y conversions are arithmetic (My inference from the JSON's relative heights).**

## Dimensions and the Teleport Pad

Allthemodium adds three dimensions, entered (and left) with one block: the **Teleport Pad** (`allthemodium:teleport_pad`). The pad's destination depends on the dimension it is placed in — Overworld → `allthemodium:mining`, Nether → `allthemodium:the_other`, The End → `allthemodium:the_beyond`, plus the return legs. The full destination table, the arrival scan and the pack's replacement recipe are on [[The Other#Where each pad sends you]] and [[The Other#How to get there]].

- **`allthemodium:mining` — the Mining Dimension.** A superflat dimension (`minecraft:flat` generator, single biome `allthemodium:mining`); from bedrock up its layers are bedrock 1, end stone 64, netherrack 64, deepslate 64, stone 119, dirt 4, grass block 1 — Y **−64 to 252**. Its biome is in `#allthemodium:mining_features/mining_biomes` (with The Other's six biomes), so it carries the Allthemodium and Alltheores ore features (coal, iron, gold, diamond, emerald, lapis, redstone, netherite, quartz, aluminium, iridium, lead, nickel, osmium, peridot, platinum, ruby, sapphire, silver, tin, uranium, zinc). **This is not JAMD's Mining Dimension** ([[Mining Dimension]]), which is a separate dimension from another mod.
- **`allthemodium:the_other` — The Other.** The hostile dimension; the vault's page is [[The Other]].
- **`allthemodium:the_beyond` — the Beyond** (the quest text calls it the "void dimension"). A single-biome noise dimension with the fixed biome `allthemodium:the_beyond`, `coordinate_scale: 50`, `piglin_safe: true`, `ambient_light: 0`, `monster_spawn_light_level` fixed at 15; reached by using a pad in The End. No vault page yet.

> [!info] Sourced — the three dimensions and the pad
> Jar `data/allthemodium/dimension/{mining,the_other,the_beyond}.json`; `dimension_type/{mining,the_other,the_beyond}.json`; `worldgen/biome/mining.json`; `forge/biome_modifier/allthemodium/dim_ores/*.json` (23 features on `#allthemodium:mining_features/mining_biomes`); `assets/allthemodium/patchouli_books/allthemodium_book/en_us/entries/dimensions/{miningdim,otherdim,teleport_pad}.json`. Pack `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.allthemodium.quest25.description1–3`: Overworld → mining dimension, Nether → "other", The End → "void dimesion" [sic]). Pad behaviour: [[The Other#Where each pad sends you]].

## Ancient trees and Ancient Logs

**No — there is no sapling for Ancient Logs in Project Infinity 0.1.** There is no `allthemodium:ancient_sapling` item (nor a Demonic or Soul Sapling), no recipe or drop that gives one, and the pack's Botany Pots crop for it does not load. Ancient Logs come from generated **Ancient Trees** in The Other, and only the `ancient_log_0` variant is placed by any feature.

| Wood | Logs | Leaves | Tree feature (configured) | Biome that gets it |
|---|---|---|---|---|
| **Ancient** | Ancient Log `ancient_log_0`, `ancient_log_1`, `ancient_log_2`; Stripped Ancient Log; Ancient Planks | Ancient Leaves `ancient_leaves`, Ancient Leaves Bottom `ancient_leaves_bottom` | `allthemodium:ancient_tree` — trunk `ancient_log_0`, leaf `ancient_leaves`, dirt `ancient_dirt` | `allthemodium:the_other` only |
| **Demonic** | Demonic Log; Stripped Demonic Log; Demonic Planks | Demonic Leaves, Demonic Leaves Bottom | `allthemodium:demonic_tree` — trunk `demonic_log` | `allthemodium:crimson_forest` |
| **Soul** | Soul Log `soul_log`, `soul_log_0`, `soul_log_1`, `soul_log_2`; Stripped Soul Log; Soul Planks | Soul Leaves, Soul Leaves Bottom | `allthemodium:soul_tree` — trunk `soul_log` | `allthemodium:warped_forest` |

**The Ancient Tree feature**

- Configured `allthemodium:ancient_tree` (`minecraft:tree`): `fancy_trunk_placer` with `base_height` 3 + `height_rand_a` 11 (a **3–14 block** trunk), `fancy_foliage_placer` radius 2, offset 4, height 4, `ignore_vines: true`.
- Placed `allthemodium:ancient_tree`: count **10 (weight 9) or 11 (weight 1)** per chunk; `in_square`; `surface_water_depth_filter` max 0; `heightmap: OCEAN_FLOOR`; `biome`; then a `block_predicate_filter` with a `minecraft:would_survive` predicate on the state `allthemodium:ancient_sapling[stage=0]`.
- Biome modifier `forge/biome_modifier/allthemodium/the_other/ancient_tree.json` adds it to the single biome `allthemodium:the_other`.
- **Only `ancient_log_0` is placed by any feature in the jar.** `ancient_log_1` and `ancient_log_2` appear in no worldgen feature, structure or recipe except the plank recipes (each makes 4 Ancient Planks). The Demonic and Soul trees have the same shape: `demonic_log` and `soul_log` are placed, while `soul_log_0/1/2` are not placed by anything.
- Leaves drops: `ancient_leaves` drops 1 `allthemodium:ancient_leaves` (single roll, `survives_explosion`); `ancient_leaves_bottom` drops `minecraft:air`; `demonic_leaves` and `soul_leaves` drop themselves. **No leaves table drops a sapling, sticks or fruit.**

> [!warning] No Ancient Sapling item (nor Demonic or Soul Sapling)
> - The jar carries the *assets and code* of a sapling: lang keys `block.allthemodium.ancient_sapling = Ancient Sapling`, `demonic_sapling = Demonic Sapling`, `soul_sapling = Soul Sapling`; blockstates, item and block models and textures; and the class `AncientSaplingBlock` (extends vanilla `SaplingBlock`, implements `BonemealableBlock`; `mayPlaceOn` accepts ancient dirt, Ancient Grass, warped nylium and crimson nylium; `advanceTree` advances one stage, then calls its `TreeGrower`; bonemeal succeeds 45 % of the time).
> - **None of the three is registered in 2.5.8.** The jar's `ModRegistry` has no sapling entry; no class in the jar contains the string `sapling` except `TagRegistry.SAPLINGS` (a tag key); and the mod's `1.20.x` source only mentions `ANCIENT_SAPLING` in commented-out `ClientEvents` lines. The same repository's `1.21.x` branch registers all three saplings — that is not this jar.
> - The pack's Botany Pots crops `kubejs/data/botanypots/recipes/allthemodium/crop/{ancient,demonic,soul}.json` are each gated by a `bookshelf:item_exists` load condition on the matching sapling, so none of the three loads. The Ancient crop, if it did load, would drop `ancient_log_0` (33 %, 2–4 rolls), `ancient_log_1` (33 %, 1–2), `ancient_log_2` (33 %, 1–2), sticks (20 %, 1–2) and `ancient_sapling` (1 %) from a planted sapling.
> - **No crafting recipe, loot table or worldgen place in the jar or the pack gives any of the three saplings.** The only other mentions of the logs in the pack are the ProjectE EMC values (`config/ProjectE/pregenerated_emc.json`: 32 for `ancient_log_0`, `ancient_log_1` and `ancient_log_2`).

> [!warning] The tree features name a block that is not registered
> Each of the three placed features ends with `would_survive` on a sapling state that does not exist in this jar (`ancient_sapling[stage=0]`, `demonic_sapling[stage=0]`, `soul_sapling[stage=0]`). In vanilla 1.20.1 that predicate calls `BlockState.canSurvive(level, pos)` on its stored state, and `BlockState.CODEC` resolves blocks through `Registry.byNameCodec`, which errors on an unknown key. The sapling class's own `canSurvive` is also overridden to test the state it is handed against the ancient-dirt tag (rather than the block below it). **My inference:** the Ancient, Demonic and Soul Trees cannot generate naturally in this version, and the state cannot resolve at all. What a running world does with these three placed features was not tested here — the 0.0.53.3 instance's logs contain no world load — so treat natural Ancient Logs as **unverified** until checked in game. See [[Sources#Not yet checked]].

> [!info] Sourced — trees, leaves and the sapling trail
> `allthemodium-1.20.1-47.1.25-2.5.8.jar`: `data/allthemodium/worldgen/configured_feature/{ancient_tree,demonic_tree,soul_tree}.json`; `worldgen/placed_feature/{ancient_tree,demonic_tree,soul_tree}.json`; `forge/biome_modifier/allthemodium/the_other/{ancient_tree,demonic_tree,soul_tree}.json`; `loot_tables/blocks/{ancient_leaves,ancient_leaves_bottom,demonic_leaves,soul_leaves}.json`; `loot_tables/blocks/{ancient_log_0,ancient_log_1,ancient_log_2,stripped_ancient_log}.json`; `recipes/ancient_planks*.json` and `soul_planks*.json`; `assets/allthemodium/lang/en_us.json` (sapling and log names); blockstates/models/textures for the three saplings; `com/thevortex/allthemodium/blocks/AncientSaplingBlock.class`; `com/thevortex/allthemodium/registry/ModRegistry.class` (no sapling field) and `TagRegistry.class` (`SAPLINGS` only). Mod source, branch `1.20.x` (`mod_version=2.5.8`): `blocks/AncientSaplingBlock.java`, `registry/ModRegistry.java`, `events/ClientEvents.java` (commented out `ANCIENT_SAPLING`/`DEMONIC_SAPLING`/`SOUL_SAPLING` lines); branch `1.21.x`: `registry/ModRegistry.java` registers `SOUL_SAPLING`, `ANCIENT_SAPLING`, `DEMONIC_SAPLING`. Pack: `kubejs/data/botanypots/recipes/allthemodium/crop/{ancient,demonic,soul}.json`; `config/ProjectE/pregenerated_emc.json`. Vanilla/Forge classes: `WouldSurvivePredicate.test`, `BlockState.CODEC`/`Registry.byNameCodec`, `RegistryDataLoader` (`client-1.20.1-20230612.114412-srg.jar`, `forge-1.20.1-47.4.29-client.jar`).

## The Piglich and the structures

- **Piglich** (`allthemodium:piglich`) — the mod's only registered entity, and it has **no spawn egg item** ([[Spawn eggs#Which mobs it covers — and the exceptions]]). It spawns in **The Other**, in the **Ancient Pyramid** structure: the structure JSON overrides monster spawns to `allthemodium:piglich` (weight 4500, 1 per piece) and its biome tag is `allthemodium:soul_sand_valley` only. Capture one live and take it to a Fluid Laser Base for the blue-lens Ether Gas recipe ([[Ether Gas#Lenses and recipes]]); its data model is on [[Hostile Neural Networks#Data models]].
- Structures the jar adds, all in The Other (`data/allthemodium/worldgen/structure_set/`):

| Structure id | Biome(s) | Placement (random spread) |
|---|---|---|
| `allthemodium:ancient_pyramid` | `allthemodium:soul_sand_valley` | spacing 15, separation 10 |
| `allthemodium:dungeon` | `allthemodium:warped_forest` | spacing 25, separation 18 |
| `allthemodium:piglin_village` | `allthemodium:crimson_forest`, `allthemodium:the_other` | spacing 10, separation 9 |

> [!info] Sourced — Piglich and structures
> Jar `data/allthemodium/worldgen/structure/{ancient_pyramid,dungeon,piglin_village}.json`; `worldgen/structure_set/{ancient_pyramid,dungeon,piglin_village}.json`; `tags/worldgen/biome/has_structure/{ancient_pyramid_biomes,dungeon_biomes,piglin_village_biomes}.json`; `assets/allthemodium/lang/en_us.json` (`entity.allthemodium.piglich` only). Spawn and loot details: [[Spawn eggs#Which mobs it covers — and the exceptions]] and [[Ether Gas]].

## Smithing templates, food and other blocks

**Smithing templates** (all three are craftable with the previous tier / duplicate recipe, see [[Armor and weapon upgrades#Allthemodium]]):

| Template | Where the pack says it comes from |
|---|---|
| **Allthemodium Upgrade Smithing Template** | **Ancient City chests at 2.5 %** — the pack's tooltip reads *"Find me inside ancient city chests. 2.5% Chance"* and its LootJS adds the template to `minecraft:chests/ancient_city` at 0.025. The quest text says *"ancient city within suspicious clay"*; the pack's FAQ guide says *"Ancient Cities in the Lost Cities dimension. Rare in chests or from brushing suspicious clay."* |
| **Vibranium Upgrade Smithing Template** | **Treasure bastions, brushing Suspicious Soul Sand** (quest text and tooltip agree; the FAQ says the same, noting the block needs one beneath it so it does not fall) |
| **Unobtainium Upgrade Smithing Template** | **The Other's Dungeon, library rooms, in chests** — the quest text and tooltip say library rooms in the underground structure; the jar's `loot_tables/chest/library_loot.json` carries the template |

> [!warning] Template source conflict — Allthemodium template
> Three pack sources disagree on the Allthemodium upgrade template: the quest text says Ancient City **suspicious clay**, the item tooltip and the pack's LootJS say Ancient City **chests at 2.5 %**, and the in-pack FAQ guide says **Lost Cities dimension** Ancient Cities plus "brushing suspicious clay". The only mechanism actually in the pack's files is the LootJS chest modifier (`kubejs/server_scripts/lootjs/lootjs_add.js`, `minecraft:chests/ancient_city`, `randomChance(0.025)`). The jar also has a `suspicious_clay` block, a `suspicious_soul_sand` block and two brush loot tables (`allthemodium:arch` → the Allthemodium template; `allthemodium:arch2` → the Vibranium template).

**Food** — the **Allthemodium Apple** and **Allthemodium Carrot** (jar recipes, `allthemodium_apple.json` / `allthemodium_carrot.json`). The guide gives the apple 20 hunger / 80 saturation and the carrot 40 hunger / 320 saturation, both "Fast to Eat", "Can Always Eat", Absorption X and Regeneration X for 30 s; see [[Foods#Summary]] for the food bar cap note.

**Other blocks and fluids** — Ancient Stone and its polished, smooth, brick, chiselled, cracked, mossy, slab, stair and wall forms; Ancient Dirt and Ancient Grass; Ancient Bookshelf; Ancient Vines (`ancient_cavevines`, `ancient_cavevines_plant`); Ancient Herb; Soul Lava (`allthemodium:soul_lava`, a crucible heat source — [[Porcelain Crucible]]); Suspicious Clay and Suspicious Soul Sand (brushable). Ancient Dirt and Ancient Grass are in `#minecraft:dirt`, so they support Botania flowers ([[Flowers#AllTheModium — 2]]); the three Alloy blocks are added to `minecraft:beacon_base_blocks` by the pack.

> [!info] Sourced — templates, food and blocks
> `allthemodium-1.20.1-47.1.25-2.5.8.jar`: `assets/allthemodium/lang/en_us.json` (`block.allthemodium.*` names, `item.allthemodium.allthemodium_apple/carrot`), Patchouli entries `armour/allthemodium.json`, `food/{atmapple,atmcarrot}.json`, `misc/tools.json`; `assets/allthemodium/lang/en_us.json` keys under `item.allthemodium.smithing_template.*`; `data/allthemodium/loot_tables/{arch,arch2}.json`, `chest/library_loot.json`. Pack: `kubejs/assets/kubejs/lang/en_us.json` (`tooltip.kubejs.allthemodium_template`, `vibranium_template`, `unobtainium_template`); `kubejs/client_scripts/tooltips.js`; `kubejs/server_scripts/lootjs/lootjs_add.js`; `kubejs/assets/kubejs/guides/kubejs/guide/faq/02.faq_smithing_templates.md`; `config/ftbquests/quests/chapters/allthemodium.snbt` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`quest14.description1`, `quest42.description1`, `quest43.description1`); `kubejs/server_scripts/tags.js` (beacon base blocks).

## Project Infinity changes

- **Teleport Pad** — the mod's own recipe is removed (`remove_recipes.js`) and replaced by a KubeJS 3×3 recipe in `allthemodium_and_alloys.js`: 4 Netherite Pressure Plates, 4 Allthemodium Nuggets, 1 Eye of Abyss ([[The Other#How to get there]]).
- **Gears** — the mod's three gear recipes are removed and replaced by KubeJS `create3x3` recipes (8 ingots + the previous tier's gear / Netherite Ingot).
- **Alloy ingots and alloy tools** — the pack adds shapeless recipes: 2× `vibranium_allthemodium_alloy_ingot` from an Allthemodium Ingot + a Vibranium Ingot, 2× `unobtainium_vibranium_alloy_ingot` from Vibranium + Unobtainium, 2× `unobtainium_allthemodium_alloy_ingot` from Allthemodium + Unobtainium; and the five Alloy tool combination crafts.
- **Ore and raw-block loot** — eight pack overrides under `kubejs/data/allthemodium/loot_tables/blocks/` remove the Fortune bonus: one raw item per block, Silk Touch keeps the block.
- **Smithing templates** — the pack adds the Allthemodium template to `minecraft:chests/ancient_city` at a 2.5 % roll with LootJS, and adds tooltip lines naming where each of the three templates is found.
- **Alloy blocks in the beacon** — `allthemodium:vibranium_allthemodium_alloy_block`, `unobtainium_allthemodium_alloy_block` and `unobtainium_vibranium_alloy_block` join `minecraft:beacon_base_blocks`.
- **Ore processing** — the pack removes `allthemodium:mek_processing/allthemodium/ore/from_raw` and `.../deepslate_from_raw`; the pack's Draconic Evolution Fusion Crafting adds `allthemodium:unobtainium_ingot` as a WYVERN-tier recipe ([[Draconic Evolution#Project Infinity changes]]).
- **Ex Deorum hammers and other integrations** — the pack adds Allthemodium hammer upgrade chains and an Allthemodium Alloy Hammer ([[Ex Deorum]]); Mystical Agriculture's Allthemodium, Vibranium and Unobtainium seeds and essences are added by the pack's Extended Crafting tier-6 recipe scripts.

> [!info] Sourced — pack changes
> `kubejs/server_scripts/mods_recipes/allthemodium/allthemodium_and_alloys.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js` (lines for `allthemodium:teleport_pad`, the three gears, the 27 smeltery salvage recipes and the two Mekanism ore-processing records); `kubejs/server_scripts/lootjs/lootjs_add.js` lines 171–178; `kubejs/client_scripts/tooltips.js` lines 23–43; `kubejs/assets/kubejs/lang/en_us.json`; `kubejs/server_scripts/tags.js` lines 212–218; `kubejs/server_scripts/mods_recipes/exdeorum/hammers.js`; `kubejs/server_scripts/mods_recipes/extendedcrafting/seed_crafting/tier6/{allthemodium,vibranium,unobtainium}_seeds.js`; `kubejs/server_scripts/mods_recipes/draconic_evolution/add_fusion_crafting.js`.

## Sources

| Source | Supports |
|---|---|
| `allthemodium-1.20.1-47.1.25-2.5.8.jar` (local 0.0.53.3 Prism instance) | `META-INF/mods.toml`; `assets/allthemodium/lang/en_us.json`; `assets/allthemodium/patchouli_books/allthemodium_book/**`; `data/allthemodium/{recipes,smithing/*,worldgen/**,forge/biome_modifier/**,loot_tables/**,tags/**}`; `com/thevortex/allthemodium/{blocks,registry}/**` |
| Allthemodium source, branch `1.20.x` (`mod_version=2.5.8`) | [AllTheMods/Allthemodium 1.20.x](https://github.com/AllTheMods/Allthemodium/tree/1.20.x) — `AncientSaplingBlock.java` (`mayPlaceOn`, `canSurvive`, `advanceTree`); `ModRegistry.java` (no sapling); `ClientEvents.java` (commented sapling lines). Branch [`1.21.x`](https://github.com/AllTheMods/Allthemodium/tree/1.21.x) registers the three saplings |
| Local 0.0.53.3 Prism instance — pack files | `config/ftbquests/quests/chapters/allthemodium.snbt`; `config/ftbquests/quests/chapter_groups.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json`; `kubejs/assets/kubejs/lang/en_us.json`; `kubejs/client_scripts/tooltips.js`; `kubejs/server_scripts/mods_recipes/allthemodium/allthemodium_and_alloys.js`; `kubejs/server_scripts/recipe_change/{remove_recipes,replace_items}.js`; `kubejs/server_scripts/lootjs/lootjs_add.js`; `kubejs/server_scripts/tags.js`; `kubejs/server_scripts/misc.js`; `kubejs/data/allthemodium/loot_tables/blocks/*.json` (8 overrides); `kubejs/data/botanypots/recipes/allthemodium/crop/{ancient,demonic,soul}.json`; `kubejs/assets/kubejs/guides/kubejs/guide/faq/02.faq_smithing_templates.md`; `config/ProjectE/pregenerated_emc.json` |
| `client-1.20.1-20230612.114412-srg.jar`, `forge-1.20.1-47.4.29-client.jar` (local Prism libraries) | `WouldSurvivePredicate.test` (`BlockState.canSurvive` on the stored state); `BlockState.CODEC` / `Registry.byNameCodec` (unknown key is an error); `RegistryDataLoader` (per-file worldgen decode errors are collected and fail the load) |

Specific files read for **[[Allthemodium]]** are listed in the Sourced callouts above. Nothing on this page was measured in a running world.

## Related

- [[The Other]] — the dimension, the Teleport Pad destinations and the pad recipe
- [[Armor and weapon upgrades#Allthemodium]] — the armour and weapon upgrade rows
- [[Tools]] — the Allthemodium tool stat tables
- [[Spawn eggs#Which mobs it covers — and the exceptions]] — the Piglich and its missing spawn egg
- [[Ether Gas]] — the Piglich's Laser Drill recipe
- [[Hostile Neural Networks]] — the Piglich data model
- [[Mining Dimension]] — JAMD's separate Mining Dimension
- [[Home]]
