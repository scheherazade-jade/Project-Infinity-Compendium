---
type: reference
title: Floating flowers
summary: "Botania's floating flowers: the 16 light-emitting decorative islands, the 52 floating flower forms (and 6 MythicBotany ones), their recipes, restyling and island effects."
keywords:
  - floating flowers
  - floating flower
  - floating_flower
  - botania
  - floating gourmaryllis
  - floating flower recipe
  - decorative
  - island type
  - glimmering flower
  - shiny flower
  - pasture seeds
  - snowball
  - light 15
mod: Botania
mod_version: 1.20.1-456-FORGE
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-27
tags:
  - mod/botania
  - flowers
  - reference
---

# Floating flowers

> [!abstract] In one line
> Botania's floating flowers: the 16 light-emitting decorative islands, the 52 floating flower forms (and 6 MythicBotany ones), their recipes, restyling and island effects.

"Floating flowers" is the name of **two different things** in Botania: the 16 coloured **Floating Flower** decorative blocks (`botania:<colour>_floating_flower`), and the **floating form** of every generating and functional flower (`botania:floating_<flower>`). Neither is planted: both sit against any block face, stay if the clicked block is removed, and can be waterlogged — the placement rules are in [[Flowers#Floating flowers]].

## On this page

- [[#The two kinds]]
- [[#The decorative Floating Flowers]]
- [[#The floating forms of flowers]]
- [[#Island types and restyling]]
- [[#In this pack]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## The two kinds

| | Decorative Floating Flower | Floating form of a flower |
|---|---|---|
| Items | 16: `botania:<colour>_floating_flower` ("Floating Red Flower" …) | 52 in Botania: `botania:floating_<flower>`; 6 in MythicBotany: `mythicbotany:<flower>_floating` |
| What it does | Decoration; emits **light 15**; the island top can be restyled | Does the flower's own job on a floating island; the island top can be restyled |
| How you get it | Glimmering Flower + Pasture Seeds + Dirt, stacked vertically | Shapeless: any floating flower + the flower |
| Normal form? | No — floating only | Yes: the planted flower it was made from |

> [!info] Sourced
> Names and ids: `block.botania.<colour>_floating_flower` and `block.botania.floating_*` in `assets/botania/lang/en_us.json` inside the shipped `Botania-1.20.1-456-FORGE.jar`. Counts: the jar has 16 `<colour>_floating_flower` recipes and **52** `floating_*.json` recipes; `kubejs/server_scripts/mods_recipes/botania/reverse_floating.js` lists the same 52, and `kubejs/server_scripts/mods_recipes/mythicbotany/reverse_floating.js` lists 6 (exoblaze, wither_aconite, aquapanthus, hellebore, raindeletia, petrunia). Guide entry: `botania.entry.shinyFlowers` = "Floral variants".

## The decorative Floating Flowers

**16 colours**, `botania:<colour>_floating_flower`. Each is a shaped recipe, one of each:

| Position (top to bottom) | Item |
|---|---|
| Top | the colour's **Glimmering Flower** — `botania:<colour>_shiny_flower` |
| Middle | **Pasture Seeds** — `botania:grass_seeds` |
| Bottom | Dirt — `minecraft:dirt` |

- A Glimmering Flower is itself shapeless: **2 glowstone dust + 1 Mystical Flower** of the colour.
- The block emits **light 15** (the same as glowstone) — see [[Blocks by colour]].
- The Botania guide calls it *"a miniature floating island that emits light and looks quite fancy indeed"*; the flower it displays is that colour's Glimmering Flower.
- It has no function beyond looking good and emitting light, and breaking it returns the same block.

> [!info] Sourced
> Recipes: `data/botania/recipes/<colour>_floating_flower.json` — pattern `"F"`, `"S"`, `"D"` with `F` = `botania:<colour>_shiny_flower`, `S` = `botania:grass_seeds`, `D` = `minecraft:dirt` — and `data/botania/recipes/<colour>_shiny_flower.json` (two glowstone dust + `botania:<colour>_mystical_flower`). Light: [[Blocks by colour]] (`botania:<colour>_floating_flower`, 15). Guide: `botania.page.shinyFlowers0` and `shinyFlowers3`. Display flower: `FloatingFlowerBlockEntity.getDisplayStack()` returns the matching shiny flower. Loot: `data/botania/loot_tables/blocks/red_floating_flower.json` drops the block itself. Botania's own lang string for the floating-craft recipe category is `botania.nei.floatingFlowers` = "Floating Flowers".

## The floating forms of flowers

The **floating form** of a generating or functional flower is a shapeless craft:

- **any floating flower** — any item in `#botania:floating_flowers` — plus the flower you want = the floating form.

`#botania:floating_flowers` is the 16 decorative Floating Flowers plus every special floating flower (its sub-tags are `mundane_floating_flowers` and `special_floating_flowers`), so you can start from any existing floating flower, planted form or decorative block. The guide's wording: crafting a Floating Flower with a Functional or Generating Flower *"will plant the latter on the former, yielding the looks and properties of a Floating Flower and the effects of the other flower, all rolled into one tiny island."*

Mechanically it is the same flower. Its block class `FloatingSpecialFlowerBlock` extends `FloatingFlowerBlock` and creates the flower's own `SpecialFlowerBlockEntity` with `setFloating(true)`, ticking it through the normal `SpecialFlowerBlockEntity::commonTick`. Its mana buffer, range, costs, timers and wand modes are the flower's own, so every number in [[Generating Flowers]] and [[Producing Flowers]] applies to its floating form unchanged. Breaking it returns the floating flower item, with the flower's saved block-entity state where the loot table copies it (for example `floating_gourmaryllis` copies `lastFoods`, `lastFoodCount` and `streakLength`).

The 6 **MythicBotany** flowers have floating forms too (`mythicbotany:<flower>_floating` — Floating Exoblaze, Floating Wither Aconite, Floating Aquapanthus, Floating Hellebore, Floating Raindeletia, Floating Petrunia). This pack adds a reverse craft for them as well as for Botania's 52.

> [!info] Sourced
> Shapeless recipes `data/botania/recipes/floating_<flower>.json` (52 files: `#botania:floating_flowers` + the flower). Tags `data/botania/tags/items/floating_flowers.json` → `#botania:mundane_floating_flowers` + `#botania:special_floating_flowers`; `mundane_floating_flowers.json` lists the 16 colours; `special_floating_flowers.json` → misc + generating + functional. Guide: `botania.page.shinyFlowers3`. [`FloatingSpecialFlowerBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/FloatingSpecialFlowerBlock.java) — extends `FloatingFlowerBlock`, `newBlockEntity` calls `te.setFloating(true)`, `getTicker` returns `SpecialFlowerBlockEntity::commonTick`. Loot: `data/botania/loot_tables/blocks/floating_gourmaryllis.json`. MythicBotany names: `block.mythicbotany.*_floating` in `MythicBotany-1.20.1-4.0.4.jar`'s `en_us.json`.

## Island types and restyling

Every floating flower carries an **island type** in its block entity — the island's top. Right-click the block to change it:

| Held item | Island type | Effect on a floating special flower |
|---|---|---|
| **Pasture Seeds** `botania:grass_seeds` | GRASS | the default; no delay |
| **Boreal Seeds** `botania:podzol_seeds` | PODZOL | **+5 ticks** item-pickup delay |
| **Infestation Spores** `botania:mycelium_seeds` | MYCEL | **+10 ticks** item-pickup delay |
| **Dry Pasture Seeds** `botania:dry_seeds` | DRY | none |
| **Golden Pasture Seeds** `botania:golden_seeds` | GOLDEN | none |
| **Vivid Pasture Seeds** `botania:vivid_seeds` | VIVID | none |
| **Scorched Pasture Seeds** `botania:scorched_seeds` | SCORCHED | none |
| **Infused Pasture Seeds** `botania:infused_seeds` | INFUSED | none |
| **Mutated Pasture Seeds** `botania:mutated_seeds` | MUTATED | none |
| **Snowball** `minecraft:snowball` | SNOW | none |

- **One item is consumed** per change (none in Creative). Clicking with the island type it already has does nothing and costs nothing.
- The restyle works on Botania's floating flowers — both the decorative blocks and the floating forms of its generating and functional flowers — because both share `FloatingFlowerBlock.use`.
- On a **decorative** Floating Flower the island type is purely visual.
- On a **floating generating or functional flower** the island type stands in for the block underneath: `SpecialFlowerBlockEntity.getModulatedDelay()` returns **5 extra ticks** for PODZOL and **10 extra ticks** for MYCEL — the same delay a planted flower gets from Podzol or Mycelium below it — before the flower will act on a dropped item. Every other island type returns 0, like a planted flower on grass. That is the only gameplay place the island type is read; the rest is model and render data — **My inference** from a scan of the jar's classes for `IslandType` / `getIslandType`, which finds the client model classes and the renderer besides the ones named here.
- A floating flower is **never on Enchanted Soil**: `isOnSpecialSoil()` returns false when floating, so the double-speed tick does not apply to it.

> [!info] Sourced
> [`FloatingFlowerBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/decor/FloatingFlowerBlock.java) — `use` (snowball → `IslandType.SNOW`; a `FloatingFlowerVariant` item → its `IslandType`; `type != flower.getIslandType()`; `stack.shrink(1)` unless `instabuild`). [`FloatingFlower.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block/FloatingFlower.java) — the ten `IslandType`s: GRASS, PODZOL, MYCEL, SNOW, DRY, GOLDEN, VIVID, SCORCHED, INFUSED, MUTATED. [`FloatingFlowerImpl.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block/FloatingFlowerImpl.java) — default `GRASS`. [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) — `getModulatedDelay()` (PODZOL +5, MYCEL +10 when floating; the planted path reads the block below), `isOnSpecialSoil()` (`false` when floating), `getRenderData()` returns the island type.

## In this pack

- **Reverse craft (pack-added).** `kubejs/server_scripts/mods_recipes/botania/reverse_floating.js` adds a shapeless recipe turning each of the 52 floating forms back into its planted flower (`botania:floating_<flower>` → `botania:<flower>`); `kubejs/server_scripts/mods_recipes/mythicbotany/reverse_floating.js` does the same for the 6 MythicBotany flowers. The 16 decorative Floating Flowers have no planted form and are in neither script.
- **No other recipe change.** No KubeJS script overrides the 16 decorative Floating Flowers or their recipes.
- **No ProjectE EMC** for any floating flower, and **no quest** names one.
- The Rechiseled top-face mixin does not touch floating flowers — they are not `BushBlock`s ([[Flowers#Floating flowers]]).

> [!info] Sourced
> 0.0.53.3 instance: the two `reverse_floating.js` scripts; `kubejs/` and `config/` searched for `floating_flower` (no other recipe override); `config/ProjectE/pregenerated_emc.json` (no `floating` entry); `config/ftbquests/quests/chapters/` (none).

## Pitfalls

- **Not planted.** Floating flowers need no grass or dirt; they go against any block face and can be waterlogged. See [[Flowers#Floating flowers]].
- **Right-clicking with a seed restyles and consumes it** — do not carry seed stacks while tidying up floating flowers.
- **Island type resets on break.** No floating-flower loot table copies the island-type tag to the dropped item, so a restyled flower comes back as the default GRASS island after breaking and replacing it.
- **Floating means no soil bonus.** `isOnSpecialSoil()` is false when floating, so Enchanted Soil's double-speed tick never applies.
- **There is no planted form of the 16 decorative Floating Flowers** — the reverse craft covers only the 52 Botania flowers and the 6 MythicBotany ones.

> [!info] Sourced
> Placement: [[Flowers#Floating flowers]]. Restyle: `FloatingFlowerBlock.use`. Loot: the 16 `<colour>_floating_flower` loot tables drop the block with no `copy_nbt`, and none of the 52 `floating_*` loot tables mentions the `floating` tag; `FloatingFlowerImpl` defaults to `GRASS`. Soil: `SpecialFlowerBlockEntity.isOnSpecialSoil()`. Reverse script: `kubejs/server_scripts/mods_recipes/botania/reverse_floating.js`.

## Sources

- Botania tag `release-1.20.1-456`: [`FloatingFlowerBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/decor/FloatingFlowerBlock.java), [`FloatingSpecialFlowerBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/FloatingSpecialFlowerBlock.java), [`FloatingFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/block_entity/FloatingFlowerBlockEntity.java), [`FloatingFlower.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block/FloatingFlower.java), [`FloatingFlowerImpl.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block/FloatingFlowerImpl.java), [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java), [`GrassSeedsItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/GrassSeedsItem.java).
- Shipped `Botania-1.20.1-456-FORGE.jar` and `MythicBotany-1.20.1-4.0.4.jar` (0.0.53.3 instance): recipes, tags, loot tables and lang strings named above.
- Pack: `kubejs/server_scripts/mods_recipes/botania/reverse_floating.js`, `kubejs/server_scripts/mods_recipes/mythicbotany/reverse_floating.js`, `config/ProjectE/pregenerated_emc.json`, `config/ftbquests/quests/chapters/`.
- Vault: [[Blocks by colour]] — floating flower light level; [[Flowers#Floating flowers]] — placement.
- Full evidence list: [[Sources]] — the *Files read for Pasture Seeds and Floating flowers* block.

## Related

- [[Pasture Seeds]] — the seed family that crafts and restyles floating flowers
- [[Flowers]] — the flower index and where planted flowers can go
- [[Generating Flowers]] · [[Producing Flowers]] — the flowers that have floating forms
- [[Home]]

Back to [[Home]].
