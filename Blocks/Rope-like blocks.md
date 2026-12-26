---
type: index
title: Rope-like blocks
summary: "Rope, chain, ladder, thread and root-strand blocks in Project Infinity 0.1 that you can obtain in survival and place, with recipes and placement."
keywords:
  - rope
  - rope-like
  - rope ladder
  - roped ladder
  - roped bone block
  - chain
  - chains
  - ladder
  - ladders
  - thread
  - root strands
  - fishing net
  - lead
  - climbable
  - blocks
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-26
tags:
  - blocks
  - reference
---

# Rope-like blocks

> [!abstract] In one line
> Rope, chain, ladder, thread and root-strand blocks in Project Infinity 0.1 that you can obtain in survival and place, with recipes and placement.

This is the rope-like reference in [[Blocks]]. Every placeable block on this page can be made or found in survival in Project Infinity 0.1; each table gives how to get it and how it is placed. Rope-like items that are not blocks come after the placeables.

**What counts as rope-like:** a block whose name, model or texture reads as rope, chain, a rope lashing, a rope ladder, a thread or a root strand; ladders are included because a ladder is the placeable climbing form the rope ladders use. That grouping is **My inference** — the pack defines no rope-like tag or category. Vines, scaffolding, cobwebs and plain iron bars are not counted; see [[#Near misses and exclusions]].

> [!info] Sourced — how the tables were built
> Recipes and final 0.0.53.3 recipe availability were read from the mod jars in the local 0.0.53.3 Prism instance and the pack's KubeJS scripts, and cross-checked against ForgeBase's 0.0.53.3 item pages (the server's final recipes after all pack scripts ran). Placement facts (`facing`, `axis`, `waterlogged`, climbable tag, connections) come from each jar's blockstates and block tags, the block classes, and the pack config. Vanilla facts come from the Minecraft 1.20.1 client jar and the Minecraft Wiki. The exact jars, files and links are in [[Sources#Rope-like blocks]]. Read 26 Dec 2026.

## On this page

- [[#At a glance]]
- [[#Rope ladders and rope-bound blocks (Chipped)]]
- [[#Chains]]
- [[#Ladders]]
- [[#Thread and root strands (Twilight Forest)]]
- [[#Rope and net blocks (Cyclic)]]
- [[#Rope-like items that are not placed]]
- [[#Near misses and exclusions]]
- [[#Related]]

## At a glance

**Rope, chain and thread blocks**

| Block | ID | Mod | How to get | How it is placed |
|---|---|---|---|---|
| Roped Ladder | `chipped:roped_ladder` | Chipped | Stonecutter: Ladder → 1, and back 1:1 (pack recipe); or Carpenters Table | Ladder: wall-facing, climbable, waterloggable; hidden in JEI |
| Rope Planked Ladder | `chipped:rope_planked_ladder` | Chipped | Same as Roped Ladder | Ladder: wall-facing, climbable, waterloggable; hidden in JEI |
| Crooked Ropeplank Ladder | `chipped:crooked_ropeplank_ladder` | Chipped | Same as Roped Ladder | Ladder: wall-facing, climbable, waterloggable; hidden in JEI |
| Roped Bone Block | `chipped:roped_bone_block` | Chipped | Stonecutter: Bone Block → 1, and back 1:1; or Botanist Workbench | Bone-block shape, axis x/y/z; not climbable; hidden in JEI |
| Double Roped Bone Block | `chipped:double_roped_bone_block` | Chipped | Same as Roped Bone Block | Bone-block shape, axis x/y/z; not climbable; hidden in JEI |
| Chained Iron Bars | `chipped:chained_iron_bars` | Chipped | Stonecutter: Iron Bars → 1, and back 1:1; or Tinkering Table | Iron-bars pane, connects sideways; not climbable; hidden in JEI |
| Chain | `minecraft:chain` | Minecraft | 2 Iron Nuggets + 1 Iron Ingot (vertical `N/I/N`) → 1 | Chain: axis x/y/z, free-standing, waterloggable; not climbable |
| Copper Chain | `cyclic:copper_chain` | Cyclic | 2 Copper Nuggets + 1 Copper Ingot (`n/i/n`) → 2 | Same ChainBlock behaviour; axis x/y/z; not climbable |
| Gold Chain | `cyclic:gold_chain` | Cyclic | 2 Gold Nuggets + 1 Gold Ingot (`n/i/n`) → 2 | Same ChainBlock behaviour; axis x/y/z; not climbable |
| Netherite Chain | `cyclic:netherite_chain` | Cyclic | 2 Netherite Nuggets + 1 Netherite Ingot (`n/i/n`) → 4 | Same ChainBlock behaviour; axis x/y/z; not climbable |
| Soul Chain | `enderio:soul_chain` | Ender IO | 2 Soularium Nuggets + 2 Quartz Dust + 1 Soularium Ingot (`N/QIQ/N`) → 2 | Same ChainBlock behaviour; axis x/y/z; not climbable |
| Red Thread | `twilightforest:red_thread` | The Twilight Forest | Twilight Forest Labyrinth chests: 5–15 in labyrinth rooms, 5–18 in dead ends; no recipe | Multiface block placed on block faces, spreads; not climbable |
| Root Strands | `twilightforest:root_strand` | The Twilight Forest | Generated underground in the Twilight Forest; shear it or grow it in a Botany Pot | Cross-plane root block; climbable |
| Fishing Net | `cyclic:fisher` | Cyclic | 4 Trapped Chests + 4 Cobwebs + 1 Block of Copper → 1 | Machine block: place in water and give it a Fishing Rod; not climbable |

**Ladders**

| Block | ID | Mod | How to get | How it is placed |
|---|---|---|---|---|
| Ladder | `minecraft:ladder` | Minecraft | 7 Sticks → 3 | Wall-facing; climbable; waterloggable |
| Dark Steel Ladder | `enderio:dark_steel_ladder` | Ender IO | 3 Dark Steel Ingots (vertical) → 12 | Ladder; climbable; waterloggable; faster climb |
| Iron Ladder | `twilightforest:iron_ladder` | The Twilight Forest | 2 Iron Bars + 4 Iron Nuggets → 3 | Ladder; climbable; waterloggable; left/right neighbours connect |
| Azure Ladder | `outer_end:azure_ladder` | The Outer End | 1 Azure Planks + 6 Sticks → 3 | Ladder; climbable; waterloggable |
| Framed Ladder | `framedblocks:framed_ladder` | FramedBlocks | 6 Framed Cubes + 1 Stick → 3; or Framing Saw | FramedBlocks camo ladder; climbable, wall-facing |
| Ten Chipped ladders (rope and rope-less) | `chipped:roped_ladder`, `chipped:rope_planked_ladder`, `chipped:crooked_ropeplank_ladder`, `chipped:crooked_ladder`, `chipped:crooked_plank_ladder`, `chipped:metal_ladder`, `chipped:mossy_ladder`, `chipped:plank_ladder`, `chipped:railed_ladder`, `chipped:strong_ladder` | Chipped | Stonecutter: Ladder → 1 each, and back 1:1; or Carpenters Table | Ladder: wall-facing, climbable, waterloggable; hidden in JEI |

## Rope ladders and rope-bound blocks (Chipped)

Chipped adds ten ladder variants, eleven bone-block variants and twenty-one iron-bars variants; the rope-named ones are below. Chipped is **hidden in JEI**: `hide_combined.js` hides everything under `@chipped` except seven workbenches (`botanist_workbench`, `glassblower`, `carpenters_table`, `loom_table`, `mason_table`, `alchemy_bench`, `tinkering_table`) and `jei_config.json` has `"chipped": true`. You can still make the blocks from the workbenches or a stonecutter — the pack adds stonecutting recipes for the Chipped sets used here, both ways, in `kubejs/server_scripts/scripts/recipe_scripts/stonecutter/chipped.js`.

| Block | ID | How it is placed | States / tags |
|---|---|---|---|
| Roped Ladder | `chipped:roped_ladder` | Ladder: placed against a wall face, climbed like a ladder | `facing` + `waterlogged`; in `minecraft:climbable` and `chipped:ladder` |
| Rope Planked Ladder | `chipped:rope_planked_ladder` | Same | `facing` + `waterlogged`; in `minecraft:climbable` and `chipped:ladder` |
| Crooked Ropeplank Ladder | `chipped:crooked_ropeplank_ladder` | Same | `facing` + `waterlogged`; in `minecraft:climbable` and `chipped:ladder` |
| Roped Bone Block | `chipped:roped_bone_block` | Decorative bone block, rotated on any axis | `axis` x/y/z; in `chipped:bone_block`; not climbable |
| Double Roped Bone Block | `chipped:double_roped_bone_block` | Same | `axis` x/y/z; in `chipped:bone_block`; not climbable |
| Chained Iron Bars | `chipped:chained_iron_bars` | Iron-bars pane: connects to bars on its four horizontal sides | `north`/`east`/`south`/`west` connections; in `chipped:iron_bars`; not climbable |

**How to get them**

- **Rope ladders:** stonecutting converts `minecraft:ladder` ↔ `chipped:roped_ladder`, `chipped:rope_planked_ladder` and `chipped:crooked_ropeplank_ladder`, 1 item each way (ForgeBase recipe ids `minecraft:kjs/chipped_roped_ladder`, `minecraft:kjs/chipped_rope_planked_ladder`, `minecraft:kjs/chipped_crooked_ropeplank_ladder`). The Chipped **Carpenters Table** takes the whole `chipped:ladder` tag (vanilla Ladder plus all ten variants).
- **Roped bone blocks:** stonecutting converts `minecraft:bone_block` ↔ `chipped:roped_bone_block` and `chipped:double_roped_bone_block`, 1 each way. The Chipped **Botanist Workbench** takes the `chipped:bone_block` tag.
- **Chained Iron Bars:** stonecutting converts `minecraft:iron_bars` ↔ `chipped:chained_iron_bars`, 1 each way. The Chipped **Tinkering Table** takes the `chipped:iron_bars` tag.
- **Other Chipped ladders on the same stonecutter recipe:** `chipped:crooked_ladder`, `chipped:crooked_plank_ladder`, `chipped:metal_ladder`, `chipped:mossy_ladder`, `chipped:plank_ladder`, `chipped:railed_ladder` and `chipped:strong_ladder` — see [[#Ladders]].

> [!info] Sourced — Chipped 3.0.7 and the pack scripts
> `chipped-forge-1.20.1-3.0.7.jar`: `data/chipped/tags/blocks/{ladder,bone_block,iron_bars}.json`, `data/minecraft/tags/blocks/climbable.json`, `data/chipped/recipes/{carpenters_table,botanist_workbench,tinkering_table}.json` (the tag each workbench accepts), `assets/chipped/blockstates/*.json` and `assets/chipped/lang/en_us.json`. Pack: `kubejs/server_scripts/scripts/recipe_scripts/stonecutter/chipped.js` (the ladder block starts at the `minecraft:ladder` base entry; bone block at `minecraft:bone_block`; iron bars at `minecraft:iron_bars`), `kubejs/client_scripts/jei/hide_combined.js` and `kubejs/config/jei_config.json`. Recipes: ForgeBase [Roped Ladder](https://forgebase.johnhalls.com/projectinfinity/items/chipped/roped_ladder), [Rope Planked Ladder](https://forgebase.johnhalls.com/projectinfinity/items/chipped/rope_planked_ladder), [Crooked Ropeplank Ladder](https://forgebase.johnhalls.com/projectinfinity/items/chipped/crooked_ropeplank_ladder), [Roped Bone Block](https://forgebase.johnhalls.com/projectinfinity/items/chipped/roped_bone_block), [Double Roped Bone Block](https://forgebase.johnhalls.com/projectinfinity/items/chipped/double_roped_bone_block), [Chained Iron Bars](https://forgebase.johnhalls.com/projectinfinity/items/chipped/chained_iron_bars).

## Chains

The five chain blocks — vanilla Chain, Cyclic's Copper, Gold and Netherite Chains, and Ender IO's Soul Chain — all use vanilla `ChainBlock` behaviour. A chain is oriented on `axis` x/y/z (place it against a block face to choose the axis), connects end-to-end with chains of the same axis, needs no support (it can float in mid-air), and is waterloggable. None of them is in `minecraft:climbable`, so a chain is decoration or a hanger, **not** a climbable rope.

| Block | ID | How to get | Notes |
|---|---|---|---|
| Chain | `minecraft:chain` | Shaped vertical `N/I/N`: 2 Iron Nuggets + 1 Iron Ingot → 1 Chain | Used in 24 recipes per ForgeBase, including framed, wood and modded hanging signs; mineable with a pickaxe |
| Copper Chain | `cyclic:copper_chain` | Shaped vertical `n/i/n`: 2 Copper Nuggets + 1 Copper Ingot → 2 | Any `forge:nuggets/copper` and `forge:ingots/copper`; no recipe uses it in the 0.0.53.3 dump |
| Gold Chain | `cyclic:gold_chain` | Shaped vertical `n/i/n`: 2 Gold Nuggets + 1 Gold Ingot → 2 | Any gold nugget and gold ingot; no recipe uses it |
| Netherite Chain | `cyclic:netherite_chain` | Shaped vertical `n/i/n`: 2 Netherite Nuggets + 1 Netherite Ingot → 4 | Any netherite nugget and netherite ingot; no recipe uses it |
| Soul Chain | `enderio:soul_chain` | Shaped `N/QIQ/N`: 2 Soularium Nuggets + 2 Quartz Dust + 1 Soularium Ingot → 2 | The one crafting use is **Ensouled Chassis**: 4 Soul Chain + 4 Soularium Ingots + 1 Quartz gem. Mineable with an iron pickaxe |

The Chipped **Chained Iron Bars** is a chain-decorated iron-bars pane rather than a `ChainBlock`; see [[#Rope ladders and rope-bound blocks (Chipped)]].

> [!info] Sourced — chains
> Vanilla: `data/minecraft/recipes/chain.json` and `data/minecraft/tags/blocks/mineable/pickaxe.json` in the Minecraft 1.20.1 client jar; [Minecraft Wiki — Chain](https://minecraft.wiki/w/Chain) (axis, free-standing placement, connection, waterlogged, uses) and [ForgeBase — Chain](https://forgebase.johnhalls.com/projectinfinity/items/minecraft/chain) (0.0.53.3 recipe and 24 uses). Cyclic: `Cyclic-1.20.1-1.13.7.jar` `data/cyclic/recipes/{copper_chain,gold_chain,netherite_chain}.json`, `com/lothrazar/cyclic/registry/BlockRegistry.class` (all three built as `ChainBlock`), `data/minecraft/tags/blocks/mineable/pickaxe.json`; ForgeBase [Copper Chain](https://forgebase.johnhalls.com/projectinfinity/items/cyclic/copper_chain), [Gold Chain](https://forgebase.johnhalls.com/projectinfinity/items/cyclic/gold_chain), [Netherite Chain](https://forgebase.johnhalls.com/projectinfinity/items/cyclic/netherite_chain). Ender IO: `EnderIO-1.20.1-6.2.18-beta-all.jar` `data/enderio/recipes/{soul_chain,ensouled_chassis}.json`, `com/enderio/base/common/init/EIOBlocks.class` (`SOUL_CHAIN` is a `ChainBlock`), `data/minecraft/tags/blocks/{mineable/pickaxe,needs_iron_tool}.json`; ForgeBase [Soul Chain](https://forgebase.johnhalls.com/projectinfinity/items/enderio/soul_chain).

## Ladders

Every ladder is climbable and placed against a wall face (`facing`); the vanilla ladder behaviour is waterloggable too.

| Block | ID | How to get | Placement / notes |
|---|---|---|---|
| Ladder | `minecraft:ladder` | 7 Sticks in the `# # / ### / # #` shape → 3 Ladders | Vanilla ladder: wall-facing, climbable, waterloggable; mineable with an axe. Also the stonecutter input for all ten Chipped ladders |
| Dark Steel Ladder | `enderio:dark_steel_ladder` | 3 Dark Steel Ingots vertically → 12 | `DarkSteelLadderBlock` extends the vanilla ladder: climbable, waterloggable, and climbs faster — the pack sets `darkSteelLadderBoost = 0.15` in `config/enderio/base-common.toml`. Mineable with an iron pickaxe |
| Iron Ladder | `twilightforest:iron_ladder` | 2 Iron Bars + 4 Iron Nuggets in the `-#- / -#-` shape → 3 | `IronLadderBlock` extends the vanilla ladder, with `left` and `right` connection states so side-by-side ladders with the same facing join up; climbable, waterloggable; mineable with a stone pickaxe |
| Azure Ladder | `outer_end:azure_ladder` | 1 Azure Planks + 6 Sticks in the `@ @ / @#@ / @ @` shape → 3 (Azure Planks: 1 Azure Stem → 4) | Registered as a vanilla `LadderBlock`: facing, climbable, waterloggable; mineable with an axe |
| Framed Ladder | `framedblocks:framed_ladder` | 6 Framed Cubes + 1 Stick in the `F F / FSF / F F` shape → 3; or the Framing Saw recipe `framedblocks:framing_saw/framed_ladder` | FramedBlocks shape extending `FramedBlock`: climbable (`isLadder` true), wall-facing, custom ladder shape, takes FramedBlocks camouflage; Framed Cube itself is 4 planks + 4 sticks → 4 |
| Chipped ladders (10) | see below | Stonecutter: Ladder → 1 each, and back 1:1; or Chipped's Carpenters Table | All are ladders: facing + waterlogged, in `minecraft:climbable`; hidden in JEI |

**Chipped's ten ladders** — all made from `minecraft:ladder` on a stonecutter (1 each way, pack recipes `minecraft:kjs/chipped_*`) or at the Carpenters Table:

| Ladder | ID | Rope-named? |
|---|---|---|
| Roped Ladder | `chipped:roped_ladder` | Yes |
| Rope Planked Ladder | `chipped:rope_planked_ladder` | Yes |
| Crooked Ropeplank Ladder | `chipped:crooked_ropeplank_ladder` | Yes |
| Crooked Ladder | `chipped:crooked_ladder` | No |
| Crooked Plank Ladder | `chipped:crooked_plank_ladder` | No |
| Metal Ladder | `chipped:metal_ladder` | No |
| Mossy Ladder | `chipped:mossy_ladder` | No |
| Plank Ladder | `chipped:plank_ladder` | No |
| Railed Ladder | `chipped:railed_ladder` | No |
| Strong Ladder | `chipped:strong_ladder` | No |

> [!warning] Conflict — ForgeBase's Framed Ladder summary
> The ForgeBase page for Framed Ladder opens with "No crafting or machine recipe in Project Infinity 0.1 produces Framed Ladder", then lists two recipes for it — shaped crafting `framedblocks:framed_ladder` and the framing-saw recipe `framedblocks:framing_saw/framed_ladder`. Both recipes are present in `FramedBlocks-9.4.3.jar` under those ids, so the recipes above follow the jar and the page's own recipe list.

> [!info] Sourced — ladders
> Vanilla: `data/minecraft/recipes/ladder.json` in the Minecraft 1.20.1 client jar; [Minecraft Wiki — Ladder](https://minecraft.wiki/w/Ladder) (wall placement, waterlogged, climbing, axe); [ForgeBase — Ladder](https://forgebase.johnhalls.com/projectinfinity/items/minecraft/ladder) (0.0.53.3 recipe and Chipped stonecutting uses). Ender IO: `data/enderio/recipes/dark_steel_ladder.json`, `com/enderio/base/common/block/DarkSteelLadderBlock.class` and `DarkSteelLadderHandler.class`, `data/minecraft/tags/blocks/{climbable,mineable/pickaxe,needs_iron_tool}.json`, pack `config/enderio/base-common.toml` (`darkSteelLadderBoost = 0.15`); ForgeBase [Dark Steel Ladder](https://forgebase.johnhalls.com/projectinfinity/items/enderio/dark_steel_ladder). Twilight Forest: `data/twilightforest/recipes/iron_ladder.json`, `twilightforest/block/IronLadderBlock.class`, `data/minecraft/tags/blocks/{climbable,mineable/pickaxe,needs_stone_tool}.json`; ForgeBase [Iron Ladder](https://forgebase.johnhalls.com/projectinfinity/items/twilightforest/iron_ladder). The Outer End: `data/outer_end/recipes/{azure_ladder,azure_planks}.json`, `blueduck/outer_end/registry/OuterEndBlocks.class` (constructs a `LadderBlock`), `data/minecraft/tags/blocks/{climbable,mineable/axe}.json`; no ForgeBase page exists for this item. FramedBlocks: `data/framedblocks/recipes/{framed_ladder,framed_cube,framing_saw/framed_ladder}.json`, `xfacthd/framedblocks/common/block/stairs/FramedLadderBlock.class`, `data/minecraft/tags/blocks/{climbable,mineable/axe}.json`; ForgeBase [Framed Ladder](https://forgebase.johnhalls.com/projectinfinity/items/framedblocks/framed_ladder). Chipped: as in the Chipped callout above.

## Thread and root strands (Twilight Forest)

| Block | ID | How to get | Placement / notes |
|---|---|---|---|
| Root Strands | `twilightforest:root_strand` | Generates underground in the Twilight Forest (`plant_roots` placed feature; all Twilight Forest biomes list it); breaking it gives 1–3 Sticks unless you use shears, which give the Root Strand itself. Also a Botany Pots crop: seed Root Strands in dirt, 1,200 ticks, drops 1 Root Strand | Cross-plane root block; in `minecraft:climbable`, so it is climbable; placed like a plant |
| Red Thread | `twilightforest:red_thread` | No crafting recipe in the 0.0.53.3 dump. Found in Twilight Forest Labyrinth chests: `labyrinth_room` (pool 1) gives 5–15, `labyrinth_dead_end` (pool 2) gives 5–18 | A `MultifaceBlock` like glow lichen: place it on block faces, it spreads and stores six connection flags (`north`, `south`, `east`, `west`, `up`, `down`); rendered by a block entity; not climbable |

> [!info] Sourced — thread and roots
> `twilightforest-1.20.1-4.3.2508-universal.jar`: `data/twilightforest/loot_tables/blocks/{root_strand,red_thread}.json`, `data/twilightforest/worldgen/{configured_feature,placed_feature}/plant_roots.json` and the biome feature lists that include `twilightforest:plant_roots`, `data/twilightforest/loot_tables/chests/{labyrinth_room,labyrinth_dead_end}.json` (Red Thread counts), `data/minecraft/tags/blocks/climbable.json`, `twilightforest/block/{IronLadderBlock,RedThreadBlock}.class`. `BotanyPots-Forge-1.20.1-13.0.0.jar` `data/botanypots/recipes/twilightforest/crop/root_strand.json`. ForgeBase [Root Strands](https://forgebase.johnhalls.com/projectinfinity/items/twilightforest/root_strand) and [Red Thread](https://forgebase.johnhalls.com/projectinfinity/items/twilightforest/red_thread) (no recipe; "find or mine it").

## Rope and net blocks (Cyclic)

| Block | ID | How to get | Placement / notes |
|---|---|---|---|
| Fishing Net | `cyclic:fisher` | Shaped `pwp / wfw / pwp`: 4 Trapped Chests (any `forge:chests/trapped`), 4 Cobwebs and 1 Block of Copper (any `forge:storage_blocks/copper`) → 1 | Place it in water and give it a Fishing Rod; it catches fish automatically and drops them in the world for pickup. Not climbable; mineable with a pickaxe |

> [!info] Sourced — Fishing Net
> `Cyclic-1.20.1-1.13.7.jar` `data/cyclic/recipes/fisher.json`, `assets/cyclic/lang/en_us.json` (`block.cyclic.fisher.guide`), `data/minecraft/tags/blocks/mineable/pickaxe.json`; ForgeBase [Fishing Net](https://forgebase.johnhalls.com/projectinfinity/items/cyclic/fisher).

## Rope-like items that are not placed

| Item | ID | How to get | What it does |
|---|---|---|---|
| Lead (the leash) | `minecraft:lead` | Vanilla recipe: 4 String + 1 Slime Ball → 2 Leads. Cyclic Solidifier also makes one from 1 String + 100 mB `#forge:slime` (`cyclic:solidifier/lead`, and a duplicate result under `cyclic:solidifier/sponge_milk`). Wandering traders' llamas drop leads too | Right-click a mob to leash it; sneak-right-click a fence or another entity to tie it. **Not** a block, and not the metal called lead |
| String | `minecraft:string` | From spiders, cobwebs, wool (several mod recipes), Flax in Actually Additions, and other mod routes | A crafting ingredient (Lead, Scaffolding and many recipes); not itself a placeable rope block |
| Chain of Soul Binding | `cataclysm:chain_of_soul_binding` | No recipe makes it and no recipe uses it in the 0.0.53.3 dump (ForgeBase) | Cataclysm item, not a placeable block |
| Block and Chain | `twilightforest:block_and_chain` | Shapeless: 1 Knightmetal Block + 3 Knightmetal Ingots + 1 Knightmetal Ring → 1 | A flail weapon (entity item), not a placeable block |
| Ender Lead | `apotheosis:ender_lead` | The item exists in `Apotheosis-1.20.1-7.4.8.jar`, but the pack switches Apotheosis' **Garden** module off (`Enable Garden Module=false` in `config/apotheosis/apotheosis.cfg`) and ForgeBase has no 0.0.53.3 item page or recipe for it | Apotheosis guide text: punch an animal to capture it, right-click to release. Not a placeable block and not a route in this pack |

> [!info] Sourced — non-block items
> Vanilla: `data/minecraft/recipes/lead.json` in the 1.20.1 client jar; [Minecraft Wiki — Lead](https://minecraft.wiki/w/Lead); [ForgeBase — Lead](https://forgebase.johnhalls.com/projectinfinity/items/minecraft/lead) (0.0.53.3 recipes, including the Cyclic Solidifier). Cyclic: `data/cyclic/recipes/solidifier/{lead,sponge_milk}.json`. Twilight Forest: `data/twilightforest/recipes/equipment/block_and_chain.json`. Cataclysm: `L_Enders_Cataclysm-3.31.jar` `assets/cataclysm/lang/en_us.json`; ForgeBase [Chain of Soul Binding](https://forgebase.johnhalls.com/projectinfinity/items/cataclysm/chain_of_soul_binding). Apotheosis: `config/apotheosis/apotheosis.cfg` (`Enable Garden Module=false`), `Apotheosis-1.20.1-7.4.8.jar` `assets/apotheosis/patchouli_books/apoth_chronicle/en_us/entries/garden/ender_lead.json`, and [[Apotheosis#Modules on in this pack]].

## Near misses and exclusions

- **Scaffolding — climbable, made with string where noted, but not rope-like.** Vanilla `minecraft:scaffolding` is shaped from 6 Bamboo + 1 String → 6 Scaffolding; it is in `minecraft:climbable`, waterloggable, mined with no tool, and can be placed up to 6 blocks out from its support (Minecraft Wiki [Scaffolding](https://minecraft.wiki/w/Scaffolding) and [ForgeBase](https://forgebase.johnhalls.com/projectinfinity/items/minecraft/scaffolding)). Cyclic adds three: `cyclic:scaffold_fragile` (6 Sticks → 16; decays over time), `cyclic:scaffold_replace` (6 Sticks + Dirt → 16; use a block on it to replace it) and `cyclic:scaffold_responsive` (6 Sticks + red dye → 16; breaks in a line when an adjacent one breaks). Their in-game guide says all can be placed in mid-air and climbed like a ladder; none of the three is in the `minecraft:climbable` tag.
- **Vines — climbable plants, not rope.** Vanilla `minecraft:vine`, cave vines, twisting and weeping vines; Chipped's eleven climbable vine blocks (`chipped:droopy_vine`, `flowery_vine`, `ivy_vine`, `leafy_vine`, `long_vine`, `lush_vine`, `nether_vine`, `poisonous_vine`, `thicc_vine`, `thin_vine`, `warped_vine`); Botania Solid Vine; Allthemodium Ancient Vines; The Outer End Azure Vines and Azure Berry Vine; Twilight Forest's climbable hollow logs. All are in climbable tags but are plants or logs.
- **Cobwebs** (vanilla and the Chipped variants) are sticky webs, not placeable rope.
- **Plain Iron Bars** are a pane, not rope; for the chain-decorated version see `chipped:chained_iron_bars` above.
- **Hanging signs** are crafted with chains and lanterns hang from chains, but the signs and lanterns are not rope-like themselves.
- **Tidal Claws** (`cataclysm:tidal_claws`) are a grappling-hook weapon item, not a placeable rope.
- **Metal lead** — `alltheores:lead_ore`, Lead Ingots, Lead Blocks and the other `lead` metal entries are the metal, unrelated to the `minecraft:lead` leash item above.

## Related

- [[Blocks]] — the block-type reference index
- [[Blocks by colour]] · [[Light producing blocks]] · [[Resource blocks]]
- [[Sources#Rope-like blocks]] — every source used here
- [[Home]]

Back to [[Home]].
