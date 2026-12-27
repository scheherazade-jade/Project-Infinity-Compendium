---
type: index
title: Flowers
summary: "Botania flower families index: Generating (mana in) and Producing (mana out)."
keywords:
  - botania
  - flowers
  - generating
  - producing
  - functional
  - index
mod: Botania
mod_version: 1.20.1-456-FORGE
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-17
tags:
  - mod/botania
  - flowers
---

# Flowers

> [!abstract] In one line
> Botania flower families index: Generating (mana in) and Producing (mana out).

Botania's flowers are the mod's working parts, and the Lexica splits them by which way the mana flows:

| Family | What it does | Folder |
|---|---|---|
| **Generating flowers** | Burn a resource into **mana** — the mod's own tagline for this chapter is *"Flowers that consume resources to make mana"* | [[Generating Flowers]] |
| **Producing flowers** | Spend **mana** to do a job — grow, mine, move, fight. The Lexica calls this chapter *"Flowers that use mana for beneficial powers"*; this vault files them by what they produce | [[Producing Flowers]] |

The vault's filing rule is the same as the mod's: **if it makes mana it lives in `Generating Flowers/`, and if it spends mana it lives in `Producing Flowers/`.** Each family has an index note, and each documented flower gets its own note beside it.

## On this page

- [[#How a flower is made]]
- [[#Where Botania flowers can be planted]]
- [[#Why the split matters]]
- [[#Related]]

## How a flower is made

Every functional or generating flower comes out of the **Petal Apothecary**: petals (and usually runes, and sometimes an item) go into the bowl with a **seed reagent**, water is added, and the bowl is filled with a full bucket of water. The result is the flower item, placed like any block on dirt or grass — or turned into its **Floating** form for sky builds (the floating craft takes any floating flower plus the flower you want — see [[Floating flowers]]).

The pack does **not** leave every apothecary recipe alone: it rewrites Hydroangeas, Pure Daisy and MythicBotany's Wither Aconite, so check the recipe rather than assuming the mod default. See each flower's note for its exact list, and [[Mechanical Apothecary]] for the same recipes run from a machine.

> [!info] Sourced
> The two chapter taglines are `botania.tagline.Intro` entries in [`en_us.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/lang/en_us.json) — *"Flowers that consume resources to make mana"* and *"Flowers that use mana for beneficial powers"* — and the apothecary is `botania:petal_apothecary`. The pack check is the 0.0.53.2 recipe dump on ForgeBase, which reports the Spectrolus petal recipe as the mod's own.

## Where Botania flowers can be planted

Every Botania flower planted on the ground uses vanilla flower placement: the 16 **Mystical Flowers**, the 16 **Shiny Flowers**, the 16 double flowers, the three Flower Motifs, and every generating, functional and misc special flower (including the `_chibi` mini flowers) all extend vanilla `FlowerBlock` or `TallFlowerBlock`, or Botania's `ForgeSpecialFlowerBlock`, whose placement test is `BushBlock.mayPlaceOn` on the block below — `#minecraft:dirt` or `minecraft:farmland`. Two mixins and one override change that in this pack:

| Rule | Adds or removes | Applies to |
|---|---|---|
| Vanilla `BushBlock.mayPlaceOn` | `#minecraft:dirt` or `minecraft:farmland` | Every planted Botania flower |
| Botania `BushBlockMixin` | adds `botania:enchanted_soil` and any `BotaniaGrassBlock` (the six Botania grasses) | Every `BushBlock` plant; the six grasses are also in `#minecraft:dirt` |
| Botania `ForgeSpecialFlowerBlock.mayPlaceOn` | adds `botania:red_string_relay` — the **Red Stringed Spoofer** | Special flowers only: generating, functional and misc special flowers and their `_chibi` forms; not the Mystical, Shiny or double flowers, or the motifs |
| Rechiseled 1.2.6 `BushBlockMixin` | removes any floor without a solid top face (`state.isFaceSturdy(level, pos, Direction.UP)`) | Every planted Botania flower |

> [!warning] Rechiseled's top-face check changes the vanilla list
> Rechiseled's mixin says it is there to prevent vegetation on *"bottom dirt slab and stairs"*, but the check runs on every floor that passes `mayPlaceOn`. In this pack it also blocks three blocks the vanilla rule allows:
>
> - `minecraft:farmland` — its shape is 15/16 of a block high, so its top face is not full.
> - `minecraft:mud` — `MudBlock` returns an empty support shape.
> - `twilightforest:uberous_soil` — its shape is 15/16 high.
>
> Because the mixin is on `BushBlock.mayPlaceOn`, this applies to vanilla flowers and saplings as well. [[Mystical Agriculture]] crops override `mayPlaceOn` themselves and are not affected.

### The full floor list

`#minecraft:dirt` in 0.0.53.3 holds **166 block entries**: 9 vanilla, 6 Botania, 2 AllTheModium, 1 Industrial Foregoing, 1 Twilight Forest, 66 Chipped and 81 Rechiseled. What each group gives a planted Botania flower, after the rules above:

#### Vanilla — 8 of 9 work

| Block | Id | Works? |
|---|---|---|
| Dirt | `minecraft:dirt` | Yes |
| Grass Block | `minecraft:grass_block` | Yes |
| Podzol | `minecraft:podzol` | Yes |
| Coarse Dirt | `minecraft:coarse_dirt` | Yes |
| Mycelium | `minecraft:mycelium` | Yes |
| Rooted Dirt | `minecraft:rooted_dirt` | Yes |
| Moss Block | `minecraft:moss_block` | Yes |
| Muddy Mangrove Roots | `minecraft:muddy_mangrove_roots` | Yes |
| Mud | `minecraft:mud` | No — Rechiseled top-face check |

`minecraft:farmland` is the other vanilla block `mayPlaceOn` accepts; in this pack the Rechiseled mixin rejects it (see the warning above).

#### Botania — 6 in the tag, plus 2 mixin blocks

| Block | Id | Works? |
|---|---|---|
| Dry Grass | `botania:dry_grass` | Yes |
| Golden Grass | `botania:golden_grass` | Yes |
| Infused Grass | `botania:infused_grass` | Yes |
| Mutated Grass | `botania:mutated_grass` | Yes |
| Scorched Grass | `botania:scorched_grass` | Yes |
| Vivid Grass | `botania:vivid_grass` | Yes |
| Enchanted Soil | `botania:enchanted_soil` | Yes — not in `#minecraft:dirt`; added by Botania's `BushBlockMixin` |
| Red Stringed Spoofer | `botania:red_string_relay` | Special flowers only — added by `ForgeSpecialFlowerBlock.mayPlaceOn` |

#### AllTheModium — 2

| Block | Id |
|---|---|
| Ancient Grass | `allthemodium:ancient_grass` |
| Ancient Dirt | `allthemodium:ancient_dirt` |

#### Industrial Foregoing — 1

| Block | Id |
|---|---|
| Hydroponic Bed | `industrialforegoing:hydroponic_bed` |

#### Twilight Forest — 1, blocked

| Block | Id | Works? |
|---|---|---|
| Uberous Soil | `twilightforest:uberous_soil` | No — 15/16 shape, rejected by the Rechiseled top-face check |

#### Chipped — 66, all work

| Block | Id |
|---|---|
| Dirt Bricks | `chipped:dirt_bricks` |
| Dirt Mini Tiles | `chipped:dirt_mini_tiles` |
| Dirt Pillar | `chipped:dirt_pillar` |
| Dirt Pillar Top | `chipped:dirt_pillar_top` |
| Dirt Scales | `chipped:dirt_scales` |
| Angry Dirt | `chipped:angry_dirt` |
| Blank Dirt Carving | `chipped:blank_dirt_carving` |
| Carved Dirt | `chipped:carved_dirt` |
| Checkered Dirt Tiles | `chipped:checkered_dirt_tiles` |
| Cobbled Dirt | `chipped:cobbled_dirt` |
| Cracked Dirt Bricks | `chipped:cracked_dirt_bricks` |
| Cracked Disordered Dirt Bricks | `chipped:cracked_disordered_dirt_bricks` |
| Cracked Flat Dirt Tiles | `chipped:cracked_flat_dirt_tiles` |
| Creeper Dirt Carving | `chipped:creeper_dirt_carving` |
| Crying Dirt | `chipped:crying_dirt` |
| Cut Blank Dirt | `chipped:cut_blank_dirt` |
| Glad Dirt | `chipped:glad_dirt` |
| Duh Dirt | `chipped:duh_dirt` |
| Engraved Dirt | `chipped:engraved_dirt` |
| Eroded Dirt | `chipped:eroded_dirt` |
| Etched Dirt Bricks | `chipped:etched_dirt_bricks` |
| Flat Dirt Tiles | `chipped:flat_dirt_tiles` |
| Inlayed Dirt | `chipped:inlayed_dirt` |
| Inscribed Dirt | `chipped:inscribed_dirt` |
| Layed Dirt Bricks | `chipped:layed_dirt_bricks` |
| Loded Dirt | `chipped:loded_dirt` |
| Offset Dirt Bricks | `chipped:offset_dirt_bricks` |
| Pillar Dirt Bricks | `chipped:pillar_dirt_bricks` |
| Prismal Dirt Remnants | `chipped:prismal_dirt_remnants` |
| Rough Dirt | `chipped:rough_dirt` |
| Rounded Dirt Bricks | `chipped:rounded_dirt_bricks` |
| Runic Carved Dirt | `chipped:runic_carved_dirt` |
| Sad Dirt | `chipped:sad_dirt` |
| Sanded Dirt | `chipped:sanded_dirt` |
| Small Dirt Bricks | `chipped:small_dirt_bricks` |
| Smooth Inlayed Dirt | `chipped:smooth_inlayed_dirt` |
| Smooth Ringed Dirt | `chipped:smooth_ringed_dirt` |
| Smoothed Double Inlayed Dirt | `chipped:smoothed_double_inlayed_dirt` |
| Spider Dirt Carving | `chipped:spider_dirt_carving` |
| Spiraled Dirt | `chipped:spiraled_dirt` |
| Stacked Dirt Bricks | `chipped:stacked_dirt_bricks` |
| Tiled Dirt | `chipped:tiled_dirt` |
| Tiny Dirt Bricks | `chipped:tiny_dirt_bricks` |
| Tiny Layered Dirt Bricks | `chipped:tiny_layered_dirt_bricks` |
| Tiny Layered Dirt Slabs | `chipped:tiny_layered_dirt_slabs` |
| Trodden Dirt | `chipped:trodden_dirt` |
| Unamused Dirt | `chipped:unamused_dirt` |
| Vertical Cut Dirt | `chipped:vertical_cut_dirt` |
| Vertical Disordered Dirt Bricks | `chipped:vertical_disordered_dirt_bricks` |
| Weathered Dirt | `chipped:weathered_dirt` |
| Bordered Dirt | `chipped:bordered_dirt` |
| Brick Bordered Dirt | `chipped:brick_bordered_dirt` |
| Cut Dirt Column | `chipped:cut_dirt_column` |
| Edged Dirt Bricks | `chipped:edged_dirt_bricks` |
| Overlapping Dirt Tiles | `chipped:overlapping_dirt_tiles` |
| Polished Dirt | `chipped:polished_dirt` |
| Smooth Dirt Column | `chipped:smooth_dirt_column` |
| Thick Inlayed Dirt | `chipped:thick_inlayed_dirt` |
| Tiled Dirt Column | `chipped:tiled_dirt_column` |
| Tiled Bordered Dirt | `chipped:tiled_bordered_dirt` |
| Tiny Brick Bordered Dirt | `chipped:tiny_brick_bordered_dirt` |
| Curly Dirt Pillar | `chipped:curly_dirt_pillar` |
| Fine Dirt Pillar | `chipped:fine_dirt_pillar` |
| Ornate Dirt Pillar | `chipped:ornate_dirt_pillar` |
| Simple Dirt Pillar | `chipped:simple_dirt_pillar` |
| Massive Dirt Bricks | `chipped:massive_dirt_bricks` |

#### Rechiseled — 27 full blocks, all work

| Block | Id |
|---|---|
| Dirt Blobs | `rechiseled:dirt_blobs` |
| Dirt Blobs | `rechiseled:dirt_blobs_connecting` |
| Dirt Bricks | `rechiseled:dirt_bricks` |
| Dirt Bricks | `rechiseled:dirt_bricks_connecting` |
| Dirt Chunks | `rechiseled:dirt_chunks` |
| Dirt Chunks | `rechiseled:dirt_chunks_connecting` |
| Dirt Clumps | `rechiseled:dirt_clumps` |
| Dirt Clumps | `rechiseled:dirt_clumps_connecting` |
| Cobbled Dirt | `rechiseled:dirt_cobbled` |
| Dirt Grooves | `rechiseled:dirt_grooves` |
| Large Dirt Tiles | `rechiseled:dirt_large_tiles` |
| Large Dirt Tiles | `rechiseled:dirt_large_tiles_connecting` |
| Muddy Dirt | `rechiseled:dirt_muddy` |
| Small Dirt Bricks | `rechiseled:dirt_small_bricks` |
| Small Dirt Bricks | `rechiseled:dirt_small_bricks_connecting` |
| Small Dirt Tiles | `rechiseled:dirt_small_tiles` |
| Small Dirt Tiles | `rechiseled:dirt_small_tiles_connecting` |
| Smooth Dirt Clumps | `rechiseled:dirt_smooth_clumps` |
| Smooth Dirt Clumps | `rechiseled:dirt_smooth_clumps_connecting` |
| Dirt Soil | `rechiseled:dirt_soil` |
| Dirt Soil | `rechiseled:dirt_soil_connecting` |
| Dirt Squares | `rechiseled:dirt_squares` |
| Dirt Squares | `rechiseled:dirt_squares_connecting` |
| Dirt Tiles | `rechiseled:dirt_tiles` |
| Dirt Tiles | `rechiseled:dirt_tiles_connecting` |
| Tilled Dirt | `rechiseled:dirt_tilled` |
| Tilled Dirt | `rechiseled:dirt_tilled_connecting` |

Rechiseled also puts **27 dirt slabs and 27 dirt stairs** (including the `_connecting` variants) in the tag. They are not full blocks, so they only take a flower in a state whose top face is solid: a top-half slab passes the `isFaceSturdy(UP)` test and a bottom slab fails it (checked against the vanilla shape code); the upside-down stair follows by the same test — **My inference**.

| Block | Id |
|---|---|
| Dirt Blobs Slab | `rechiseled:dirt_blobs_slab` |
| Dirt Blobs Slab | `rechiseled:dirt_blobs_slab_connecting` |
| Dirt Bricks Slab | `rechiseled:dirt_bricks_slab` |
| Dirt Bricks Slab | `rechiseled:dirt_bricks_slab_connecting` |
| Dirt Chunks Slab | `rechiseled:dirt_chunks_slab` |
| Dirt Chunks Slab | `rechiseled:dirt_chunks_slab_connecting` |
| Dirt Clumps Slab | `rechiseled:dirt_clumps_slab` |
| Dirt Clumps Slab | `rechiseled:dirt_clumps_slab_connecting` |
| Cobbled Dirt Slab | `rechiseled:dirt_cobbled_slab` |
| Dirt Grooves Slab | `rechiseled:dirt_grooves_slab` |
| Large Dirt Tiles Slab | `rechiseled:dirt_large_tiles_slab` |
| Large Dirt Tiles Slab | `rechiseled:dirt_large_tiles_slab_connecting` |
| Muddy Dirt Slab | `rechiseled:dirt_muddy_slab` |
| Small Dirt Bricks Slab | `rechiseled:dirt_small_bricks_slab` |
| Small Dirt Bricks Slab | `rechiseled:dirt_small_bricks_slab_connecting` |
| Small Dirt Tiles Slab | `rechiseled:dirt_small_tiles_slab` |
| Small Dirt Tiles Slab | `rechiseled:dirt_small_tiles_slab_connecting` |
| Smooth Dirt Clumps Slab | `rechiseled:dirt_smooth_clumps_slab` |
| Smooth Dirt Clumps Slab | `rechiseled:dirt_smooth_clumps_slab_connecting` |
| Dirt Soil Slab | `rechiseled:dirt_soil_slab` |
| Dirt Soil Slab | `rechiseled:dirt_soil_slab_connecting` |
| Dirt Squares Slab | `rechiseled:dirt_squares_slab` |
| Dirt Squares Slab | `rechiseled:dirt_squares_slab_connecting` |
| Dirt Tiles Slab | `rechiseled:dirt_tiles_slab` |
| Dirt Tiles Slab | `rechiseled:dirt_tiles_slab_connecting` |
| Tilled Dirt Slab | `rechiseled:dirt_tilled_slab` |
| Tilled Dirt Slab | `rechiseled:dirt_tilled_slab_connecting` |
| Dirt Blobs Stairs | `rechiseled:dirt_blobs_stairs` |
| Dirt Blobs Stairs | `rechiseled:dirt_blobs_stairs_connecting` |
| Dirt Bricks Stairs | `rechiseled:dirt_bricks_stairs` |
| Dirt Bricks Stairs | `rechiseled:dirt_bricks_stairs_connecting` |
| Dirt Chunks Stairs | `rechiseled:dirt_chunks_stairs` |
| Dirt Chunks Stairs | `rechiseled:dirt_chunks_stairs_connecting` |
| Dirt Clumps Stairs | `rechiseled:dirt_clumps_stairs` |
| Dirt Clumps Stairs | `rechiseled:dirt_clumps_stairs_connecting` |
| Cobbled Dirt Stairs | `rechiseled:dirt_cobbled_stairs` |
| Dirt Grooves Stairs | `rechiseled:dirt_grooves_stairs` |
| Large Dirt Tiles Stairs | `rechiseled:dirt_large_tiles_stairs` |
| Large Dirt Tiles Stairs | `rechiseled:dirt_large_tiles_stairs_connecting` |
| Muddy Dirt Stairs | `rechiseled:dirt_muddy_stairs` |
| Small Dirt Bricks Stairs | `rechiseled:dirt_small_bricks_stairs` |
| Small Dirt Bricks Stairs | `rechiseled:dirt_small_bricks_stairs_connecting` |
| Small Dirt Tiles Stairs | `rechiseled:dirt_small_tiles_stairs` |
| Small Dirt Tiles Stairs | `rechiseled:dirt_small_tiles_stairs_connecting` |
| Smooth Dirt Clumps Stairs | `rechiseled:dirt_smooth_clumps_stairs` |
| Smooth Dirt Clumps Stairs | `rechiseled:dirt_smooth_clumps_stairs_connecting` |
| Dirt Soil Stairs | `rechiseled:dirt_soil_stairs` |
| Dirt Soil Stairs | `rechiseled:dirt_soil_stairs_connecting` |
| Dirt Squares Stairs | `rechiseled:dirt_squares_stairs` |
| Dirt Squares Stairs | `rechiseled:dirt_squares_stairs_connecting` |
| Dirt Tiles Stairs | `rechiseled:dirt_tiles_stairs` |
| Dirt Tiles Stairs | `rechiseled:dirt_tiles_stairs_connecting` |
| Tilled Dirt Stairs | `rechiseled:dirt_tilled_stairs` |
| Tilled Dirt Stairs | `rechiseled:dirt_tilled_stairs_connecting` |

### Floating flowers

[[Floating flowers]] is the full note on the family — the 16 decorative Floating Flowers, the 52 floating forms of Botania’s flowers and their 6 MythicBotany counterparts, their recipes and the island types [[Pasture Seeds]] set. The floating forms (`botania:*_floating_flower` and `botania:floating_*`) are not planted on a floor: `FloatingFlowerBlock` extends `BotaniaWaterloggedBlock`, neither overrides `canSurvive` or `mayPlaceOn`, and the vanilla default `Block.canSurvive` returns true. They can be placed against any block face — and stay there if the clicked block is removed — and they can be waterlogged. The Rechiseled mixin does not touch them because they are not `BushBlock`s.

> [!info] Sourced
> - Vanilla: `BushBlock.mayPlaceOn` is `state.is(BlockTags.DIRT) || state.is(Blocks.FARMLAND)`, and `BushBlock.canSurvive` calls it on the block below; `DoublePlantBlock.canSurvive` delegates to it for the lower half. Read from the 1.20.1 client jar (SRG) in the local Prism instance with `javap`; the face test was run against the vanilla `Shapes`/`VoxelShape` classes.
> - Botania tag `release-1.20.1-456`: [`BotaniaFlowerBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/BotaniaFlowerBlock.java), [`BotaniaDoubleFlowerBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/BotaniaDoubleFlowerBlock.java), [`FlowerMotifBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/decor/FlowerMotifBlock.java), [`FloatingFlowerBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/decor/FloatingFlowerBlock.java), [`ForgeSpecialFlowerBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Forge/src/main/java/vazkii/botania/forge/block/ForgeSpecialFlowerBlock.java) and [`BushBlockMixin.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/mixin/BushBlockMixin.java); the shipped Botania 1.20.1-456-FORGE jar's bytecode matches.
> - Rechiseled 1.2.6: [`BushBlockMixin.java`](https://github.com/supermartijn642/Rechiseled/blob/forge-1.20/src/main/java/com/supermartijn642/rechiseled/mixin/BushBlockMixin.java) on branch `forge-1.20`, and the shipped jar's `data/minecraft/tags/blocks/dirt.json`.
> - Tag additions and block names: the `data/minecraft/tags/blocks/dirt.json` and `lang/en_us.json` inside each mod jar of the 0.0.53.3 instance — Botania, AllTheModium 2.5.8, Chipped 3.0.7, Industrial Foregoing 3.5.28, Rechiseled 1.2.6, Twilight Forest 4.3.2508. Block classes and models were checked for full-cube shapes.

## Why the split matters

- **Generating flowers are limited by their fuel and their buffer.** A flower only helps if something drains its internal mana into a spreader, and a buffer that fills stops production — see [[Generating Flowers]] for the per-flower numbers.
- **Producing flowers are limited by mana supply.** They are the reason to build the generation side at all, and they draw from the same network.

## Related

- [[Generating Flowers]] — the 13 mana makers, with costs and cycles
- [[Producing Flowers]] — the mana spenders, grouped by job
- [[Floating flowers]] — the decorative islands, the 52 floating flower forms and island restyling
- [[Pasture Seeds]] — the nine seed items that grow grass, podzol, mycelium and the six Botania grasses
- [[Spectrolus]] — the first flower written up in full
- [[Mechanical Apothecary]] — the same recipes, run from a machine, no mana
- [[Elven Gateway Core]] — where Alfheim-gated flowers get their materials
- [[Home]] — the rest of the compendium

Back to [[Home]].
