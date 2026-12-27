---
type: mod
title: Extended Crafting
summary: "Extended Crafting: Expanded 6.2.0 overview: tiered crafting tables, Combination Crafting, Ender and Flux Crafting, the Quantum Compressor, singularities and the pack's recipe changes."
keywords:
  - extended crafting
  - extendedcrafting
  - crafting table
  - basic crafting table
  - advanced crafting table
  - elite crafting table
  - ultimate crafting table
  - epic crafting table
  - legendary crafting table
  - combination crafting
  - crafting core
  - pedestal
  - ender crafting
  - ender crafter
  - ender alternator
  - flux crafting
  - flux crafter
  - flux alternator
  - quantum compressor
  - singularity
  - black iron
  - catalyst
  - component
  - luminessence
mod: Extended Crafting
mod_version: 1.20.1-6.2.0
mod_id: extendedcrafting
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-27
tags:
  - mod/extended-crafting
  - guide
---

# Extended Crafting

> [!abstract] In one line
> Extended Crafting: Expanded 6.2.0 overview: tiered crafting tables, Combination Crafting, Ender and Flux Crafting, the Quantum Compressor, singularities and the pack's recipe changes.

**Extended Crafting: Expanded** (`extendedcrafting`, **6.2.0**, by WithersChat with BlakeBr0, MIT — the jar manifest titles it *Extended Crafting: Expanded Plus*, and the pack's Welcome! text calls it *Extended Crafting: Expanded Reforked*) adds oversized crafting tables, in-world **Combination Crafting**, **Ender** and **Flux Crafting**, the **Quantum Compressor** with **Singularities**, and the catalysts and components those recipes use. This page is the folder's overview of the blocks and their controls; the full Combination Crafting detail is on [[Crafting Core]].

## On this page

- [[#At a glance]]
- [[#Tiered crafting tables]]
- [[#Combination Crafting]]
- [[#Ender and Flux Crafting]]
- [[#Quantum Compressor and singularities]]
- [[#Utility items and materials]]
- [[#Project Infinity changes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Mod | Extended Crafting: Expanded **6.2.0** (`extendedcrafting`), MIT; jar `ExtendedCrafting-1.20.1-6.2.0.jar` |
| Crafting tables | Six tiers — **Basic 3×3**, **Advanced 5×5**, **Elite 7×7**, **Ultimate 9×9**, **Epic 11×11**, **Legendary 13×13** |
| Combination Crafting | **Crafting Core** + **Pedestals**; **5,000,000 FE** buffer, **500 FE/t** default rate |
| Ender Crafting | **Ender Crafter** + **Ender Alternators**; no FE; default craft **60 s**, each alternator **−1%** |
| Flux Crafting | **Flux Crafter** + **Flux Alternators**; each alternator holds **80,000 FE** and feeds **400 FE/t** |
| Quantum Compressor | **10,000,000 FE** buffer, **5,000 FE/t** while crafting; default singularity **25,000 items + 5,000,000 FE** |
| Auto tables | **Off** in this pack — `autoTablesEnabled = false` |
| Quest chapter | **Extended Crafting** in the Production group (`extended_crafting.snbt`, `order_index: 11`) |

> [!info] Sourced — identity and config
> `ExtendedCrafting-1.20.1-6.2.0.jar`: `META-INF/MANIFEST.MF` (`Implementation-Version: 6.2.0`, `Specification-Title: Extended Crafting: Expanded Plus`, `Specification-Vendor: BOLT_M4G1C, WithersChat, BlakeBr0`); `META-INF/mods.toml` (`modId="extendedcrafting"`, `displayName="Extended Crafting: Expanded"`, `authors="WithersChat, BlakeBr0 (original author)"`, `license="MIT"`); `assets/extendedcrafting/lang/en_us.json` (`book.extendedcrafting.entry.*` guide text; `block.extendedcrafting.*` names). Config values: local 0.0.53.3 Prism instance `config/extendedcrafting-common.toml`. Quest chapter: `config/ftbquests/quests/chapters/extended_crafting.snbt` (`filename: "extended_crafting"`, `order_index: 11`). Pack name: `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.welcome_2.quest3.description1`).

## Tiered crafting tables

Right-click a table to open it: it is a crafting grid of the tier's size, **it keeps its inventory when closed**, and its output slot works like a crafting table's. The mod's own guide says the tiers are 3×3, 5×5, 7×7, 9×9, 11×11 and 13×13. A `shaped_table` recipe only fits a table of its size — JEI notes `Requires Tier <n> Crafting Table`. The **Basic Crafting Table** also accepts vanilla recipes (`useVanillaRecipes = true`).

| Tier | Block id | Grid | How it is made in Project Infinity |
|---|---|---|---|
| Basic | `extendedcrafting:basic_table` | 3×3 | **No recipe** — see below; treat as unobtainable |
| Advanced | `extendedcrafting:advanced_table` | 5×5 | PneumaticCraft **Pressure Chamber** recipe added by the pack (`add_pressure_chamber.js`) |
| Elite | `extendedcrafting:elite_table` | 7×7 | Pack `shaped_table` recipe crafted on the **Advanced** table (`tablecrafting.js`) |
| Ultimate | `extendedcrafting:ultimate_table` | 9×9 | Pack `shaped_table` recipe crafted on the **Elite** table |
| Epic | `extendedcrafting:epic_table` | 11×11 | Pack `shaped_table` recipe crafted on the **Ultimate** table |
| Legendary | `extendedcrafting:legendary_table` | 13×13 | Pack `shaped_table` recipe crafted on the **Epic** table |

**Auto Crafting Tables** (Basic → Legendary) exist in the jar, but the pack's config sets `autoTablesEnabled = false` and the pack's `remove_recipes.js` removes `extendedcrafting:basic_auto_table`. PackagedExtendedCrafting's crafter recipes are rewritten to use the plain tables instead of the auto tables (`replace_items.js`).

> [!info] Sourced — tables
> `ExtendedCrafting-1.20.1-6.2.0.jar` → `assets/extendedcrafting/lang/en_us.json`: `book.extendedcrafting.entry.tables.page.1` ("tiered crafting tables that come in 3x3, 5x5, 7x7, 9x9, 11x11, and 13x13 sizes … hold their inventories when closed"), `book.extendedcrafting.entry.auto_tables.page.1`–`3`, `tooltip.extendedcrafting.requires_table`, `jei.category.extendedcrafting.*_crafting`; classes `block/{Basic,Advanced,Elite,Ultimate,Epic,Legendary}TableBlock`, `client/screen/*TableScreen`, `container/*TableContainer`; recipe JSONs `data/extendedcrafting/recipes/{basic,advanced,elite,ultimate,epic,legendary}_table.json`. Pack/mod config: `config/extendedcrafting-common.toml` (`useVanillaRecipes = true`, `autoTablesEnabled = false`, `enabled = true`). Pack: `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/tablecrafting.js` (four recipes: `extendedcrafting:elite_table`, `ultimate_table`, `epic_table`, `legendary_table`), `kubejs/server_scripts/mods_recipes/pneumaticcraft/add_pressure_chamber.js` (the Advanced Table pressure-chamber recipe), `kubejs/server_scripts/recipe_change/remove_recipes.js` (all six tables and `basic_auto_table` in the output removal list), `kubejs/server_scripts/recipe_change/replace_items.js` (PackagedExtendedCrafting inputs changed from auto tables to plain tables). The Basic Crafting Table's jar recipe is removed by `remove_recipes.js` and no pack script re-adds it — **unobtainable in Project Infinity** ([[Editing rules#The rules]] rule 13).

## Combination Crafting

A **Crafting Core** with **Pedestals** around it, all supplied with **FE**. Full mechanics — slot handling, 7×7 pedestal rule, recipe matching, power and progress, automation — are on **[[Crafting Core]]**. The controls in short:

- **Core:** right-click the **top face** with an item to place one centre item; right-click the top face again to eject it; right-click any other face opens the status GUI (`Pedestals: N`, `FE Cost`, `FE Rate`, progress, stored FE).
- **Pedestals:** right-click an empty Pedestal with an item to place one; right-click an occupied one to eject it. They must be on the **same Y level** as the Core, within a **3-block radius** (the 7×7 square).
- **Power:** any Forge Energy connection to the Core; **5,000,000 FE** buffer and **500 FE/t** default rate in this pack. The craft starts by itself once the items match a recipe.

The pack's combination recipes are KubeJS (`type: 'extendedcrafting:combination'`) across its `mods_recipes` scripts; JEI lists them under **Combination Crafting**.

> [!info] Sourced — combination crafting
> `assets/extendedcrafting/lang/en_us.json`: `book.extendedcrafting.entry.combination.page.1`–`2`; `screen.extendedcrafting.crafting_core.*`; `jei.category.extendedcrafting.combination`. `config/extendedcrafting-common.toml`: `[Combination Crafting]` `powerCapacity = 5000000`, `powerRate = 500`, `enabled = true`. Block ids and the full rule list: [[Crafting Core]]. Pack recipes: `kubejs/server_scripts/mods_recipes/` (searches for `extendedcrafting:combination` — e.g. the extendedcrafting seed-crafting scripts and other mod folders).

## Ender and Flux Crafting

Both are 3×3-grid crafters that **draw their speed from alternator blocks placed around them**. Alternators may go anywhere within a **3-block radius** of the crafter — above, below or beside (the quest text calls this a 7×7×7 area with the crafter in the centre).

| | Ender Crafting | Flux Crafting |
|---|---|---|
| Crafter | **Ender Crafter** (`extendedcrafting:ender_crafter`) | **Flux Crafter** (`extendedcrafting:flux_crafter`) |
| Alternator | **Ender Alternator** (`extendedcrafting:ender_alternator`) | **Flux Alternator** (`extendedcrafting:flux_alternator`) |
| Power source | none — Ender Alternators draw time from the void | **FE** — Flux Alternators store 80,000 FE each and supply 400 FE/t to the crafter |
| Base craft time | **60 s** (`defaultTimeRequired = 60`) | wait-based, with the crafter pulling FE from the alternators |
| Alternator effect | each alternator cuts the time required by **1%** (`alternatorEffectiveness = 0.01`) | more alternators = faster; each feeds up to **400 FE/t** (`defaultPowerRate = 400`) |
| Auto version | **Auto Ender Crafter** — enabled; 500,000 FE buffer; auto-insert 100 FE/t | **Auto Flux Crafter** — enabled; 500,000 FE buffer; auto-insert 100 FE/t |
| JEI category | `extendedcrafting:ender_crafting` | `extendedcrafting:flux_crafting` |

**How to use one:** place the crafter, put the recipe's 3×3 items in its grid (right-click to open it), and surround it with alternators inside the 3-block radius. The craft completes on its own; the result appears in the output slot (the auto versions pull items in and can be piped out through their item handlers).

> [!info] Sourced — ender and flux crafting
> `assets/extendedcrafting/lang/en_us.json`: `book.extendedcrafting.entry.ender_crafting.page.1`–`2` and `flux_crafting.page.1`–`2` ("anywhere around … in a 3 block radius. Even above or below!"); `jei.category.extendedcrafting.{ender_crafting,flux_crafting}`. `config/extendedcrafting-common.toml`: `[Ender Crafting]` `defaultTimeRequired = 60`, `alternatorEffectiveness = 0.01`, `autoCrafterPowerCapacity = 500000`, `autoCrafterInsertPowerRate = 100`, `enabled = true`, `autoCrafterEnabled = true`; `[Flux Crafting]` `defaultPowerRate = 400`, `powerCapacity = 80000`, `autoCrafterPowerCapacity = 500000`, `autoCrafterInsertPowerRate = 100`, `enabled = true`, `autoCrafterEnabled = true`. Jar recipes `data/extendedcrafting/recipes/{ender_crafter,ender_alternator,flux_crafter,flux_alternator,auto_ender_crafter,auto_flux_crafter}.json`. Pack: `kubejs/server_scripts/mods_recipes/extendedcrafting/ender_crafting/add_ender_crafting.js` (pack Ender Crafting recipes, including `extendedcrafting:shaped_ender_crafter` and `shaped_flux_crafter`); quest text `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.extended_crafting.quest14.description1–2` — Ender Alternators in a 7×7×7 area; `quest32.description1` — Flux Crafter).

## Quantum Compressor and singularities

The **Quantum Compressor** (`extendedcrafting:compressor`) is the powered compression machine. Its controls, from the mod's guide:

- Right-click to open its GUI. A **catalyst** goes in the **left-most slot** and is **not consumed**.
- Items put into the input are absorbed into an internal **buffer** (the blue bar); the compressor starts crafting once the buffer holds enough of the recipe's items and it has FE. It uses power **only while crafting** — **10,000,000 FE** buffer, **5,000 FE/t** by default.
- The **eject button** above the input slot returns what is in the buffer as items.
- The **lock button** beside the input buffer toggles **Limited Input** / **Unlimited Input** (by default the buffer only holds as many items as the current recipe needs).
- **Breaking the block loses everything in the buffer** — eject first if the materials matter.

**Singularities:** the mod ships **81** singularity definitions in `config/extendedcrafting/singularities/`. Defaults are **25,000 items** and **5,000,000 FE** per singularity with the **Ultimate Catalyst** as catalyst (`defaultMaterialsRequired = 25000`, `defaultPowerRequired = 5000000`, `defaultCatalyst = extendedcrafting:ultimate_catalyst`, `defaultRecipes = true`, `enabled = true`). The default Ultimate Singularity recipe is switched off (`ultimateSingularityRecipe = false`) and the pack adds its own in `endgame_items/ultimate_singularity.js`.

> [!info] Sourced — compressor and singularities
> `assets/extendedcrafting/lang/en_us.json`: `book.extendedcrafting.entry.compression.page.1`–`3` and `singularities.page.1` ("Items placed inside the Quantum Compressor go into an internal buffer … the blue bar"; "catalyst … left-most slot and does not get used up"; "press the eject button above the input slot to get them back"; "Breaking the block will cause those items to get lost forever"; the lock button); `tooltip.extendedcrafting.{limited_input,unlimited_input}`, `jei.category.extendedcrafting.compressor`. `config/extendedcrafting-common.toml`: `[Quantum Compression]` `powerCapacity = 10000000`, `powerRate = 5000`, `enabled = true`; `[Singularities]` values above. `config/extendedcrafting/singularities/` (81 JSON files). Pack: `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/quantum_compressor.js` (the pack's 7×7 `shaped_table` recipe for the compressor), `.../ultimate_singularity.js`. The mod's own `compressor` recipe is in `remove_recipes.js`'s output removal list and is replaced by the pack's `shaped_table` recipe.

## Utility items and materials

| Item / block | What it does / how to use it |
|---|---|
| **Handheld Crafting Table** (`extendedcrafting:handheld_table`) | A portable crafting table item — right-click to open a 3×3 grid. Enabled (`handheldWorkbench = true`) |
| **Recipe Maker** (`extendedcrafting:recipe_maker`) | Copies the recipe laid out in its grid to the clipboard (`Copied recipe to clipboard`); config `useNBT = true`, `useTags = false`, `enabled = true` |
| **Guide book** (`extendedcrafting:guide_book`, Patchouli book `extendedcrafting:guide`) | The mod's own guide — shapeless **Book + Black Iron Ingot** |
| **Black Iron** slate / frame / block / ingot | The mod's base material line; slate and frame build machines; **Black Iron Frame** is the centre of the Crafting Core recipe |
| **Catalysts and Components** — basic, advanced, elite, ultimate, epic; redstone, enhanced redstone, ender, enhanced ender, crystaltine, the ultimate | Ingredients for the tables, machines and recipes; the catalysts are the tier markers (`basic_catalyst`, `advanced_catalyst`, `elite_catalyst`, `ultimate_catalyst`, `epic_catalyst` …) and the components are their matching parts |
| **Ingots and blocks** — redstone, enhanced redstone, ender, enhanced ender, crystaltine, the ultimate; Luminessence; Flux Star; Ender Star; Nether Star Block | Crafted materials and storage blocks; block ↔ ingot compression recipes exist in the jar |
| **Singularities** — 81 material singularities + Ultimate Singularity | Quantum Compressor outputs; the Ultimate Singularity is made from the other singularities in the Ultimate Crafting Table |

> [!info] Sourced — items
> `assets/extendedcrafting/lang/en_us.json`: `item.extendedcrafting.*`, `block.extendedcrafting.*`, `book.extendedcrafting.*`, `message.extendedcrafting.copied_recipe`, `tooltip.extendedcrafting.*`; jar recipes `guide_book.json`, `handheld_table.json`, `pedestal.json`, `frame.json`, `crafting_core.json`, `*_catalyst.json`, `*_component.json`, block/uncraft/recraft files; `config/extendedcrafting-common.toml` (`[General] handheldWorkbench = true`; `[Recipe Maker] useNBT = true`, `useTags = false`, `enabled = true`). Pack: `kubejs/server_scripts/kubejs_materials.js` (48 Black Iron Ingots from 4 Compressed Slate + 4 HDPE Sheet + Wyvern Core), `kubejs/server_scripts/misc.js` (9 Crystaltine Ingots from a Crystaltine Block; Redstone Ingot 3×3 from Iron Ingot + Redstone), `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/crystaltine_ingot.js` (new shaped_table Crystaltine Ingot recipe).

## Project Infinity changes

- **Every vanilla Extended Crafting table recipe is removed** (`remove_recipes.js`: basic, advanced, elite, ultimate, epic, legendary tables and `basic_auto_table`), and so are `black_iron_ingot`, `redstone_ingot`, `crystaltine_ingot` and the compressor's own recipe. **Elite, Ultimate, Epic and Legendary tables**, the **Advanced Table** (Pressure Chamber) and the **compressor** are re-added by pack scripts. The **Basic Crafting Table** has no replacement.
- **Auto Crafting Tables are disabled** (`autoTablesEnabled = false`); PackagedExtendedCrafting's recipes point at the plain tables instead.
- **Materials re-added:** Black Iron Ingot (48 at a time, `kubejs_materials.js`), Redstone Ingot (3×3 iron + redstone, `misc.js`), Crystaltine Ingot (9 from Crystaltine Block, `misc.js`; plus a shaped_table recipe in `crystaltine_ingot.js`).
- **Large recipe set added:** the pack's `kubejs/server_scripts/mods_recipes/extendedcrafting/` folder has **104 script files** — `shaped_table` and `shapeless_table` recipes (108 + 16 type occurrences), `combination` recipes (8 in this folder, plus others under other mod folders), Ender Crafting recipes, endgame items, seed crafting, Voidminer and HNN extras.
- **Mod guide book:** the mod ships its Patchouli guide (`Extended Crafting`), crafted with Book + Black Iron Ingot.

> [!info] Sourced — pack changes
> Local 0.0.53.3 Prism instance: `kubejs/server_scripts/recipe_change/remove_recipes.js` (the `removeRecipebyOutput` list and `removeRecipebyType`), `kubejs/server_scripts/recipe_change/replace_items.js`, `kubejs/server_scripts/misc.js`, `kubejs/server_scripts/kubejs_materials.js`, `kubejs/server_scripts/mods_recipes/pneumaticcraft/add_pressure_chamber.js`, `kubejs/server_scripts/mods_recipes/extendedcrafting/**` (104 `.js` files; `endgame_items/{tablecrafting,quantum_compressor,crystaltine_ingot,ultimate_singularity}.js`), `config/extendedcrafting-common.toml`.

## Sources

| Source | Supports |
|---|---|
| `ExtendedCrafting-1.20.1-6.2.0.jar` (local 0.0.53.3 Prism instance) | `META-INF/MANIFEST.MF`, `META-INF/mods.toml`; `assets/extendedcrafting/lang/en_us.json`; `assets/extendedcrafting/patchouli_books/guide/**`; `data/extendedcrafting/recipes/**` (93 files, 53 shaped + 34 shapeless + 2 shaped_ender_crafter + 2 shaped_flux_crafter + 1 shaped_table + 1 ultimate_singularity); block/container/screen classes |
| `config/extendedcrafting-common.toml`; `config/extendedcrafting-client.toml`; `config/extendedcrafting/singularities/` (81 files) | All config values quoted above |
| `kubejs/server_scripts/mods_recipes/extendedcrafting/**`; `kubejs/server_scripts/mods_recipes/pneumaticcraft/add_pressure_chamber.js`; `kubejs/server_scripts/recipe_change/{remove_recipes,replace_items}.js`; `kubejs/server_scripts/{misc,kubejs_materials}.js` | Pack recipes, removals and replacements |
| `config/ftbquests/quests/chapters/extended_crafting.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json` | The Extended Crafting quest chapter and its Ender/Flux Crafting text |

> [!info] Sourced
> Read from the local 0.0.53.3 Prism instance on 27 Dec 2026: the `ExtendedCrafting-1.20.1-6.2.0.jar` manifest, `mods.toml`, lang keys, guide text and recipe JSONs; the instance's `config/extendedcrafting-common.toml`, `config/extendedcrafting/singularities/` and `kubejs/` scripts and quest files. Nothing here was measured in a running world.

## Related

- [[Crafting Core]] — the full Combination Crafting guide (pedestal rules, recipe matching, power, automation)
- [[Machines and Automation]] — Actually Additions machines
- [[Home]] — the vault index
- [[Vault map]] — folder map and progress

Back to [[Home]].
