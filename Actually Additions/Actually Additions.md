---
type: mod
title: Actually Additions
summary: "Mod overview: Actually Subtractions (Actually Additions backport), its crystals, Empowerer, CF machines and what is actually obtainable."
keywords:
  - actually additions
  - actually subtractions
  - crystals
  - empowerer
  - atomic reconstructor
  - cf
  - fe
  - mod
mod: Actually Subtractions (Actually Additions backport)
mod_version: 1.2.14.20+mc1.20.1
mod_id: actuallyadditions
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-21
tags:
  - mod/actuallyadditions
  - tech
  - crystals
  - oil
---

# Actually Additions

> [!abstract] In one line
> Mod overview: Actually Subtractions (Actually Additions backport), its crystals, Empowerer, CF machines and what is actually obtainable.

Project Infinity 0.1 ships **Actually Subtractions 1.2.14.20+mc1.20.1**, an unofficial 1.20.1 backport of Ellpeck's **Actually Additions** (mod id `actuallyadditions`, MIT). The pack's configs, recipes and item ids all use the `actuallyadditions` namespace, and the in-game manual still calls itself the Actually Additions Manual. Everything in this section is about that jar.

The mod is a mid-game tech mod built around **six crystal colours**, the **Atomic Reconstructor** and **Empowerer**, **CF** (the mod's name for FE) machines, **Laser Relays**, **canola oil**, and handheld tools. Its in-game guide is a six-entry stub — see [[In-game Manual]] — so this section is the working reference for the mod in this pack.

> [!info] Sourced — identity and version
> **Actually Subtractions 1.2.14.20+mc1.20.1**, Modrinth project `p0GIFyBv`, file `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar`. Mod id `actuallyadditions`, MIT, by MelnCat (the port's repository is `MelnCat/ActuallyAdditions`, branch `port/1.20.1`, commit `da2c776ea3ce78f1e5c0156f09d9bec7676b2e13`, whose `gradle.properties` says `mod_version=1.2.14.20`). [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions) confirms 0.0.53.3 ships this version; [Modrinth version page](https://modrinth.com/project/p0GIFyBv/version/W4qz3vMV). Source jar and pack read 21 Dec 2026.

## On this page

- [[#At a glance]]
- [[#Controls and operation]]
- [[#The systems]]
- [[#Progression at a glance]]
- [[#What is actually obtainable]]
- [[#Nothing here was measured in a running world]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Pack version | Project Infinity 0.1 **0.0.53.3** |
| Mod version | Actually Subtractions **1.2.14.20+mc1.20.1** |
| Mod id | `actuallyadditions` |
| Energy unit | **CF** — "Crystal Flux"; the same Forge Energy (FE) used by the rest of the pack |
| Guidebook | **Actually Additions Manual (WIP)** — one Patchouli category, six entries, no unlocks ([[In-game Manual]]) |
| Quest placement | No dedicated chapter. Required by **Masterful Machinery** and **ProjectE Philo Stone** quests ([[Project Infinity Changes]]) |
| Mod WIP state | Several blocks/items are registered but uncraftable or non-functional — see [What is actually obtainable](#what-is-actually-obtainable) |

## Controls and operation

| Block | How you use it | Operation |
|---|---|---|
| **Atomic Reconstructor** (`actuallyadditions:atomic_reconstructor`) | Right-click with a **lens** to insert it (right-click empty-handed to take it out) | A 300,000 FE buffer (5,000 FE/t input). With a lens fitted it fires automatically about every **5 s**; in **pulse mode** it fires once per redstone pulse. Each firing costs **1,000 FE** plus the recipe's energy, and the lens decides the job (the default conversion lens scans its 10-block beam for convertible blocks and items). Full detail: [[Crystals and Lenses]] |
| **Empowerer** (`actuallyadditions:empowerer`) + **Display Stands** | Put the **base item** in the Empowerer (its GUI or automation); place **four Display Stands exactly 3 blocks away** in the four cardinal directions on the same Y level, one **modifier** on each | Each Display Stand needs its **own FE** (80,000 FE buffer, 1,000 FE/t input) and pays its share of the recipe's energy per tick; on completion the base item becomes the result and **one item is consumed from each stand**. Full detail: [[Empowerer]] |
| **Laser Relays** | Place relays of the same type within **15 blocks** (35 with a **Range Modifier** in the relay's single upgrade slot) and link them with the **Laser Wrench** (right-click the first relay to store its position, right-click the second to connect) | Right-click a relay with a **compass** to cycle its flow mode (Both directions → only into adjacent blocks → only out of adjacent blocks); right-click with the configured redstone torch to toggle redstone mode. Full detail: [[Laser Relays]] |
| **Phantomfaces** | Bind with the **Phantom Connector**: right-click the block you want to reach, then right-click the Phantomface (same dimension) | The face becomes a remote copy of the bound block's inventory, fluid handler, energy capability or redstone signal; the **Phantom Placer** and **Phantom Breaker** operate on the bound block from the side chosen in their GUI. Full detail: [[Phantomfaces]] |
| **Machines** (Crusher, Powered Furnace, Lava Factory, Farmer, Breaker/Placer, Vertical Digger, Coffee Maker, …) | Right-click to open the machine GUI | Every machine runs on **CF/FE** and follows its page's slot and energy figures: processing machines on [[Machines and Automation]], generators on [[Power Generation and Oil]]. |
| **Canola and the oil chain** | Plant canola and press/ferment it into oil | The canola → oil → generator chain is on [[Power Generation and Oil]]; the crops are on [[Crops and Food]]. |

> [!info] Sourced — controls and operation
> Collated from this folder's notes: [[Crystals and Lenses]] (Atomic Reconstructor lens slot, energy, pulse mode, beam), [[Empowerer]] (Display Stand layout, per-stand energy, consumption), [[Laser Relays]] (range, Laser Wrench, compass and redstone-torch controls), [[Phantomfaces]] (Phantom Connector binding, Placer/Breaker), [[Machines and Automation]] and [[Power Generation and Oil]]. The class and recipe citations for every figure are in those notes.

## The systems

| Page | What it covers |
|---|---|
| [[Getting Started]] | Black Quartz → Atomic Reconstructor → Basic Coil → Coal Generator → Crusher → Empowerer, with the first recipes and the exact build order |
| [[In-game Manual]] | What the six-entry manual contains, why **Getting Started** and **Entry Index** show the same list, and why nothing unlocks |
| [[Crystals and Lenses]] | The six crystals, shards and blocks, the Atomic Reconstructor's numbers, every lens, and every laser conversion recipe |
| [[Empowerer]] | The four Display Stands, how power is charged, and all 13 mod recipes plus the pack's two Ender IO capacitor recipes |
| [[Power Generation and Oil]] | Coal Generator, Oil Generator, Bio Reactor, Leaf-Eating Generator, Heat Collector, Energizer/Enervator, Battery Box, batteries and the canola → oil chain |
| [[Machines and Automation]] | Crusher, Double Crusher, Powered Furnace, Lava Factory, Farmer, Breaker/Placer, Long-Range Breaker, Ranged Collector, Dropper, Vertical Digger, Coffee Maker, XP Solidifier and utility blocks |
| [[Laser Relays]] | Energy, Fluid and Item Laser Relays, their ranges, loss, modes, upgrades, relays' Item Interfaces and the Laser Wrench |
| [[Phantomfaces]] | Phantom Itemface, Liquiface, Energyface, Redstoneface, Placer and Breaker, binding with the Phantom Connector, and Range Boosters |
| [[Tools and Gear]] | Drills and augments, AIOTs, battery items, rings, Teleport Staff, Leaf Blowers, sacks, goggles, Water Bowl, Worms and other handheld items |
| [[Crops and Food]] | Canola, Flax, Rice and Coffee crops, coffee brewing and its ingredient effects, Solidified Experience, and the mod's loot drops |
| [[Project Infinity Changes]] | Every pack script, recipe change, quest requirement, config value and mod integration that touches this mod |

## Progression at a glance

1. **Black Quartz** — the root material. It generates in the Overworld (and in the pack's Mining Dimension), smelts/blasts from Black Quartz Ore, and crushes from the ore into 2 quartz. The pack also adds a Botania Smokey Quartz smelting route and a Mining Lens recipe.
2. **Iron Casing → Basic machines** — Iron Casings turn Black Quartz into the frame for the Atomic Reconstructor, Coal Generator, Crusher, Powered Furnace and the rest.
3. **Restonia Crystal** — the first crystal; Redstone Dust through the Atomic Reconstructor. It makes the **Basic Coil**, which is the ingredient every machine recipe starts from.
4. **Power** — the Atomic Reconstructor needs CF to fire; a Coal Generator (20 FE/t) is the earliest in-mod source. Canola Oil (Oil Generator) takes over later.
5. **Empowerer** — Advanced Coil → Ethetic Quartz → Display Stands → Empowerer. Empowered crystals are what the pack's Extended Crafting, Avaritia, Ender IO, Botania and Masterful Machinery recipes demand.
6. **Crystal blocks and Ender Casing** — 9 crystals compress into a block, and Empowering a block makes the empowered block. **Ender Casing** takes 4 Empowered Diamatine Crystals, 4 Ender Pearls and a Block of Black Quartz; the Masterful Machinery quests want 16 + 47 of them.

Details and recipes are on [[Getting Started]] and the individual system pages.

## What is actually obtainable

*(Sourced from the jar's recipe/data files and the 0.0.53.3 pack scripts.)*

| Area | State |
|---|---|
| Crystals, crystal blocks, empowered crystals/blocks | Craftable/convertible; all recipes present |
| Atomic Reconstructor, Empowerer, Display Stand, Crusher, Double Crusher, Powered Furnace, Coal Generator, Oil Generator, Canola Press, Fermenting Barrel, Bio Reactor, Leaf Generator, Heat Collector, Energizer, Enervator, Battery Box, Lava Factory, Vertical Digger, Farmer, Breaker, Placer, Long-Range Breaker, Ranged Collector, Dropper, Firework Box, Shock Suppressor, Feeder, Fluid Collector/Placer, Greenhouse Glass, Phantomfaces, Laser Relays, Item Interface, Hopping Item Interface | Craftable unless noted |
| **XP Solidifier** | Block exists and works, but **no recipe makes it** in 0.0.53.3 (ForgeBase recipe dump) — see [[Experience farms]] |
| **Lamps, lamp controller** | Lamps have only the 16 colour-change conversions, no base recipe; Lamp Controller has no recipe ([[Light producing blocks]]) |
| **Crystal Clusters** | Blocks exist with a 2–8 shard loot table, but the mod's lush-cave generation code is commented out and there is no recipe or pack placement (**My inference:** not obtainable in survival) |
| **Wings of the Bats** | Item and recipe exist, but the flight event handler is disabled in code (`if (false && ...)`); labelled `(WIP)` |
| **Storage Crates, Storage Crate Keeper, Wall-Mount Manual, Item Distributor, Firework Box Cart, Dough, Crushed dusts** | Labelled `(WIP)` and have no recipe in the jar; treat as unobtainable |
| **Lens of Disruption** | Item and working code exist, but Project Infinity removes its recipe ([[Project Infinity Changes]]) |
| **Lens of the Killer, Laser Relay Range/Invisibility modifiers** | Recipes exist and the code paths are wired; the lang still calls them WIP (the Range modifier works in the relay's upgrade slot; the Invisibility modifier is read by the relay renderer) |

> [!info] Sourced — WIP labels and recipe presence
> WIP labels are in `assets/actuallyadditions/lang/en_us.json`. The missing-recipe items are absent from `data/actuallyadditions/recipes` in `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar`; ForgeBase's 0.0.53.3 recipe dump agrees for the XP Solidifier, Lamp Controller, White Lamp and crates. Wings disabled: [`ItemWingsOfTheBats.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemWingsOfTheBats.java) line ~117. Crystal cluster generation commented out: [`WorldGenLushCaves.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/gen/WorldGenLushCaves.java). Invisibility upgrade rendering: [`RenderLaserRelay.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/blocks/render/RenderLaserRelay.java).

## Nothing here was measured in a running world

Every number in this section comes from the shipped **Actually Subtractions 1.2.14.20** jar (its data files and the matching `MelnCat/ActuallyAdditions` `port/1.20.1` source) and the Project Infinity 0.0.53.3 pack files, read 21 Dec 2026. ForgeBase's 0.0.53.3 pages were used as a cross-check for recipes and quests. Arithmetic (totals, FE/t, per-bucket figures) is marked **My inference**.

## Sources

> [!info] Sourced
> - Shipped jar: `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` — [Modrinth file W4qz3vMV](https://modrinth.com/project/p0GIFyBv/version/W4qz3vMV); its `data/actuallyadditions/recipes`, `assets/actuallyadditions/lang/en_us.json`, `assets/actuallyadditions/patchouli_books/booklet` and `data/actuallyadditions/worldgen`
> - Source matching that version: [MelnCat/ActuallyAdditions `port/1.20.1` at `da2c776`](https://github.com/MelnCat/ActuallyAdditions/tree/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13) (`gradle.properties` = `1.2.14.20`)
> - Pack: [Project Infinity 0.1 0.0.53.3 zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) — `overrides/config/actuallyadditions-common.toml`, `overrides/kubejs/...`, `overrides/config/ftbquests/quests/chapters/{masterful_machinery,projecte}.snbt`
> - [ForgeBase — Actually Subtractions guide](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions) and [recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/actually-subtractions)
> - Full source list: [[Sources]]

## Related

- [[Masterful Machinery]] — the multiblocks whose quests and recipes consume empowered crystals and Ender Casings
- [[Crafting Core]] — Extended Crafting's table recipes that use empowered crystals
- [[Blocks by colour]] · [[Light producing blocks]] · [[Foods]] · [[Experience farms]] — existing vault pages that already cover some Actually Additions blocks and items
- [[Home]]

Back to [[Home]].
