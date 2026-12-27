---
type: mod
title: PneumaticCraft
summary: "PneumaticCraft: Repressurized 6.0.23 overview: pressure and heat, compressors, pressure tubes, the Pneumatic Wrench, machines, upgrades and pneumatic armor."
keywords:
  - pneumaticcraft
  - pneumaticcraft repressurized
  - pnc
  - pressure
  - compressed air
  - air compressor
  - manual compressor
  - pressure tube
  - pneumatic wrench
  - charging station
  - pressure chamber
  - refinery
  - assembly system
  - drones
  - programmer
  - heat
  - upgrades
  - pneumatic armor
  - security station
  - tanks
  - desht
mod: PneumaticCraft: Repressurized
mod_version: 6.0.23+mc1.20.1
mod_id: pneumaticcraft
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-27
tags:
  - mod/pneumaticcraft
  - guide
---

# PneumaticCraft

> [!abstract] In one line
> PneumaticCraft: Repressurized 6.0.23 overview: pressure and heat, compressors, pressure tubes, the Pneumatic Wrench, machines, upgrades and pneumatic armor.

**PneumaticCraft: Repressurized** (`pneumaticcraft`, **6.0.23+mc1.20.1**, by desht and MineMaarten, GPLv3 — *"doing cool stuff with compressed air"*) is the pack's compressed-air tech mod. Compressors make **air** (measured in mL), **pressure** is air divided by volume, **Pressure Tubes** carry it, machines use a minimum pressure to run and consume air, and **heat** drives the Refinery and cools the high-end machines. This page is the folder's overview of the pressure system, the hand controls (the **Pneumatic Wrench** and **Charging Station**), compressors, tubes, machines and automation; the two multiblocks this vault documents in detail are on [[Pressure Chamber]] and [[Refinery]].

## On this page

- [[#At a glance]]
- [[#How pressure works]]
- [[#Hand controls: wrench, charging station and upgrades]]
- [[#Compressors]]
- [[#Pressure tubes and modules]]
- [[#Machines and manufacturing]]
- [[#Drones and the Programmer]]
- [[#Pneumatic armor and tools]]
- [[#Heat]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Mod | PneumaticCraft: Repressurized **6.0.23+mc1.20.1** (`pneumaticcraft`), by desht and MineMaarten, GPLv3 |
| Power | **Compressed air** in mL; pressure in **bar** = (air ÷ volume) − 1 |
| Pressure tiers | **Tier 1**: 5 bar; **Tier 1.5 (Reinforced)**: 10 bar; **Tier 2 (Advanced)**: 20 bar |
| Tubes | Pressure Tube — 1,000 mL, 5 bar; Reinforced — 1,000 mL, 10 bar; Advanced — 4,000 mL, 20 bar |
| Hand tools | **Pneumatic Wrench** (charge first), **GPS Tool**, **Air Canister**, **Jackhammer**, **Minigun**, **Vortex Cannon**, **Manometer**, **Memory Stick** |
| First steps | Blow up Iron and Stone to make **Compressed Iron**; Pressure Tubes; Reinforced Stone; Pressure Chamber |
| Detailed multiblocks | [[Pressure Chamber]] · [[Refinery]] |
| Armor | Pneumatic Armor (4 pieces) — upgrades in a Charging Station; see [[Armor and weapon upgrades#PneumaticCraft: Repressurized]] |
| Quest chapter | **PneumaticCraft** in the Production group (`pneumatic_craft.snbt`, `order_index: 14`) |

> [!info] Sourced — identity and guide
> `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar`: `META-INF/mods.toml` (`modId="pneumaticcraft"`, `version="6.0.23+mc1.20.1"`, `displayName="PneumaticCraft: Repressurized"`, `authors="desht, MineMaarten"`, GPLv3); `assets/pneumaticcraft/lang/en_us.json` (`block.pneumaticcraft.*`, `item.pneumaticcraft.*`, `gui.tooltip.*`); Patchouli guide `assets/pneumaticcraft/patchouli_books/book/en_us/` (`entries/base_concepts/{getting_started,pressure,pressure_tiers,gui,upgrades,heat}.json`, `entries/tubes/pressure_tubes.json`). Quest chapter: local instance `config/ftbquests/quests/chapters/pneumatic_craft.snbt` (`filename: "pneumatic_craft"`, `order_index: 14`).

## How pressure works

The mod's own base-concept guide gives the rule:

> `P = (A / V) - 1` — where `V` is the **volume** in mL and `A` is the **air** in the machine. A machine with 5,000 mL volume storing 20,000 mL air has a pressure of 3 bar.

- **Air moves from high pressure to low pressure.** Unconnected tubes or machines leak air audibly (hissing) and visibly (particles).
- **Machines need pressure to work but consume air, not pressure.** A machine with a minimum pressure starts once the pressure is high enough; every operation removes air.
- **Volume Upgrades** raise a machine's volume, so the pressure drops more slowly for the same air use.
- **Over-pressure explodes** — the red area on a machine's pressure gauge shows the danger range; the exact explosion point is not predictable. **Tiers:** Tier 1 machines resist 5 bar, Tier 1.5 (Reinforced) 10 bar, Tier 2 (Advanced) 20 bar. Negative pressure is a vacuum (down to −1 bar).

> [!info] Sourced — pressure
> `entries/base_concepts/pressure.json` ("Compressed air is the power system… P = (A / V) - 1"; "operations that a machine carries out consume air, not pressure"; "Pressure applies force on the inner walls… explosions"), `entries/base_concepts/pressure_tiers.json` ("Tier one … 5 bar. Tier one-point-five … 10 bar. Tier two … 20 bar"; gauge pressure, 0 bar = unpressurized, −1 bar = vacuum), `entries/base_concepts/upgrades.json` (Volume Upgrade). Read from the local 0.0.53.3 `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar`.

## Hand controls: wrench, charging station and upgrades

**Pneumatic Wrench** (`pneumaticcraft:pneumatic_wrench`) — the mod's wrench item; it **must be pressurized in a Charging Station** before use:

| Action | Result |
|---|---|
| Right-click a vanilla or modded block | Rotate it |
| Sneak + right-click a machine | Pick the machine up as an item, keeping its stored upgrades and air |
| Right-click a Drone | Dismantle it, dropping it as an item |
| Right-click a Pressure Tube | Close/re-open a tube section to isolate it from the rest of the line (also opens the tube's side connections) |

**Charging Station** (`pneumaticcraft:charging_station`) — put a pneumatic item in it and it equalises pressure with the station, charging or discharging the item. Most charged items cap at **10 bar** (they do not explode). With a **Dispenser Upgrade** it becomes a **Charge Pad**: it charges items on the ground above it, players standing on it, and drones directly above it. For tools and armor it is also the **upgrade station**: put the item in the Charging Station, click the **up-arrow** above its slot to open the upgrade GUI, and insert upgrades there — the GUI's side tab documents every upgrade that item accepts.

**Machine GUIs** share side tabs: **Redstone behaviour**, **Information**, **Upgrades**, **Pressure Status** (pressure and volume) and **Problems** (what is wrong when it is not working).

**Upgrades** are craftable items inserted into a machine's GUI or into a tool/armor in a Charging Station. The mod's list includes Volume, Dispenser, Inventory, Item Life, Entity Tracker, Block Tracker, Speed, Search, Coordinate Tracker, Range, Security, Magnet, Charging, Armor, Jet Boots (Tier I–V), Jumping (Tier I–IV), Night Vision, Scuba, Flippers, Standby, Minigun, Air Conditioning, Radiation Shielding, Gilded, Ender Visor, Stomp and Chunkloader upgrades. In this pack's `config/pneumaticcraft-common.toml` a **Speed Upgrade** multiplies speed by **1.5** per upgrade and air/fuel use by **1.65** per upgrade (`speed_upgrade_speed_multiplier = 1.5`, `speed_upgrade_usage_multiplier = 1.649999976158142`).

> [!info] Sourced — hand controls
> `entries/tools/pneumatic_wrench.json` (rotate, pick up with upgrades/air kept, dismantle drones, close/re-open Pressure Tubes, "must be pressurized in a Charging Station before use"); `entries/machines/charging_station.json` (pressure equalisation, 10 bar item cap, Charge Pad with Dispenser Upgrade, up-arrow upgrade GUI); `entries/base_concepts/gui.json` (side tabs); `entries/base_concepts/upgrades.json` (the upgrade list); `config/pneumaticcraft-common.toml` (Speed Upgrade multipliers).

## Compressors

Every compressor turns something into compressed air. From the mod's block tooltips and guide:

| Compressor | Input | What it does |
|---|---|---|
| **Manual Compressor** (`pneumaticcraft:manual_compressor`) | Player's right-click and hunger | Hold right-click to pump air in; **1,000 mL** air per pump cycle and **0.1** hunger per cycle step in this pack (`manual_compressor_air_per_cycle = 1000`, `manual_compressor_hunger_drain_per_cycle_step = 0.1`) |
| **Air Compressor** (`pneumaticcraft:air_compressor`) | Any solid furnace fuel | Base **10 mL air/tick**; **will not accept lava buckets** or any liquid-fuel bucket — use the Liquid Compressor |
| **Advanced Air Compressor** (`pneumaticcraft:advanced_air_compressor`) | Solid fuel | Tier-two version of the Air Compressor |
| **Liquid Compressor** (`pneumaticcraft:liquid_compressor`) | Fluid fuels (see its **Available Fuels** tab) | Generates compressed air from fluid fuel |
| **Advanced Liquid Compressor** (`pneumaticcraft:advanced_liquid_compressor`) | Fluid fuels | Much faster (50 mL/tick) but **produces heat**; higher heat lowers efficiency |
| **Flux Compressor** (`pneumaticcraft:flux_compressor`) | **FE** | **40 FE/t** base, **100,000 FE** buffer, accepts FE at double its use rate; **must be cooled** or its efficiency drops to zero (`flux_compressor_efficiency = 40` in this pack) |
| **Solar Compressor** (`pneumaticcraft:solar_compressor`) | Sunlight | More efficient the hotter it is, but accumulated heat shuts it down |
| **Thermal Compressor** (`pneumaticcraft:thermal_compressor`) | A temperature difference (hot block on one side, cold on the other) | Converts the difference into compressed air |
| **Electrostatic Compressor** (`pneumaticcraft:electrostatic_compressor`) | Lightning | Generates a lot of air from lightning strikes |
| **Electric Compressor** (`pneumaticcraft:electric_compressor`) | IC2 EU | Converts EU into compressed air (only useful when an EU mod is present) |
| **Creative Compressor** (`pneumaticcraft:creative_compressor`) | Creative only | Generates any pressure |

**Making the first one:** the getting-started guide says to throw **Iron** on the ground and blow it up to get **Compressed Iron**, make **Pressure Tubes** and **Reinforced Stone**, then build a **Pressure Chamber** — the explosion crafting is the mod's own first step.

> [!info] Sourced — compressors
> `assets/pneumaticcraft/lang/en_us.json` `gui.tooltip.block.pneumaticcraft.*` strings (each compressor above); `entries/compressors/{air_compressor,advanced_air_compressor,liquid_compressor,advanced_liquid_compressor,flux_compressor,solar_compressor,thermal_compressor,electrostatic_compressor,electric_compressor,creative_compressor}.json`, `entries/compressors/maunal_compressor.json` (the file name is misspelled in the jar); `entries/base_concepts/getting_started.json`; `config/pneumaticcraft-common.toml` (`manual_compressor_air_per_cycle = 1000`, `manual_compressor_hunger_drain_per_cycle_step = 0.1`, `flux_compressor_efficiency = 40`, `electric_compressor_efficiency = 40`).

## Pressure tubes and modules

**Pressure Tubes** are the pipes of the air system. Three tiers:

| Tier | Block | Capacity | Max safe pressure |
|---|---|---|---|
| 1 | `pneumaticcraft:pressure_tube` | 1,000 mL | 5 bar |
| 1.5 (Reinforced) | `pneumaticcraft:reinforced_pressure_tube` | 1,000 mL | 10 bar |
| 2 (Advanced) | `pneumaticcraft:advanced_pressure_tube` | 4,000 mL | 20 bar |

- **Open/close sides:** right-click a tube with the **Pneumatic Wrench** to toggle that section open or shut. **Unconnected tubes leak air.**
- **Tube Modules** attach to tubes: **Air Grate Module** (range = 4.0 × pressure, or −16 × pressure in vacuum; repels or attracts entities), **Charging Module**, **Flow Detector Module**, **Logistics Module**, **Module Expansion Card**, **Pressure Gauge Module**, **Redstone Module**, **Regulator Module**, **Safety Module**, **Thermostat Module** and **Vacuum Module**.
- **Tube Junction** (`pneumaticcraft:tube_junction`) lets two tube lines of any tier cross **without connecting**; rotate it with a wrench.
- **Camouflage Applicator** hides tubes and other blocks with any block's appearance.

> [!info] Sourced — tubes
> `entries/tubes/pressure_tubes.json` (tiers, capacities, pressures, wrench side toggling, leaking, modules, camouflage); `entries/tubes/{tube_junction,air_grate_module,charging_module,flow_detector_module,logistics_module,module_expansion_card,pressure_gauge_module,redstone_module,regulator_module,safety_module,thermostat_module,vacuum_module}.json`; `assets/pneumaticcraft/lang/en_us.json` (`gui.tooltip.item.pneumaticcraft.air_grate_module` formula; `gui.tooltip.block.pneumaticcraft.{pressure_tube,reinforced_pressure_tube,advanced_pressure_tube,tube_junction}` "Max Safe Pressure: …").

## Machines and manufacturing

| Machine / block | Controls and operation |
|---|---|
| **Pressure Chamber** | Hollow 3×3×3 / 4×4×4 / 5×5×5 cube of wall, glass, valve and interface blocks; stores air and compressor-crafts materials. Full guide: [[Pressure Chamber]] |
| **Refinery** | Multiblock that refines oil into LPG/Diesel/Kerosene/Gasoline with heat (373 K minimum in this pack). Full guide: [[Refinery]] |
| **Thermopneumatic Processing Plant** | Processes liquids into other liquids — e.g. LPG + Coal → Liquid Plastic; needs pressure |
| **Fluid Mixer** | Uses pressure to mix two fluids into a fluid and/or item output; more pressure speeds it up and uses more air |
| **Assembly System** | Assembly Controller + Assembly IO Unit (import, blue / export, orange) + Assembly Platform + Assembly Drill + Assembly Laser; machines must be horizontally adjacent (IO Units excepted); **only the Controller needs air**. Put an **Assembly Program** in the Controller and items in the input inventory |
| **UV Light Box** + **Etching Tank** | Expose Empty PCBs in the UV Light Box, then put them in an Etching Tank with **Etching Acid** (heating above 50 °C speeds it up) to get Empty PCBs / Failed PCBs |
| **Air Cannon** | Sends items flying to a target set with a **GPS Tool** |
| **Vacuum Pump** / **Vacuum Trap** | Vacuum Pump reaches vacuum from 2 bar at its `+` tube; Vacuum Trap absorbs nearby entities using negative pressure and a Spawner Core (needs Memory Essence in its tank) |
| **Gas Lift** + **Drill Pipe** | Pressure pump that lifts fluids from below using Drill Pipes |
| **Elevator Base** + **Elevator Frame** + **Elevator Caller** | Pneumatic elevator; stack frames on a base and place Callers beside frames |
| **Tanks** | Small 32,000 mB, Medium 64,000 mB, Large 128,000 mB, Huge 512,000 mB; connect tanks above/below with a wrench |
| **Reinforced Chest** / **Smart Chest** | Blastproof chests that keep their contents when broken; the Smart Chest has per-slot filters and per-side push/pull |
| **Omnidirectional Hopper** / **Liquid Hopper** | Hoppers that transfer from/to any side (a Dispenser Upgrade lets them dispense into the world) |
| **Security Station** | Protects an area: untrusted players cannot open GUIs or place/break blocks. Needs a network of Network Components (one Diagnostic Subroutine, one Network IO Port, one Network Registry, connected with Network Nodes), accepts Range/Security/Entity Tracker upgrades and has a Shared Users tab |
| **Universal Sensor** | Sensor configured by upgrades and its GUI; monitors block/entity/world conditions and emits redstone |
| **Pneumatic Dynamo** / **Pneumatic Generator** | Converts compressed air to **FE** (40% base efficiency, 100 mL air per 100 FE) or IC2 EU |
| **Sentry Turret** / **Pressurized Spawner** / **Spawner Extractor** / **Empty Spawner** | Turret fires at living entities within 16 blocks with Gun Ammo; Pressurized Spawner spawns mobs using pressure and a Spawner Core (ignores light); Spawner Extractor pulls Spawner Cores from vanilla spawners |
| **Kerosene Lamp**, **Pneumatic Door**, **Aphorism Tile**, **Display Table**, **Display Shelf**, **Tag Workbench**, **Drone Interface**, **Programmable Controller**, **Crop Support**, **Heat Frame**, **Transfer Gadget** | Lamps and decoration, doors, programmable signs, item displays, tag filters, drone control and misc automation |

> [!info] Sourced — machines
> `assets/pneumaticcraft/lang/en_us.json` `gui.tooltip.block.pneumaticcraft.*` for every block above (quoted); `entries/manufacturing/{assembly_system,thermopneumatic_processing_plant,fluid_mixer,etching_tank,etching_acid,uv_light_box,assembly_programs}.json`; `entries/machines/{air_cannon,vacuum_pump,gas_lift,elevators,tanks,reinforced_chest,smart_chest,omnidirectional_hopper,liquid_hopper,security_station,universal_sensor,pneumatic_dynamo,pneumatic_door,sentry_turret,display_table,display_shelf,tag_workbench,vacuum_trap}.json`; `entries/spawning/{pressurized_spawner,spawner_extractor,vacuum_trap}.json`; `entries/semiblocks/{crop_support,heat_frame,transfer_gadget}.json`.

## Drones and the Programmer

- **Programmer** (`pneumaticcraft:programmer`) — programs **Drones** with a visual puzzle-piece system; it needs **no pressure**. Right-click to open the programming GUI: drag widgets from the tray (Space/Tab expands the tray; the mouse wheel zooms) and snap them together into a program, then program a Drone by placing it in the gear slot.
- **Programmed Drone / Network API** goes into a **Programmable Controller** — a machine that runs a drone program without a drone.
- **Standard drones:** Drone (basic), Collector Drone, Guard Drone, Harvesting Drone and Logistics Drone; **Amadron Tablet** orders items and fluids paid for with resources, delivered by Amadron drones.
- **Drone Interface** lets ComputerCraft/OpenComputers control drones.

> [!info] Sourced — drones
> `entries/programming/programmer.json` (no pressure, puzzle pieces, zoom, tray), `entries/programming/programmable_controller.json`, `entries/tools/{drone,collector_drone,guard_drone,harvesting_drone,amadron_tablet}.json`, `entries/machines/drone_interface.json`; `assets/pneumaticcraft/lang/en_us.json` (`gui.tooltip.item.pneumaticcraft.amadron_tablet`, `gui.tooltip.block.pneumaticcraft.{programmer,programmable_controller,drone_interface}`).

## Pneumatic armor and tools

- **Pneumatic Armor** — helmet, chestplate, leggings and boots. Put each piece in a **Charging Station** to pressurise it and install upgrades. The armor boots up for a few seconds when equipped; a keybind opens its configuration GUI (`pneumaticcraft.armor.options`) to toggle upgrades and adjust the HUD. It is recolourable, repaired in an anvil with Compressed Iron Ingots, self-repairs with Item Life Upgrades and takes Mending. Two Armor Upgrades per piece match diamond armour; the maximum is four. Full gear detail: [[Armor and weapon upgrades#PneumaticCraft: Repressurized]].
- **Compressed Iron armor** — the unupgraded starter set (`compressed_iron_{helmet,chestplate,leggings,boots}`).
- **Tools:** **Jackhammer** (pneumatic pick/drill with drill bits — iron, compressed iron, diamond, netherite), **Minigun** (with its ammo types), **Vortex Cannon**, **GPS Tool** / **GPS Area Tool** (save coordinates; used to set targets for the Air Cannon and programs), **Air Canister** (charge/discharge in a Charging Station), **Manometer** (reads pressure), **Memory Stick** (copies settings), **Bandage** (right-click and hold 2 s; restores 3 hearts, 8 s cooldown in this pack: `bandage_cooldown = 160`, `bandage_use_time = 40`, `bandage_health_restored = 6.0`), **Sentry Turret ammo** and **Micromissiles**.

> [!info] Sourced — armor and tools
> `entries/armor/{overview,compressed_iron_armor,pneumatic_helmet,pneumatic_chestplate,pneumatic_leggings,pneumatic_boots}.json`; `entries/tools/{jackhammer,minigun,minigun_ammo,vortex_cannon,gps_tool,gps_area_tool,manometer,memory_stick,remote,seismic_sensor}.json`; `config/pneumaticcraft-common.toml` (`bandage_cooldown = 160`, `bandage_use_time = 40`, `bandage_health_restored = 6.0`); [[Armor and weapon upgrades#PneumaticCraft: Repressurized]].

## Heat

Heat spreads from hotter to colder blocks through adjacent heat-capable blocks; the rate depends on the temperature gap and each block's **thermal resistance** and **thermal capacity**. Exposed faces lose heat to air — **cover them** with any non-conducting block (slabs and trapdoors work) or use **Thermal Lagging**. **Heat Pipes** move heat without losing any to the air; **Compressed Iron Blocks** are excellent conductors; **Heat Sinks** disperse heat into the air. Heat matters for the Refinery (needs ≥ 373 K), the Flux Compressor, the Advanced Liquid Compressor, the Solar Compressor and the Thermopneumatic Processing Plant.

In Project Infinity, the pack **removes every `pneumaticcraft:heat_properties` recipe** (`remove_recipes.js` type removal), so the mod's usual static block heat sources (magma, campfires, torches etc.) do nothing — the working heat sources are a **Vortex Tube** and **hot fluids such as lava**; the full analysis is on [[Refinery#Heat sources in Project Infinity]].

> [!info] Sourced — heat
> `entries/base_concepts/heat.json` and `entries/base_concepts/heat_sources.json`; `entries/machines/{heat_pipe,heat_sink,thermal_lagging,vortex_tube}.json`; `assets/pneumaticcraft/lang/en_us.json` (`gui.tooltip.block.pneumaticcraft.{heat_pipe,heat_sink,thermal_lagging,compressed_iron_block}`); pack `kubejs/server_scripts/recipe_change/remove_recipes.js` (`removeRecipebyType` includes `'pneumaticcraft:heat_properties'`).

## Project Infinity notes

- **Heat properties removed:** every `pneumaticcraft:heat_properties` recipe is removed by `remove_recipes.js`; see [[Refinery#Heat sources in Project Infinity]] for what heats a Refinery instead.
- **Pack-added recipes:** `kubejs/server_scripts/mods_recipes/pneumaticcraft/` holds `add_pressure_chamber.js`, `add_fluid_mixer.js`, `add_thermo_plant.js` and `add_assembly_laser.js`. `add_pressure_chamber.js` adds the pack's Pressure Chamber recipes, including the **Advanced Crafting Table** recipe.
- **Tags:** `kubejs/server_scripts/tags.js` adds `pneumaticcraft:plastic` to `#forge:plastic`; `kubejs_materials.js` adds a compressed-iron block round-trip (9 blocks ↔ …) and a recipe using `pneumaticcraft:plastic`.
- **Config:** the local 0.0.53.3 instance's `config/pneumaticcraft-common.toml` carries the values quoted above; `config/pneumaticcraft/` holds the armor HUD layout, micromissile defaults, programming-puzzle blacklist and third-party config.
- **Quest chapter:** PneumaticCraft is one of the Production chapters (`pneumatic_craft.snbt`, `order_index: 14`).

> [!info] Sourced — pack
> Local 0.0.53.3 Prism instance: `kubejs/server_scripts/mods_recipes/pneumaticcraft/{add_pressure_chamber,add_fluid_mixer,add_thermo_plant,add_assembly_laser}.js`; `kubejs/server_scripts/tags.js`; `kubejs/server_scripts/kubejs_materials.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js`; `config/pneumaticcraft-common.toml`; `config/pneumaticcraft/`; `config/ftbquests/quests/chapters/pneumatic_craft.snbt`.

## Sources

| Source | Supports |
|---|---|
| `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar` (local 0.0.53.3 Prism instance) | `META-INF/mods.toml`; `assets/pneumaticcraft/lang/en_us.json`; Patchouli guide `assets/pneumaticcraft/patchouli_books/book/en_us/**` (214 entries) |
| `config/pneumaticcraft-common.toml`; `config/pneumaticcraft/` | Config values quoted above; armor HUD layout, micromissile defaults, programming-puzzle blacklist |
| `kubejs/server_scripts/mods_recipes/pneumaticcraft/*.js`; `kubejs/server_scripts/{tags,kubejs_materials}.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js` | Pack-added recipes, tag and heat-property removal |
| [[Pressure Chamber]] · [[Refinery]] | The two multiblocks documented in full |

> [!info] Sourced
> Everything here comes from the local 0.0.53.3 Prism instance's `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar` (its Patchouli guide entries, tooltips and `mods.toml`) and the pack's `kubejs` and `config` files, read 27 Dec 2026. Nothing here was measured in a running world.

## Related

- [[Pressure Chamber]] — the 3×3×3 to 5×5×5 compressed-air multiblock and its recipes
- [[Refinery]] — the oil refinery multiblock and the heat sources that work in this pack
- [[Armor and weapon upgrades#PneumaticCraft: Repressurized]] — Pneumatic Armor and its upgrades
- [[Home]] — the vault index
- [[Vault map]] — folder map and progress

Back to [[Home]].
