---
type: block
subtype: multiblock
title: Refinery
summary: "PneumaticCraft: Repressurized Refinery: multiblock, 100 °C minimum, and the heat sources that actually work in Project Infinity (Vortex Tube, lava and other hot fluids)."
keywords:
  - refinery
  - refinery controller
  - refinery output
  - pneumaticcraft
  - heat
  - heat sources
  - heat properties
  - vortex tube
  - lava
  - temperature
  - multiblock
  - oil
mod: PneumaticCraft: Repressurized
mod_version: 6.0.23+mc1.20.1
block_id: pneumaticcraft:refinery
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - mod/pneumaticcraft
  - multiblock
  - refinery
---

# Refinery

> [!abstract] In one line
> PneumaticCraft: Repressurized Refinery: multiblock, 100 °C minimum, and the heat sources that actually work in Project Infinity (Vortex Tube, lava and other hot fluids).

The **Refinery** (the **Refinery Controller**, `pneumaticcraft:refinery`, with **Refinery Output** blocks, `pneumaticcraft:refinery_output`) is PneumaticCraft: Repressurized's multiblock that turns crude oil into LPG, gasoline, kerosene and diesel. It runs on **heat**: it starts at **373 K (100 °C)** and refines faster the hotter it gets.

In Project Infinity most of the mod's usual static block heat sources are switched off: the pack's KubeJS script removes every `pneumaticcraft:heat_properties` recipe, so magma, campfires, fire, torches and the other block entries do nothing. A **Vortex Tube** or a **hot fluid such as lava** is what heats a Refinery here.

## On this page

- [[#At a glance]]
- [[#Building the multiblock]]
- [[#Heat sources in Project Infinity]]
- [[#What does not work in this pack]]
- [[#Moving and keeping heat]]
- [[#Refining oil]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Blocks | **Refinery Controller** `pneumaticcraft:refinery`; **Refinery Output** `pneumaticcraft:refinery_output` |
| Structure | One controller, with **2–4 Refinery Outputs** stacked on top of or beside it |
| Working temperature | **373 K (100 °C)** minimum for all three oil recipes; hotter = faster |
| Speed | `progress` per tick = clamp((temperature − 373 + 30) ÷ 30, 0, 5) → **1** at 100 °C, **5** at 220 °C — **My inference** from the controller bytecode; one 10 mB step needs 20 progress |
| Input | 10 mB of `forge:crude_oil` per step; the controller's input tank holds 16,000 mB |
| Comparator | Signal strength 15 while it has work (oil to refine and output space), 0 otherwise |
| Heat sources that work in this pack | **Vortex Tube**, **lava**, other **fluids hotter than 373 K**, and waste heat from running PNC machines |
| Heat sources that do not work in this pack | Every static block entry: magma, campfires, fire, torches, Blaze Block, Block of Uranium, etc. |

> [!info] Sourced
> Multiblock, 100 °C start, yields, comparator and setup tips: PneumaticCraft 6.0.23 [`refinery.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/manufacturing/refinery.json). Block names: `assets/pneumaticcraft/lang/en_us.json` (`block.pneumaticcraft.refinery` = "Refinery Controller", `block.pneumaticcraft.refinery_output` = "Refinery Output"). 373 K minimum: the three recipe files are `data/pneumaticcraft/recipes/refinery/oil_2.json`, `oil_3.json` and `oil_4.json`, each with `"min_temp": 373`. Input tank 16,000 mB and comparator: [`RefineryControllerBlockEntity.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/RefineryControllerBlockEntity.java) (constructor `RefineryInputTank(16000)`; comparator logic). Read from the local `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar`.

> [!info] My inference — speed arithmetic
> The controller's tick code computes `clamp((temperatureInt - minTemp + 30) / 30, 0, 5)` and adds that much to `workTimer` each tick; every 20 work it runs one recipe step (10 mB oil) and drains `progress` heat from its exchanger. At 373 K that is 1 per tick (20 ticks = 1 s per 10 mB); at 403 K, 2; 433 K, 3; 463 K, 4; 493 K (220 °C) or above, 5 per tick (4 ticks per 10 mB). Computed from `RefineryControllerBlockEntity.tickServer` bytecode in the installed jar.

## Building the multiblock

1. Place a **Refinery Controller**.
2. Stack **2–4 Refinery Outputs** on top of the controller or beside it. The controller finds the outputs and forms the multiblock; adding an output later lets it rearrange existing liquids into the right output (lightest fuel at the top, heaviest at the bottom).
3. Pipe oil into the controller and connect pressure if you are using a Vortex Tube.
4. Keep the fuel types matching the output count — the output count selects the recipe:

| Outputs | Products per 10 mB oil |
|---:|---|
| 2 | LPG 2 mB + Diesel 4 mB |
| 3 | LPG 2 mB + Kerosene 3 mB + Diesel 2 mB |
| 4 | LPG 2 mB + Gasoline 3 mB + Kerosene 3 mB + Diesel 2 mB |

All three recipes take 10 mB of `forge:crude_oil`; the products are used in the Liquid Compressor as fuel, LPG makes Plastic (Thermopneumatic Processing Plant) and Diesel makes Lubricant.

> [!info] Sourced
> Recipe inputs, outputs and `min_temp`: `data/pneumaticcraft/recipes/refinery/oil_2.json`, `oil_3.json`, `oil_4.json` in the installed jar. Output-count yields, top/bottom ordering and product uses: Patchouli [`refinery.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/manufacturing/refinery.json). Output discovery and rearrangement: `RefineryControllerBlockEntity.findAdjacentOutput` / `redistributeFluids`.

## Heat sources in Project Infinity

In stock PneumaticCraft the Refinery is heated by any "static heat source" block (magma, campfire, fire, torch, blaze block, uranium block…) or by a "dynamic heat source" (Vortex Tube, a hot machine). **In Project Infinity only the dynamic and fluid routes survive**, because KubeJS removes all block heat-property recipes (see [[#What does not work in this pack]]).

| Heat source | Type | How to use it |
|---|---|---|
| **Vortex Tube** (`pneumaticcraft:vortex_tube`) | Dynamic PNC heat | Put its **hot end** against the controller or any Refinery Output and supply pressurized air. Recommended. |
| **Lava** | Hot fluid block | Place lava directly next to the controller or any Refinery Output. Its heat is drained and it cools to Obsidian. |
| **Other hot fluids** | Hot fluid block | Any fluid whose Forge fluid-type temperature is above 373 K, placed next to the multiblock. |
| **Running PNC machines** | Dynamic PNC heat | Advanced Air Compressor, Advanced Liquid Compressor, Flux Compressor, Solar Compressor, and exothermic Thermopneumatic Processing Plant recipes heat their own heat exchanger; sit one next to a refinery block to share it. |
| **Heat Pipe**, **Block of Compressed Iron** | Heat conductors (not sources) | Carry heat from a source to the Refinery. |

### Vortex Tube

- A Vortex Tube splits pressurized air into a **hot side** and a **cold side**. When placed or rotated, the **hot end faces you**; each end has a red or blue band (red = hot).
- It uses air at `pressure × 10` mL per tick and adds `pressure` heat to the hot side and removes it from the cold side. More pressure = bigger temperature difference and faster air use — **My inference** from `VortexTubeBlockEntity.tickServer` bytecode; the guide says "Pressurized air is required … Higher pressure leads to greater temperature differentials, but air will also be used at a greater rate".
- The two sides are thermally connected, so put a **Heat Sink** on the unused cold end to vent the cold; a Heat Sink only works on the block it is directly attached to. An Air Grate Module boosts Heat Sink cooling (active cooling).
- Heat pipes or a Block of Compressed Iron can carry the hot side's heat to the multiblock if you do not want the tube touching it.

### Lava and other hot fluids

- PNC still generates a default heat property for every fluid in the game, from the fluid's `FluidType` temperature (`addDefaultFluidEntries = true`), because that path does not use `heat_properties` recipes. In Project Infinity `config/pneumaticcraft-common.toml` keeps `addDefaultFluidEntries = true`.
- Forge's lava fluid type is **1300 K**, so lava is more than hot enough. The guide's static-source list says **Lava (cools to Obsidian)**; heat extraction is tracked per block, so breaking and replacing the block does not reset its heat.
- Any other fluid with a fluid-type temperature above 373 K behaves the same way; cold fluids (ice, snow, Powah Dry Ice) are coolants, not heaters.
- Heat loss: the Refinery has many exposed faces. Cover every unused face with any non-conducting block — full blocks, **slabs** or **trapdoors** all work — or with **Thermal Lagging**, which the guide especially recommends.

### Waste heat from machines

- PNC's **Advanced Air Compressor**, **Advanced Liquid Compressor**, **Flux Compressor** and **Solar Compressor** all have heat exchangers and add heat to them as they run; the **Thermopneumatic Processing Plant** adds heat for `exothermic` recipes (for example yeast/ethanol recipes). They can be used as dynamic heat sources by adjacency, but they are mainly machines that need cooling — do not rely on them as the Refinery's main heat source.
- **Mekanism heat integration is off** in this pack: `config/pneumaticcraft-common.toml` sets `mek_thermal_conversion_efficiency = 0` (`mek_thermal_resistance_factor = 2.147555555555E12`), so Mekanism heaters cannot heat a PNC machine.

> [!info] Sourced
> Vortex Tube description, hot end facing the player, pressure behaviour and Heat Sink recommendation: Patchouli [`vortex_tube.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/machines/vortex_tube.json). Vortex Tube heat/air code: [`VortexTubeBlockEntity.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/VortexTubeBlockEntity.java). Fluid default entries and fluid-type temperature: [`BlockHeatProperties.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/heat/BlockHeatProperties.java) (`registerDefaultFluidValues`, `buildDefaultFluidEntry`). Lava temperature 1300 K: Forge `net/minecraftforge/common/ForgeMod` `LAVA_TYPE` (`FluidType.Properties.temperature(1300)`), read from the local Forge 1.20.1-47.4.29 universal jar. Lava, static sources, insulation and Heat Sink text: Patchouli [`heat_sources.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/base_concepts/heat_sources.json), [`refinery.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/manufacturing/refinery.json), [`heat_sink.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/machines/heat_sink.json). Config values: instance `config/pneumaticcraft-common.toml` lines 254, 251 and 309. Machine heat: `AdvancedAirCompressorBlockEntity`, `AdvancedLiquidCompressorBlockEntity`, `FluxCompressorBlockEntity`, `SolarCompressorBlockEntity`, `ThermopneumaticProcessingPlantBlockEntity` (`addHeat` calls) in the installed jar.

### Where the heat has to touch

- The **controller** is the block that checks its own heat-exchanger temperature against the recipe minimum. Every Refinery Output also has a heat exchanger; when blocks are placed or a neighbour changes, PNC's hull-heat setup connects adjacent heat-capable blocks (`IHeatExchangingTE.initializeHullHeatExchangers` → `HeatExchangerLogicTicking.initializeAsHull` → `HeatExchangerManager.getLogic`), so the outputs pass heat to the controller. A source touching **any block of the Refinery** therefore reaches the controller.
- Heat sources connect through the normal heat system: a block entity with the PNC heat capability (Vortex Tube, machine, Heat Pipe, Compressed Iron Block) or a static fluid entry (lava). A static block entry would work by the same route, but none is left in this pack.

> [!info] Sourced
> Both refinery blocks implement `IHeatExchangingTE` with their own `makeHeatExchangerLogic()` exchanger; the controller tests `operatingTemp.inRange(heatExchanger.getTemperature())`. Hull connection code: [`HeatExchangerLogicTicking.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/heat/HeatExchangerLogicTicking.java) `initializeAsHull`; neighbour re-init in `AbstractPneumaticCraftBlockEntity.onNeighborBlockUpdate`; lookup of adjacent capability or static entry in [`HeatExchangerManager.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/heat/HeatExchangerManager.java). Read from the installed jar.

## What does not work in this pack

Project Infinity's KubeJS recipe script **removes the `pneumaticcraft:heat_properties` recipe type**:

- `kubejs/server_scripts/recipe_change/remove_recipes.js` puts `'pneumaticcraft:heat_properties'` in `removeRecipebyType` (line 700) and applies it with `removeRecipebyType.forEach((item) => event.remove({ type: item }))` (line 717).
- That is the recipe type PneumaticCraft uses for **block** heat properties: `BlockHeatProperties.populateCustomHeatEntries` fills its table from `ModRecipeTypes.BLOCK_HEAT_PROPERTIES`, and both the recipe type and serializer are registered as `pneumaticcraft:heat_properties`.
- The mod jar ships **33** such JSON recipes under `data/pneumaticcraft/recipes/block_heat_properties/`. The ones whose blocks exist in this pack are: `minecraft:magma_block` (1300 K), `minecraft:campfire` / `soul_campfire` (1700 K, lit), `minecraft:fire` (1700 K), `minecraft:torch` / `wall_torch` (1700 K), `minecraft:ice` / `packed_ice` / `blue_ice` and `snow` / `snow_block` (cold), `botania:blaze_block` (773 K), `mekanism:block_uranium` (438 K) and `powah:dry_ice` (173 K, cold). The other entries belong to mods not installed (BetterEnd, BYG, Create Blaze Burners, Decorative Blocks, Immersive Engineering, Natura, Occultism, Quark, Valhelsia Structures).
- With the recipes gone, **no block acts as a heat source**: magma, campfire, fire, torches, Botania's Blaze Block and Mekanism's Block of Uranium will all sit cold next to a Refinery. The JEI heat-properties list is gone with them. The guidebook's "place hot fluids (Lava…) or blocks (Magma…) next to any Refinery blocks" line only holds for the fluid half in this pack.
- Jars/Log evidence that the removal runs: `logs/kubejs/server.log` says `Loaded script server_scripts:recipe_change/remove_recipes.js`, `Loaded 301/301 KubeJS server scripts … 0 errors`, and the recipe event reports `removed 3996 recipes`.

> [!info] Sourced
> Removal script: `kubejs/server_scripts/recipe_change/remove_recipes.js` lines 690–717 (the list starts at 690; `'pneumaticcraft:heat_properties'` at 700; `event.remove({ type: item })` at 717). Recipe type and serializer names: `ModRecipeTypes` (`heat_properties`, `BLOCK_HEAT_PROPERTIES`) and `ModRecipeSerializers` (`heat_properties`), plus the 33 JSON files in the installed jar. PNC's block heat table loading: [`BlockHeatProperties.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/heat/BlockHeatProperties.java) `populateCustomHeatEntries` / `getCustomHeatEntry`. The guidebook's magma/lava line: Patchouli [`refinery.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/manufacturing/refinery.json). Log: local `logs/kubejs/server.log`.

> [!info] My inference — why lava still works
> The KubeJS removal deletes the `heat_properties` recipes, not the fluid defaults. `BlockHeatProperties.populateCustomHeatEntries` runs the recipe table load and then always calls `registerDefaultFluidValues`, which builds an entry for every fluid block from that fluid's `FluidType` temperature (gated only by the `addDefaultFluidEntries` config, which is `true` here). So lava and other hot fluids keep working while every block entry is gone.

## Moving and keeping heat

- **Heat Pipe** (`pneumaticcraft:heat_pipe`): an insulated compressed-iron core that transmits heat between blocks with **no thermal connection to adjacent air or fluid blocks** (`heatExchangerBlockFilter = NO_AIR_OR_LIQUIDS`). It has a heat exchanger, can be camouflaged, and can have Heat Sinks attached. Use it to run heat from a Vortex Tube or lava to the Refinery without heating the room.
- **Block of Compressed Iron** (`pneumaticcraft:compressed_iron_block`): also has a heat-exchanger block entity and is the guide's cheaper, bulkier alternative to Heat Pipes; the guide calls it a very low thermal-resistance block.
- **Insulation:** the Refinery loses heat to air through exposed faces; cover all unused faces with any non-conducting block (full blocks, slabs or trapdoors) or **Thermal Lagging**. The guide strongly recommends covering the multiblock to keep efficiency.
- **Heat Sink** (`pneumaticcraft:heat_sink`): removes heat (or cold) from the block it is directly attached to; a Heat Sink hotter than 60 °C or colder than −60 °C hurts when touched. Use it on the Vortex Tube's cold end or on waste-heat machines, not on the Refinery itself.

> [!info] Sourced
> Heat Pipe text and NO_AIR_OR_LIQUIDS filter: Patchouli [`heat_pipe.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/machines/heat_pipe.json) and `HeatPipeBlockEntity` bytecode; heat sink text and 60 °C damage: [`heat_sink.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/machines/heat_sink.json); compressed iron block conductor: `CompressedIronBlockBlockEntity` (has `IHeatExchangingTE` and a `makeHeatExchangerLogic()` exchanger) and [`heat_sources.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/base_concepts/heat_sources.json) / [`heat.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/base_concepts/heat.json); insulation: [`refinery.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/manufacturing/refinery.json).

## Refining oil

- All three oil recipes take 10 mB `forge:crude_oil` per step and require **373 K (100 °C)** minimum.
- The controller needs a valid refinery recipe (matching the current output count), redstone permission, at least 10 mB of oil in its input tank, and heat within the recipe range.
- The controller consumes `progress` heat from its heat exchanger each working tick, so the heat source has to keep supplying heat; if temperature drops below 373 K, refining stops.
- A Comparator outputs 15 when the Refinery has work and 0 otherwise; the guide suggests using it to switch off the air supply to the Vortex Tube when idle.
- Produced liquids: LPG is used for Plastic, Diesel for Lubricant (both in the Thermopneumatic Processing Plant); all products are fuels for the Liquid Compressor.

> [!info] Sourced
> Recipe values and `min_temp`: `data/pneumaticcraft/recipes/refinery/oil_2.json`, `oil_3.json`, `oil_4.json`. Refining condition, heat drain and comparator: `RefineryControllerBlockEntity.tickServer` bytecode; product uses, comparator tip and setup tips: Patchouli [`refinery.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/manufacturing/refinery.json).

## Sources

| Source | Supports |
|---|---|
| [PneumaticCraft: Repressurized `1.20.1` branch, commit `2639a983eb9e3352517aed6dc03994a50e84883f`](https://github.com/TeamPneumatic/pnc-repressurized/tree/2639a983eb9e3352517aed6dc03994a50e84883f) | Refinery, output and Vortex Tube code; block heat-properties loading; fluid defaults; hull heat connections; Patchouli guide pages |
| Installed `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar` | `data/pneumaticcraft/recipes/refinery/oil_2.json`, `oil_3.json`, `oil_4.json`; the 33 `data/pneumaticcraft/recipes/block_heat_properties/**/*.json` files; `assets/pneumaticcraft/patchouli_books/book/en_us/entries/{base_concepts/heat_sources,base_concepts/heat,manufacturing/refinery,machines/vortex_tube,machines/heat_pipe,machines/heat_sink}.json`; `assets/pneumaticcraft/lang/en_us.json`; classes `RefineryControllerBlockEntity`, `RefineryOutputBlockEntity`, `BlockHeatProperties`, `HeatExchangerManager`, `HeatExchangerLogicTicking`, `IHeatExchangingTE`, `AbstractPneumaticCraftBlockEntity`, `HeatPipeBlockEntity`, `CompressedIronBlockBlockEntity`, `VortexTubeBlockEntity`, `AdvancedAirCompressorBlockEntity`, `AdvancedLiquidCompressorBlockEntity`, `FluxCompressorBlockEntity`, `SolarCompressorBlockEntity`, `ThermopneumaticProcessingPlantBlockEntity`, `ModRecipeTypes`, `ModRecipeSerializers` |
| Pack instance | `kubejs/server_scripts/recipe_change/remove_recipes.js` lines 690–717 (type removal); `config/pneumaticcraft-common.toml` lines 251, 254, 309 (`mek_thermal_resistance_factor`, `mek_thermal_conversion_efficiency`, `addDefaultFluidEntries`); `logs/kubejs/server.log` (script loaded, 0 errors, removed 3996 recipes) |
| Forge `1.20.1-47.4.29` universal jar | `net/minecraftforge/common/ForgeMod` `LAVA_TYPE` temperature 1300 K |

## Related

- [[Pressure Chamber]] — the other PneumaticCraft multiblock
- [[Tips]] — short practical answers
- [[Home]] — back to the compendium index

Back to [[Home]].
