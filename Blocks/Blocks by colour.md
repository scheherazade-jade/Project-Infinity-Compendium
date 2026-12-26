---
type: index
title: Blocks by colour
summary: "Every colour-named non-station block JEI shows, grouped by primary, secondary and tertiary colour and lightness, by mod."
keywords:
  - colour
  - color
  - blocks
  - dye
  - light
  - dark
  - decoration
  - jei
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-22
tags:
  - blocks
  - reference
---

# Blocks by colour

> [!abstract] In one line
> Every colour-named non-station block JEI shows, grouped by primary, secondary and tertiary colour and lightness, by mod.

A colour index of the non-station blocks Project Infinity shows in JEI. Every block whose registered id or display name carries a dye colour is listed under **primary**, **secondary** or **tertiary** colours; the neutral colours are kept apart at the end. Each colour section is split into **Lighter** and **Darker** subsections by the measured lightness of the block's textures. Blocks the pack excludes are left out — see below.

**What counts as a station block:** a block you put items into to process or refine them into other things — the furnace, the [[Blood Magic/Alchemical Reaction Chamber|Alchemical Reaction Chamber]], the Fluid Encapsulator and their like. Station blocks are left out of this index. The colour-named station blocks found and dropped:

- **Botany Pots** (botanypots, botanypotstiers) — 384 blocks: coloured concrete, terracotta and glazed terracotta pots and hopper pots.
- **Ex Deorum** — 8 blocks: the archwood crucibles and compressed sieves.
- **ProjectE** — 1 block: the Red Matter Furnace (`projecte:rm_furnace`).

**How the colour groups work:** a block is assigned by the colour word in its display name (or, when the display name has none, in its id path). The mapping from the 16 dye colours to colour-theory groups is **My inference** — colour theory does not come from a pack file:

| Group | Dye colours |
|---|---|
| Primary | Red, yellow, blue |
| Secondary | Orange (red + yellow), green (yellow + blue), purple (red + blue) |
| Tertiary | Lime (yellow-green), cyan (green-blue), light blue (blue-green tint), magenta (red-purple), pink (red-purple tint) |
| Neutral (separate) | White, light gray, gray, black, brown |

**How lighter and darker are decided:** each block's model is traced from its blockstate through its model chain to its textures in the pack's mod jars and the vanilla 1.20.1 client jar; the opaque pixels (alpha ≥ 32) of the model's textures are averaged and the average converted to CIELAB lightness L* (0 is black, 100 is white). Where a model face carries `tintindex` and the block's name holds a dye colour, the texture is multiplied by the standard Minecraft dye colour (red `#B02E26`, light blue `#3AB3DA` and so on). Vanilla beds and banners use their coloured entity textures; a candle cake measures only its candle, a potted plant only its plant; Twilight Forest's castle doors tint their rune overlays as in game. Within each colour section the blocks are split at the section's **median L\***: **Lighter** is at or above the median and **Darker** below it. That median cut is **My inference** — the pack itself defines no shades — and it is relative to the colour, so a Lighter blue can be darker than a Darker yellow.

> [!note] Limits of the measurement
> The figure is an average of model textures, not a screenshot: a block with a neutral casing and a coloured trim averages both; see-through textures count only their painted pixels; animated textures are measured from one frame. Where a block has several random model variants (for example Twilight Forest's castle rune bricks), the textures of all its variants are averaged.

**Excluded as name matches, not colour names:** `Black Hole` / `White Hole` (Industrial Foregoing black hole tanks and units, Molecular Manipulator, NuclearCraft — 19 blocks) and Builder's Pattern's `Flip Regions (purple is source, white is target)` — 20 blocks total.

**Excluded by the pack:** the pack's own JEI exclusion script (`overrides/kubejs/client_scripts/jei/hide_combined.js`, with every flag in `overrides/kubejs/config/jei_config.json` set to hide) hides 3,520 of the colour-named blocks, so they are left out here:

- **chipped** — all 2,091 colour-named blocks. The script hides the whole mod except its seven workbenches, none of which is colour-named.
- **rechiseled** — all 171 colour-named blocks. The script hides the whole mod except `rechiseled:chisel`.
- **betterblockz** — 846 blocks; 66 stay (the script keeps its short allow-list and every id ending `_0`).
- **enviromats** — 336 blocks whose id contains cobble, polished, brick or tile; 160 stay (plain alabaster blocks, borderless glass, mica and smooth glass with their slabs, stairs, walls and panes).
- **chisel_chipped_integration** — 76 blocks; 5 stay from the script's allow-list (`factory_blue_framed_circuit`, `factory_blue_wireframe`, `futura_cyan_screen`, `futura_gray_screen`, `futura_purple_me_controller`).

**Excluded by the JEI item blacklist:** the pack's `overrides/config/jei/blacklist.json` (7,399 item ids hidden in JEI) hides a further 769 colour-named blocks, so these are left out too:

- **enderio** — 640 blocks: every patterned clear-glass and fused-quartz variant; only the 32 plain `clear_glass_<colour>` and `fused_quartz_<colour>` blocks stay (2 per colour).
- **armorplus** — 96 blocks: all its coloured castle-block and stone-brick blocks (12 blocks each in red, yellow, blue, orange, green, purple, white and black).
- **waystones** — 16 blocks: every sharestone (`<colour>_sharestone`). `waystones:blackstone_waystone` stays.
- **silentgems** — 16 blocks: the `_glowrose`, `_lamp`, `_lamp_inverted_on`, `_small_bricks`, `_tiles`, `chiseled_`, `polished_` and `smooth_` blocks for white and black diamond (8 per colour).
- **exdeorum** — 1 block: `exdeorum:compressed_red_sand`.

**Not in this index:** the remaining 17,195 registered blocks carry no dye colour in their id or display name, so there is no colour name to sort them by; they belong on their mod and system pages.

> [!info] Sourced — how the list was built
> Block ids and display names come from the **Project Infinity 0.1 0.0.53.3** pack archive (<https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip>): the 374 mod jars named in its `manifest.json` (each jar's `assets/*/lang/en_us.json` and `assets/*/blockstates/` read directly), the pack's `overrides/` language files and `overrides/mods/cc-tweaked-1.20.1-forge-1.122.0.jar`, plus the vanilla Minecraft 1.20.1 client jar's language file and blockstates. Read 16 Dec 2026; the JEI exclusions in `overrides/kubejs/client_scripts/jei/hide_combined.js` and `overrides/config/jei/blacklist.json` were re-checked 18 Dec 2026. The lightness values come from the block textures in the 28 mod jars named in that manifest plus the vanilla 1.20.1 client jar, downloaded from the CurseForge CDN (manifest file IDs; jar names cross-checked against ForgeBase's 0.0.53.3 mod list) and read directly on 22 Dec 2026; the texture averaging, the dye-tint rule and the median L* split are **My inference**, not statements in the pack. The colour-word matching, station filtering and group assignment are **My inference**, not statements in the pack.

## On this page

- [[#Counts]]
- [[#Light-emitting blocks]]
- [[#Primary colours]]
- [[#Secondary colours]]
- [[#Tertiary colours]]
- [[#Neutral colours]]

## Counts

| Group | Blocks | Lighter | Darker |
|---|---:|---:|---:|
| Primary | 223 | 114 | 109 |
| Secondary | 176 | 89 | 87 |
| Tertiary | 272 | 141 | 131 |
| Neutral (separate) | 330 | 170 | 160 |
| **Total listed** | **1,001** | **514** | **487** |

Each colour is split into a **Lighter** and a **Darker** subsection at the section's median texture lightness, then grouped by mod; blocks are grouped by family within each mod, and a family row lists every block in the family and its id. Colours in the group order: primary — red, yellow, blue; secondary — orange, green, purple; tertiary — lime, cyan, light blue, magenta, pink; neutral — white, light gray, gray, black, brown.

## Light-emitting blocks

Blocks on this page that emit block light, with the level they emit on Minecraft's 0–15 scale. This is a cross-cut of the colour tables below — the same blocks also appear under their colour — and gives only the light values; how to make each block and the other light sources in the pack are on [[Light producing blocks]].

**299 of the 1,001 blocks listed on this page can emit light** (counted from their IDs — **My inference**, not a pack statement). The table covers 301 blocks: the other two are Silent's Gems' unlit lamp blocks (`white_diamond_lamp_inverted` and `black_diamond_lamp_inverted`). Where the light depends on a block state (lit/unlit, redstone power, candle count), every state is given.

| Mod | Block family | IDs | Light | Notes |
|---|---|---|---:|---|
| Minecraft | Candles (16 colours) | `minecraft:<colour>_candle` | 3 / 6 / 9 / 12 lit (1–4 candles), 0 unlit | Placed unlit; light with flint and steel, a fire charge or a flaming projectile. Up to four candles share one block, each adding 3 light. |
| Minecraft | Candle Cakes (16 colours) | `minecraft:<colour>_candle_cake` | 3 lit, 0 unlit | Behaves as one lit candle. |
| Actually Additions | Coloured Lamps (16 colours) | `actuallyadditions:lamp_<colour>` | 15 lit, 0 unlit | Placed unlit; right-click with an empty hand toggles it. |
| Actually Additions | Crystal Clusters (6) | `actuallyadditions:enori_crystal_cluster`, `restonia_crystal_cluster`, `palis_crystal_cluster`, `diamatine_crystal_cluster`, `void_crystal_cluster`, `emeradic_crystal_cluster` | 7 | All six use `CrystalClusterBlock`, whose properties set light 7. |
| BetterBlockZ | Cyber Light full-block forms | `betterblockz:cyberlight_blockz_0`, `betterblockz:cyberlight_alt_blockz_0` | 15 lit, 0 while powered | Placed lit (`LIT=true`). A redstone update turns them off while powered and back on when unpowered (`CyberLightRedstoneControlBlock`). |
| BetterBlockZ | Cyber Light thin, panel and bar forms | `betterblockz:cyberlight_thin_0`, `betterblockz:cyberlight_thin_alt_0`, `betterblockz:cyberlight_bar_0`, `betterblockz:cyberlight_bar_vertical_0` | 15 | Fixed light 15; these forms have no `LIT` property and redstone does not turn them off. |
| BetterBlockZ | Zeon bases (16 colours) | `betterblockz:zeon_<colour>_blockz_0` | 15 lit, 0 while powered | `GlowingBlock`: placed lit (`LIT=true`); a redstone update turns it off while powered and back on when unpowered. |
| Botania | Glimmering flowers and their potted forms (16 each) | `botania:<colour>_shiny_flower`, `botania:potted_<colour>_shiny_flower` | 15 | The potted block is given the same light level as the flower. |
| Botania | Floating flowers (16) | `botania:<colour>_floating_flower` | 15 | |
| Botania | Buried petals (16) | `botania:<colour>_buried_petals` | 4 | The buried petal block emits light 4. |
| Botania | Shimmering mushrooms and their potted forms (16 each) | `botania:<colour>_mushroom`, `botania:potted_<colour>_mushroom` | 3 | The potted block is given the same light level as the mushroom. |
| Endless Biomes | Radon Lamps (16 colours) | `endlessbiomes:<colour>_radon_lamp` | 15 | |
| PneumaticCraft: Repressurized | Wall Lamps (16 colours) | `pneumaticcraft:wall_lamp_<colour>` | 15 lit, 0 off | Lit when no redstone signal is present. |
| PneumaticCraft: Repressurized | Inverted Wall Lamps (16 colours) | `pneumaticcraft:wall_lamp_inverted_<colour>` | 15 lit, 0 off | Lit while powered by redstone. |
| ProjectE | Red Matter Block | `projecte:red_matter_block` | 14 | ProjectE registers every matter block with light 14. |
| ProjectExpansion | Advanced Alchemical Chests (16 colours) | `projectexpansion:<colour>_advanced_alchemical_chest` | 10 | Every colour uses the same light 10. |
| ProjectExpansion | Matter-tier machines and blocks (11 colours) | `projectexpansion:<colour>_collector`, `projectexpansion:<colour>_emc_link`, `projectexpansion:<colour>_power_flower`, `projectexpansion:<colour>_relay`, and for 10 colours (not red) `projectexpansion:<colour>_matter_block` | see table below | Light is `min(matter.ordinal(), 15)` — one less than the MK number in the block's name. |
| Silent's Gems | White and Black Diamond Gem Lamps | `silentgems:white_diamond_lamp_on`, `silentgems:black_diamond_lamp_on`, `silentgems:white_diamond_lamp_inverted`, `silentgems:black_diamond_lamp_inverted` | `_lamp_on`: 15; `_lamp_inverted`: 0 | A normal lamp swaps to its `_lamp_on` block (15) while powered. The inverted lamp's unlit block `_lamp_inverted` (0) is on this page; its lit block `_lamp_inverted_on` (15) is hidden by the pack's JEI script. |
| Silent's Gems | Potted Glowroses | `silentgems:potted_white_diamond_glowrose`, `silentgems:potted_black_diamond_glowrose` | 15 | Pack config `overrides/config/silentgems-common.toml` sets `[block.glowrose] pottedLight = 15`; the hidden free-standing glowrose has `normalLight = 10`. |
| The Twilight Forest | Force Fields | `twilightforest:blue_force_field`, `twilightforest:green_force_field`, `twilightforest:orange_force_field`, `twilightforest:pink_force_field` | 2 | Every `ForceFieldBlock` colour on this page emits 2. |

### ProjectExpansion matter-tier light by colour

| Colour | MK | Collector, EMC Link, Power Flower, Relay | Matter Block |
|---|---:|---:|---:|
| Red | MK 3 | 2 | — (no `projectexpansion:red_matter_block`; ProjectE's Red Matter Block is the red matter block, 14) |
| Magenta | MK 4 | 3 | 3 |
| Pink | MK 5 | 4 | 4 |
| Purple | MK 6 | 5 | 5 |
| Blue | MK 8 | 7 | 7 |
| Cyan | MK 9 | 8 | 8 |
| Green | MK 10 | 9 | 9 |
| Lime | MK 11 | 10 | 10 |
| Yellow | MK 12 | 11 | 11 |
| Orange | MK 13 | 12 | 12 |
| White | MK 14 | 13 | 13 |

Violet (MK 7, light 6) is not on this page because `violet` is not one of the 16 dye colour words.

**Checked and not emitting:** colour-named blocks on this page whose registered light level is 0:

- **BetterBlockZ** — `zeno_<colour>_blockz_0` and `zome_<colour>_blockz_0` (16 each): only names starting `zeon` get the light-15 property. The other colour-named BetterBlockZ families on this page (`agon_blockz_0`, `lablink_19_blockz_0`, `myst_blockz_0`, `number_blockz_0`, `reactor_1_blockz_0`, `reactor_7_blockz_0`, `tintedglass_blockz_0`, `zenohex_blockz_0`, `zoea_0_blockz_0`–`zoea_3_blockz_0`) use the default properties with no light.
- **Chisel Chipped Integration** — `futura_cyan_screen`, `futura_gray_screen`, `futura_purple_me_controller`, `factory_blue_framed_circuit` and `factory_blue_wireframe` set no light; the purple ME controller's light lambda returns 0 for every `BLOCKSTATE`.
- **EnderIO** — `clear_glass_<colour>` and `fused_quartz_<colour>` are the plain non-emitting glass variants (`GlassLighting.NONE`, light 0).
- **ElevatorID** — the colour elevators have no fixed light level; `ElevatorBlock.getLightEmission` returns the light emission of the block state the elevator holds (`tile.getHeldState()`), so an elevator emits nothing of its own unless it is set to hold a light-emitting block.
- **Botania** — Mystical flowers, Tall Mystical flowers, petal blocks, pavements, red quartz and the red-string blocks have no light property.
- **ProjectExpansion** — the colour fuel blocks (`<colour>_fuel_block`) are plain blocks with no light.
- **Others** — the remaining blocks on the page (terracotta, wool, concrete, glass, beds, banners, carpets, shulker boxes, alabaster, shield templates, ores, plants and so on) have no light property.

> [!warning] Conflict — [[Light producing blocks]] BetterBlockZ row
> [[Light producing blocks]] gives every Cyber Light form "15 while lit, 0 when switched off". In `betterblockz-0.2.10-1.20.1-forge.jar`, only the full block, `cyberlight_alt`, `cyberlight_secret` and `cyberlight_cycle` families use the `LIT` property; `cyberlight_thin_<0-15>`, `cyberlight_thin_alt_<0-15>`, `cyberlight_bar_<0-15>` and `cyberlight_bar_vertical_<0-15>` are built with a fixed light 15 and no `LIT` property (`ModBlocks`, `WallOrFloorLightBlock`, `LightPanelBlock`, `FlatBarLightBlock`, `FlatBarLightVerticalBlock`). This section states the jar values; the row on [[Light producing blocks]] still reads the old wording.

> [!info] Sourced — light levels
> Light values were read on 26 Dec 2026 from the mod jars named in the shipped Project Infinity 0.1 0.0.53.3 `manifest.json`, downloaded from the CurseForge CDN by manifest file ID:
> - **Actually Additions blocks** — `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` (mod id `actuallyadditions`, display name Actually Subtractions): `BlockColoredLamp.getLightEmission` (15 when `LIT`, else 0) and `CrystalClusterBlock` properties (light 7).
> - **BetterBlockZ 0.2.10** — `betterblockz-0.2.10-1.20.1-forge.jar`: `ModBlocks.getProps` (light 15 for names starting `zeon`; `LIT ? 15 : 0` for `cyberlight` and `cyberlight_alt`) and `ModBlocks` `m_60953_` lambdas (fixed 15 on `cyberlight_thin_`, `cyberlight_thin_alt_`, `cyberlight_bar_`, `cyberlight_bar_vertical_`), `GlowingBlock` (15 lit / 0 unlit), `CyberLightRedstoneControlBlock` (placed lit, redstone update toggles `LIT`), `WallOrFloorLightBlock`, `LightPanelBlock`, `FlatBarLightBlock`, `FlatBarLightVerticalBlock`.
> - **Botania 1.20.1-456-FORGE** — `Botania-1.20.1-456-FORGE.jar`: `BotaniaBlocks` (shiny flowers 15, potted shiny flowers 15 via `flowerPot(..., 15)`, floating flowers 15 via `FLOATING_PROPS`, buried petals 4, mushrooms 3, potted mushrooms 3 via `flowerPot(..., 3)`; mystical flowers, tall mystical flowers, petal blocks and the other colour blocks carry no light property).
> - **Endless Biomes 1.6.1** — `EndlessBiomes 1.6.1 - 1.20.1.jar`: the sixteen `*RadonLampBlock` constructors (`lightLevel` 15).
> - **PneumaticCraft: Repressurized 6.0.23** — `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar`: `WallLampBlock.getLightValue` (15 when lit, else 0) and `shouldLight` (`inverted != hasNeighborSignal`); `ModBlocks` registers all 16 `wall_lamp_<colour>` and 16 `wall_lamp_inverted_<colour>`, and the plastic bricks without light.
> - **ProjectE PE1.0.1** — `ProjectE-1.20.1-PE1.0.1.jar`: `PEBlocks.registerMatterBlock` (light 14).
> - **ProjectExpansion 1.1.3** — `projectexpansion-1.20.1-1.1.3.jar`: `BlockCollector`, `BlockEMCLink`, `BlockMatter`, `BlockPowerFlower` and `BlockRelay` (`Math.min(matter.ordinal(), 15)`), `BlockAdvancedAlchemicalChest` (light 10), the `Matter` enum declaration order (ordinal), and `Fuel` (fuel blocks registered as plain `Block` with no light property).
> - **Silent's Gems 4.7.0** — `silents-gems-1.20.1-4.7.0.jar`: `Gems.registerLamp` (15 when `state.lit()`, else 0), `GemLampBlock.State` (`_lamp_on` is ON, lit; `_lamp_inverted` is INVERTED_OFF, unlit), `Gems` glowrose properties (`normalLight` default 10) and potted glowrose properties (`pottedLight` default 15); pack `overrides/config/silentgems-common.toml` sets `[block.glowrose] pottedLight = 15`.
> - **The Twilight Forest 4.3.2508** — `twilightforest-1.20.1-4.3.2508-universal.jar`: `TFBlocks` (`*_FORCE_FIELD` entries use `lightLevel` 2; castle doors, castle rune bricks, thorns, `red_thread` and `potted_green_thorn` carry no light property).
> - **Minecraft candles and candle cakes** — Minecraft Wiki [Candle](https://minecraft.wiki/w/Candle) and [Light](https://minecraft.wiki/w/Light); the same values are on [[Light producing blocks]].
>
> Every other mod jar behind this page's blocks (Chipped, Chisel Chipped Integration, Cyclic, EnderIO, ElevatorID, EnviroMats, L_Ender's Cataclysm, aether_dragon, ExtendedCrafting, insaneae2addons, NeoECOAE, Waystones, Ex Deorum, Snad, Thermal Foundation, Industrial Foregoing, KubeJS, RFTools Builder and Rechiseled) was scanned the same way for `lightLevel`/`getLightEmission`; none of their colour-named blocks on this page has a fixed non-zero light level (the ElevatorID elevator's dynamic held-state light is noted above).

## Primary colours

The three primary colours: red, yellow and blue.

### Red — 92 blocks

#### Lighter — 48 blocks
Measured texture lightness L* 42.2–88.0 (at or above the red median L* 42.2).

##### actuallyadditions (1)

| Blocks | IDs |
|---|---|
| Red Lamp | `actuallyadditions:lamp_red` |

##### aether_dragon (1)

| Blocks | IDs |
|---|---|
| Red glazed mosaic | `aether_dragon:redglazedmosaic` |

##### botania (22)

| Blocks | IDs |
|---|---|
| Block of Redquartz, Pillar Redquartz Block, Redquartz Slab, Redquartz Stairs | `botania:red_quartz`, `botania:red_quartz_pillar`, `botania:red_quartz_slab`, `botania:red_quartz_stairs` |
| Chiseled Redquartz Block | `botania:chiseled_red_quartz` |
| Floating Red Flower | `botania:red_floating_flower` |
| Glimmering Red Flower | `botania:red_shiny_flower` |
| Mystical Red Flower | `botania:red_mystical_flower` |
| Potted Glimmering Red Flower | `botania:potted_red_shiny_flower` |
| Potted Mystical Red Flower | `botania:potted_red_mystical_flower` |
| Potted Red Shimmering Mushroom | `botania:potted_red_mushroom` |
| Red Portuguese Pavement, Red Portuguese Pavement Slab, Red Portuguese Pavement Stairs | `botania:red_pavement`, `botania:red_pavement_slab`, `botania:red_pavement_stairs` |
| Red Shimmering Mushroom | `botania:red_mushroom` |
| Red Stringed Comparator | `botania:red_string_comparator` |
| Red Stringed Container | `botania:red_string_container` |
| Red Stringed Dispenser | `botania:red_string_dispenser` |
| Red Stringed Interceptor | `botania:red_string_interceptor` |
| Red Stringed Nutrifier | `botania:red_string_fertilizer` |
| Red Stringed Spoofer | `botania:red_string_relay` |
| Tall Mystical Red Flower | `botania:red_double_flower` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Red Elevator | `elevatorid:elevator_red` |

##### minecraft (18)

| Blocks | IDs |
|---|---|
| Chiseled Red Sandstone | `minecraft:chiseled_red_sandstone` |
| Cut Red Sandstone, Cut Red Sandstone Slab | `minecraft:cut_red_sandstone`, `minecraft:cut_red_sandstone_slab` |
| Potted Red Mushroom | `minecraft:potted_red_mushroom` |
| Potted Red Tulip | `minecraft:potted_red_tulip` |
| Red Bed | `minecraft:red_bed` |
| Red Glazed Terracotta | `minecraft:red_glazed_terracotta` |
| Red Mushroom | `minecraft:red_mushroom` |
| Red Mushroom Block | `minecraft:red_mushroom_block` |
| Red Sand | `minecraft:red_sand` |
| Red Sandstone, Red Sandstone Slab, Red Sandstone Stairs, Red Sandstone Wall | `minecraft:red_sandstone`, `minecraft:red_sandstone_slab`, `minecraft:red_sandstone_stairs`, `minecraft:red_sandstone_wall` |
| Red Tulip | `minecraft:red_tulip` |
| Smooth Red Sandstone, Smooth Red Sandstone Slab, Smooth Red Sandstone Stairs | `minecraft:smooth_red_sandstone`, `minecraft:smooth_red_sandstone_slab`, `minecraft:smooth_red_sandstone_stairs` |

##### projectexpansion (3)

| Blocks | IDs |
|---|---|
| Red Collector [MK 3] | `projectexpansion:red_collector` |
| Red EMC Link [MK 3] | `projectexpansion:red_emc_link` |
| Red Power Flower [MK 3] | `projectexpansion:red_power_flower` |

##### rftoolsbuilder (1)

| Blocks | IDs |
|---|---|
| Red Shield Template | `rftoolsbuilder:red_shield_template_block` |

##### snad (1)

| Blocks | IDs |
|---|---|
| Red Snad | `snad:red_snad` |

#### Darker — 44 blocks
Measured texture lightness L* 11.0–41.1 (below the red median L* 42.2).

##### actuallyadditions (1)

| Blocks | IDs |
|---|---|
| Red Crystal Cluster | `actuallyadditions:restonia_crystal_cluster` |

##### betterblockz (3)

| Blocks | IDs |
|---|---|
| Zeno Red Base | `betterblockz:zeno_red_blockz_0` |
| Zeon Red Base (CTM) | `betterblockz:zeon_red_blockz_0` |
| Zome Red Base (CTM) | `betterblockz:zome_red_blockz_0` |

##### botania (2)

| Blocks | IDs |
|---|---|
| Buried Red Petal | `botania:red_buried_petals` |
| Red Petal Block | `botania:red_petal_block` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Red Clear Glass | `enderio:clear_glass_red` |
| Red Fused Quartz | `enderio:fused_quartz_red` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Red Radon Lamp | `endlessbiomes:red_radon_lamp` |

##### enviromats (10)

| Blocks | IDs |
|---|---|
| Red Alabaster, Red Alabaster Slab, Red Alabaster Stairs, Red Alabaster Wall | `enviromats:alabaster_red`, `enviromats:alabaster_red_slab`, `enviromats:alabaster_red_stairs`, `enviromats:alabaster_red_wall` |
| Red Borderless Glass | `enviromats:borderless_glass_red` |
| Red Borderless Glass Pane | `enviromats:borderless_glass_pane_red` |
| Red Mica | `enviromats:mica_red` |
| Red Mica Pane | `enviromats:mica_pane_red` |
| Red Smooth Glass | `enviromats:smooth_glass_red` |
| Red Smooth Glass Pane | `enviromats:smooth_glass_pane_red` |

##### minecraft (16)

| Blocks | IDs |
|---|---|
| Red Banner | `minecraft:red_banner` |
| Red Candle | `minecraft:red_candle` |
| Red Candle Cake | `minecraft:red_candle_cake` |
| Red Carpet | `minecraft:red_carpet` |
| Red Concrete | `minecraft:red_concrete` |
| Red Concrete Powder | `minecraft:red_concrete_powder` |
| Red Nether Brick Slab, Red Nether Brick Stairs, Red Nether Brick Wall | `minecraft:red_nether_brick_slab`, `minecraft:red_nether_brick_stairs`, `minecraft:red_nether_brick_wall` |
| Red Nether Bricks | `minecraft:red_nether_bricks` |
| Red Shulker Box | `minecraft:red_shulker_box` |
| Red Stained Glass, Red Stained Glass Pane | `minecraft:red_stained_glass`, `minecraft:red_stained_glass_pane` |
| Red Terracotta | `minecraft:red_terracotta` |
| Red Wall Banner | `minecraft:red_wall_banner` |
| Red Wool | `minecraft:red_wool` |

##### pneumaticcraft (4)

| Blocks | IDs |
|---|---|
| Red Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_red` |
| Red Wall Lamp | `pneumaticcraft:wall_lamp_red` |
| Red Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_red` |
| Smooth Red Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_red` |

##### projecte (1)

| Blocks | IDs |
|---|---|
| Red Matter Block | `projecte:red_matter_block` |

##### projectexpansion (2)

| Blocks | IDs |
|---|---|
| Red Advanced Alchemical Chest | `projectexpansion:red_advanced_alchemical_chest` |
| Red Relay [MK 3] | `projectexpansion:red_relay` |

##### thermal (1)

| Blocks | IDs |
|---|---|
| Bituminous Red Sand | `thermal:oil_red_sand` |

##### twilightforest (1)

| Blocks | IDs |
|---|---|
| Red Thread | `twilightforest:red_thread` |

### Yellow — 59 blocks

#### Lighter — 30 blocks
Measured texture lightness L* 71.3–88.4 (at or above the yellow median L* 71.3).

##### actuallyadditions (1)

| Blocks | IDs |
|---|---|
| Yellow Lamp | `actuallyadditions:lamp_yellow` |

##### botania (5)

| Blocks | IDs |
|---|---|
| Buried Yellow Petal | `botania:yellow_buried_petals` |
| Glimmering Yellow Flower | `botania:yellow_shiny_flower` |
| Potted Glimmering Yellow Flower | `botania:potted_yellow_shiny_flower` |
| Tall Mystical Yellow Flower | `botania:yellow_double_flower` |
| Yellow Petal Block | `botania:yellow_petal_block` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Yellow Elevator | `elevatorid:elevator_yellow` |

##### enviromats (10)

| Blocks | IDs |
|---|---|
| Yellow Alabaster, Yellow Alabaster Slab, Yellow Alabaster Stairs, Yellow Alabaster Wall | `enviromats:alabaster_yellow`, `enviromats:alabaster_yellow_slab`, `enviromats:alabaster_yellow_stairs`, `enviromats:alabaster_yellow_wall` |
| Yellow Borderless Glass | `enviromats:borderless_glass_yellow` |
| Yellow Borderless Glass Pane | `enviromats:borderless_glass_pane_yellow` |
| Yellow Mica | `enviromats:mica_yellow` |
| Yellow Mica Pane | `enviromats:mica_pane_yellow` |
| Yellow Smooth Glass | `enviromats:smooth_glass_yellow` |
| Yellow Smooth Glass Pane | `enviromats:smooth_glass_pane_yellow` |

##### minecraft (9)

| Blocks | IDs |
|---|---|
| Yellow Candle | `minecraft:yellow_candle` |
| Yellow Carpet | `minecraft:yellow_carpet` |
| Yellow Concrete | `minecraft:yellow_concrete` |
| Yellow Concrete Powder | `minecraft:yellow_concrete_powder` |
| Yellow Glazed Terracotta | `minecraft:yellow_glazed_terracotta` |
| Yellow Shulker Box | `minecraft:yellow_shulker_box` |
| Yellow Stained Glass, Yellow Stained Glass Pane | `minecraft:yellow_stained_glass`, `minecraft:yellow_stained_glass_pane` |
| Yellow Wool | `minecraft:yellow_wool` |

##### projectexpansion (1)

| Blocks | IDs |
|---|---|
| Yellow Collector [MK 12] | `projectexpansion:yellow_collector` |

##### rftoolsbuilder (1)

| Blocks | IDs |
|---|---|
| Yellow Shield Template | `rftoolsbuilder:yellow_shield_template_block` |

##### twilightforest (2)

| Blocks | IDs |
|---|---|
| Yellow Castle Door | `twilightforest:yellow_castle_door` |
| Yellow Castle Rune Brick | `twilightforest:yellow_castle_rune_brick` |

#### Darker — 29 blocks
Measured texture lightness L* 22.5–70.8 (below the yellow median L* 71.3).

##### betterblockz (3)

| Blocks | IDs |
|---|---|
| Zeno Yellow Base | `betterblockz:zeno_yellow_blockz_0` |
| Zeon Yellow Base (CTM) | `betterblockz:zeon_yellow_blockz_0` |
| Zome Yellow Base (CTM) | `betterblockz:zome_yellow_blockz_0` |

##### botania (8)

| Blocks | IDs |
|---|---|
| Floating Yellow Flower | `botania:yellow_floating_flower` |
| Mystical Yellow Flower | `botania:yellow_mystical_flower` |
| Potted Mystical Yellow Flower | `botania:potted_yellow_mystical_flower` |
| Potted Yellow Shimmering Mushroom | `botania:potted_yellow_mushroom` |
| Yellow Portuguese Pavement, Yellow Portuguese Pavement Slab, Yellow Portuguese Pavement Stairs | `botania:yellow_pavement`, `botania:yellow_pavement_slab`, `botania:yellow_pavement_stairs` |
| Yellow Shimmering Mushroom | `botania:yellow_mushroom` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Yellow Clear Glass | `enderio:clear_glass_yellow` |
| Yellow Fused Quartz | `enderio:fused_quartz_yellow` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Yellow Radon Lamp | `endlessbiomes:yellow_radon_lamp` |

##### minecraft (5)

| Blocks | IDs |
|---|---|
| Yellow Banner | `minecraft:yellow_banner` |
| Yellow Bed | `minecraft:yellow_bed` |
| Yellow Candle Cake | `minecraft:yellow_candle_cake` |
| Yellow Terracotta | `minecraft:yellow_terracotta` |
| Yellow Wall Banner | `minecraft:yellow_wall_banner` |

##### pneumaticcraft (4)

| Blocks | IDs |
|---|---|
| Smooth Yellow Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_yellow` |
| Yellow Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_yellow` |
| Yellow Wall Lamp | `pneumaticcraft:wall_lamp_yellow` |
| Yellow Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_yellow` |

##### projectexpansion (6)

| Blocks | IDs |
|---|---|
| Yellow Advanced Alchemical Chest | `projectexpansion:yellow_advanced_alchemical_chest` |
| Yellow EMC Link [MK 12] | `projectexpansion:yellow_emc_link` |
| Yellow Fuel Block | `projectexpansion:yellow_fuel_block` |
| Yellow Matter Block | `projectexpansion:yellow_matter_block` |
| Yellow Power Flower [MK 12] | `projectexpansion:yellow_power_flower` |
| Yellow Relay [MK 12] | `projectexpansion:yellow_relay` |

### Blue — 72 blocks

#### Lighter — 36 blocks
Measured texture lightness L* 35.3–81.6 (at or above the blue median L* 34.0).

##### actuallyadditions (2)

| Blocks | IDs |
|---|---|
| Blue Crystal Cluster | `actuallyadditions:palis_crystal_cluster` |
| Blue Lamp | `actuallyadditions:lamp_blue` |

##### aether_dragon (6)

| Blocks | IDs |
|---|---|
| Aureate blue beam | `aether_dragon:aureatebluebeam` |
| Aureate blue beam brick | `aether_dragon:aureatebluebeambrick` |
| Aureate blue head | `aether_dragon:aureatebluehead` |
| Aureate blue pillar | `aether_dragon:aureatebluepillar` |
| Blue glazed mosaic | `aether_dragon:blueglazedmosaic` |
| Mosaic blue | `aether_dragon:mosaicblue` |

##### botania (7)

| Blocks | IDs |
|---|---|
| Blue Portuguese Pavement, Blue Portuguese Pavement Slab, Blue Portuguese Pavement Stairs | `botania:blue_pavement`, `botania:blue_pavement_slab`, `botania:blue_pavement_stairs` |
| Blue Shimmering Mushroom | `botania:blue_mushroom` |
| Glimmering Blue Flower | `botania:blue_shiny_flower` |
| Potted Blue Shimmering Mushroom | `botania:potted_blue_mushroom` |
| Potted Glimmering Blue Flower | `botania:potted_blue_shiny_flower` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Blue Elevator | `elevatorid:elevator_blue` |

##### enviromats (4)

| Blocks | IDs |
|---|---|
| Blue Borderless Glass | `enviromats:borderless_glass_blue` |
| Blue Borderless Glass Pane | `enviromats:borderless_glass_pane_blue` |
| Blue Smooth Glass | `enviromats:smooth_glass_blue` |
| Blue Smooth Glass Pane | `enviromats:smooth_glass_pane_blue` |

##### minecraft (9)

| Blocks | IDs |
|---|---|
| Blue Bed | `minecraft:blue_bed` |
| Blue Candle | `minecraft:blue_candle` |
| Blue Candle Cake | `minecraft:blue_candle_cake` |
| Blue Concrete Powder | `minecraft:blue_concrete_powder` |
| Blue Ice | `minecraft:blue_ice` |
| Blue Orchid | `minecraft:blue_orchid` |
| Blue Stained Glass, Blue Stained Glass Pane | `minecraft:blue_stained_glass`, `minecraft:blue_stained_glass_pane` |
| Potted Blue Orchid | `minecraft:potted_blue_orchid` |

##### projectexpansion (3)

| Blocks | IDs |
|---|---|
| Blue Collector [MK 8] | `projectexpansion:blue_collector` |
| Blue EMC Link [MK 8] | `projectexpansion:blue_emc_link` |
| Blue Power Flower [MK 8] | `projectexpansion:blue_power_flower` |

##### rftoolsbuilder (1)

| Blocks | IDs |
|---|---|
| Blue Shield Template | `rftoolsbuilder:blue_shield_template_block` |

##### twilightforest (3)

| Blocks | IDs |
|---|---|
| Blue Castle Door | `twilightforest:blue_castle_door` |
| Blue Castle Rune Brick | `twilightforest:blue_castle_rune_brick` |
| Blue Force Field | `twilightforest:blue_force_field` |

#### Darker — 36 blocks
Measured texture lightness L* 6.1–32.7 (below the blue median L* 34.0).

##### betterblockz (3)

| Blocks | IDs |
|---|---|
| Zeno Blue Base | `betterblockz:zeno_blue_blockz_0` |
| Zeon Blue Base (CTM) | `betterblockz:zeon_blue_blockz_0` |
| Zome Blue Base (CTM) | `betterblockz:zome_blue_blockz_0` |

##### botania (6)

| Blocks | IDs |
|---|---|
| Blue Petal Block | `botania:blue_petal_block` |
| Buried Blue Petal | `botania:blue_buried_petals` |
| Floating Blue Flower | `botania:blue_floating_flower` |
| Mystical Blue Flower | `botania:blue_mystical_flower` |
| Potted Mystical Blue Flower | `botania:potted_blue_mystical_flower` |
| Tall Mystical Blue Flower | `botania:blue_double_flower` |

##### chisel_chipped_integration (2)

| Blocks | IDs |
|---|---|
| Factory Block | `chisel_chipped_integration:factory_blue_wireframe` |
| Factory Block | `chisel_chipped_integration:factory_blue_framed_circuit` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Blue Clear Glass | `enderio:clear_glass_blue` |
| Blue Fused Quartz | `enderio:fused_quartz_blue` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Blue Radon Lamp | `endlessbiomes:blue_radon_lamp` |

##### enviromats (6)

| Blocks | IDs |
|---|---|
| Blue Alabaster, Blue Alabaster Slab, Blue Alabaster Stairs, Blue Alabaster Wall | `enviromats:alabaster_blue`, `enviromats:alabaster_blue_slab`, `enviromats:alabaster_blue_stairs`, `enviromats:alabaster_blue_wall` |
| Blue Mica | `enviromats:mica_blue` |
| Blue Mica Pane | `enviromats:mica_pane_blue` |

##### minecraft (8)

| Blocks | IDs |
|---|---|
| Blue Banner | `minecraft:blue_banner` |
| Blue Carpet | `minecraft:blue_carpet` |
| Blue Concrete | `minecraft:blue_concrete` |
| Blue Glazed Terracotta | `minecraft:blue_glazed_terracotta` |
| Blue Shulker Box | `minecraft:blue_shulker_box` |
| Blue Terracotta | `minecraft:blue_terracotta` |
| Blue Wall Banner | `minecraft:blue_wall_banner` |
| Blue Wool | `minecraft:blue_wool` |

##### pneumaticcraft (4)

| Blocks | IDs |
|---|---|
| Blue Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_blue` |
| Blue Wall Lamp | `pneumaticcraft:wall_lamp_blue` |
| Blue Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_blue` |
| Smooth Blue Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_blue` |

##### projectexpansion (4)

| Blocks | IDs |
|---|---|
| Blue Advanced Alchemical Chest | `projectexpansion:blue_advanced_alchemical_chest` |
| Blue Fuel Block | `projectexpansion:blue_fuel_block` |
| Blue Matter Block | `projectexpansion:blue_matter_block` |
| Blue Relay [MK 8] | `projectexpansion:blue_relay` |

## Secondary colours

The secondary colours, each a mix of two primaries: orange (red + yellow), green (yellow + blue) and purple (red + blue).

### Orange — 56 blocks

#### Lighter — 28 blocks
Measured texture lightness L* 57.0–81.6 (at or above the orange median L* 56.9).

##### actuallyadditions (1)

| Blocks | IDs |
|---|---|
| Orange Lamp | `actuallyadditions:lamp_orange` |

##### botania (6)

| Blocks | IDs |
|---|---|
| Buried Orange Petal | `botania:orange_buried_petals` |
| Glimmering Orange Flower | `botania:orange_shiny_flower` |
| Orange Shimmering Mushroom | `botania:orange_mushroom` |
| Potted Glimmering Orange Flower | `botania:potted_orange_shiny_flower` |
| Potted Orange Shimmering Mushroom | `botania:potted_orange_mushroom` |
| Tall Mystical Orange Flower | `botania:orange_double_flower` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Orange Elevator | `elevatorid:elevator_orange` |

##### enviromats (10)

| Blocks | IDs |
|---|---|
| Orange Alabaster, Orange Alabaster Slab, Orange Alabaster Stairs, Orange Alabaster Wall | `enviromats:alabaster_orange`, `enviromats:alabaster_orange_slab`, `enviromats:alabaster_orange_stairs`, `enviromats:alabaster_orange_wall` |
| Orange Borderless Glass | `enviromats:borderless_glass_orange` |
| Orange Borderless Glass Pane | `enviromats:borderless_glass_pane_orange` |
| Orange Mica | `enviromats:mica_orange` |
| Orange Mica Pane | `enviromats:mica_pane_orange` |
| Orange Smooth Glass | `enviromats:smooth_glass_orange` |
| Orange Smooth Glass Pane | `enviromats:smooth_glass_pane_orange` |

##### minecraft (8)

| Blocks | IDs |
|---|---|
| Orange Candle | `minecraft:orange_candle` |
| Orange Carpet | `minecraft:orange_carpet` |
| Orange Concrete Powder | `minecraft:orange_concrete_powder` |
| Orange Glazed Terracotta | `minecraft:orange_glazed_terracotta` |
| Orange Shulker Box | `minecraft:orange_shulker_box` |
| Orange Stained Glass, Orange Stained Glass Pane | `minecraft:orange_stained_glass`, `minecraft:orange_stained_glass_pane` |
| Orange Wool | `minecraft:orange_wool` |

##### projectexpansion (1)

| Blocks | IDs |
|---|---|
| Orange Collector [MK 13] | `projectexpansion:orange_collector` |

##### twilightforest (1)

| Blocks | IDs |
|---|---|
| Orange Force Field | `twilightforest:orange_force_field` |

#### Darker — 28 blocks
Measured texture lightness L* 20.5–56.7 (below the orange median L* 56.9).

##### betterblockz (3)

| Blocks | IDs |
|---|---|
| Zeno Orange Base | `betterblockz:zeno_orange_blockz_0` |
| Zeon Orange Base (CTM) | `betterblockz:zeon_orange_blockz_0` |
| Zome Orange Base (CTM) | `betterblockz:zome_orange_blockz_0` |

##### botania (4)

| Blocks | IDs |
|---|---|
| Floating Orange Flower | `botania:orange_floating_flower` |
| Mystical Orange Flower | `botania:orange_mystical_flower` |
| Orange Petal Block | `botania:orange_petal_block` |
| Potted Mystical Orange Flower | `botania:potted_orange_mystical_flower` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Orange Clear Glass | `enderio:clear_glass_orange` |
| Orange Fused Quartz | `enderio:fused_quartz_orange` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Orange Radon Lamp | `endlessbiomes:orange_radon_lamp` |

##### minecraft (8)

| Blocks | IDs |
|---|---|
| Orange Banner | `minecraft:orange_banner` |
| Orange Bed | `minecraft:orange_bed` |
| Orange Candle Cake | `minecraft:orange_candle_cake` |
| Orange Concrete | `minecraft:orange_concrete` |
| Orange Terracotta | `minecraft:orange_terracotta` |
| Orange Tulip | `minecraft:orange_tulip` |
| Orange Wall Banner | `minecraft:orange_wall_banner` |
| Potted Orange Tulip | `minecraft:potted_orange_tulip` |

##### pneumaticcraft (4)

| Blocks | IDs |
|---|---|
| Orange Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_orange` |
| Orange Wall Lamp | `pneumaticcraft:wall_lamp_orange` |
| Orange Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_orange` |
| Smooth Orange Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_orange` |

##### projectexpansion (6)

| Blocks | IDs |
|---|---|
| Orange Advanced Alchemical Chest | `projectexpansion:orange_advanced_alchemical_chest` |
| Orange EMC Link [MK 13] | `projectexpansion:orange_emc_link` |
| Orange Fuel Block | `projectexpansion:orange_fuel_block` |
| Orange Matter Block | `projectexpansion:orange_matter_block` |
| Orange Power Flower [MK 13] | `projectexpansion:orange_power_flower` |
| Orange Relay [MK 13] | `projectexpansion:orange_relay` |

### Green — 65 blocks

#### Lighter — 33 blocks
Measured texture lightness L* 42.8–85.1 (at or above the green median L* 42.8).

##### actuallyadditions (6)

| Blocks | IDs |
|---|---|
| Ethetic Green Quartz | `actuallyadditions:ethetic_green_block` |
| Ethetic Green Quartz Slab, Ethetic Green Quartz Stairs, Ethetic Green Quartz Wall | `actuallyadditions:ethetic_green_slab`, `actuallyadditions:ethetic_green_stairs`, `actuallyadditions:ethetic_green_wall` |
| Green Crystal Cluster | `actuallyadditions:emeradic_crystal_cluster` |
| Green Lamp | `actuallyadditions:lamp_green` |

##### betterblockz (1)

| Blocks | IDs |
|---|---|
| Zeno Green Base | `betterblockz:zeno_green_blockz_0` |

##### botania (5)

| Blocks | IDs |
|---|---|
| Buried Green Petal | `botania:green_buried_petals` |
| Glimmering Green Flower | `botania:green_shiny_flower` |
| Green Shimmering Mushroom | `botania:green_mushroom` |
| Potted Glimmering Green Flower | `botania:potted_green_shiny_flower` |
| Potted Green Shimmering Mushroom | `botania:potted_green_mushroom` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Green Elevator | `elevatorid:elevator_green` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Green Radon Lamp | `endlessbiomes:green_radon_lamp` |

##### enviromats (6)

| Blocks | IDs |
|---|---|
| Green Borderless Glass | `enviromats:borderless_glass_green` |
| Green Borderless Glass Pane | `enviromats:borderless_glass_pane_green` |
| Green Mica | `enviromats:mica_green` |
| Green Mica Pane | `enviromats:mica_pane_green` |
| Green Smooth Glass | `enviromats:smooth_glass_green` |
| Green Smooth Glass Pane | `enviromats:smooth_glass_pane_green` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Green Bed | `minecraft:green_bed` |
| Green Carpet | `minecraft:green_carpet` |
| Green Concrete Powder | `minecraft:green_concrete_powder` |
| Green Glazed Terracotta | `minecraft:green_glazed_terracotta` |
| Green Stained Glass, Green Stained Glass Pane | `minecraft:green_stained_glass`, `minecraft:green_stained_glass_pane` |
| Green Wool | `minecraft:green_wool` |

##### projectexpansion (4)

| Blocks | IDs |
|---|---|
| Green Collector [MK 10] | `projectexpansion:green_collector` |
| Green EMC Link [MK 10] | `projectexpansion:green_emc_link` |
| Green Fuel Block | `projectexpansion:green_fuel_block` |
| Green Power Flower [MK 10] | `projectexpansion:green_power_flower` |

##### rftoolsbuilder (1)

| Blocks | IDs |
|---|---|
| Green Shield Template | `rftoolsbuilder:green_shield_template_block` |

##### twilightforest (1)

| Blocks | IDs |
|---|---|
| Green Force Field | `twilightforest:green_force_field` |

#### Darker — 32 blocks
Measured texture lightness L* 21.3–41.9 (below the green median L* 42.8).

##### betterblockz (2)

| Blocks | IDs |
|---|---|
| Zeon Green Base (CTM) | `betterblockz:zeon_green_blockz_0` |
| Zome Green Base (CTM) | `betterblockz:zome_green_blockz_0` |

##### botania (8)

| Blocks | IDs |
|---|---|
| Floating Green Flower | `botania:green_floating_flower` |
| Green Petal Block | `botania:green_petal_block` |
| Green Portuguese Pavement, Green Portuguese Pavement Slab, Green Portuguese Pavement Stairs | `botania:green_pavement`, `botania:green_pavement_slab`, `botania:green_pavement_stairs` |
| Mystical Green Flower | `botania:green_mystical_flower` |
| Potted Mystical Green Flower | `botania:potted_green_mystical_flower` |
| Tall Mystical Green Flower | `botania:green_double_flower` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Green Clear Glass | `enderio:clear_glass_green` |
| Green Fused Quartz | `enderio:fused_quartz_green` |

##### enviromats (4)

| Blocks | IDs |
|---|---|
| Green Alabaster, Green Alabaster Slab, Green Alabaster Stairs, Green Alabaster Wall | `enviromats:alabaster_green`, `enviromats:alabaster_green_slab`, `enviromats:alabaster_green_stairs`, `enviromats:alabaster_green_wall` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Green Banner | `minecraft:green_banner` |
| Green Candle | `minecraft:green_candle` |
| Green Candle Cake | `minecraft:green_candle_cake` |
| Green Concrete | `minecraft:green_concrete` |
| Green Shulker Box | `minecraft:green_shulker_box` |
| Green Terracotta | `minecraft:green_terracotta` |
| Green Wall Banner | `minecraft:green_wall_banner` |

##### pneumaticcraft (4)

| Blocks | IDs |
|---|---|
| Green Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_green` |
| Green Wall Lamp | `pneumaticcraft:wall_lamp_green` |
| Green Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_green` |
| Smooth Green Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_green` |

##### projectexpansion (3)

| Blocks | IDs |
|---|---|
| Green Advanced Alchemical Chest | `projectexpansion:green_advanced_alchemical_chest` |
| Green Matter Block | `projectexpansion:green_matter_block` |
| Green Relay [MK 10] | `projectexpansion:green_relay` |

##### twilightforest (2)

| Blocks | IDs |
|---|---|
| Green Thorns | `twilightforest:green_thorns` |
| Potted Green Thorn | `twilightforest:potted_green_thorn` |

### Purple — 55 blocks

#### Lighter — 28 blocks
Measured texture lightness L* 33.9–61.2 (at or above the purple median L* 33.9).

##### actuallyadditions (1)

| Blocks | IDs |
|---|---|
| Purple Lamp | `actuallyadditions:lamp_purple` |

##### botania (3)

| Blocks | IDs |
|---|---|
| Buried Purple Petal | `botania:purple_buried_petals` |
| Potted Purple Shimmering Mushroom | `botania:potted_purple_mushroom` |
| Purple Shimmering Mushroom | `botania:purple_mushroom` |

##### chisel_chipped_integration (1)

| Blocks | IDs |
|---|---|
| Futura Block | `chisel_chipped_integration:futura_purple_me_controller` |

##### cyclic (1)

| Blocks | IDs |
|---|---|
| Purple Tulip | `cyclic:flower_purple_tulip` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Purple Elevator | `elevatorid:elevator_purple` |

##### enviromats (10)

| Blocks | IDs |
|---|---|
| Purple Alabaster, Purple Alabaster Slab, Purple Alabaster Stairs, Purple Alabaster Wall | `enviromats:alabaster_purple`, `enviromats:alabaster_purple_slab`, `enviromats:alabaster_purple_stairs`, `enviromats:alabaster_purple_wall` |
| Purple Borderless Glass | `enviromats:borderless_glass_purple` |
| Purple Borderless Glass Pane | `enviromats:borderless_glass_pane_purple` |
| Purple Mica | `enviromats:mica_purple` |
| Purple Mica Pane | `enviromats:mica_pane_purple` |
| Purple Smooth Glass | `enviromats:smooth_glass_purple` |
| Purple Smooth Glass Pane | `enviromats:smooth_glass_pane_purple` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Purple Bed | `minecraft:purple_bed` |
| Purple Carpet | `minecraft:purple_carpet` |
| Purple Concrete Powder | `minecraft:purple_concrete_powder` |
| Purple Stained Glass, Purple Stained Glass Pane | `minecraft:purple_stained_glass`, `minecraft:purple_stained_glass_pane` |
| Purple Terracotta | `minecraft:purple_terracotta` |
| Purple Wool | `minecraft:purple_wool` |

##### projectexpansion (4)

| Blocks | IDs |
|---|---|
| Purple Collector [MK 6] | `projectexpansion:purple_collector` |
| Purple EMC Link [MK 6] | `projectexpansion:purple_emc_link` |
| Purple Fuel Block | `projectexpansion:purple_fuel_block` |
| Purple Power Flower [MK 6] | `projectexpansion:purple_power_flower` |

#### Darker — 27 blocks
Measured texture lightness L* 11.9–33.3 (below the purple median L* 33.9).

##### betterblockz (3)

| Blocks | IDs |
|---|---|
| Zeno Purple Base | `betterblockz:zeno_purple_blockz_0` |
| Zeon Purple Base (CTM) | `betterblockz:zeon_purple_blockz_0` |
| Zome Purple Base (CTM) | `betterblockz:zome_purple_blockz_0` |

##### botania (7)

| Blocks | IDs |
|---|---|
| Floating Purple Flower | `botania:purple_floating_flower` |
| Glimmering Purple Flower | `botania:purple_shiny_flower` |
| Mystical Purple Flower | `botania:purple_mystical_flower` |
| Potted Glimmering Purple Flower | `botania:potted_purple_shiny_flower` |
| Potted Mystical Purple Flower | `botania:potted_purple_mystical_flower` |
| Purple Petal Block | `botania:purple_petal_block` |
| Tall Mystical Purple Flower | `botania:purple_double_flower` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Purple Clear Glass | `enderio:clear_glass_purple` |
| Purple Fused Quartz | `enderio:fused_quartz_purple` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Purple Radon Lamp | `endlessbiomes:purple_radon_lamp` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Purple Banner | `minecraft:purple_banner` |
| Purple Candle | `minecraft:purple_candle` |
| Purple Candle Cake | `minecraft:purple_candle_cake` |
| Purple Concrete | `minecraft:purple_concrete` |
| Purple Glazed Terracotta | `minecraft:purple_glazed_terracotta` |
| Purple Shulker Box | `minecraft:purple_shulker_box` |
| Purple Wall Banner | `minecraft:purple_wall_banner` |

##### pneumaticcraft (4)

| Blocks | IDs |
|---|---|
| Purple Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_purple` |
| Purple Wall Lamp | `pneumaticcraft:wall_lamp_purple` |
| Purple Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_purple` |
| Smooth Purple Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_purple` |

##### projectexpansion (3)

| Blocks | IDs |
|---|---|
| Purple Advanced Alchemical Chest | `projectexpansion:purple_advanced_alchemical_chest` |
| Purple Matter Block | `projectexpansion:purple_matter_block` |
| Purple Relay [MK 6] | `projectexpansion:purple_relay` |

## Tertiary colours

The tertiary colours in the dye palette: lime (yellow-green), cyan (green-blue), light blue (blue-green tint), magenta (red-purple) and pink (red-purple tint).

### Lime — 54 blocks

#### Lighter — 28 blocks
Measured texture lightness L* 64.7–84.4 (at or above the lime median L* 64.7).

##### actuallyadditions (1)

| Blocks | IDs |
|---|---|
| Lime Lamp | `actuallyadditions:lamp_lime` |

##### botania (6)

| Blocks | IDs |
|---|---|
| Buried Lime Petal | `botania:lime_buried_petals` |
| Glimmering Lime Flower | `botania:lime_shiny_flower` |
| Lime Shimmering Mushroom | `botania:lime_mushroom` |
| Potted Glimmering Lime Flower | `botania:potted_lime_shiny_flower` |
| Potted Lime Shimmering Mushroom | `botania:potted_lime_mushroom` |
| Tall Mystical Lime Flower | `botania:lime_double_flower` |

##### cyclic (1)

| Blocks | IDs |
|---|---|
| Lime Carnation | `cyclic:flower_lime_carnation` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Lime Elevator | `elevatorid:elevator_lime` |

##### enviromats (10)

| Blocks | IDs |
|---|---|
| Lime Alabaster, Lime Alabaster Slab, Lime Alabaster Stairs, Lime Alabaster Wall | `enviromats:alabaster_lime`, `enviromats:alabaster_lime_slab`, `enviromats:alabaster_lime_stairs`, `enviromats:alabaster_lime_wall` |
| Lime Borderless Glass | `enviromats:borderless_glass_lime` |
| Lime Borderless Glass Pane | `enviromats:borderless_glass_pane_lime` |
| Lime Mica | `enviromats:mica_lime` |
| Lime Mica Pane | `enviromats:mica_pane_lime` |
| Lime Smooth Glass | `enviromats:smooth_glass_lime` |
| Lime Smooth Glass Pane | `enviromats:smooth_glass_pane_lime` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Lime Candle | `minecraft:lime_candle` |
| Lime Carpet | `minecraft:lime_carpet` |
| Lime Concrete Powder | `minecraft:lime_concrete_powder` |
| Lime Glazed Terracotta | `minecraft:lime_glazed_terracotta` |
| Lime Stained Glass, Lime Stained Glass Pane | `minecraft:lime_stained_glass`, `minecraft:lime_stained_glass_pane` |
| Lime Wool | `minecraft:lime_wool` |

##### projectexpansion (2)

| Blocks | IDs |
|---|---|
| Lime Collector [MK 11] | `projectexpansion:lime_collector` |
| Lime Fuel Block | `projectexpansion:lime_fuel_block` |

#### Darker — 26 blocks
Measured texture lightness L* 22.2–63.8 (below the lime median L* 64.7).

##### betterblockz (3)

| Blocks | IDs |
|---|---|
| Zeno Lime Base | `betterblockz:zeno_lime_blockz_0` |
| Zeon Lime Base (CTM) | `betterblockz:zeon_lime_blockz_0` |
| Zome Lime Base (CTM) | `betterblockz:zome_lime_blockz_0` |

##### botania (4)

| Blocks | IDs |
|---|---|
| Floating Lime Flower | `botania:lime_floating_flower` |
| Lime Petal Block | `botania:lime_petal_block` |
| Mystical Lime Flower | `botania:lime_mystical_flower` |
| Potted Mystical Lime Flower | `botania:potted_lime_mystical_flower` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Lime Clear Glass | `enderio:clear_glass_lime` |
| Lime Fused Quartz | `enderio:fused_quartz_lime` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Lime Radon Lamp | `endlessbiomes:lime_radon_lamp` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Lime Banner | `minecraft:lime_banner` |
| Lime Bed | `minecraft:lime_bed` |
| Lime Candle Cake | `minecraft:lime_candle_cake` |
| Lime Concrete | `minecraft:lime_concrete` |
| Lime Shulker Box | `minecraft:lime_shulker_box` |
| Lime Terracotta | `minecraft:lime_terracotta` |
| Lime Wall Banner | `minecraft:lime_wall_banner` |

##### pneumaticcraft (4)

| Blocks | IDs |
|---|---|
| Lime Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_lime` |
| Lime Wall Lamp | `pneumaticcraft:wall_lamp_lime` |
| Lime Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_lime` |
| Smooth Lime Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_lime` |

##### projectexpansion (5)

| Blocks | IDs |
|---|---|
| Lime Advanced Alchemical Chest | `projectexpansion:lime_advanced_alchemical_chest` |
| Lime EMC Link [MK 11] | `projectexpansion:lime_emc_link` |
| Lime Matter Block | `projectexpansion:lime_matter_block` |
| Lime Power Flower [MK 11] | `projectexpansion:lime_power_flower` |
| Lime Relay [MK 11] | `projectexpansion:lime_relay` |

### Cyan — 55 blocks

#### Lighter — 30 blocks
Measured texture lightness L* 50.0–70.9 (at or above the cyan median L* 50.0).

##### actuallyadditions (1)

| Blocks | IDs |
|---|---|
| Cyan Lamp | `actuallyadditions:lamp_cyan` |

##### betterblockz (1)

| Blocks | IDs |
|---|---|
| Zeno Cyan Base | `betterblockz:zeno_cyan_blockz_0` |

##### botania (5)

| Blocks | IDs |
|---|---|
| Buried Cyan Petal | `botania:cyan_buried_petals` |
| Cyan Shimmering Mushroom | `botania:cyan_mushroom` |
| Glimmering Cyan Flower | `botania:cyan_shiny_flower` |
| Potted Cyan Shimmering Mushroom | `botania:potted_cyan_mushroom` |
| Potted Glimmering Cyan Flower | `botania:potted_cyan_shiny_flower` |

##### cyclic (1)

| Blocks | IDs |
|---|---|
| Cyan Rose | `cyclic:flower_cyan` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Cyan Elevator | `elevatorid:elevator_cyan` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Cyan Radon Lamp | `endlessbiomes:cyan_radon_lamp` |

##### enviromats (10)

| Blocks | IDs |
|---|---|
| Cyan Alabaster, Cyan Alabaster Slab, Cyan Alabaster Stairs, Cyan Alabaster Wall | `enviromats:alabaster_cyan`, `enviromats:alabaster_cyan_slab`, `enviromats:alabaster_cyan_stairs`, `enviromats:alabaster_cyan_wall` |
| Cyan Borderless Glass | `enviromats:borderless_glass_cyan` |
| Cyan Borderless Glass Pane | `enviromats:borderless_glass_pane_cyan` |
| Cyan Mica | `enviromats:mica_cyan` |
| Cyan Mica Pane | `enviromats:mica_pane_cyan` |
| Cyan Smooth Glass | `enviromats:smooth_glass_cyan` |
| Cyan Smooth Glass Pane | `enviromats:smooth_glass_pane_cyan` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Cyan Bed | `minecraft:cyan_bed` |
| Cyan Candle | `minecraft:cyan_candle` |
| Cyan Carpet | `minecraft:cyan_carpet` |
| Cyan Concrete Powder | `minecraft:cyan_concrete_powder` |
| Cyan Stained Glass, Cyan Stained Glass Pane | `minecraft:cyan_stained_glass`, `minecraft:cyan_stained_glass_pane` |
| Cyan Wool | `minecraft:cyan_wool` |

##### projectexpansion (3)

| Blocks | IDs |
|---|---|
| Cyan Collector [MK 9] | `projectexpansion:cyan_collector` |
| Cyan Fuel Block | `projectexpansion:cyan_fuel_block` |
| Cyan Power Flower [MK 9] | `projectexpansion:cyan_power_flower` |

#### Darker — 25 blocks
Measured texture lightness L* 21.8–49.2 (below the cyan median L* 50.0).

##### betterblockz (2)

| Blocks | IDs |
|---|---|
| Zeon Cyan Base (CTM) | `betterblockz:zeon_cyan_blockz_0` |
| Zome Cyan Base (CTM) | `betterblockz:zome_cyan_blockz_0` |

##### botania (5)

| Blocks | IDs |
|---|---|
| Cyan Petal Block | `botania:cyan_petal_block` |
| Floating Cyan Flower | `botania:cyan_floating_flower` |
| Mystical Cyan Flower | `botania:cyan_mystical_flower` |
| Potted Mystical Cyan Flower | `botania:potted_cyan_mystical_flower` |
| Tall Mystical Cyan Flower | `botania:cyan_double_flower` |

##### chisel_chipped_integration (1)

| Blocks | IDs |
|---|---|
| Futura Block | `chisel_chipped_integration:futura_cyan_screen` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Cyan Clear Glass | `enderio:clear_glass_cyan` |
| Cyan Fused Quartz | `enderio:fused_quartz_cyan` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Cyan Banner | `minecraft:cyan_banner` |
| Cyan Candle Cake | `minecraft:cyan_candle_cake` |
| Cyan Concrete | `minecraft:cyan_concrete` |
| Cyan Glazed Terracotta | `minecraft:cyan_glazed_terracotta` |
| Cyan Shulker Box | `minecraft:cyan_shulker_box` |
| Cyan Terracotta | `minecraft:cyan_terracotta` |
| Cyan Wall Banner | `minecraft:cyan_wall_banner` |

##### pneumaticcraft (4)

| Blocks | IDs |
|---|---|
| Cyan Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_cyan` |
| Cyan Wall Lamp | `pneumaticcraft:wall_lamp_cyan` |
| Cyan Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_cyan` |
| Smooth Cyan Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_cyan` |

##### projectexpansion (4)

| Blocks | IDs |
|---|---|
| Cyan Advanced Alchemical Chest | `projectexpansion:cyan_advanced_alchemical_chest` |
| Cyan EMC Link [MK 9] | `projectexpansion:cyan_emc_link` |
| Cyan Matter Block | `projectexpansion:cyan_matter_block` |
| Cyan Relay [MK 9] | `projectexpansion:cyan_relay` |

### Light blue — 48 blocks

#### Lighter — 24 blocks
Measured texture lightness L* 61.2–77.6 (at or above the light blue median L* 60.7).

##### actuallyadditions (2)

| Blocks | IDs |
|---|---|
| Light Blue Crystal Cluster | `actuallyadditions:diamatine_crystal_cluster` |
| Light Blue Lamp | `actuallyadditions:lamp_light_blue` |

##### botania (4)

| Blocks | IDs |
|---|---|
| Buried Light Blue Petal | `botania:light_blue_buried_petals` |
| Light Blue Shimmering Mushroom | `botania:light_blue_mushroom` |
| Potted Light Blue Shimmering Mushroom | `botania:potted_light_blue_mushroom` |
| Tall Mystical Light Blue Flower | `botania:light_blue_double_flower` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Light Blue Elevator | `elevatorid:elevator_light_blue` |

##### enviromats (10)

| Blocks | IDs |
|---|---|
| Light Blue Alabaster, Light Blue Alabaster Slab, Light Blue Alabaster Stairs, Light Blue Alabaster Wall | `enviromats:alabaster_light_blue`, `enviromats:alabaster_light_blue_slab`, `enviromats:alabaster_light_blue_stairs`, `enviromats:alabaster_light_blue_wall` |
| Light Blue Borderless Glass | `enviromats:borderless_glass_light_blue` |
| Light Blue Borderless Glass Pane | `enviromats:borderless_glass_pane_light_blue` |
| Light Blue Mica | `enviromats:mica_light_blue` |
| Light Blue Mica Pane | `enviromats:mica_pane_light_blue` |
| Light Blue Smooth Glass | `enviromats:smooth_glass_light_blue` |
| Light Blue Smooth Glass Pane | `enviromats:smooth_glass_pane_light_blue` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Light Blue Carpet | `minecraft:light_blue_carpet` |
| Light Blue Concrete Powder | `minecraft:light_blue_concrete_powder` |
| Light Blue Glazed Terracotta | `minecraft:light_blue_glazed_terracotta` |
| Light Blue Shulker Box | `minecraft:light_blue_shulker_box` |
| Light Blue Stained Glass, Light Blue Stained Glass Pane | `minecraft:light_blue_stained_glass`, `minecraft:light_blue_stained_glass_pane` |
| Light Blue Wool | `minecraft:light_blue_wool` |

#### Darker — 24 blocks
Measured texture lightness L* 20.2–60.1 (below the light blue median L* 60.7).

##### betterblockz (3)

| Blocks | IDs |
|---|---|
| Zeno Light Blue Base | `betterblockz:zeno_light_blue_blockz_0` |
| Zeon Light Blue Base (CTM) | `betterblockz:zeon_light_blue_blockz_0` |
| Zome Light Blue Base (CTM) | `betterblockz:zome_light_blue_blockz_0` |

##### botania (6)

| Blocks | IDs |
|---|---|
| Floating Light Blue Flower | `botania:light_blue_floating_flower` |
| Glimmering Light Blue Flower | `botania:light_blue_shiny_flower` |
| Light Blue Petal Block | `botania:light_blue_petal_block` |
| Mystical Light Blue Flower | `botania:light_blue_mystical_flower` |
| Potted Glimmering Light Blue Flower | `botania:potted_light_blue_shiny_flower` |
| Potted Mystical Light Blue Flower | `botania:potted_light_blue_mystical_flower` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Light Blue Clear Glass | `enderio:clear_glass_light_blue` |
| Light Blue Fused Quartz | `enderio:fused_quartz_light_blue` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Light Blue Radon Lamp | `endlessbiomes:light_blue_radon_lamp` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Light Blue Banner | `minecraft:light_blue_banner` |
| Light Blue Bed | `minecraft:light_blue_bed` |
| Light Blue Candle | `minecraft:light_blue_candle` |
| Light Blue Candle Cake | `minecraft:light_blue_candle_cake` |
| Light Blue Concrete | `minecraft:light_blue_concrete` |
| Light Blue Terracotta | `minecraft:light_blue_terracotta` |
| Light Blue Wall Banner | `minecraft:light_blue_wall_banner` |

##### pneumaticcraft (4)

| Blocks | IDs |
|---|---|
| Light Blue Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_light_blue` |
| Light Blue Wall Lamp | `pneumaticcraft:wall_lamp_light_blue` |
| Light Blue Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_light_blue` |
| Smooth Light Blue Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_light_blue` |

##### projectexpansion (1)

| Blocks | IDs |
|---|---|
| Light Blue Advanced Alchemical Chest | `projectexpansion:light_blue_advanced_alchemical_chest` |

### Magenta — 56 blocks

#### Lighter — 29 blocks
Measured texture lightness L* 44.5–75.3 (at or above the magenta median L* 44.5).

##### actuallyadditions (1)

| Blocks | IDs |
|---|---|
| Magenta Lamp | `actuallyadditions:lamp_magenta` |

##### botania (5)

| Blocks | IDs |
|---|---|
| Buried Magenta Petal | `botania:magenta_buried_petals` |
| Glimmering Magenta Flower | `botania:magenta_shiny_flower` |
| Magenta Shimmering Mushroom | `botania:magenta_mushroom` |
| Potted Glimmering Magenta Flower | `botania:potted_magenta_shiny_flower` |
| Potted Magenta Shimmering Mushroom | `botania:potted_magenta_mushroom` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Magenta Elevator | `elevatorid:elevator_magenta` |

##### enviromats (6)

| Blocks | IDs |
|---|---|
| Magenta Borderless Glass | `enviromats:borderless_glass_magenta` |
| Magenta Borderless Glass Pane | `enviromats:borderless_glass_pane_magenta` |
| Magenta Mica | `enviromats:mica_magenta` |
| Magenta Mica Pane | `enviromats:mica_pane_magenta` |
| Magenta Smooth Glass | `enviromats:smooth_glass_magenta` |
| Magenta Smooth Glass Pane | `enviromats:smooth_glass_pane_magenta` |

##### minecraft (10)

| Blocks | IDs |
|---|---|
| Magenta Bed | `minecraft:magenta_bed` |
| Magenta Candle | `minecraft:magenta_candle` |
| Magenta Carpet | `minecraft:magenta_carpet` |
| Magenta Concrete Powder | `minecraft:magenta_concrete_powder` |
| Magenta Glazed Terracotta | `minecraft:magenta_glazed_terracotta` |
| Magenta Shulker Box | `minecraft:magenta_shulker_box` |
| Magenta Stained Glass, Magenta Stained Glass Pane | `minecraft:magenta_stained_glass`, `minecraft:magenta_stained_glass_pane` |
| Magenta Terracotta | `minecraft:magenta_terracotta` |
| Magenta Wool | `minecraft:magenta_wool` |

##### projectexpansion (3)

| Blocks | IDs |
|---|---|
| Magenta Collector [MK 4] | `projectexpansion:magenta_collector` |
| Magenta Fuel Block | `projectexpansion:magenta_fuel_block` |
| Magenta Power Flower [MK 4] | `projectexpansion:magenta_power_flower` |

##### twilightforest (3)

| Blocks | IDs |
|---|---|
| Magenta Castle Door | `twilightforest:pink_castle_door` |
| Magenta Castle Rune Brick | `twilightforest:pink_castle_rune_brick` |
| Magenta Force Field | `twilightforest:pink_force_field` |

#### Darker — 27 blocks
Measured texture lightness L* 14.9–44.4 (below the magenta median L* 44.5).

##### betterblockz (3)

| Blocks | IDs |
|---|---|
| Zeno Magenta Base | `betterblockz:zeno_magenta_blockz_0` |
| Zeon Magenta Base (CTM) | `betterblockz:zeon_magenta_blockz_0` |
| Zome Magenta Base (CTM) | `betterblockz:zome_magenta_blockz_0` |

##### botania (5)

| Blocks | IDs |
|---|---|
| Floating Magenta Flower | `botania:magenta_floating_flower` |
| Magenta Petal Block | `botania:magenta_petal_block` |
| Mystical Magenta Flower | `botania:magenta_mystical_flower` |
| Potted Mystical Magenta Flower | `botania:potted_magenta_mystical_flower` |
| Tall Mystical Magenta Flower | `botania:magenta_double_flower` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Magenta Clear Glass | `enderio:clear_glass_magenta` |
| Magenta Fused Quartz | `enderio:fused_quartz_magenta` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Magenta Radon Lamp | `endlessbiomes:magenta_radon_lamp` |

##### enviromats (4)

| Blocks | IDs |
|---|---|
| Magenta Alabaster, Magenta Alabaster Slab, Magenta Alabaster Stairs, Magenta Alabaster Wall | `enviromats:alabaster_magenta`, `enviromats:alabaster_magenta_slab`, `enviromats:alabaster_magenta_stairs`, `enviromats:alabaster_magenta_wall` |

##### minecraft (4)

| Blocks | IDs |
|---|---|
| Magenta Banner | `minecraft:magenta_banner` |
| Magenta Candle Cake | `minecraft:magenta_candle_cake` |
| Magenta Concrete | `minecraft:magenta_concrete` |
| Magenta Wall Banner | `minecraft:magenta_wall_banner` |

##### pneumaticcraft (4)

| Blocks | IDs |
|---|---|
| Magenta Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_magenta` |
| Magenta Wall Lamp | `pneumaticcraft:wall_lamp_magenta` |
| Magenta Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_magenta` |
| Smooth Magenta Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_magenta` |

##### projectexpansion (4)

| Blocks | IDs |
|---|---|
| Magenta Advanced Alchemical Chest | `projectexpansion:magenta_advanced_alchemical_chest` |
| Magenta EMC Link [MK 4] | `projectexpansion:magenta_emc_link` |
| Magenta Matter Block | `projectexpansion:magenta_matter_block` |
| Magenta Relay [MK 4] | `projectexpansion:magenta_relay` |

### Pink — 59 blocks

#### Lighter — 30 blocks
Measured texture lightness L* 59.4–81.4 (at or above the pink median L* 59.4).

##### actuallyadditions (1)

| Blocks | IDs |
|---|---|
| Pink Lamp | `actuallyadditions:lamp_pink` |

##### botania (3)

| Blocks | IDs |
|---|---|
| Buried Pink Petal | `botania:pink_buried_petals` |
| Pink Shimmering Mushroom | `botania:pink_mushroom` |
| Potted Pink Shimmering Mushroom | `botania:potted_pink_mushroom` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Pink Elevator | `elevatorid:elevator_pink` |

##### enviromats (10)

| Blocks | IDs |
|---|---|
| Pink Alabaster, Pink Alabaster Slab, Pink Alabaster Stairs, Pink Alabaster Wall | `enviromats:alabaster_pink`, `enviromats:alabaster_pink_slab`, `enviromats:alabaster_pink_stairs`, `enviromats:alabaster_pink_wall` |
| Pink Borderless Glass | `enviromats:borderless_glass_pink` |
| Pink Borderless Glass Pane | `enviromats:borderless_glass_pane_pink` |
| Pink Mica | `enviromats:mica_pink` |
| Pink Mica Pane | `enviromats:mica_pane_pink` |
| Pink Smooth Glass | `enviromats:smooth_glass_pink` |
| Pink Smooth Glass Pane | `enviromats:smooth_glass_pane_pink` |

##### industrialforegoing (1)

| Blocks | IDs |
|---|---|
| Pink Mycelial Generator | `industrialforegoing:mycelial_pink` |

##### insaneae2addons (1)

| Blocks | IDs |
|---|---|
| Research Cable Pink | `insaneae2addons:research_cable_pink` |

##### minecraft (11)

| Blocks | IDs |
|---|---|
| Pink Candle | `minecraft:pink_candle` |
| Pink Carpet | `minecraft:pink_carpet` |
| Pink Concrete Powder | `minecraft:pink_concrete_powder` |
| Pink Glazed Terracotta | `minecraft:pink_glazed_terracotta` |
| Pink Petals | `minecraft:pink_petals` |
| Pink Shulker Box | `minecraft:pink_shulker_box` |
| Pink Stained Glass, Pink Stained Glass Pane | `minecraft:pink_stained_glass`, `minecraft:pink_stained_glass_pane` |
| Pink Tulip | `minecraft:pink_tulip` |
| Pink Wool | `minecraft:pink_wool` |
| Potted Pink Tulip | `minecraft:potted_pink_tulip` |

##### projectexpansion (2)

| Blocks | IDs |
|---|---|
| Pink Collector [MK 5] | `projectexpansion:pink_collector` |
| Pink Fuel Block | `projectexpansion:pink_fuel_block` |

#### Darker — 29 blocks
Measured texture lightness L* 18.9–58.6 (below the pink median L* 59.4).

##### betterblockz (3)

| Blocks | IDs |
|---|---|
| Zeno Pink Base | `betterblockz:zeno_pink_blockz_0` |
| Zeon Pink Base (CTM) | `betterblockz:zeon_pink_blockz_0` |
| Zome Pink Base (CTM) | `betterblockz:zome_pink_blockz_0` |

##### botania (7)

| Blocks | IDs |
|---|---|
| Floating Pink Flower | `botania:pink_floating_flower` |
| Glimmering Pink Flower | `botania:pink_shiny_flower` |
| Mystical Pink Flower | `botania:pink_mystical_flower` |
| Pink Petal Block | `botania:pink_petal_block` |
| Potted Glimmering Pink Flower | `botania:potted_pink_shiny_flower` |
| Potted Mystical Pink Flower | `botania:potted_pink_mystical_flower` |
| Tall Mystical Pink Flower | `botania:pink_double_flower` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Pink Clear Glass | `enderio:clear_glass_pink` |
| Pink Fused Quartz | `enderio:fused_quartz_pink` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Pink Radon Lamp | `endlessbiomes:pink_radon_lamp` |

##### kubejs (1)

| Blocks | IDs |
|---|---|
| Pink Slime Block | `kubejs:pink_slime_block` |

##### minecraft (6)

| Blocks | IDs |
|---|---|
| Pink Banner | `minecraft:pink_banner` |
| Pink Bed | `minecraft:pink_bed` |
| Pink Candle Cake | `minecraft:pink_candle_cake` |
| Pink Concrete | `minecraft:pink_concrete` |
| Pink Terracotta | `minecraft:pink_terracotta` |
| Pink Wall Banner | `minecraft:pink_wall_banner` |

##### pneumaticcraft (4)

| Blocks | IDs |
|---|---|
| Pink Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_pink` |
| Pink Wall Lamp | `pneumaticcraft:wall_lamp_pink` |
| Pink Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_pink` |
| Smooth Pink Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_pink` |

##### projectexpansion (5)

| Blocks | IDs |
|---|---|
| Pink Advanced Alchemical Chest | `projectexpansion:pink_advanced_alchemical_chest` |
| Pink EMC Link [MK 5] | `projectexpansion:pink_emc_link` |
| Pink Matter Block | `projectexpansion:pink_matter_block` |
| Pink Power Flower [MK 5] | `projectexpansion:pink_power_flower` |
| Pink Relay [MK 5] | `projectexpansion:pink_relay` |

## Neutral colours

Neutral colours, kept apart because they sit outside primary / secondary / tertiary.

### White — 93 blocks

#### Lighter — 47 blocks
Measured texture lightness L* 74.9–100.0 (at or above the white median L* 74.9).

##### actuallyadditions (5)

| Blocks | IDs |
|---|---|
| Ethetic Quartz | `actuallyadditions:ethetic_white_block` |
| Ethetic Quartz Slab, Ethetic Quartz Stairs, Ethetic Quartz Wall | `actuallyadditions:ethetic_white_slab`, `actuallyadditions:ethetic_white_stairs`, `actuallyadditions:ethetic_white_wall` |
| White Lamp | `actuallyadditions:lamp_white` |

##### aether_dragon (1)

| Blocks | IDs |
|---|---|
| Mosaic white | `aether_dragon:mosaicwhite` |

##### betterblockz (8)

| Blocks | IDs |
|---|---|
| Agon White | `betterblockz:agon_blockz_0` |
| Cyber Light Flat White | `betterblockz:cyberlight_thin_0` |
| Cyber Light White | `betterblockz:cyberlight_blockz_0` |
| Cyber Light ◇ White | `betterblockz:cyberlight_alt_blockz_0` |
| Lab Link 19 White | `betterblockz:lablink_19_blockz_0` |
| Myst White | `betterblockz:myst_blockz_0` |
| Number Decal White | `betterblockz:number_blockz_0` |
| Tinted Glass White | `betterblockz:tintedglass_blockz_0` |

##### botania (4)

| Blocks | IDs |
|---|---|
| Buried White Petal | `botania:white_buried_petals` |
| Potted White Shimmering Mushroom | `botania:potted_white_mushroom` |
| White Petal Block | `botania:white_petal_block` |
| White Shimmering Mushroom | `botania:white_mushroom` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| White Elevator | `elevatorid:elevator_white` |

##### enviromats (10)

| Blocks | IDs |
|---|---|
| Mica | `enviromats:mica_white` |
| Mica Pane | `enviromats:mica_pane_white` |
| White Alabaster, White Alabaster Slab, White Alabaster Stairs, White Alabaster Wall | `enviromats:alabaster_white`, `enviromats:alabaster_white_slab`, `enviromats:alabaster_white_stairs`, `enviromats:alabaster_white_wall` |
| White Borderless Glass | `enviromats:borderless_glass_white` |
| White Borderless Glass Pane | `enviromats:borderless_glass_pane_white` |
| White Smooth Glass | `enviromats:smooth_glass_white` |
| White Smooth Glass Pane | `enviromats:smooth_glass_pane_white` |

##### insaneae2addons (1)

| Blocks | IDs |
|---|---|
| Research Cable White | `insaneae2addons:research_cable_white` |

##### minecraft (13)

| Blocks | IDs |
|---|---|
| White Banner | `minecraft:white_banner` |
| White Candle | `minecraft:white_candle` |
| White Candle Cake | `minecraft:white_candle_cake` |
| White Carpet | `minecraft:white_carpet` |
| White Concrete | `minecraft:white_concrete` |
| White Concrete Powder | `minecraft:white_concrete_powder` |
| White Glazed Terracotta | `minecraft:white_glazed_terracotta` |
| White Shulker Box | `minecraft:white_shulker_box` |
| White Stained Glass, White Stained Glass Pane | `minecraft:white_stained_glass`, `minecraft:white_stained_glass_pane` |
| White Terracotta | `minecraft:white_terracotta` |
| White Wall Banner | `minecraft:white_wall_banner` |
| White Wool | `minecraft:white_wool` |

##### pneumaticcraft (2)

| Blocks | IDs |
|---|---|
| Smooth White Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_white` |
| White Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_white` |

##### projectexpansion (1)

| Blocks | IDs |
|---|---|
| White Fuel Block | `projectexpansion:white_fuel_block` |

##### silentgems (1)

| Blocks | IDs |
|---|---|
| White Diamond End Ore | `silentgems:white_diamond_end_ore` |

#### Darker — 46 blocks
Measured texture lightness L* 22.8–74.7 (below the white median L* 74.9).

##### actuallyadditions (1)

| Blocks | IDs |
|---|---|
| White Crystal Cluster | `actuallyadditions:enori_crystal_cluster` |

##### betterblockz (13)

| Blocks | IDs |
|---|---|
| Cyber Light Bar (Vertical) White | `betterblockz:cyberlight_bar_vertical_0` |
| Cyber Light Bar White | `betterblockz:cyberlight_bar_0` |
| Cyber Light Panel White | `betterblockz:cyberlight_thin_alt_0` |
| Reactor 1 White | `betterblockz:reactor_1_blockz_0` |
| Reactor 7 White | `betterblockz:reactor_7_blockz_0` |
| Zeno Hex White | `betterblockz:zenohex_blockz_0` |
| Zeno White Base | `betterblockz:zeno_white_blockz_0` |
| Zeon White Base (CTM) | `betterblockz:zeon_white_blockz_0` |
| Zoea 1 White | `betterblockz:zoea_1_blockz_0` |
| Zoea 2 White | `betterblockz:zoea_2_blockz_0` |
| Zoea 3 White | `betterblockz:zoea_3_blockz_0` |
| Zoea Base White | `betterblockz:zoea_0_blockz_0` |
| Zome White Base (CTM) | `betterblockz:zome_white_blockz_0` |

##### botania (9)

| Blocks | IDs |
|---|---|
| Floating White Flower | `botania:white_floating_flower` |
| Glimmering White Flower | `botania:white_shiny_flower` |
| Mystical White Flower | `botania:white_mystical_flower` |
| Potted Glimmering White Flower | `botania:potted_white_shiny_flower` |
| Potted Mystical White Flower | `botania:potted_white_mystical_flower` |
| Tall Mystical White Flower | `botania:white_double_flower` |
| White Portuguese Pavement, White Portuguese Pavement Slab, White Portuguese Pavement Stairs | `botania:white_pavement`, `botania:white_pavement_slab`, `botania:white_pavement_stairs` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| White Clear Glass | `enderio:clear_glass_white` |
| White Fused Quartz | `enderio:fused_quartz_white` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| White Radon Lamp | `endlessbiomes:white_radon_lamp` |

##### minecraft (3)

| Blocks | IDs |
|---|---|
| Potted White Tulip | `minecraft:potted_white_tulip` |
| White Bed | `minecraft:white_bed` |
| White Tulip | `minecraft:white_tulip` |

##### pneumaticcraft (2)

| Blocks | IDs |
|---|---|
| White Wall Lamp | `pneumaticcraft:wall_lamp_white` |
| White Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_white` |

##### projectexpansion (6)

| Blocks | IDs |
|---|---|
| White Advanced Alchemical Chest | `projectexpansion:white_advanced_alchemical_chest` |
| White Collector [MK 14] | `projectexpansion:white_collector` |
| White EMC Link [MK 14] | `projectexpansion:white_emc_link` |
| White Matter Block | `projectexpansion:white_matter_block` |
| White Power Flower [MK 14] | `projectexpansion:white_power_flower` |
| White Relay [MK 14] | `projectexpansion:white_relay` |

##### silentgems (9)

| Blocks | IDs |
|---|---|
| Deepslate White Diamond Ore | `silentgems:deepslate_white_diamond_ore` |
| Potted White Diamond Glowrose | `silentgems:potted_white_diamond_glowrose` |
| White Diamond Block | `silentgems:white_diamond_block` |
| White Diamond Bricks | `silentgems:white_diamond_bricks` |
| White Diamond Glass | `silentgems:white_diamond_glass` |
| White Diamond Lamp Inverted, White Diamond Lamp On | `silentgems:white_diamond_lamp_inverted`, `silentgems:white_diamond_lamp_on` |
| White Diamond Nether Ore | `silentgems:white_diamond_nether_ore` |
| White Diamond Ore | `silentgems:white_diamond_ore` |

### Light gray — 47 blocks

#### Lighter — 25 blocks
Measured texture lightness L* 54.0–82.0 (at or above the light gray median L* 54.0).

##### actuallyadditions (1)

| Blocks | IDs |
|---|---|
| Light Gray Lamp | `actuallyadditions:lamp_light_gray` |

##### botania (10)

| Blocks | IDs |
|---|---|
| Buried Light Gray Petal | `botania:light_gray_buried_petals` |
| Floating Light Gray Flower | `botania:light_gray_floating_flower` |
| Glimmering Light Gray Flower | `botania:light_gray_shiny_flower` |
| Light Gray Petal Block | `botania:light_gray_petal_block` |
| Light Gray Shimmering Mushroom | `botania:light_gray_mushroom` |
| Mystical Light Gray Flower | `botania:light_gray_mystical_flower` |
| Potted Glimmering Light Gray Flower | `botania:potted_light_gray_shiny_flower` |
| Potted Light Gray Shimmering Mushroom | `botania:potted_light_gray_mushroom` |
| Potted Mystical Light Gray Flower | `botania:potted_light_gray_mystical_flower` |
| Tall Mystical Light Gray Flower | `botania:light_gray_double_flower` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Light Gray Elevator | `elevatorid:elevator_light_gray` |

##### enviromats (6)

| Blocks | IDs |
|---|---|
| Light Gray Borderless Glass | `enviromats:borderless_glass_light_gray` |
| Light Gray Borderless Glass Pane | `enviromats:borderless_glass_pane_light_gray` |
| Light Gray Mica | `enviromats:mica_light_gray` |
| Light Gray Mica Pane | `enviromats:mica_pane_light_gray` |
| Light Gray Smooth Glass | `enviromats:smooth_glass_light_gray` |
| Light Gray Smooth Glass Pane | `enviromats:smooth_glass_pane_light_gray` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Light Gray Candle | `minecraft:light_gray_candle` |
| Light Gray Carpet | `minecraft:light_gray_carpet` |
| Light Gray Concrete Powder | `minecraft:light_gray_concrete_powder` |
| Light Gray Glazed Terracotta | `minecraft:light_gray_glazed_terracotta` |
| Light Gray Stained Glass, Light Gray Stained Glass Pane | `minecraft:light_gray_stained_glass`, `minecraft:light_gray_stained_glass_pane` |
| Light Gray Wool | `minecraft:light_gray_wool` |

#### Darker — 22 blocks
Measured texture lightness L* 22.1–53.6 (below the light gray median L* 54.0).

##### betterblockz (3)

| Blocks | IDs |
|---|---|
| Zeno Light Gray Base | `betterblockz:zeno_light_gray_blockz_0` |
| Zeon Light Gray Base (CTM) | `betterblockz:zeon_light_gray_blockz_0` |
| Zome Light Gray Base (CTM) | `betterblockz:zome_light_gray_blockz_0` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Light Gray Clear Glass | `enderio:clear_glass_light_gray` |
| Light Gray Fused Quartz | `enderio:fused_quartz_light_gray` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Light Gray Radon Lamp | `endlessbiomes:light_gray_radon_lamp` |

##### enviromats (4)

| Blocks | IDs |
|---|---|
| Light Gray Alabaster, Light Gray Alabaster Slab, Light Gray Alabaster Stairs, Light Gray Alabaster Wall | `enviromats:alabaster_light_gray`, `enviromats:alabaster_light_gray_slab`, `enviromats:alabaster_light_gray_stairs`, `enviromats:alabaster_light_gray_wall` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Light Gray Banner | `minecraft:light_gray_banner` |
| Light Gray Bed | `minecraft:light_gray_bed` |
| Light Gray Candle Cake | `minecraft:light_gray_candle_cake` |
| Light Gray Concrete | `minecraft:light_gray_concrete` |
| Light Gray Shulker Box | `minecraft:light_gray_shulker_box` |
| Light Gray Terracotta | `minecraft:light_gray_terracotta` |
| Light Gray Wall Banner | `minecraft:light_gray_wall_banner` |

##### pneumaticcraft (4)

| Blocks | IDs |
|---|---|
| Light Gray Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_light_gray` |
| Light Gray Wall Lamp | `pneumaticcraft:wall_lamp_light_gray` |
| Light Gray Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_light_gray` |
| Smooth Light Gray Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_light_gray` |

##### projectexpansion (1)

| Blocks | IDs |
|---|---|
| Light Gray Advanced Alchemical Chest | `projectexpansion:light_gray_advanced_alchemical_chest` |

### Gray — 48 blocks

#### Lighter — 24 blocks
Measured texture lightness L* 29.5–56.2 (at or above the gray median L* 29.4).

##### actuallyadditions (1)

| Blocks | IDs |
|---|---|
| Gray Lamp | `actuallyadditions:lamp_gray` |

##### botania (8)

| Blocks | IDs |
|---|---|
| Floating Gray Flower | `botania:gray_floating_flower` |
| Glimmering Gray Flower | `botania:gray_shiny_flower` |
| Gray Shimmering Mushroom | `botania:gray_mushroom` |
| Mystical Gray Flower | `botania:gray_mystical_flower` |
| Potted Glimmering Gray Flower | `botania:potted_gray_shiny_flower` |
| Potted Gray Shimmering Mushroom | `botania:potted_gray_mushroom` |
| Potted Mystical Gray Flower | `botania:potted_gray_mystical_flower` |
| Tall Mystical Gray Flower | `botania:gray_double_flower` |

##### chisel_chipped_integration (1)

| Blocks | IDs |
|---|---|
| Futura Block | `chisel_chipped_integration:futura_gray_screen` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Gray Elevator | `elevatorid:elevator_gray` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Gray Radon Lamp | `endlessbiomes:gray_radon_lamp` |

##### enviromats (5)

| Blocks | IDs |
|---|---|
| Gray Borderless Glass | `enviromats:borderless_glass_gray` |
| Gray Borderless Glass Pane | `enviromats:borderless_glass_pane_gray` |
| Gray Mica Pane | `enviromats:mica_pane_gray` |
| Gray Smooth Glass | `enviromats:smooth_glass_gray` |
| Gray Smooth Glass Pane | `enviromats:smooth_glass_pane_gray` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Gray Bed | `minecraft:gray_bed` |
| Gray Candle | `minecraft:gray_candle` |
| Gray Candle Cake | `minecraft:gray_candle_cake` |
| Gray Concrete Powder | `minecraft:gray_concrete_powder` |
| Gray Glazed Terracotta | `minecraft:gray_glazed_terracotta` |
| Gray Stained Glass, Gray Stained Glass Pane | `minecraft:gray_stained_glass`, `minecraft:gray_stained_glass_pane` |

#### Darker — 24 blocks
Measured texture lightness L* 13.6–29.2 (below the gray median L* 29.4).

##### betterblockz (3)

| Blocks | IDs |
|---|---|
| Zeno Gray Base | `betterblockz:zeno_gray_blockz_0` |
| Zeon Gray Base (CTM) | `betterblockz:zeon_gray_blockz_0` |
| Zome Gray Base (CTM) | `betterblockz:zome_gray_blockz_0` |

##### botania (2)

| Blocks | IDs |
|---|---|
| Buried Gray Petal | `botania:gray_buried_petals` |
| Gray Petal Block | `botania:gray_petal_block` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Gray Clear Glass | `enderio:clear_glass_gray` |
| Gray Fused Quartz | `enderio:fused_quartz_gray` |

##### enviromats (5)

| Blocks | IDs |
|---|---|
| Gray Alabaster, Gray Alabaster Slab, Gray Alabaster Stairs, Gray Alabaster Wall | `enviromats:alabaster_gray`, `enviromats:alabaster_gray_slab`, `enviromats:alabaster_gray_stairs`, `enviromats:alabaster_gray_wall` |
| Gray Mica | `enviromats:mica_gray` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Gray Banner | `minecraft:gray_banner` |
| Gray Carpet | `minecraft:gray_carpet` |
| Gray Concrete | `minecraft:gray_concrete` |
| Gray Shulker Box | `minecraft:gray_shulker_box` |
| Gray Terracotta | `minecraft:gray_terracotta` |
| Gray Wall Banner | `minecraft:gray_wall_banner` |
| Gray Wool | `minecraft:gray_wool` |

##### pneumaticcraft (4)

| Blocks | IDs |
|---|---|
| Gray Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_gray` |
| Gray Wall Lamp | `pneumaticcraft:wall_lamp_gray` |
| Gray Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_gray` |
| Smooth Gray Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_gray` |

##### projectexpansion (1)

| Blocks | IDs |
|---|---|
| Gray Advanced Alchemical Chest | `projectexpansion:gray_advanced_alchemical_chest` |

### Black — 91 blocks

#### Lighter — 47 blocks
Measured texture lightness L* 10.8–75.2 (at or above the black median L* 10.8).

##### actuallyadditions (8)

| Blocks | IDs |
|---|---|
| Black Crystal Cluster | `actuallyadditions:void_crystal_cluster` |
| Black Lamp | `actuallyadditions:lamp_black` |
| Black Lotus | `actuallyadditions:black_lotus` |
| Black Quartz Ore | `actuallyadditions:black_quartz_ore` |
| Smooth Black Quartz | `actuallyadditions:smooth_black_quartz_block` |
| Smooth Black Quartz Slab, Smooth Black Quartz Stairs, Smooth Black Quartz Wall | `actuallyadditions:smooth_black_quartz_slab`, `actuallyadditions:smooth_black_quartz_stair`, `actuallyadditions:smooth_black_quartz_wall` |

##### betterblockz (1)

| Blocks | IDs |
|---|---|
| Zeno Black Base | `betterblockz:zeno_black_blockz_0` |

##### botania (11)

| Blocks | IDs |
|---|---|
| Black Portuguese Pavement, Black Portuguese Pavement Slab, Black Portuguese Pavement Stairs | `botania:black_pavement`, `botania:black_pavement_slab`, `botania:black_pavement_stairs` |
| Black Shimmering Mushroom | `botania:black_mushroom` |
| Floating Black Flower | `botania:black_floating_flower` |
| Glimmering Black Flower | `botania:black_shiny_flower` |
| Mystical Black Flower | `botania:black_mystical_flower` |
| Potted Black Shimmering Mushroom | `botania:potted_black_mushroom` |
| Potted Glimmering Black Flower | `botania:potted_black_shiny_flower` |
| Potted Mystical Black Flower | `botania:potted_black_mystical_flower` |
| Tall Mystical Black Flower | `botania:black_double_flower` |

##### cataclysm (3)

| Blocks | IDs |
|---|---|
| Black Steel Block | `cataclysm:black_steel_block` |
| Black Steel Fence, Black Steel Wall | `cataclysm:black_steel_fence`, `cataclysm:black_steel_wall` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Black Elevator | `elevatorid:elevator_black` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Black Radon Lamp | `endlessbiomes:black_radon_lamp` |

##### extendedcrafting (2)

| Blocks | IDs |
|---|---|
| Black Iron Block | `extendedcrafting:black_iron_block` |
| Black Iron Frame | `extendedcrafting:frame` |

##### minecraft (4)

| Blocks | IDs |
|---|---|
| Black Bed | `minecraft:black_bed` |
| Black Candle | `minecraft:black_candle` |
| Black Candle Cake | `minecraft:black_candle_cake` |
| Black Glazed Terracotta | `minecraft:black_glazed_terracotta` |

##### neoecoae (2)

| Blocks | IDs |
|---|---|
| Black Tungsten Alloy Block | `neoecoae:black_tungsten_alloy_block` |
| Black Tungsten Alloy Casing | `neoecoae:black_tungsten_alloy_casing` |

##### pneumaticcraft (2)

| Blocks | IDs |
|---|---|
| Black Wall Lamp | `pneumaticcraft:wall_lamp_black` |
| Black Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_black` |

##### projectexpansion (1)

| Blocks | IDs |
|---|---|
| Black Advanced Alchemical Chest | `projectexpansion:black_advanced_alchemical_chest` |

##### silentgems (10)

| Blocks | IDs |
|---|---|
| Black Diamond Block | `silentgems:black_diamond_block` |
| Black Diamond Bricks | `silentgems:black_diamond_bricks` |
| Black Diamond End Ore | `silentgems:black_diamond_end_ore` |
| Black Diamond Glass | `silentgems:black_diamond_glass` |
| Black Diamond Lamp Inverted, Black Diamond Lamp On | `silentgems:black_diamond_lamp_inverted`, `silentgems:black_diamond_lamp_on` |
| Black Diamond Nether Ore | `silentgems:black_diamond_nether_ore` |
| Black Diamond Ore | `silentgems:black_diamond_ore` |
| Deepslate Black Diamond Ore | `silentgems:deepslate_black_diamond_ore` |
| Potted Black Diamond Glowrose | `silentgems:potted_black_diamond_glowrose` |

##### waystones (1)

| Blocks | IDs |
|---|---|
| Black Waystone | `waystones:blackstone_waystone` |

#### Darker — 44 blocks
Measured texture lightness L* 2.9–10.6 (below the black median L* 10.8).

##### actuallyadditions (16)

| Blocks | IDs |
|---|---|
| Black Quartz Brick Slab, Black Quartz Brick Stairs, Black Quartz Brick Wall | `actuallyadditions:black_quartz_brick_slab`, `actuallyadditions:black_quartz_brick_stair`, `actuallyadditions:black_quartz_brick_wall` |
| Black Quartz Bricks | `actuallyadditions:black_quartz_brick_block` |
| Black Quartz Pillar Slab, Black Quartz Pillar Stairs, Black Quartz Pillar Wall, Black Quartz Slab, Black Quartz Stairs, Black Quartz Wall | `actuallyadditions:black_quartz_pillar_slab`, `actuallyadditions:black_quartz_pillar_stair`, `actuallyadditions:black_quartz_pillar_wall`, `actuallyadditions:black_quartz_slab`, `actuallyadditions:black_quartz_stair`, `actuallyadditions:black_quartz_wall` |
| Block of Black Quartz | `actuallyadditions:black_quartz_block` |
| Chiseled Black Quartz | `actuallyadditions:chiseled_black_quartz_block` |
| Chiseled Black Quartz Slab, Chiseled Black Quartz Stairs, Chiseled Black Quartz Wall | `actuallyadditions:chiseled_black_quartz_slab`, `actuallyadditions:chiseled_black_quartz_stair`, `actuallyadditions:chiseled_black_quartz_wall` |
| Pillar of Black Quartz | `actuallyadditions:black_quartz_pillar_block` |

##### betterblockz (2)

| Blocks | IDs |
|---|---|
| Zeon Black Base (CTM) | `betterblockz:zeon_black_blockz_0` |
| Zome Black Base (CTM) | `betterblockz:zome_black_blockz_0` |

##### botania (2)

| Blocks | IDs |
|---|---|
| Black Petal Block | `botania:black_petal_block` |
| Buried Black Petal | `botania:black_buried_petals` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Black Clear Glass | `enderio:clear_glass_black` |
| Black Fused Quartz | `enderio:fused_quartz_black` |

##### enviromats (10)

| Blocks | IDs |
|---|---|
| Black Alabaster, Black Alabaster Slab, Black Alabaster Stairs, Black Alabaster Wall | `enviromats:alabaster_black`, `enviromats:alabaster_black_slab`, `enviromats:alabaster_black_stairs`, `enviromats:alabaster_black_wall` |
| Black Borderless Glass | `enviromats:borderless_glass_black` |
| Black Borderless Glass Pane | `enviromats:borderless_glass_pane_black` |
| Black Mica | `enviromats:mica_black` |
| Black Mica Pane | `enviromats:mica_pane_black` |
| Black Smooth Glass | `enviromats:smooth_glass_black` |
| Black Smooth Glass Pane | `enviromats:smooth_glass_pane_black` |

##### minecraft (10)

| Blocks | IDs |
|---|---|
| Black Banner | `minecraft:black_banner` |
| Black Carpet | `minecraft:black_carpet` |
| Black Concrete | `minecraft:black_concrete` |
| Black Concrete Powder | `minecraft:black_concrete_powder` |
| Black Shulker Box | `minecraft:black_shulker_box` |
| Black Stained Glass, Black Stained Glass Pane | `minecraft:black_stained_glass`, `minecraft:black_stained_glass_pane` |
| Black Terracotta | `minecraft:black_terracotta` |
| Black Wall Banner | `minecraft:black_wall_banner` |
| Black Wool | `minecraft:black_wool` |

##### pneumaticcraft (2)

| Blocks | IDs |
|---|---|
| Black Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_black` |
| Smooth Black Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_black` |

### Brown — 51 blocks

#### Lighter — 27 blocks
Measured texture lightness L* 34.5–60.9 (at or above the brown median L* 34.5).

##### actuallyadditions (1)

| Blocks | IDs |
|---|---|
| Brown Lamp | `actuallyadditions:lamp_brown` |

##### botania (9)

| Blocks | IDs |
|---|---|
| Brown Shimmering Mushroom | `botania:brown_mushroom` |
| Buried Brown Petal | `botania:brown_buried_petals` |
| Floating Brown Flower | `botania:brown_floating_flower` |
| Glimmering Brown Flower | `botania:brown_shiny_flower` |
| Mystical Brown Flower | `botania:brown_mystical_flower` |
| Potted Brown Shimmering Mushroom | `botania:potted_brown_mushroom` |
| Potted Glimmering Brown Flower | `botania:potted_brown_shiny_flower` |
| Potted Mystical Brown Flower | `botania:potted_brown_mystical_flower` |
| Tall Mystical Brown Flower | `botania:brown_double_flower` |

##### elevatorid (1)

| Blocks | IDs |
|---|---|
| Brown Elevator | `elevatorid:elevator_brown` |

##### enviromats (6)

| Blocks | IDs |
|---|---|
| Brown Borderless Glass | `enviromats:borderless_glass_brown` |
| Brown Borderless Glass Pane | `enviromats:borderless_glass_pane_brown` |
| Brown Mica | `enviromats:mica_brown` |
| Brown Mica Pane | `enviromats:mica_pane_brown` |
| Brown Smooth Glass | `enviromats:smooth_glass_brown` |
| Brown Smooth Glass Pane | `enviromats:smooth_glass_pane_brown` |

##### minecraft (10)

| Blocks | IDs |
|---|---|
| Brown Bed | `minecraft:brown_bed` |
| Brown Candle | `minecraft:brown_candle` |
| Brown Carpet | `minecraft:brown_carpet` |
| Brown Concrete Powder | `minecraft:brown_concrete_powder` |
| Brown Glazed Terracotta | `minecraft:brown_glazed_terracotta` |
| Brown Mushroom | `minecraft:brown_mushroom` |
| Brown Mushroom Block | `minecraft:brown_mushroom_block` |
| Brown Stained Glass | `minecraft:brown_stained_glass` |
| Brown Wool | `minecraft:brown_wool` |
| Potted Brown Mushroom | `minecraft:potted_brown_mushroom` |

#### Darker — 24 blocks
Measured texture lightness L* 15.1–34.3 (below the brown median L* 34.5).

##### betterblockz (3)

| Blocks | IDs |
|---|---|
| Zeno Brown Base | `betterblockz:zeno_brown_blockz_0` |
| Zeon Brown Base (CTM) | `betterblockz:zeon_brown_blockz_0` |
| Zome Brown Base (CTM) | `betterblockz:zome_brown_blockz_0` |

##### botania (1)

| Blocks | IDs |
|---|---|
| Brown Petal Block | `botania:brown_petal_block` |

##### enderio (2)

| Blocks | IDs |
|---|---|
| Brown Clear Glass | `enderio:clear_glass_brown` |
| Brown Fused Quartz | `enderio:fused_quartz_brown` |

##### endlessbiomes (1)

| Blocks | IDs |
|---|---|
| Brown Radon Lamp | `endlessbiomes:brown_radon_lamp` |

##### enviromats (4)

| Blocks | IDs |
|---|---|
| Brown Alabaster, Brown Alabaster Slab, Brown Alabaster Stairs, Brown Alabaster Wall | `enviromats:alabaster_brown`, `enviromats:alabaster_brown_slab`, `enviromats:alabaster_brown_stairs`, `enviromats:alabaster_brown_wall` |

##### minecraft (7)

| Blocks | IDs |
|---|---|
| Brown Banner | `minecraft:brown_banner` |
| Brown Candle Cake | `minecraft:brown_candle_cake` |
| Brown Concrete | `minecraft:brown_concrete` |
| Brown Shulker Box | `minecraft:brown_shulker_box` |
| Brown Stained Glass Pane | `minecraft:brown_stained_glass_pane` |
| Brown Terracotta | `minecraft:brown_terracotta` |
| Brown Wall Banner | `minecraft:brown_wall_banner` |

##### pneumaticcraft (4)

| Blocks | IDs |
|---|---|
| Brown Plastic Construction Brick™ | `pneumaticcraft:plastic_brick_brown` |
| Brown Wall Lamp | `pneumaticcraft:wall_lamp_brown` |
| Brown Wall Lamp (inverted) | `pneumaticcraft:wall_lamp_inverted_brown` |
| Smooth Brown Plastic Construction Brick™ | `pneumaticcraft:smooth_plastic_brick_brown` |

##### projectexpansion (1)

| Blocks | IDs |
|---|---|
| Brown Advanced Alchemical Chest | `projectexpansion:brown_advanced_alchemical_chest` |

##### twilightforest (1)

| Blocks | IDs |
|---|---|
| Thorns | `twilightforest:brown_thorns` |
