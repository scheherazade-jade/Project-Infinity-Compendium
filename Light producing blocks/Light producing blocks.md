---
type: index
title: Light producing blocks
summary: "Light-emitting blocks grouped by mod, with light levels and how to get each."
keywords:
  - light
  - lighting
  - lamp
  - torch
  - glowstone
  - light level
  - blocks
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - blocks
  - reference
---

# Light producing blocks

> [!abstract] In one line
> Light-emitting blocks grouped by mod, with light levels and how to get each.

Blocks in Project Infinity 0.1 whose job is to make light, grouped by mod.

**What counts here:** a dedicated light block — a torch, lantern, lamp, light block or glowstone-like light source. Multi-colour families, forms (flat/panel/bar) and technical on/off counterparts get one row each. **What does not:** blocks that happen to glow while doing something else — ores, flowers, crops, leaves, logs, mana glass, fire jets, or the Lava Crystal family already filed under [[Resource blocks]]. Near misses are listed at the end.

Light values are the **block light level** the block emits, on Minecraft's 0–15 scale. Where the value depends on a block state (lit/unlit, powered, candle count, redstone signal) both ends are given. For the Tau Fruit farm, remember the crop needs raw brightness **9 or more** — see [[Tau Fruit]].

> [!info] Sourced — how the tables were built
> Light levels and mechanics come from the mod source or from the shipped jar, read at the exact pack version where the exact jar could be fetched; the file for each mod is named in that mod's callout. Recipes and "no recipe in Project Infinity 0.1" statements come from the **Project Infinity 0.1 0.0.53.3 recipe dump** as shown on [ForgeBase item pages](https://forgebase.johnhalls.com/projectinfinity/items). Verifications are against 0.0.53.3 (released 12 Dec 2026), read 16 Dec 2026.

## On this page

- [[#Minecraft (vanilla)]]
- [[#Actually Additions]]
- [[#BetterBlockZ]]
- [[#Blood Magic]]
- [[#Botania]]
- [[#Chipped and Rechiseled]]
- [[#Cyclic]]
- [[#Ender IO]]
- [[#Endless Biomes]]
- [[#FramedBlocks]]
- [[#Integrated Dynamics]]
- [[#L_Ender's Cataclysm]]
- [[#PneumaticCraft: Repressurized]]
- [[#ProjectE and ProjectExtended]]
- [[#Silent's Gems]]
- [[#The Outer End]]
- [[#Torchmaster]]
- [[#The Twilight Forest]]
- [[#Void Lords]]
- [[#Near misses and exclusions]]

## Minecraft (vanilla)

| Block family | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Torch / Soul Torch / Redstone Torch (and wall forms) | `minecraft:torch`, `soul_torch`, `redstone_torch`, wall forms | 14 / 10 / 7 lit (0 unlit) | Vanilla crafting: coal or charcoal + stick for Torch; soul sand or soul soil for Soul Torch; redstone dust + stick for Redstone Torch. | Wall forms are the same block placed on a wall. A lit Redstone Torch gives 7; an unlit one gives 0. |
| Lantern / Soul Lantern | `minecraft:lantern`, `soul_lantern` | 15 / 10 | Vanilla crafting: iron nuggets around a Torch (Lantern) or Soul Torch (Soul Lantern). | Hanging or standing. |
| Glowstone | `minecraft:glowstone` | 15 | 4 Glowstone Dust → 1 block; also generates in the Nether. | The brightest vanilla level. |
| Sea Lantern | `minecraft:sea_lantern` | 15 | Crafted from Prismarine Shards and Prismarine Crystals; also found in ocean monuments. | — |
| Shroomlight | `minecraft:shroomlight` | 15 | Found in the Nether's Crimson and Warped forests; no crafting recipe. | — |
| Jack o'Lantern | `minecraft:jack_o_lantern` | 15 | Carved Pumpkin + Torch. | — |
| Ochre / Pearlescent / Verdant Froglight | `minecraft:ochre_froglight`, `pearlescent_froglight`, `verdant_froglight` | 15 | A frog eating a small magma cube; no crafting recipe. | Three colour variants. |
| End Rod | `minecraft:end_rod` | 14 | Blaze Rod + Popped Chorus Fruit → 4; also found in End cities. | — |
| Redstone Lamp | `minecraft:redstone_lamp` | 15 lit, 0 unlit | Glowstone + 4 Redstone Dust. | Lights while receiving a redstone signal. |
| Candle (16 colours) and Candle Cake | `minecraft:candle`, `<colour>_candle`, `candle_cake`, `<colour>_candle_cake` | One to four candles (lit): 3 / 6 / 9 / 12; candle cake (lit): 3 | Crafted from string and honeycomb, dyed; a candle used on an uneaten cake makes a candle cake. | Candles are not lit when placed: light with flint and steel, a fire charge or a flaming projectile; up to four candles share one block (each adds 3 light); a candle cake behaves as a single candle. |
| Campfire / Soul Campfire | `minecraft:campfire`, `soul_campfire` | 15 lit / 10 lit (0 unlit) | Crafted from logs, sticks and coal/charcoal (Soul Campfire uses soul sand/soil). | Right-click with a shovel or empty hand to extinguish. |
| Beacon | `minecraft:beacon` | 15 | Nether Star + 5 Glass + 3 Obsidian. | Gives off light even when no beam is active. |
| Conduit | `minecraft:conduit` | 15 | Heart of the Sea + 8 Nautilus Shells. | Emits 15 whether active or not. |

> [!info] Sourced — vanilla
> Light levels and recipes: Minecraft Wiki pages [Torch](https://minecraft.wiki/w/Torch), [Soul Torch](https://minecraft.wiki/w/Soul_Torch), [Redstone Torch](https://minecraft.wiki/w/Redstone_Torch), [Lantern](https://minecraft.wiki/w/Lantern), [Soul Lantern](https://minecraft.wiki/w/Soul_Lantern), [Glowstone](https://minecraft.wiki/w/Glowstone), [Sea Lantern](https://minecraft.wiki/w/Sea_Lantern), [Shroomlight](https://minecraft.wiki/w/Shroomlight), [Jack o'Lantern](https://minecraft.wiki/w/Jack_o%27Lantern), [Froglight](https://minecraft.wiki/w/Froglight), [End Rod](https://minecraft.wiki/w/End_Rod), [Redstone Lamp](https://minecraft.wiki/w/Redstone_Lamp), [Candle](https://minecraft.wiki/w/Candle), [Campfire](https://minecraft.wiki/w/Campfire), [Soul Campfire](https://minecraft.wiki/w/Soul_Campfire), [Beacon](https://minecraft.wiki/w/Beacon), and [Conduit](https://minecraft.wiki/w/Conduit); general rules on [Light](https://minecraft.wiki/w/Light). Candle cake acts as a single lit candle (light 3) from the Candle page.

## Actually Additions

| Block | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Coloured Lamps (16 colours) | `actuallyadditions:lamp_<colour>` (`white`, `orange`, `magenta`, `light_blue`, `yellow`, `lime`, `pink`, `gray`, `light_gray`, `cyan`, `purple`, `blue`, `brown`, `green`, `red`, `black`) | 15 lit, 0 unlit | The only recipes in the 0.0.53.3 dump are the 16 **colour-change** conversions, each lamp converting to the next colour in a loop; no recipe makes the first lamp from raw materials. The first lamp comes from an **Engineer house** in a village — every Engineer house has one `actuallyadditions:lamp_<colour>` (white or a random non-white colour, lit) and breaking it drops the lamp. The void Overworld has no villages; villages generate in the Hunting Dimension, the Lost City and the NuclearCraft Wasteland's desert patches — see [[Project Infinity Changes]]. | Placed **unlit** (`LIT=false`). Right-click with an empty hand to toggle. Dyeing a placed lamp changes its colour and keeps the lit state. The colour-change recipe is used by the Lens of Color (200 energy per conversion). |
| Tiny Torch | `actuallyadditions:tiny_torch` | 12 | Shaped: 1 Tiny Coal + 1 wooden rod → 2 Tiny Torches. | Small, no collision; accepts a floor or any wall face. |

- **Lamp Controller** (`actuallyadditions:lamp_controller`) has **no recipe** in the 0.0.53.3 dump (the item is named "Lamp Controller (WIP)"). It emits no light itself; when powered it switches connected coloured lamps on or off (source `BlockLampController`).
- The pack manifest does not list an Actually Additions entry, although its config and items are in the 0.0.53.3 pack; the source was read on branch `1.20.1` (`mod_version=1.1.52`).

> [!info] Sourced — Actually Additions
> [`BlockColoredLamp.java`](https://github.com/Ellpeck/ActuallyAdditions/blob/1.20.1/src/main/java/de/ellpeck/actuallyadditions/mod/blocks/BlockColoredLamp.java) (light 15 when `LIT`, off by default, empty-hand toggle, dye-in-place), [`BlockTinyTorch.java`](https://github.com/Ellpeck/ActuallyAdditions/blob/1.20.1/src/main/java/de/ellpeck/actuallyadditions/mod/blocks/BlockTinyTorch.java) (light 12, placement faces), [`BlockLampController.java`](https://github.com/Ellpeck/ActuallyAdditions/blob/1.20.1/src/main/java/de/ellpeck/actuallyadditions/mod/blocks/BlockLampController.java), [`ColorChangeGenerator.java`](https://github.com/Ellpeck/ActuallyAdditions/blob/1.20.1/src/main/java/de/ellpeck/actuallyadditions/data/ColorChangeGenerator.java) (only the 16 lamp colour-change recipes; no base lamp recipe, and source reads `mod_version=1.1.52` in `gradle.properties`), [`LensColor.java`](https://github.com/Ellpeck/ActuallyAdditions/blob/1.20.1/src/main/java/de/ellpeck/actuallyadditions/mod/items/lens/LensColor.java) (200 energy per conversion). Pack recipes: ForgeBase [White Lamp](https://forgebase.johnhalls.com/projectinfinity/items/actuallyadditions/lamp_white), [Tiny Torch](https://forgebase.johnhalls.com/projectinfinity/items/actuallyadditions/tiny_torch), [Lamp Controller](https://forgebase.johnhalls.com/projectinfinity/items/actuallyadditions/lamp_controller). Engineer house lamp: jar `data/actuallyadditions/structures/andrew_period_house.nbt`, `data/actuallyadditions/worldgen/processor_list/engineer_house.json`, `data/actuallyadditions/loot_tables/blocks/lamp_*.json`; where the houses generate and the pool weights are on [[Project Infinity Changes]].

## BetterBlockZ

| Block family | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Cyber Lights (full block, ◇, flat, panel, bar, vertical bar, cycle, secret) | `betterblockz:cyberlight_blockz_<0-15>`, `cyberlight_alt_blockz_<0-15>`, `cyberlight_thin_<0-15>`, `cyberlight_thin_alt_<0-15>`, `cyberlight_bar_<0-15>`, `cyberlight_bar_vertical_<0-15>`, plus `cyberlight_cycle_blockz_0` and `cyberlight_secret_blockz_<0-17>` | 15 while lit, 0 when switched off | Shaped 8× Cyber Light White from 4 BlockZ Core + 4 Glass + 1 Glowstone Dust; the stonecutter converts colours and forms (ForgeBase shows colour-to-colour stonecutting). | Placed **lit**. A redstone signal turns them off (`GlowingBlock`: powered and lit → `LIT=false`; unpowered and unlit → `LIT=true`). No-shade, full-colour light blocks. |
| Zeon set (16 colours × 11 blocks) | `betterblockz:zeon_<colour>_blockz_0` through `_blockz_10` | 15 | 8× Zeon `<colour>` Base (CTM) from 8 Eclipse Base + 1 Cyber Light of that colour; the stonecutter converts between the 11 patterns. | All Zeon blocks emit light 15 (`ModBlocks.getProps` for keys starting `zeon`). The set is described as neon-style in the BetterBlockZ guide. |
| Flat Lamp (Transparent) | `betterblockz:flat_lamp` | 15 | Shaped 8× from 1 BlockZ Core + 4 Glass + 4 Glowstone Dust (a 3×3 ring). | Thin wall/floor light. |

> [!info] Sourced — BetterBlockZ 0.2.10-1.20.1-forge
> Lighting behaviour is from the shipped jar (Modrinth version `jU3M3Rc4`): `ModBlocks.class` (`getProps` light 15 for Zeon; `Flat Lamp` supplier uses a 15 light lambda), `GlowingBlock.class` (lit 15 / off 0; redstone turns it off), `WallOrFloorLightBlock.class` (Flat Lamp). Recipes and the guide's lighting summary: ForgeBase [Cyber Light White](https://forgebase.johnhalls.com/projectinfinity/items/betterblockz/cyberlight_blockz_0), [Zeon White Base](https://forgebase.johnhalls.com/projectinfinity/items/betterblockz/zeon_white_blockz_0), [Flat Lamp](https://forgebase.johnhalls.com/projectinfinity/items/betterblockz/flat_lamp), and the [BetterBlockZ guide](https://forgebase.johnhalls.com/projectinfinity/mods/betterblockz).

## Blood Magic

| Block / item | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Sigil of the Blood Lamp → Blood Light | item `bloodmagic:bloodlightsigil`; block `bloodmagic:bloodlight` | Blood Light: 15 | **Blood Lamp Reagent** in the Alchemy Table: 1 glowstone dust + 1 torch + 2 redstone dust, 1,000 LP, 200 ticks. **Sigil**: Alchemy Array, Imbued Slate + Blood Lamp Reagent. | Using the sigil costs **10 LP** (pack config `blood_light = 10`) and has a 10-tick cooldown. On an empty adjacent space it places a Blood Light; when not targeting a block it fires a Blood Light projectile. Blood Light has no collision and drops nothing. |

> [!info] Sourced — Blood Magic 3.3.8-50
> [`BlockBloodLight.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BlockBloodLight.java) (light 15, no collision, no loot), [`ItemSigilBloodLight.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/sigil/ItemSigilBloodLight.java) (10-tick cooldown, placement/projectile, LP cost via config), [`BloodMagicBlocks.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BloodMagicBlocks.java) (`bloodlight`), [`AlchemyTableRecipeProvider.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/recipe/AlchemyTableRecipeProvider.java) (reagent: 1,000 LP, 200 ticks, tier 3) and [`AlchemyArrayRecipeProvider.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/recipe/AlchemyArrayRecipeProvider.java) (sigil array). Pack config: `overrides/config/bloodmagic-common.toml` (`blood_light = 10`). ForgeBase [Sigil of the Blood Lamp](https://forgebase.johnhalls.com/projectinfinity/items/bloodmagic/bloodlightsigil), [Blood Lamp Reagent](https://forgebase.johnhalls.com/projectinfinity/items/bloodmagic/reagentbloodlight).

## Botania

| Block | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Animated Torch | `botania:animated_torch` | 7 | Shaped: 1 Redstone Torch + 1 Mana Powder (any mana dust). | Also emits a redstone signal of 15 on one side and rotates; the light level is 7 (same as a redstone torch). |

- **Not a light source:** Botania's **Luminizer** family (`botania:light_relay`, `detector_light_relay`, `fork_light_relay`, `toggle_light_relay`) and the **Luminizer Launcher** (`botania:light_launcher`) have **no `lightLevel` and no `getLightEmission`** — despite the name, they emit no block light. `LuminizerBlock` is a teleport/relay block only.
- Other Botania blocks that emit light but are not dedicated lamps (for example mana glass 15, glimmering flowers 15, mana flame 15, blaze block 15, Mana Pylon 7, an open Alfheim portal 15) are outside this section's scope.

> [!info] Sourced — Botania 1.20.1-456-FORGE
> [`BotaniaBlocks.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/BotaniaBlocks.java) (`animatedTorch` light 7; Luminizer constructors carry no `lightLevel`; the other glowing blocks' values), [`LuminizerBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/LuminizerBlock.java) and [`LuminizerLauncherBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/LuminizerLauncherBlock.java) (no light emission), [`AnimatedTorchBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/AnimatedTorchBlock.java). Recipe: ForgeBase [Animated Torch](https://forgebase.johnhalls.com/projectinfinity/items/botania/animated_torch).

## Chipped and Rechiseled

| Mod | Block family | IDs | Light | How to get | Notes |
|---|---|---|---:|---|---|
| Chipped 3.0.7 | Textured variants of vanilla light blocks: Torch, Redstone Torch, Lantern, Soul Lantern, Glowstone, Sea Lantern, Shroomlight, Jack o'Lantern, and Ochre / Pearlescent / Verdant Froglights, including the special big/tall/donut/wide lanterns | `chipped:*` (e.g. `chipped:edged_redstone_lamp`, `chipped:glowstone_lantern`, `chipped:big_lantern`) | Same as the vanilla base block (e.g. Redstone Lamp 15 when lit; Soul Lantern 10; Glowstone 15) | Pack-added stonecutting: base block → each variant and back (`chipped.js`); the stonecutter is the recipe | Chipped builds each variant with `Properties.copy(base)` and drops the base's loot table, so light levels follow the vanilla source block. |
| Rechiseled 1.2.6 | Glowstone pattern families: bricks, brick pattern, brick paving, crushed, large tiles, rotated bricks, small tiles, smooth, tiles — each with connecting, slab and stairs forms | `rechiseled:glowstone_*` (e.g. `rechiseled:glowstone_bricks`) | 15 | Pack-added stonecutting: Glowstone → variant and variant → Glowstone (`rechiseled.js`) | All use the GLOWSTONE block properties (light 15). |

> [!info] Sourced — Chipped and Rechiseled
> Chipped jar `chipped-forge-1.20.1-3.0.7.jar` (Modrinth version `pi3f4er3`): `ModBlocks.createProperties(Block)` calls `BlockBehaviour.Properties.copy(base).noLootTable()`, and `registerSpecialLanterns` / `createTorchRegistry` copy the vanilla base properties. Rechiseled jar `rechiseled-1.2.6-forge-mc1.20.1.jar` (version `H9XQzWIp`): `RechiseledBlocks` defines the glowstone block properties with the light-15 lambda. Pack scripts: `overrides/kubejs/server_scripts/scripts/recipe_scripts/stonecutter/chipped.js` and `rechiseled.js` in the 0.0.53.3 pack zip. ForgeBase [Edged Redstone Lamp](https://forgebase.johnhalls.com/projectinfinity/items/chipped/edged_redstone_lamp), [Glowstone Lantern](https://forgebase.johnhalls.com/projectinfinity/items/chipped/glowstone_lantern), [Glowstone Bricks](https://forgebase.johnhalls.com/projectinfinity/items/rechiseled/glowstone_bricks).

## Cyclic

| Block | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Gold Lantern | `cyclic:gold_lantern` | 14 | Shaped: 8 gold nuggets around a Torch. | Standard Lantern block (hanging or standing). |
| Gold Soul Lantern | `cyclic:gold_soul_lantern` | 15 | Shaped: 8 gold nuggets around a Soul Torch. | Brighter than its normal gold counterpart here. |
| Copper Lantern | `cyclic:copper_lantern` | 12 | Shaped: 8 copper nuggets around a Torch. | — |
| Copper Soul Lantern | `cyclic:copper_soul_lantern` | 13 | Shaped: 8 copper nuggets around a Soul Torch. | — |
| Netherite Lantern | `cyclic:netherite_lantern` | 15 | Shaped: 8 netherite nuggets around a Soul Torch → 4. | — |
| Glowstone Facade | `cyclic:light_camo` | 15 | Shaped: 4 Tempered Dark Glass + 1 Glowstone Dust. | Facade block; emits light 15. |
| Waxed Lamp | `cyclic:lamp` | 0–15, equal to the redstone signal level (0–15) | Shapeless: Redstone Lamp + Honeycomb; or Cyclic Solidifier with wax. | `MembraneLamp` reads a 0–15 `POWER` blockstate and updates it from redstone power each tick. |
| Peace Candle | `cyclic:peace_candle` | 6 lit, 0 unlit | Shaped (pack-changed): calcite ×3 + any emerald + any candle. | Lit by default; right-click toggles. While lit it registers in the Peace Candle spawn-blocking cache and denies spawns of `isBad` mobs (hostile/non-friendly, wandering traders and trader llamas) within its configured radius and height. |
| Water Candle | `cyclic:water_candle` | 1 lit, 0 unlit | Shaped: Amethyst Block + Quartz + any candle + 3 Light Weighted Pressure Plates. | Lit by default; right-click toggles. While lit it periodically tries to spawn a monster from the biome's monster list in its configured radius. |

> [!info] Sourced — Cyclic 1.20.1-1.13.7
> [`BlockRegistry.java`](https://github.com/Lothrazar/Cyclic/blob/v1.20.1-1.13.7/src/main/java/com/lothrazar/cyclic/registry/BlockRegistry.java) (all lantern light levels, Glowstone Facade 15, Peace/Water Candle light 6/1, Waxed Lamp properties), [`MembraneLamp.java`](https://github.com/Lothrazar/Cyclic/blob/v1.20.1-1.13.7/src/main/java/com/lothrazar/cyclic/block/phantom/MembraneLamp.java) and [`MembraneLampTile.java`](https://github.com/Lothrazar/Cyclic/blob/v1.20.1-1.13.7/src/main/java/com/lothrazar/cyclic/block/phantom/MembraneLampTile.java) (Waxed Lamp light = `POWER`, updated from redstone), [`BlockLightFacade.java`](https://github.com/Lothrazar/Cyclic/blob/v1.20.1-1.13.7/src/main/java/com/lothrazar/cyclic/block/facade/light/BlockLightFacade.java), [`CandlePeaceBlock.java`](https://github.com/Lothrazar/Cyclic/blob/v1.20.1-1.13.7/src/main/java/com/lothrazar/cyclic/block/spawntriggers/CandlePeaceBlock.java), [`CandleWaterBlock.java`](https://github.com/Lothrazar/Cyclic/blob/v1.20.1-1.13.7/src/main/java/com/lothrazar/cyclic/block/CandleWaterBlock.java), [`BlockSpawnEvents.java`](https://github.com/Lothrazar/Cyclic/blob/v1.20.1-1.13.7/src/main/java/com/lothrazar/cyclic/event/BlockSpawnEvents.java). Recipes: ForgeBase [Copper Lantern](https://forgebase.johnhalls.com/projectinfinity/items/cyclic/copper_lantern), [Gold Lantern](https://forgebase.johnhalls.com/projectinfinity/items/cyclic/gold_lantern), [Gold Soul Lantern](https://forgebase.johnhalls.com/projectinfinity/items/cyclic/gold_soul_lantern), [Netherite Lantern](https://forgebase.johnhalls.com/projectinfinity/items/cyclic/netherite_lantern), [Glowstone Facade](https://forgebase.johnhalls.com/projectinfinity/items/cyclic/light_camo), [Waxed Lamp](https://forgebase.johnhalls.com/projectinfinity/items/cyclic/lamp), [Peace Candle](https://forgebase.johnhalls.com/projectinfinity/items/cyclic/peace_candle), [Water Candle](https://forgebase.johnhalls.com/projectinfinity/items/cyclic/water_candle).

## Ender IO

| Block | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Light / Light Inverted | `enderio:light`, `enderio:light_inverted` | 15 while `ENABLED`, 0 otherwise | **No recipe** in the 0.0.53.3 dump. | Face-attached fixture (wall, floor or ceiling); `ENABLED` follows redstone through `checkPoweredState`; the inverted variant is the opposite mode. |
| Powered Light / Powered Light Inverted / Wireless / Inverted Wireless | `enderio:powered_light`, `enderio:powered_light_inverted`, `enderio:powered_light_wireless`, `enderio:powered_light_inverted_wireless` | 15 while `ENABLED`, 0 otherwise | **No recipe** in the 0.0.53.3 dump. | Powered variants extract **1 FE/t** from energy storage on the block behind them (`RF_USE_TICK = 1`) while active. Wireless variants follow the wireless path (the source marks the wireless power capability TODO) and, when active, spread invisible Light Nodes through air within ±2 blocks of themselves (a 5×5×5 cube), stopping at blocks. |
| Light Node | `enderio:light_node` | 15 | Technical block; no recipe; placed by wireless Powered Lights. | Air-like: no collision, no occlusion, no loot table. |

> [!info] Sourced — Ender IO 6.2.18-beta
> [`EIOBlocks.java`](https://github.com/Team-EnderIO/EnderIO/blob/1.20.1/src/main/java/com/enderio/base/common/init/EIOBlocks.java) (`lightBlock` property: light 15 when `ENABLED`, 0 otherwise; Light Node has fixed light 15; the six block ids), [`Light.java`](https://github.com/Team-EnderIO/EnderIO/blob/1.20.1/src/main/java/com/enderio/base/common/block/light/Light.java), [`PoweredLight.java`](https://github.com/Team-EnderIO/EnderIO/blob/1.20.1/src/main/java/com/enderio/base/common/block/light/PoweredLight.java), [`PoweredLightBlockEntity.java`](https://github.com/Team-EnderIO/EnderIO/blob/1.20.1/src/main/java/com/enderio/base/common/blockentity/PoweredLightBlockEntity.java) (`RF_USE_TICK = 1`, `SPREAD = 2`, node spreading; wireless TODO). ForgeBase item pages: [Light](https://forgebase.johnhalls.com/projectinfinity/items/enderio/light), [Powered Light](https://forgebase.johnhalls.com/projectinfinity/items/enderio/powered_light), [Powered Light Wireless](https://forgebase.johnhalls.com/projectinfinity/items/enderio/powered_light_wireless), [Light Node](https://forgebase.johnhalls.com/projectinfinity/items/enderio/light_node) — all four say no crafting or machine recipe in 0.0.53.3.

## Endless Biomes

| Block | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Radon Lamps (16 colours) | `endlessbiomes:<colour>_radon_lamp` (`black`, `blue`, `brown`, `cyan`, `gray`, `green`, `light_blue`, `light_gray`, `lime`, `magenta`, `orange`, `pink`, `purple`, `red`, `white`, `yellow`) | 15 | Shapeless: Arkan Glass + Radon + matching dye; or re-dye any Radon Lamp with the matching dye. | All 16 colour blocks use the same 15 light level. |
| Penumbral Shoal Lamp | `endlessbiomes:penumbral_shoal_lamp` | 15 | Shapeless: Twisted Shoal Lamp + Resistive Grease. | — |
| Twisted Shoal Lamp | `endlessbiomes:twisted_shoal_lamp` | 12 | No recipe in the 0.0.53.3 dump; placed by the mod's world generation. | Used to make the Penumbral Shoal Lamp. |

- **Plant, not a lamp:** Penumbral Bulb (`endlessbiomes:penumbral_bulb`) emits 11 but is a crop/bulb block obtained from Penumbral Vines through Botany Pots, so it is not listed as a dedicated light block.

> [!warning] Version difference — Endless Biomes
> ForgeBase's mod page says 1.6.0, but the 0.0.53.3 manifest entry (project 667688, file 8493142) resolves to **EndlessBiomes 1.6.1 – 1.20.1.jar**. The light levels and the Penumbral Bulb value above were read from that 1.6.1 jar.

> [!info] Sourced — Endless Biomes 1.6.1
> Shipped `EndlessBiomes 1.6.1 - 1.20.1.jar` (CurseForge file 8493142): `RadonLampBlock` classes and `PenumbralShoalLampBlock` / `TwistedShoalLampBlock` / `PenumbralBulbBlock` constructors (`lightLevel` lambdas 15 / 15 / 12 / 11). Recipes: ForgeBase [White Radon Lamp](https://forgebase.johnhalls.com/projectinfinity/items/endlessbiomes/white_radon_lamp), [Penumbral Shoal Lamp](https://forgebase.johnhalls.com/projectinfinity/items/endlessbiomes/penumbral_shoal_lamp), [Twisted Shoal Lamp](https://forgebase.johnhalls.com/projectinfinity/items/endlessbiomes/twisted_shoal_lamp), [Penumbral Bulb](https://forgebase.johnhalls.com/projectinfinity/items/endlessbiomes/penumbral_bulb).

## FramedBlocks

| Block family | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Framed Torch / Framed Soul Torch (+ wall variants) | `framedblocks:framed_torch`, `framed_soul_torch`, `framed_wall_torch`, `framed_soul_wall_torch` | 14 each | Frame Saw: any coal → 4 Framed Torch; Soul Sand + any coal → 4 Framed Soul Torch. Also shaped with a Framed Cube (Soul Torch also needs a soul-fire base block). | Framed Soul Torch is set to **14**, not the vanilla soul torch's 10. |
| Framed Redstone Torch (+ wall variant) | `framedblocks:framed_redstone_torch`, `framed_redstone_wall_torch` | 7 lit, 0 unlit | Frame Saw: any redstone dust → 4; or shaped with a Framed Cube + redstone dust. | Lit state like the vanilla redstone torch. |
| Framed Glowing Cube | `framedblocks:framed_glowing_cube` | Follows the framed-block glowing/camo value: 0 unless `GLOWING` is set or a light-emitting camo is applied; then the greater of the glowstone light level and the camo's light emission | Frame Saw: 1 Frame + 4 glowstone dust; shaped: Framed Cube + 4 glowstone dust → 1. | The cube's model is rendered fullbright, but it is **not a fixed light level**: framed blocks emit light only while their `GLOWING` flag is set with glowstone dust, or when the applied camo block emits light (any framed block can be dusted; `FramedBlockEntity.getLightValue` takes the max). |

> [!info] Sourced — FramedBlocks 9.4.3
> Source read at branch `1.20` plus the shipped 9.4.3 jar: [`FramedSoulTorchBlock.java`](https://github.com/XFactHD/FramedBlocks/blob/1.20/src/main/java/xfacthd/framedblocks/common/block/torch/FramedSoulTorchBlock.java) and the other `Framed*Torch*Block` classes (light 14, redstone torch 7 lit / 0 off), [`FramedGlowingCube.java`](https://github.com/XFactHD/FramedBlocks/blob/1.20/src/main/java/xfacthd/framedblocks/common/block/cube/FramedGlowingCube.java), [`IFramedBlock.java`](https://github.com/XFactHD/FramedBlocks/blob/1.20/src/main/java/xfacthd/framedblocks/api/block/IFramedBlock.java) (`getLightEmission` requires `GLOWING`), [`FramedBlockEntity.java`](https://github.com/XFactHD/FramedBlocks/blob/1.20/src/main/java/xfacthd/framedblocks/api/block/FramedBlockEntity.java) (`applyGlowstone`, `getLightValue`), `FramedGlowingCubeModel.java` (fullbright quads). Recipes: ForgeBase [Framed Torch](https://forgebase.johnhalls.com/projectinfinity/items/framedblocks/framed_torch), [Framed Soul Torch](https://forgebase.johnhalls.com/projectinfinity/items/framedblocks/framed_soul_torch), [Framed Redstone Torch](https://forgebase.johnhalls.com/projectinfinity/items/framedblocks/framed_redstone_torch), [Framed Glowing Cube](https://forgebase.johnhalls.com/projectinfinity/items/framedblocks/framed_glowing_cube).

## Integrated Dynamics

| Block / item | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Menril Torch (+ wall) | `integrateddynamics:menril_torch`, `menril_torch_wall` | 14 | Shapeless: Stick + Menril Berries → 4. | Torch block with no particles; wall placement via the wall id. |
| Menril Torch Stone (+ wall) | `integrateddynamics:menril_torch_stone`, `menril_torch_stone_wall` | 14 | Shapeless: 2 stone (or 2 cobblestone) + Menril Berries → 4. | Two stone inputs in the shapeless recipe. |
| Light Panels and Invisible Light | items `integrateddynamics:part_static_light_panel`, `part_dynamic_light_panel`; block `integrateddynamics:invisible_light` | Static panel: 15; Dynamic panel: 0–15 from its variable; Invisible Light: state value 0–15 | Static panel: Menril Berries ×3 + Output Variable Transformer + redstone dust; Dynamic panel: Static panel + 4 redstone dust. Invisible Light has no recipe. | The Static Light Panel sets its target light to 15. The Dynamic Light Panel reads a light level from its variable (for example a fluid's light level). With `invisibleLightBlock` enabled, both place or update an Invisible Light block at their target; the block's `LIGHT` state (0–15) is its emission. Panels consume network energy. |

> [!info] Sourced — Integrated Dynamics 1.31.5
> [`BlockMenrilTorchConfig.java`](https://github.com/CyclopsMC/IntegratedDynamics/blob/1.20.1-1.31.5/src/main/java/org/cyclops/integrateddynamics/block/BlockMenrilTorchConfig.java), [`BlockMenrilTorchStoneConfig.java`](https://github.com/CyclopsMC/IntegratedDynamics/blob/1.20.1-1.31.5/src/main/java/org/cyclops/integrateddynamics/block/BlockMenrilTorchStoneConfig.java) and wall variants (light 14), [`BlockInvisibleLight.java`](https://github.com/CyclopsMC/IntegratedDynamics/blob/1.20.1-1.31.5/src/main/java/org/cyclops/integrateddynamics/block/BlockInvisibleLight.java) (`LIGHT` 0–15; `getLightEmission` returns `LIGHT`), [`PartTypePanelLightStatic.java`](https://github.com/CyclopsMC/IntegratedDynamics/blob/1.20.1-1.31.5/src/main/java/org/cyclops/integrateddynamics/part/PartTypePanelLightStatic.java) (15), [`PartTypePanelLightDynamic.java`](https://github.com/CyclopsMC/IntegratedDynamics/blob/1.20.1-1.31.5/src/main/java/org/cyclops/integrateddynamics/part/PartTypePanelLightDynamic.java) (variable light/power). Recipes: ForgeBase [Menril Torch](https://forgebase.johnhalls.com/projectinfinity/items/integrateddynamics/menril_torch), [Menril Stone Torch](https://forgebase.johnhalls.com/projectinfinity/items/integrateddynamics/menril_torch_stone), [Part Static Light Panel](https://forgebase.johnhalls.com/projectinfinity/items/integrateddynamics/part_static_light_panel), [Part Dynamic Light Panel](https://forgebase.johnhalls.com/projectinfinity/items/integrateddynamics/part_dynamic_light_panel), [Invisible Light](https://forgebase.johnhalls.com/projectinfinity/items/integrateddynamics/invisible_light).

## L_Ender's Cataclysm

| Block | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Void Lantern Block | `cataclysm:void_lantern_block` | 15 | **No recipe** in the 0.0.53.3 dump. | Plain block with a light-15 property lambda in `ModBlocks`. |

> [!info] Sourced — L_Ender's Cataclysm 3.31
> Shipped `L_Enders_Cataclysm-3.31.jar`: `com/github/L_Ender/cataclysm/init/ModBlocks.class` (`void_lantern_block` supplier uses the light-15 lambda `lambda$static$16`). Recipe absence: ForgeBase [Void Lantern Block](https://forgebase.johnhalls.com/projectinfinity/items/cataclysm/void_lantern_block).

## PneumaticCraft: Repressurized

| Block | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Wall Lamps (16 colours) | `pneumaticcraft:wall_lamp_<colour>` | 15 lit, 0 off | Shaped 4×: Glowstone + 2 Compressed Iron Ingots + redstone dust + matching dye (ForgeBase White Wall Lamp recipe). | Normal lamp: `shouldLight = inverted != hasNeighborSignal` with `inverted=false`, so it is **lit when no redstone signal** is present. Attaches to any face and is waterloggable. |
| Inverted Wall Lamps (16 colours) | `pneumaticcraft:wall_lamp_inverted_<colour>` | 15 lit, 0 off | Shaped 4× like the normal lamp but with a Redstone Torch instead of redstone dust (ForgeBase White Wall Lamp (inverted)). | `inverted=true`: **lit while powered** by redstone. Same shapes/waterlogging. |
| Kerosene Lamp | `pneumaticcraft:kerosene_lamp` | 15 while `LIT`, 0 off | Shaped from a Small Fluid Tank, Compressed Iron Ingots and glass panes. | 2,000 mB tank. Burns any fluid fuel with the pack's `kerosene_lamp_can_use_any_fuel = true` (or kerosene only if set false); kerosene gets ×2.5 fuel quality; pack efficiency 1.0. Range defaults to 10 (max 30), and every 5 ticks it consumes `range² × 3` fuel units and places Kerosene Lamp Light blocks on a 3-block grid. Removing the lamp removes its lights. |
| Kerosene Lamp Light | `pneumaticcraft:kerosene_lamp_light` | 15 | Technical block; no recipe. | Air-like block placed by a Kerosene Lamp; no collision. |

> [!info] Sourced — PneumaticCraft: Repressurized 6.0.23+mc1.20.1
> [`WallLampBlock.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/1.20.1/src/main/java/me/desht/pneumaticcraft/common/block/WallLampBlock.java) (`getLightValue` 15/0; `shouldLight = inverted != hasNeighborSignal`), [`KeroseneLampBlock.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/1.20.1/src/main/java/me/desht/pneumaticcraft/common/block/KeroseneLampBlock.java) (lit 15), [`KeroseneLampBlockEntity.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/1.20.1/src/main/java/me/desht/pneumaticcraft/common/block/entity/KeroseneLampBlockEntity.java) (2,000 mB tank, `TICK_RATE = 5`, `LIGHT_SPACING = 3`, `MAX_RANGE = 30`, default range 10, fuel quality/use, light placement/removal), [`KeroseneLampLightBlock.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/1.20.1/src/main/java/me/desht/pneumaticcraft/common/block/KeroseneLampLightBlock.java) (light 15, air copy), [`ModBlocks.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/1.20.1/src/main/java/me/desht/pneumaticcraft/common/core/ModBlocks.java) (16 colours + 16 inverted). Pack config: `overrides/config/pneumaticcraft-common.toml` (`kerosene_lamp_can_use_any_fuel = true`, `kerosene_lamp_fuel_efficiency = 1.0`). Recipes: ForgeBase [White Wall Lamp](https://forgebase.johnhalls.com/projectinfinity/items/pneumaticcraft/wall_lamp_white), [White Wall Lamp (inverted)](https://forgebase.johnhalls.com/projectinfinity/items/pneumaticcraft/wall_lamp_inverted_white), [Kerosene Lamp](https://forgebase.johnhalls.com/projectinfinity/items/pneumaticcraft/kerosene_lamp), [Kerosene Lamp Light](https://forgebase.johnhalls.com/projectinfinity/items/pneumaticcraft/kerosene_lamp_light).

## ProjectE and ProjectExtended

| Block | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Interdiction Torch (+ wall) | `projecte:interdiction_torch`, `projecte:wall_interdiction_torch` | 14 | Pack-changed shaped recipe: Fake Philosopher's Stone, 2 Redstone Torches, 3 diamonds and 3 glowstone dust (ForgeBase shows the changed recipe). | Repels entities in a 17×17×17 box around it (±8 blocks) every tick. |
| Interdiction Lantern | `projectextended:interdiction_lantern` | 15 | Pack-changed shaped recipe: Fake Philosopher's Stone, 2 Soul Lanterns, diamonds and glowstone dust (ForgeBase shows the changed recipe). | Same ±8 block repulsion box as the torch. ProjectExtended is a separate addon; grouped here because it extends ProjectE's interdiction line. |

> [!info] Sourced — ProjectE PE1.0.1 and ProjectExtended 1.5.0
> [`PEBlocks.java`](https://github.com/sinkillerj/ProjectE/blob/mc1.20.x/src/main/java/moze_intel/projecte/gameObjs/registries/PEBlocks.java) (`interdiction_torch` light 14), [`InterdictionTorchBlockEntity.java`](https://github.com/sinkillerj/ProjectE/blob/mc1.20.x/src/main/java/moze_intel/projecte/gameObjs/block_entities/InterdictionTorchBlockEntity.java) (AABB ±8, repel), [`ProjectExtendedBlocks.java`](https://github.com/pupnewfster/ProjectExtended/blob/1.20.x/src/main/java/gg/galaxygaming/projectextended/common/registries/ProjectExtendedBlocks.java) (`interdiction_lantern` light 15), [`InterdictionLanternBlockEntity.java`](https://github.com/pupnewfster/ProjectExtended/blob/1.20.x/src/main/java/gg/galaxygaming/projectextended/common/block_entity/InterdictionLanternBlockEntity.java) (same ±8 repulsion). Recipes: ForgeBase [Interdiction Torch](https://forgebase.johnhalls.com/projectinfinity/items/projecte/interdiction_torch), [Interdiction Lantern](https://forgebase.johnhalls.com/projectinfinity/items/projectextended/interdiction_lantern).

## Silent's Gems

| Block family | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Gem Lamps (16 gems, normal and inverted) | `silentgems:<gem>_lamp` (OFF item), `<gem>_lamp_inverted_on` (inverted item); technical blocks `<gem>_lamp_on` and `<gem>_lamp_inverted` | 15 lit, 0 unlit | Normal lamp: shaped 3×3, gem in the centre with 4 glowstone dust at the edge middles and 4 redstone dust at the corners (`r g r` / `g o g` / `r g r` on ForgeBase's Alexandrite page). Inverted lamp: shapeless OFF lamp + Redstone Torch. | Normal lamp swaps to its `_on` block and emits 15 while receiving redstone; inverted lamp is lit while **unpowered** and swaps to `_inverted` when powered. The `_on` and `_inverted` blocks are technical states with no item form. Gems: alexandrite, ammolite, black diamond, carnelian, citrine, heliodor, iolite, kyanite, moldavite, peridot, rose quartz, ruby, sapphire, topaz, turquoise, white diamond. |

> [!info] Sourced — Silent's Gems 4.7.0
> [`GemLampBlock.java`](https://github.com/SilentChaos512/SilentGems/blob/1.20.x/src/main/java/net/silentchaos512/gems/block/GemLampBlock.java) (`State` lit/inverted, block swaps on redstone), [`Gems.java`](https://github.com/SilentChaos512/SilentGems/blob/1.20.x/src/main/java/net/silentchaos512/gems/util/Gems.java) (`registerLamp`: light 15 when lit else 0; item only for OFF and INVERTED_ON), [`GemsRecipeProvider.java`](https://github.com/SilentChaos512/SilentGems/blob/1.20.x/src/main/java/net/silentchaos512/gems/data/recipe/GemsRecipeProvider.java) (lamp recipe pattern; inverted shapeless). Recipes: ForgeBase [Alexandrite Lamp](https://forgebase.johnhalls.com/projectinfinity/items/silentgems/alexandrite_lamp), [Alexandrite Lamp Inverted On](https://forgebase.johnhalls.com/projectinfinity/items/silentgems/alexandrite_lamp_inverted_on), [Alexandrite Lamp On](https://forgebase.johnhalls.com/projectinfinity/items/silentgems/alexandrite_lamp_on), [Alexandrite Lamp Inverted](https://forgebase.johnhalls.com/projectinfinity/items/silentgems/alexandrite_lamp_inverted).

## The Outer End

| Block | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Cobalt / Mint / Rose Crystal Lamp | `outer_end:cobalt_crystal_lamp`, `outer_end:mint_crystal_lamp`, `outer_end:rose_crystal_lamp` | 15 | Shaped 2×2 of the matching Crystal → 4 Lamps. | The matching Crystal block emits 13 and the crystal bud emits 8; the Lamps are the 15-light blocks. |

> [!warning] Version difference — The Outer End
> ForgeBase's mod page says 1.0.0, but the 0.0.53.3 manifest entry (project 430404, file 7753949) resolves to **TheOuterEnd-1.0.13.jar**. The light levels and recipes above were read from that 1.0.13 jar.

> [!info] Sourced — The Outer End 1.0.13
> Shipped `TheOuterEnd-1.0.13.jar`: `blueduck/outer_end/registry/OuterEndBlocks.class` (lamps light 15; crystals 13; buds 8) and the three `data/outer_end/recipes/*_crystal_lamp.json` files (2×2 crystals → 4 lamps). Recipe also shown on ForgeBase [Cobalt Crystal Lamp](https://forgebase.johnhalls.com/projectinfinity/items/outer_end/cobalt_crystal_lamp).

## Torchmaster

| Block | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Mega Torch | `torchmaster:megatorch` | 15 | Pack-changed shaped recipe: 3 Torches, 2 diamond gems, 2 logs and 2 gold storage blocks (ForgeBase recipe). | Blocks natural spawns of **non-friendly** mob categories within a 64-block cube in the pack config, and block village zombie sieges. It does not block spawners when `blockOnlyNaturalSpawns = true` (pack value). |
| Dread Lamp | `torchmaster:dreadlamp` | 15 | Shaped from Glowstone, obsidian, glass panes and any black dye (ForgeBase recipe). | Targets the opposite half: **friendly/passive** mob categories (MobCategory friendly and not MISC) within a 64-block cube; it does not stop village sieges. |
| Feral Flare Lantern | `torchmaster:feral_flare_lantern` | 15 | Shaped: 2 gold ingots, 2 glass and 1 glowstone dust (ForgeBase recipe). | Every 5 ticks (pack config) picks a random position in the ±16 block cube around it; if the block is air and its block light is below 10 (pack config), it places an Invisible Light. Caps at 255 child lights per lantern in the pack config. |
| Invisible Light | `torchmaster:invisible_light` | 15 | Technical block; no recipe; placed by a Feral Flare Lantern. | Air-like: no collision, replaceable, no loot. |

> [!info] Sourced — Torchmaster 20.1.9
> [`ModRegistry.java`](https://github.com/Xalcon/TorchMaster/blob/mc1.20.1-20.1.9/common/src/main/java/net/xalcon/torchmaster/ModRegistry.java) (Mega Torch, Dread Lamp, Feral Flare Lantern and Invisible Light all light 15), [`MegatorchEntityBlockingLight.java`](https://github.com/Xalcon/TorchMaster/blob/mc1.20.1-20.1.9/common/src/main/java/net/xalcon/torchmaster/logic/entityblocking/megatorch/MegatorchEntityBlockingLight.java), [`DreadLampEntityBlockingLight.java`](https://github.com/Xalcon/TorchMaster/blob/mc1.20.1-20.1.9/common/src/main/java/net/xalcon/torchmaster/logic/entityblocking/dreadlamp/DreadLampEntityBlockingLight.java) and [`VanillaCompat.java`](https://github.com/Xalcon/TorchMaster/blob/mc1.20.1-20.1.9/common/src/main/java/net/xalcon/torchmaster/compat/VanillaCompat.java) (mega torch non-friendly vs dread lamp friendly non-MISC filters), [`FeralFlareLanternBlockEntity.java`](https://github.com/Xalcon/TorchMaster/blob/mc1.20.1-20.1.9/common/src/main/java/net/xalcon/torchmaster/blocks/FeralFlareLanternBlockEntity.java) (random position in radius; min light level; child light cap). Pack config: `overrides/config/torchmaster.toml` (`megaTorchRadius = 64`, `dreadLampRadius = 64`, `feralFlareRadius = 16`, `feralFlareTickRate = 5`, `feralFlareMinLightLevel = 10`, `feralFlareLanternLightCountHardcap = 255`, `blockOnlyNaturalSpawns = true`). Recipes: ForgeBase [Mega Torch](https://forgebase.johnhalls.com/projectinfinity/items/torchmaster/megatorch), [Dread Lamp](https://forgebase.johnhalls.com/projectinfinity/items/torchmaster/dreadlamp), [Feral Flare Lantern](https://forgebase.johnhalls.com/projectinfinity/items/torchmaster/feral_flare_lantern), [Invisible Light](https://forgebase.johnhalls.com/projectinfinity/items/torchmaster/invisible_light).

## The Twilight Forest

| Block family | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Firefly / Firefly Jar / Firefly Particle Spawner | `twilightforest:firefly`, `firefly_jar`, `firefly_particle_spawner` | 15 each | Firefly: pack HNN recipe (2 Generalized Twilight Prediction + Torch → 8 Firefly). Firefly Jar: shapeless Firefly + Glass Bottle. Firefly Particle Spawner: technical block, no recipe. | Firefly and Firefly Jar are the visible pieces; the particle spawner is a technical light-15 block. |
| Moonworm | `twilightforest:moonworm` | 14 | Pack HNN recipe: 2 Generalized Twilight Prediction + Soul Torch → 8 Moonworms. | Fragile critter block. Moonworm Queen (which places them) has no recipe in the 0.0.53.3 dump. |
| Candelabra | `twilightforest:candelabra` | 15 normal lit, 7 ominous, 0 unlit | No recipe in the 0.0.53.3 dump; drops itself. | Floor or wall, waterloggable. Light with flint and steel or fire charge (or a burning projectile); extinguish with an empty hand. |
| Skull Candles (zombie, skeleton, wither skeleton, creeper, player, piglin; floor and wall forms) | `twilightforest:<head>_skull_candle` and `<head>_wall_skull_candle` | 3 per candle in normal state, 2 per candle in ominous state, 0 unlit; up to 4 candles per skull (12 normal / 8 ominous max) | No crafting table recipe: right-click a placed matching skull head with a vanilla candle (not sneaking) or dispense a candle onto the skull; add matching-colour candles up to 4. | Light with flint and steel or fire charge; extinguish with an empty hand. The `_wall_` forms are the wall-mounted half of each family. |

- **Not a block:** **Lamp of Cinders** is an item (`twilightforest:lamp_of_cinders`), not a light-producing block.
- Twilight Forest's other glowing blocks (Mushgloom 3, Huge Mushgloom 5, Trollber 15, fire jets, force fields 2, Carminite Reactor 15 when active, Ghast Trap 15 when active) are not dedicated lamps and are outside this scope.

> [!info] Sourced — The Twilight Forest 4.3.2508
> [`TFBlocks.java`](https://github.com/TeamTwilight/twilightforest/blob/1.20.1/src/main/java/twilightforest/init/TFBlocks.java) (Firefly jar/firefly/spawner light 15, Moonworm 14, Candelabra light expression, skull candle light via the block class, other glowing blocks), [`AbstractSkullCandleBlock.java`](https://github.com/TeamTwilight/twilightforest/blob/1.20.1/src/main/java/twilightforest/block/AbstractSkullCandleBlock.java) and [`LightableBlock.java`](https://github.com/TeamTwilight/twilightforest/blob/1.20.1/src/main/java/twilightforest/block/LightableBlock.java) (candle count/light values, flint-and-steel/fire-charge lighting, extinguish), [`CandelabraBlock.java`](https://github.com/TeamTwilight/twilightforest/blob/1.20.1/src/main/java/twilightforest/block/CandelabraBlock.java), [`EntityEvents.java`](https://github.com/TeamTwilight/twilightforest/blob/1.20.1/src/main/java/twilightforest/events/EntityEvents.java) and [`SkullCandleDispenseBehavior.java`](https://github.com/TeamTwilight/twilightforest/blob/1.20.1/src/main/java/twilightforest/dispenser/SkullCandleDispenseBehavior.java) (skull candle creation), [`MoonwormBlock.java`](https://github.com/TeamTwilight/twilightforest/blob/1.20.1/src/main/java/twilightforest/block/MoonwormBlock.java). Recipes: ForgeBase [Firefly](https://forgebase.johnhalls.com/projectinfinity/items/twilightforest/firefly), [Firefly Jar](https://forgebase.johnhalls.com/projectinfinity/items/twilightforest/firefly_jar), [Moonworm](https://forgebase.johnhalls.com/projectinfinity/items/twilightforest/moonworm), [Moonworm Queen](https://forgebase.johnhalls.com/projectinfinity/items/twilightforest/moonworm_queen), [Candelabra](https://forgebase.johnhalls.com/projectinfinity/items/twilightforest/candelabra), [Zombie Skull Candle](https://forgebase.johnhalls.com/projectinfinity/items/twilightforest/zombie_skull_candle). `TFItems.java` has Lamp of Cinders as an item.

## Void Lords

| Block | IDs | Light | How to get | Notes |
|---|---|---:|---|---|
| Ancient Lamp | `void_lords:ancient_lamp` | 15 lit, 0 unlit | Ancient Shaped: 4 Ancient Plating + 4 Prismarine Crystals + 1 Glowstone → 4. | `AncientLitBlock`: placed with `LIT=true`; light returns 15 while lit and 0 when unlit. |
| Ancient Light Strip | `void_lords:ancient_strip` | 13 lit, 0 unlit | Ancient Shaped: 6 Ancient Plating + 3 Prismarine Crystals → 6. | Same `LIT` property; light returns 13 while lit and 0 when unlit. |

> [!info] Sourced — Void Lords 1.1.3
> Shipped `void_lords-1.1.3.jar`: `com/yunus/voidlords/registry/ModBlocks.class` (`ancient_lamp` uses light lambda `lambda$static$13` returning 15; `ancient_strip` uses `lambda$static$28` returning 13; both supply `AncientLitBlock`) and `com/yunus/voidlords/block/AncientLitBlock.class` (`LIT` property, placed lit, `light(state, base)` returns base or 0). Recipes: ForgeBase [Ancient Lamp](https://forgebase.johnhalls.com/projectinfinity/items/void_lords/ancient_lamp), [Ancient Light Strip](https://forgebase.johnhalls.com/projectinfinity/items/void_lords/ancient_strip).

## Near misses and exclusions

- **Botania Luminizers** — no light emission (see the Botania section).
- **Actually Additions Lamp Controller** — no recipe, no light emission of its own; controller only.
- **FramedBlocks Framed Glowing Cube** — fullbright model, but its light follows the framed-block glowing flag or the camo block's emission; not a fixed lamp (see the FramedBlocks section).
- **Endless Biomes Penumbral Bulb** — emits 11, but is a Botany Pots crop/bulb block; not counted as a lamp.
- **Twilight Forest Lamp of Cinders** — an item, not a block.
- **Lava Crystal family** — Block of Lava Crystal, its compressed forms, Infused variants and Lava Crystal Ore emit light 8; filed under [[Resource blocks]].
- All other incidental emitters — glow lichen, glow berries, magma blocks, enchanting tables, crying obsidian, lava and fire — are not dedicated light blocks and are not listed.

Back to [[Home]] · [[Sources]]
