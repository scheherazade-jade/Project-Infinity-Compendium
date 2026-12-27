---
type: mod
title: Industrial Foregoing
summary: "Industrial Foregoing 3.5.28 overview: machine frames and addons, the Dissolution Chamber, Laser Bases, transport, agriculture, generators and tools, plus the Extra Upgrades and Souls addons."
keywords:
  - industrial foregoing
  - industrialforegoing
  - if
  - industrial foregoing extra upgrades
  - ifeu
  - industrial foregoing souls
  - soul laser base
  - machine frame
  - addon
  - range addon
  - speed addon
  - efficiency addon
  - processing addon
  - dissolution chamber
  - laser drill
  - ore laser base
  - fluid laser base
  - ether gas
  - potion brewer
  - stasis chamber
  - mob crusher
  - mob imprisonment tool
  - black hole unit
  - conveyor
  - mycelial
  - plastic
mod: Industrial Foregoing
mod_version: 1.20.1-3.5.28
mod_id: industrialforegoing
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-27
tags:
  - mod/industrial-foregoing
  - guide
---

# Industrial Foregoing

> [!abstract] In one line
> Industrial Foregoing 3.5.28 overview: machine frames and addons, the Dissolution Chamber, Laser Bases, transport, agriculture, generators and tools, plus the Extra Upgrades and Souls addons.

**Industrial Foregoing** (`industrialforegoing`, **1.20.1-3.5.28**, by Buuz135) is the pack's broad automation mod. Its machines are built from **Machine Frames** (Pity → Simple → Advanced → Supreme), powered by **FE**, and tuned with **addons** (Range, Speed, Efficiency, Processing). It covers item crafting (Dissolution Chamber), laser drilling (Laser Drill + Ore/Fluid Laser Bases), agriculture and mob farms, transport (conveyors, transporters, Black Hole storage), Mycelial generators and the Infinity tool set. This folder also documents its two addons in the pack: **Industrial Foregoing: Extra Upgrades** (`ifeu`) and **Industrial Foregoing Souls** (`industrialforegoingsouls`, with **IFSoulsDisks**). This page is the folder's overview of the controls and how the blocks work; the detailed notes are [[Big Dissolution Chamber]], [[Ether Gas]], [[Fluid Laser Base]], [[Liquid Sculk Matter]], [[Potion Brewer]], [[Soul Laser Base]] and [[Stasis Chamber]].

## On this page

- [[#At a glance]]
- [[#Getting started and machine basics]]
- [[#Addons and machine controls]]
- [[#Resource production]]
- [[#Agriculture and husbandry]]
- [[#Generators]]
- [[#Transport and storage]]
- [[#Enchanting, tools and misc]]
- [[#Extra Upgrades (ifeu)]]
- [[#Industrial Foregoing Souls]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Mod | **Industrial Foregoing 1.20.1-3.5.28** (`industrialforegoing`, Buuz135) |
| Addons in this folder | **Industrial Foregoing: Extra Upgrades** (`ifeu`, 1.20.1-2.5.000, Y_Xiao233) · **Industrial Foregoing Souls** (`industrialforegoingsouls`, 1.0.4, Buuz135 / Rid; backport by Rerurate_514) · **IFSoulsDisks** (`ifsoulsdisks`, 1.0-SNAPSHOT — AE2 soul cells) |
| Machine frames | **Pity**, **Simple**, **Advanced**, **Supreme** (+ Extra Upgrades' **Ultimate Machine Frame**) |
| In-game guide | **Industrial Foregoing's Manual** (`industrialforegoing:book_manual`) — a Patchouli book with the categories basics, generators, agriculture_husbandry, resource_production, transport, tools, misc |
| Addons | **Range**, **Speed**, **Efficiency**, **Processing** (tiers 1–6 with Extra Upgrades) plus Fortune, Leaf Shearing, Energy Field, Fluid Transfer, Itemstack Transfer and the Machine Settings Copier |
| Registered content | 99 blocks and 52 items in the base jar, plus Extra Upgrades and Souls |
| Quest chapter | **Industrial Foregoing** in the Production group (`industrial_foregoing.snbt`, `order_index: 12`) |
| Detailed vault notes | [[Big Dissolution Chamber]] · [[Ether Gas]] · [[Fluid Laser Base]] · [[Liquid Sculk Matter]] · [[Potion Brewer]] · [[Soul Laser Base]] · [[Stasis Chamber]] |

> [!info] Sourced — identity and contents
> `industrial-foregoing-1.20.1-3.5.28.jar`: `META-INF/mods.toml` (`modId="industrialforegoing"`, `authors="Buuz135"`, `displayName="Industrial Foregoing"`, titanium/jei dependencies); `assets/industrialforegoing/lang/en_us.json` (99 `block.industrialforegoing.*`, 52 `item.industrialforegoing.*`); `assets/industrialforegoing/patchouli_books/industrial_foregoing/en_us/` (73 entries, 7 categories). `ifeu-1.20.1-2.5.000.jar` → `mods.toml` (`modId="ifeu"`, `displayName="Industrial Foregoing: Extra Upgrades"`, `authors="Y_Xiao233"`); `soulplied_energistics_backport_forge_1.20.1-1.20.1-1.0.4.jar` → `modid="industrialforegoingsouls"`, `displayName="Industrial Foregoing Souls"`, `version="1.0.4"`; `ifsoulsdisks-1.0-SNAPSHOT.jar` → `modId = "ifsoulsdisks"`. Quest chapter: local instance `config/ftbquests/quests/chapters/industrial_foregoing.snbt` (`filename: "industrial_foregoing"`, `order_index: 12`).

## Getting started and machine basics

The manual's welcome text gives the opening loop: place a **Fluid Extractor** in front of a log to collect **Latex**, pump the Latex (with water) into a **Latex Processing Unit** to make **Dry Rubber**, smelt Dry Rubber into **Plastic**, then build a **Dissolution Chamber** (and from it the machine frames and addons).

- **Machines need FE.** Each machine has a GUI that shows its energy buffer and progress; the pack's configs (`config/industrialforegoing/machine-*.toml`) set each machine's `maxProgress`, `powerPerOperation` / `powerPerTick` and `maxStoredPower`.
- **Machine Frames:** Pity, Simple, Advanced and Supreme Machine Frames are the four base-jar frames used in the machine recipes; Extra Upgrades adds the **Ultimate Machine Frame**.
- **Dissolution Chamber:** crafts materials from up to **8 items and/or 1 fluid** — all recipes are shapeless, and while a recipe is present the machine **locks its slots** so more items cannot be inserted. The 3×3×3 Extra Upgrades version is on [[Big Dissolution Chamber]].
- **Potion Brewer:** an automatic vanilla brewer — fills empty bottles from its internal water tank (which is not consumed) and brews with power. Full guide: [[Potion Brewer]].
- **Stasis Chamber:** freezes and heals entities in a 3×3×3 box above it. Full guide: [[Stasis Chamber]].

> [!info] Sourced — basics
> `industrial-foregoing-1.20.1-3.5.28.jar`: `assets/industrialforegoing/lang/en_us.json` (`text.industrialforegoing.book.welcome_manual`: "place a Tree Fluid Extractor in front of a log to collect Latex and pump into Latex Processing Unit with water"); Patchouli entries `entries/basics/{dissolution_chamber,latex,latex_processing_unit,plastic}.json`, `entries/resource_production/potion_brewer.json`, `entries/misc/stasis_chamber.json`. Config: local instance `config/industrialforegoing/machine-*.toml`.

## Addons and machine controls

The manual's **Addons** page describes the four core addons and what each tier does:

| Addon | Effect (base jar) | Where it goes |
|---|---|---|
| **Range Addon** | Increases the machine's working area — each tier **+1** range. Not all machines accept range addons (the tooltip shows `* Accepts Range Addon`) | Addon slot in the machine GUI, or sneak-right-click the machine |
| **Speed Addon** | Tier 1 **+1**, Tier 2 **+2** to the progress gained per tick | Same |
| **Efficiency Addon** | Tier 1 **−10%**, Tier 2 **−20%** to the ticks an operation needs | Same |
| **Processing Addon** | Tier 1 **+1**, Tier 2 **+2** operations per completed progress bar | Same |

- **Tiers run to 6** with Extra Upgrades installed (`kubejs:`/`ifeu:` addons 1–6). The pack's quest text says: *"They go up to Tier 6. You can Install them if you put them in the right corner of a machine or with sneak right click on a machine."*
- **Fortune Addon** (`industrialforegoing:fortune_addon`) — takes a Fortune enchantment and adds its level as fortune/looting to machines that accept it.
- **Leaf Shearing Addon** — for the Plant Gatherer (shears leaves).
- **Energy Field Addon**, **Fluid Transfer Addon**, **Itemstack Transfer Addon** — special-purpose addons (energy field charge/link, fluid and item transfer between inventories).
- **Machine Settings Copier** — right-click a machine to copy its settings, right-click another to paste; **sneak + right-click** copies a machine's settings and **sneak + right-click in the air** clears them (`Settings Copied` / `Settings Stored` messages).
- **Farmer-style controls:** most working machines show their **working area** and accept a Range Addon; the tooltip's `Accepts Range Addon` / `Accepts Fortune Addon` / `Accepts Leaf Shearing Addon` lines tell you which addons fit that machine.

> [!info] Sourced — addons
> `entries/basics/addons.json` (Range +1 per tier; Speed +1/+2; Efficiency −10%/−20%; Processing +1/+2 operations); `assets/industrialforegoing/lang/en_us.json` (`item.industrialforegoing.{range_addon,speed,efficiency,processing,fortune_addon,leaf_shearing_addon,energy_field_addon,fluid_transfer_addon,itemstack_transfer_addon,machine_settings_copier}`, `text.industrialforegoing.book.{range_addon,fortune_addon,transfer_addon}`, `text.industrialforegoing.tooltip.{accepts_range_addons,fortune_addon}`, `text.industrialforegoing.machine_settings_copier.*`); quest text `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.industrial_foregoing.quest41.description1–2`); pack conversion scripts `kubejs/server_scripts/mods_recipes/industrialforegoing/{add_kubejs,add_dissolution_chamber,add_precision_shapeless}.js`.

## Resource production

| Machine | Controls and operation |
|---|---|
| **Laser Drill** (`industrialforegoing:laser_drill`) | When powered, it **charges the first Ore Laser Base and Fluid Laser Base it finds in its working area** |
| **Ore Laser Base** (`industrialforegoing:ore_laser_base`) | Fully charged by a Laser Drill, produces ores; each ore's weight depends on the **biome** and the configured **mining depth**. A **Laser Lens** catalyst increases an ore's weight. Details: [[Fluid Laser Base]] (addons/throughput) |
| **Fluid Laser Base** (`industrialforegoing:fluid_laser_base`) | Fully charged by a Laser Drill, produces fluids; needs a non-consumed **catalyst** (Laser Lens), the right biome and depth, and sometimes an **entity under/at the machine**. Full guide: [[Fluid Laser Base]]; **Ether Gas** on [[Ether Gas]] |
| **Block Breaker / Block Placer** | Breaks or places blocks in the working area |
| **Fluid Collector / Fluid Placer / Fluid Pump** | Collects fluids from the world, places fluids, or pumps a fluid body |
| **Water Condensator** | Condenses water from nearby water source blocks |
| **Lava Fabricator** | Generates lava from FE |
| **Dye Mixer** | Mixes dyes/fluids |
| **Fermentation Station** | Ferments fluids; its GUI lets you pick the catalyst, the Sealing level (1 bucket → full), and shows 2×–5× production times (config `ticksFor2XProduction`–`5XProduction`) |
| **Washing Factory** | Washes meat into output fluids |
| **Sludge Refiner** | Refines Sludge into resources |
| **Spores Recreator** | Recreates spores |
| **Resourceful Furnace** | Smelts with FE |
| **Material StoneWork Factory** | Generates stone/ore style outputs |
| **Mechanical Dirt** | Produces dirt/resource drops with power |
| **Marine Fisher** | Fishes for loot |
| **Fluid Sieving Machine** | Sieves fluids |
| **Fluid Crafter** | Crafts with fluids |

> [!info] Sourced — resource production
> `entries/resource_production/{laser_drill,ore_laser_base,fluid_laser_base,ether_gas,block_breaker,block_placer,fluid_collector,fluid_placer,water_condensator,fermentation_station,washing_factory,sludge_refiner,spores_recreator,mechanical_dirt,marine_fisher,fluid_sieving_machine,resourceful_furnace,stonework_factory,lava_fabricator}.json`; exact texts quoted from `laser_drill.json`, `ore_laser_base.json`, `fluid_laser_base.json`, `ether_gas.json`, `fermentation_station.json`; block and item names from `assets/industrialforegoing/lang/en_us.json`. `config/industrialforegoing/machine-resource-production.toml` (`FermentationStationConfig` thresholds).

## Agriculture and husbandry

| Machine | Controls and operation |
|---|---|
| **Plant Sower** / **Plant Gatherer** / **Plant Fertilizer** / **Plant Interactor** | Sow, harvest, fertilise and interact with crops in the working area (the Gatherer takes the Leaf Shearing addon) |
| **Hydroponic Bed** / **Simulated Hydroponic Bed** | Speed crop growth with power and water (or lava for nether crops); a small amount of **Ether Gas** speeds it up much further and replants crops automatically. The pack removes the base-jar Hydroponic Bed and Simulated Hydroponic Bed recipes (`remove_recipes.js`); Extra Upgrades registers its own `ifeu:simulated_hydroponic_bed` |
| **Animal Rancher** / **Animal Feeder** / **Animal Baby Separator** / **Animal Grower** | Produce animal drops, feed animals, separate babies and grow them |
| **Sewer** / **Sewage Composter** | Collect Sewage from nearby sewers and compost it |
| **Mob Crusher** | Kills mobs like a player, producing drops and Essence; an alternate mode gives drops with random levels of Fortune |
| **Mob Slaughter Factory** | Kills mobs for **Pink Slime** and **Liquid Meat** (passive mobs give more Pink Slime; hostile mobs give more Liquid Meat) |
| **Mob Duplicator** | Spawns the mob stored in a **Mob Imprisonment Tool** using Essence and power; stops when too many entities are nearby |
| **Mob Detector** | Emits redstone when mobs are in its area |
| **Wither Builder** | Builds Withers from soul sand and skulls |

> [!info] Sourced — agriculture and husbandry
> Patchouli entries `entries/agr_hus/{plant_sower,plant_gatherer,plant_fertilizer,hydroponic_bed,simulated_hydroponic_bed,animal_rancher,animal_feeder,animal_baby_separator,sewer,sewage_composter,mob_crusher,mob_slaughter_factory,mob_duplicator,wither_builder}.json`; text quoted from `hydroponic_bed.json`, `mob_crusher.json`, `mob_duplicator.json`; quest text `ftbquests.chapter.industrial_foregoing.quest15.description1–2` (Pink Slime/Liquid Meat splits). Pack `remove_recipes.js` (`industrialforegoing:hydroponic_bed`, `industrialforegoing:hydroponic_simulation_processor`, `industrialforegoing:simulated_hydroponic_bed`).

## Generators

- **Pitiful Generator** (`industrialforegoing:pitiful_generator`) — burns solid fuel very inefficiently; keeps consuming fuel even when its buffer is full. The pack's `machine-generator.toml` sets `powerPerTick = 30`.
- **Bioreactor** + **Biofuel Generator** — the Bioreactor turns plant material into **Biofuel**, and the Biofuel Generator burns Biofuel for FE (pack: 160 FE/t, 1,000,000 FE buffer, 4,000 mB tank).
- **Mycelial Generators** — one generator per mob/mechanic type (Crimed, Culinary, Death, Disenchantment, Ender, Explosive, Frosty, Furnace, Halitosis, Magma, Netherstar, Pink, Potion, Rocket, Slimey, and more). The **Mycelial Reactor** detects the other mycelial generators: when **one instance of each generator** is working at the same time, it produces massive FE.
- **Extra Upgrades** adds the **Dragon Star Generator** and **Dragon Generator** (see [[#Extra Upgrades (ifeu)]]).

> [!info] Sourced — generators
> Patchouli entries `entries/generators/{pity,bioreactor,biofuel,biofuel_generator,mycelial_reactor}.json`; block names `mycelial_*` from `assets/industrialforegoing/lang/en_us.json`; `config/industrialforegoing/machine-generator.toml` (`BiofuelGeneratorConfig`: `powerPerTick = 160`, `maxStoredPower = 1000000`, `maxBiofuelTankSize = 4000`; `PitifulGeneratorConfig`: `powerPerTick = 30`).

## Transport and storage

- **Conveyor Belt** (`industrialforegoing:conveyor`) — moves items, entities and fluids; items/entities can go up/down slopes (fluids horizontal only). **Right-click with dye** to colour it; **glowstone** makes it very fast; **plastic** stops items from being picked up. **Conveyor Upgrades**: Extraction, Insertion (insert-touching modes), Detection, Bouncing (launch), Dropping, Teleporting and Splitting — each has its own GUI filter and settings. The pack removes the base conveyor and conveyor-upgrade recipes (`remove_recipes.js`).
- **Item Transporter / Fluid Transporter / World Transporter** — transport between inventories **1 block apart**: put one transporter on the extraction side and one on the insertion side; **right-click the middle area** to switch insert/extract modes; filters with whitelist/blacklist; **regulator mode** for a target amount; **Speed/Efficiency Addons** go in the outer ring by right-clicking them onto the transporter; **sneak + right-click** removes a transporter or upgrade.
- **Black Hole Units / Tanks** — void-less bulk storage (items in units, fluids in tanks) across tiers: Pity, Common, Simple, Advanced, Supreme. The **Black Hole Controller** combines them and the **Black Hole Label** names them. The quest text notes the base ones: a unit holds **500K** of one item and a tank **1K buckets**; later tiers reach billions of items and millions of buckets.
- **Infinity Backpack** — portable bulk storage item.

> [!info] Sourced — transport
> Patchouli entries `entries/transport/{conveyor,conveyor_upgrades,item_transporter,fluid_transporter,world_transporter}.json` (quoted above); block names from `assets/industrialforegoing/lang/en_us.json` (`conveyor`, `conveyor_*_upgrade`, `*_black_hole_unit`, `*_black_hole_tank`, `black_hole_controller`, `black_hole_label`); quest text `ftbquests.chapter.industrial_foregoing.quest7.description1` ("hold 500k of one Item"), `quest8.description1` ("hold 1k Buckets"), `quest33.description1` ("2 Billion Items"), `quest34.description1` ("2 millions buckets"); pack `remove_recipes.js` (conveyor, the seven conveyor upgrades, `item_transporter_type`).

## Enchanting, tools and misc

- **Enchantment machines:** Enchantment Applicator (adds enchantments to armour and tools — pack removes its recipe), Enchantment Extractor (pulls enchantments off), Enchantment Factory (enchants), Enchantment Sorter (sorts enchantments).
- **Infinity Tools:** Infinity Backpack, Infinity Drill, Infinity Hammer, Infinity Launcher, Infinity Nuke, Infinity Saw, Infinity Trident and Infinity Tools follow one rule — **the more power they hold, the better they are**; seven tiers from Poor up to Artifact; biofuel inside them makes them more efficient (it burns fuel instead of power). **Sneak + right-click** opens the tool GUI; charging can be disabled in the GUI; all Infinity tools teleport their drops to the player.
- **Infinity Charger** — charges power-holding items, very fast for Infinity items.
- **Meat Feeder** — feeds the player Liquid Meat to restore hunger.
- **Mob Imprisonment Tool** (`industrialforegoing:mob_imprisonment_tool`, MIB) — **right-click an entity** to store it; **right-click the ground** to release it. Used by the Mob Duplicator and as an entity filter.
- **Pink Slime** — from the Mob Slaughter Factory; ingots are used in pack recipes.

> [!info] Sourced — misc
> Patchouli entries `entries/misc/{enchantment_applicator,enchantment_extractor,enchantment_factory,enchantment_sorter,infinity_charger,mob_detector,stasis_chamber}.json`, `entries/tools/{infinity_tools,infinity_backpack,infinity_drill,infinity_hammer,infinity_launcher,infinity_nuke,infinity_saw,infinity_trident,meat_feeder,mib}.json`; lang `item.industrialforegoing.{machinehull,book_manual,infinity_*,mob_imprisonment_tool,straw,...}`; quest text `quest22.description1`, `quest41.description1–2`.

## Extra Upgrades (ifeu)

**Industrial Foregoing: Extra Upgrades** (`ifeu`, 1.20.1-2.5.000, by Y_Xiao233) extends the base mod. Its blocks include **Big Dissolution Chamber** (detailed on [[Big Dissolution Chamber]]), **Ultimate Machine Frame**, **Fluid Crafting Table**, **Precision Crafting Table**, **Infuser**, **Platform Builder**, **Simulated Hydroponic Bed**, **Fluid Transfer**, **Dragon Star Generator**, **Dragon Generator**, **Arcane Dragon Egg Forging**, **Dead Dragon Egg**, **Rule Controller**, **Weather Controller**, **Time Controller** and **Creative Capacitor**; its fluids are **Liquid Sculk Matter** (detailed on [[Liquid Sculk Matter]]), **Liquid Dragon Breath**, **Liquid Malic Acid** and **Dragon Star Essence**. Its items include the **Thread Addon Tier 1–6** (used only by the Big Dissolution Chamber), **Apple Addon Tier 1–6** (heal, used by the Stasis Chamber — see [[Stasis Chamber#Project Infinity notes]]), **Silk Addon**, **Chance Addon** tiers, **Netherite / Sculk Gears**, the **Dragon Star** weapon/tool/armour set, the **Sculk and Dragon Laser Lenses**, and the **Connect Tool, Wrench and Configuration Tool**. The pack's `add_precision_shapeless.js` adds an `ifeu:precision_shapeless` recipe for `ifeu:creative_chance_addon`.

> [!info] Sourced — Extra Upgrades
> `ifeu-1.20.1-2.5.000.jar` → `META-INF/mods.toml` (`modId="ifeu"`, `version="1.20.1-2.5.000"`, `displayName="Industrial Foregoing: Extra Upgrades"`, `authors="Y_Xiao233"`, description "This mod adds more upgrade to Industrial Foregoing.", depends on industrialforegoing/kubejs/architectury); `assets/ifeu/lang/en_us.json` (blocks, fluids, items above); pack `kubejs/server_scripts/mods_recipes/industrialforegoing/add_precision_shapeless.js` (`ifeu:creative_chance_addon`). Details: [[Big Dissolution Chamber]], [[Liquid Sculk Matter]].

## Industrial Foregoing Souls

**Industrial Foregoing Souls** (`industrialforegoingsouls`, 1.0.4, by Buuz135 and Rid; backported by Rerurate_514) adds **souls**:

- **Soul Laser Base** (`industrialforegoingsouls:soul_laser_base`) — drains a **Warden** for **2 souls** per Laser Drill–driven operation (config `SOULS_PER_OPERATION = 2`, `SOUL_STORAGE_AMOUNT = 1350`, `MAX_PROGRESS = 20`, `KILL_WARDEN = false`). Full guide: [[Soul Laser Base]].
- **Soul Pipe** (`industrialforegoingsouls:soul_network_pipe`) — carries souls (each pipe holds 4 by config).
- **Soul Surge** (`industrialforegoingsouls:soul_surge`) — placed on a machine's side to accelerate its ticks (4 extra ticks per surge, `SOUL_TIME = 300`; the config has an ignore list of blocks it will not speed up).
- **IFSoulsDisks** adds AE2 soul storage: **ME Souls Cell Housing** and **1k / 4k / 16k / 64k / 256k ME Souls Storage Cells** (item ids `ifsoulsdisks:souls_cell_housing`, `ifsoulsdisks:souls_storage_cell_<size>`).

> [!info] Sourced — Souls
> `soulplied_energistics_backport_forge_1.20.1-1.20.1-1.0.4.jar` → `META-INF/mods.toml` (`modId = "industrialforegoingsouls"`, `version = "1.0.4"`, `displayName = "Industrial Foregoing Souls"`, `authors = "Buuz135, Rid - backporter:Rerurate_514"`), `assets/industrialforegoingsouls/lang/en_us.json` (`soul_laser_base`, `soul_network_pipe`, `soul_surge`); `ifsoulsdisks-1.0-SNAPSHOT.jar` → `META-INF/mods.toml` (`modId = "ifsoulsdisks"`, `displayName = "IFSoulsDisks"`), lang (`ME Souls Cell Housing`, the five cell sizes). Config: local instance `config/industrialforegoingsouls/industrialforegoing-souls-machines.toml`. Details: [[Soul Laser Base]].

## Project Infinity notes

| Pack file | What it does |
|---|---|
| `kubejs/server_scripts/recipe_change/remove_recipes.js` | Removes recipes for `industrialforegoing:hydroponic_bed`, `hydroponic_simulation_processor`, `conveyor`, all seven `conveyor_*_upgrade` items, `mycelial_meatallurgic`, `speed_addon_1/2`, `efficiency_addon_1/2`, `processing_addon_1/2`, `enchantment_applicator`, `item_transporter_type` and `simulated_hydroponic_bed`; removes the `industrialforegoing:mycelial_meatallurgic` recipe type |
| `kubejs/server_scripts/mods_recipes/industrialforegoing/add_kubejs.js` | KubeJS versions of the Efficiency, Speed and Processing Addons (tiers 1–5; with `TitaniumAugment` NBT values; tier 3–5 are `ifeu` addons) and their shapeless round-trips |
| `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js` | Pack Dissolution Chamber recipes for the `kubejs:processing_addon_1`–… addons |
| `kubejs/server_scripts/mods_recipes/industrialforegoing/add_ether_gas.js` | Pack `laser_drill_fluid` recipe: `allthemodium:piglich` + blue lens (`laser_lens11`) → 25 mB Ether Gas (see [[Ether Gas]]) |
| `kubejs/server_scripts/mods_recipes/industrialforegoing/add_laser.js` | Pack `laser_drill_ore` recipe for `mekanism:uranium_ore` |
| `kubejs/server_scripts/mods_recipes/industrialforegoing/add_precision_shapeless.js` | `ifeu:precision_shapeless` recipe for `ifeu:creative_chance_addon` |
| `config/industrialforegoing/machine-*.toml`; `config/industrialforegoingsouls/*.toml` | Pack machine values (quoted where they matter above and on the individual notes) |
| Quest chapter | **Industrial Foregoing** (`industrial_foregoing.snbt`, Production group, `order_index: 12`) |

> [!info] Sourced — pack
> Local 0.0.53.3 Prism instance: `kubejs/server_scripts/recipe_change/remove_recipes.js`; `kubejs/server_scripts/mods_recipes/industrialforegoing/{add_kubejs,add_dissolution_chamber,add_ether_gas,add_laser,add_precision_shapeless}.js`; `config/industrialforegoing/*.toml`; `config/industrialforegoingsouls/industrialforegoing-souls-machines.toml`; `config/ftbquests/quests/chapters/industrial_foregoing.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json`.

## Sources

| Source | Supports |
|---|---|
| `industrial-foregoing-1.20.1-3.5.28.jar` (local 0.0.53.3 Prism instance) | `META-INF/mods.toml`; `assets/industrialforegoing/lang/en_us.json`; `assets/industrialforegoing/patchouli_books/industrial_foregoing/en_us/**` (73 entries) |
| `ifeu-1.20.1-2.5.000.jar`; `soulplied_energistics_backport_forge_1.20.1-1.20.1-1.0.4.jar`; `ifsoulsdisks-1.0-SNAPSHOT.jar` | Addon identities, blocks, items and fluids |
| `config/industrialforegoing/*.toml`; `config/industrialforegoingsouls/*.toml` | Machine values; souls config |
| `kubejs/server_scripts/mods_recipes/industrialforegoing/*.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js` | Pack recipes, addon conversions and removals |
| [[Big Dissolution Chamber]] · [[Ether Gas]] · [[Fluid Laser Base]] · [[Liquid Sculk Matter]] · [[Potion Brewer]] · [[Soul Laser Base]] · [[Stasis Chamber]] | The per-machine detailed notes in this folder |

> [!info] Sourced
> Everything here comes from the local 0.0.53.3 Prism instance's Industrial Foregoing base and addon jars (their `mods.toml`, lang keys and Patchouli manual entries) and the pack's `config` and `kubejs` files, read 27 Dec 2026. Nothing here was measured in a running world.

## Related

- [[Big Dissolution Chamber]] — the Extra Upgrades 3×3×3 chamber and its Thread Addon tiers
- [[Ether Gas]] — making Industrial Foregoing's Ether Gas from a Wither or Piglich
- [[Fluid Laser Base]] — how the Laser Drill feeds Fluid/Ore Laser Bases, addons and throughput
- [[Liquid Sculk Matter]] — the Extra Upgrades fluid from a Warden with the Sculk Laser Lens
- [[Potion Brewer]] — the potion brewer and its AE2 subnet automation
- [[Soul Laser Base]] — the Souls addon's Warden draining, Soul Pipes and Soul Surges
- [[Stasis Chamber]] — the mob-freezing and healing machine
- [[Home]] — the vault index
- [[Vault map]] — folder map and progress

Back to [[Home]].
