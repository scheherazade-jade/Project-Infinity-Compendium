---
type: block
subtype: machine
title: Mechanical Apothecary
summary: "Automated Petal Apothecary: seed, 16 ingredients, water, no mana; how to use it and its breaking pitfall."
keywords:
  - mechanical apothecary
  - apothecary
  - seed
  - water
  - flowers
  - automation
  - voids inventory
mod: Botanical Machinery
mod_version: 1.20.1-3.0.10
block_id: botanicalmachinery:mechanical_apothecary
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/botania
  - botanical-machinery
  - automation
---

# Mechanical Apothecary

> [!abstract] In one line
> Automated Petal Apothecary: seed, 16 ingredients, water, no mana; how to use it and its breaking pitfall.

The **Mechanical Apothecary** is Botanical Machinery's automated Petal Apothecary: a GUI machine that takes a **seed**, up to **16 ingredients** and **water**, and turns them into flowers one at a time. The pack uses it as the icon of its Botanical Machinery chapter, and it is the block the Base Apothecary is built from.

Two things surprise people. It uses **no mana at all** — the water tank is the fuel — and it **voids its contents when broken**.

## On this page

- [[#At a glance]]
- [[#Crafting it]]
- [[#Working it]]
- [[#What it can make]]
- [[#Compared with the Petal Apothecary]]
- [[#In this pack]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block id | `botanicalmachinery:mechanical_apothecary` |
| Mod / version | Botanical Machinery 1.20.1-3.0.10 |
| Job | Runs any `botania:petal_apothecary` recipe |
| Mana | **None** — no buffer, no spark, no wand binding |
| Water tank | **8,000 mB**, water only; fill-only, it cannot be drained |
| Water per craft | **1,000 mB** — 8 crafts per full tank |
| Seed per craft | **1** (the reagent slot) |
| Input slots | **16**, stacks up to 64 |
| Output slots | **4** |
| Craft time | **20 ticks (1 s)** at the pack's multiplier of 1 |
| Parallel crafts | **1** — one recipe at a time |
| Redstone | Not needed; the comparator reads 15 while it is working |
| Breaking it | **Contents are lost** — the block drops no inventory |

## Crafting it

Shaped, 3×3. This is the mod's recipe; the pack does not change it.

| | | |
|---|---|---|
| Elementium ingot | Any petal | Elementium ingot |
| Any petal | **Greater Band of Aura** | Any petal |
| Elementium ingot | **Petal Apothecary** | Elementium ingot |

That is **4 elementium ingots**, **4 petals**, one **Greater Band of Aura** (`botania:aura_ring_greater`) and one plain **Petal Apothecary** (`botania:apothecary_default`) — not one of the cosmetic variants.

> [!info] Sourced
> [`mechanical_apothecary.json`](https://github.com/ChaoticTrials/BotanicalMachinery/blob/1.20.x/src/generated/resources/data/botanicalmachinery/recipes/mechanical_apothecary.json): pattern `exe / xax / ese`, with `e` = `#botania:elementium_ingots`, `x` = `#botania:petals`, `a` = `botania:aura_ring_greater`, `s` = `botania:apothecary_default`. [ForgeBase — Mechanical Apothecary](https://forgebase.johnhalls.com/projectinfinity/items/botanicalmachinery/mechanical_apothecary) labels it **Mod recipe** and lists it as an ingredient in the Basic Apothecary.

## Working it

### 1. Fill the tank

Right-click the block with a water bucket, or any container that holds water. **1,000 mB** goes into the tank and the empty container comes back; if that succeeds the GUI does not open. Right-click with anything else, or with an empty hand, and the GUI opens.

Pipes and fluid handlers can also fill it. Nothing can drain it — the tank's `drain` methods return empty — so it is a sink, not a water source.

The tank holds **8,000 mB**, which is **8 crafts**. For a long run, keep a water line attached.

> [!info] Sourced
> [`BlockMechanicalApothecary.use`](https://github.com/ChaoticTrials/BotanicalMachinery/blob/1.20.x/src/main/java/de/melanx/botanicalmachinery/blocks/BlockMechanicalApothecary.java) calls `FluidUtil.tryEmptyContainer(..., 1000, ...)` before opening the menu. [`BlockEntityMechanicalApothecary`](https://github.com/ChaoticTrials/BotanicalMachinery/blob/1.20.x/src/main/java/de/melanx/botanicalmachinery/blocks/tiles/BlockEntityMechanicalApothecary.java): `FLUID_CAPACITY = 8000`, `ApothecaryFluidTank.drain` returns `FluidStack.EMPTY`, and `onCrafted` subtracts `FluidType.BUCKET_VOLUME` (1,000 mB).

#### Getting water from a source

Continuous crafting drinks **1,000 mB per second** — one craft every 20 ticks — so an 8,000 mB tank is only eight seconds of work. The line has to keep up; filling it once is not enough.

**The simplest source is the Mekanism Electric Pump.** One water source block is enough in this pack: `pumpWaterSources = false` only stops the pump **removing** the block, so it keeps pulling water from it. The pump has a **10,000 mB** tank, uses **100 FE/t**, pumps **1,000 mB per 19 ticks** at base (≈1,050 mB/s — just above the draw), and emits **256 mB/t** from its **top** face. Put the apothecary directly above it, or pipe from the top. Full detail, including the air/storage claim: [[Mekanism#Electric Pump]].

> [!warning] Correction — 2026-12-12
> This page previously said the Electric Pump could not pump water here because `pumpWaterSources = false`. That was wrong: the flag controls whether the source block is **removed**, not whether water is accepted. The pump produces water forever from the same block, and it has a 10,000 mB tank — it does not require air.

**The quest-book alternative is the NuclearCraft Pump with a Water Collector.** The Tips and Tricks chapter's *Infinite Water* quest asks for the pump and all three collector tiers, and the pack adds a tooltip to each collector telling you to put it inside the pump.

1. Place the **Pump** (`nuclearcraft:pump`) on solid ground — it checks for a solid block underneath.
2. Put the collector in its item slot. It is a **catalyst**, not fuel: the pump's `updateRecipe` skips input consumption, so one collector is not used up.
3. Power the pump; the pack's `processors.toml` sets `base_power = 50` and `base_time = 200`.
4. Pipe the pump's 1,000,000 mB output tank into the apothecary with any Forge fluid pipe.

| Collector | Water per operation | Per second, on the pack's 2 s tooltip | Enough for continuous crafting? |
|---|---:|---:|---|
| Water Collector | 200 mB | 100 mB/s | **No** — one craft every 10 s |
| Compact Water Collector | 2,000 mB | 1,000 mB/s | **Yes** — exactly the draw |
| Dense Water Collector | 10,000 mB | 5,000 mB/s | Yes, with headroom |

The base collector is the trap: it is ten times too slow. The compact is the practical minimum; the dense one leaves room for several apothecaries.

**The Industrial Foregoing Water Condensator** is the slower alternative. It needs at least two water source blocks touching it, and at the pack's defaults it makes `100 mB × adjacent sources` per 5-second operation — half that without power. With five faces that is 100 mB/s, a tenth of the apothecary's draw, so plan on several or on intermittent crafting.

A bucket remains the one-off answer: 1,000 mB per right-click, eight fills per tank, eight crafts.

> [!info] Sourced
> NuclearCraft pump: [`PumpBE.java`](https://github.com/igentuman/NuclearCraft-Neoteric/blob/1.20/src/main/java/igentuman/nc/block/entity/processor/PumpBE.java) (1,000,000 mB tank; `updateRecipe` skips input consumption), generated recipes [`pump/water_collector.json`](https://github.com/igentuman/NuclearCraft-Neoteric/blob/1.20/src/generated/resources/data/nuclearcraft/recipes/pump/water_collector.json) (200 mB), [`compact_water_collector.json`](https://github.com/igentuman/NuclearCraft-Neoteric/blob/1.20/src/generated/resources/data/nuclearcraft/recipes/pump/compact_water_collector.json) (2,000 mB) and [`dense_water_collector.json`](https://github.com/igentuman/NuclearCraft-Neoteric/blob/1.20/src/generated/resources/data/nuclearcraft/recipes/pump/dense_water_collector.json) (10,000 mB), each with `timeModifier 0.1`; the pack's `config/nuclearcraft/processors.toml` sets `base_power = 50` and `base_time = 200`. Collector tooltips: `overrides/kubejs/client_scripts/tooltips.js` and `tooltip.nuclearcraft.water_collector` in the pack's `en_us.json`; quest: `tips_and_tricks.snbt`, title *Infinite Water*. Electric Pump: [`TileEntityElectricPump.java`](https://github.com/mekanism/Mekanism/blob/1.20.x/src/main/java/mekanism/common/tile/machine/TileEntityElectricPump.java) (10,000 mB tank, `BASE_TICKS_REQUIRED = 19`, 256 mB/t top output, the water branch), [`MekanismBlockTypes.java`](https://github.com/mekanism/Mekanism/blob/1.20.x/src/main/java/mekanism/common/registries/MekanismBlockTypes.java) (energy config), and the pack's `config/Mekanism/{general,machine-usage,machine-storage}.toml` (`pumpWaterSources = false`, `maxPumpRange = 80`, 100 FE/t, 40,000 FE); ForgeBase's [Mekanism guide](https://forgebase.johnhalls.com/projectinfinity/mods/mekanism) confirms the source blocks are not removed. Industrial Foregoing: [`WaterCondensatorTile.java`](https://github.com/InnovativeOnlineIndustries/Industrial-Foregoing/blob/1.20/src/main/java/com/buuz135/industrial/block/resourceproduction/tile/WaterCondensatorTile.java) (two or more adjacent sources; `water × 100` mB per operation, `× 50` without power) and the pack's `config/industrialforegoing/machine-resource-production.toml` (100-tick operation).
>
> **Conflict:** the generated recipe plus `base_time 200` and `timeModifier 0.1` implies a **20-tick** operation, while the pack's own tooltip says **2 seconds**. The table uses the tooltip because it is the pack author's user-facing figure; either way the ranking holds — base too slow, compact enough. (**My inference** on the tick arithmetic.)

### 2. Put a seed in the centre slot

The GUI's single centre slot (at 90,43) is the **reagent** slot. It accepts the same tag the hand-fed apothecary uses, `botania:seed_apothecary_reagent`:

- Wheat seeds, beetroot seeds, melon seeds, pumpkin seeds
- Anything in the `#forge:seeds` tag

**One seed is consumed per craft.** A stack of 64 is 64 flowers' worth of reagent.

The machine will not match a recipe unless this slot has something in it, so an empty centre slot means an idle machine.

> [!info] Sourced
> Slot 0 validator: `stack.is(CommonTags.MECHANICAL_APOTHECARY_CATALYSTS)`, whose generated tag is `#botania:seed_apothecary_reagent` ([tag file](https://github.com/ChaoticTrials/BotanicalMachinery/blob/1.20.x/src/generated/resources/data/botanicalmachinery/tags/items/mechanical_apothecary_catalysts.json)); the Botania tag lists the four vanilla seeds plus `#forge:seeds` ([`seed_apothecary_reagent.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/tags/items/seed_apothecary_reagent.json)). `onCrafted` does `inventory.extractItem(0, 1, false)`.

### 3. Load the ingredients

The 4×4 grid on the left is **16 input slots**. Each slot takes up to **64** items, and only items that are valid in at least one petal apothecary recipe are accepted — the machine will not hold random junk.

Two useful consequences:

- **Stacks work.** One slot of 64 white petals is 64 white petals, not one.
- **Matching counts items, not slots.** A recipe needing four white petals can take all four from one slot; you do not need four separate slots.

Sixteen is the hand-fed apothecary's own limit, so every recipe that works in Botania's bowl fits this grid.

> [!info] Sourced
> Slot validator: `RecipeHelper.isItemValidInput(level.getRecipeManager(), BotaniaRecipeTypes.PETAL_TYPE, stack)` ([`LibX RecipeHelper`](https://github.com/moddingx/LibX/blob/1.20/src/main/java/org/moddingx/libx/crafting/RecipeHelper.java)). Stack limit 64 is `BaseItemStackHandler.Builder.defaultSlotLimit = 64`. `RecipeHelper.matches` counts stack sizes and its own doc comment says it "does not check that all ingredients are on different slots".

### 4. Read the outputs

Finished flowers go into the 2×2 output grid on the right — **4 output slots**, up to 64 each. Hoppers and pipes can pull from those slots. The machine also auto-pushes outputs into adjacent blocks on the config's `autoExportAllowed` list, which in this pack is AE2 pattern providers and their addon equivalents — **not** ordinary chests or hoppers.

If the four output slots have no room for the next result, the recipe stops matching and the machine waits. A farm with no output drain will fill four slots and stop.

> [!info] Sourced
> `firstOutputSlot = 17`, four output slots (`BaseItemStackHandler.builder(21).output(17, 18, 19, 20)`); `getExtracts` allows extraction from slots 17–20; `updateRecipe` requires `inventory.hasSpaceFor(resultItems, 17, 21)`. Auto-export allow-list: `config/botanicalmachinery/server.json5` (`ae2:pattern_provider`, `advanced_ae:*`, `expatternprovider:*`, `megacells:*`, `insaneae2addons:*`).

### 5. Let it cycle

Once the seed is present, the tank has at least 1,000 mB and the grid matches a recipe, the machine works:

1. Progress goes up **1 per tick**.
2. At **20 ticks** it crafts: one of each ingredient, one seed and **1,000 mB** of water are consumed.
3. The flower lands in an output slot and the machine starts again if the recipe still matches.

There is **no mana cost, no fuel and no heat**. It is not a mana receiver and cannot take a spark, so a mana network is irrelevant to it. It also has no redstone control: it runs whenever it can, and the comparator output is 15 only while progress is above zero.

> [!info] Sourced
> `getAndApplyProgressThisTick()` returns `1`; `getMaxProgress` is `WORKING_DURATION (20) × LibXServerConfig.WorkingDurationMultiplier.mechanicalApothecary`; the pack sets that multiplier to 1. `super(..., 0, 1, 17)` gives a mana capacity of 0, and `actAsMana()` returns `false`, so the mana capabilities are never exposed. `getComparatorOutput` returns 15 when progress > 0.

## What it can make

Anything of recipe type **`botania:petal_apothecary`**:

- Botania's generating flowers and functional flowers — the same recipes the hand-fed apothecary uses
- Addon flowers that register petal apothecary recipes, such as MythicBotany's

In this pack that includes the three recipes the pack rewrites:

| Flower | Ingredients | Reagent |
|---|---|---|
| **Hydroangeas** | 2 blue petals + 2 cyan petals + 1 lapis lazuli | any seed |
| **Pure Daisy** | 4 white petals + 1 bone meal | any seed |
| **Wither Aconite** (MythicBotany) | 1 `kubejs:wither_token` with `{self_aware:1b}` + 15 specific Botania/MythicBotany flowers | any seed |

The Wither Aconite recipe is exactly 16 ingredients, so it fills the grid. Its token's NBT is part of the match — a token without `self_aware:1b` will not craft it.

> [!info] Sourced
> `overrides/kubejs/server_scripts/mods_recipes/botania/add_pedestal_craft.js`: `botania:hydroangeas`, `botania:pure_daisy` and `mythicbotany:wither_aconite`, with the corresponding default recipes removed in `recipe_change/remove_recipes.js` (`botania:petal_apothecary/hydroangeas`, `botania:petal_apothecary/pure_daisy`, `mythicbotany:wither_aconite_petal_apothecary`). The machine reads the same `BotaniaRecipeTypes.PETAL_TYPE`.

## Compared with the Petal Apothecary

| | **Petal Apothecary** (Botania) | **Mechanical Apothecary** |
|---|---|---|
| Water | One bucket, held as a block state; a craft empties it | 8,000 mB tank; 1,000 mB per craft |
| Inputs | 16 slots, **one item each** | 16 slots, **stacks of 64** |
| Reagent | Must be the item that completes the recipe — thrown in last | Own slot, consumed per craft |
| Trigger | Item entity touches the bowl | Automatic, 20-tick cycle |
| Output | Item entity spawned above the block | Four output slots |
| Automation | Drop items in; no GUI | Pipes, hoppers, GUI |
| Speed | Instant once the reagent lands | 1 s per craft |
| Mana | None | None |
| Breaking it | Drops its contents | **Voids its contents** |
| Variants | 12 cosmetic variants | One block |

The hand-fed block is the early-game option and the only one rain can fill. The mechanical one is what you build when the recipe is needed more than once.

> [!info] Sourced
> [`PetalApothecaryBlockEntity`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/block_entity/PetalApothecaryBlockEntity.java): a 16-slot `SimpleContainer` with `getMaxStackSize() = 1`, crafting on the item entity that matches `recipe.getReagent()`, `setFluid(State.EMPTY)` after the craft, output spawned at Y+1.5. [`PetalApothecaryBlock`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/PetalApothecaryBlock.java): 12 `Variant`s, rain fill, `Containers.dropContents` on removal.

## In this pack

- **Version 1.20.1-3.0.10**, recipe unchanged.
- **Quest:** chapter **"Botanical Machinery + Extra"** (`botanic.snbt`, Production group, 74 quests) uses this block as its icon, and its first machine quest asks for it. The reward is a `kubejs:apotheotic_coin`.

> [!warning] Correction — 2026-12-23
> This line previously gave the position as "chapter 28 of 44" (ForgeBase). The 0.0.53.3 instance has **43** chapter files in `config/ftbquests/quests/chapters/`; `botanic.snbt` is `order_index: 3` in group `29543B666C58207C` (Production) and its 74-quest count matches.
- **The quest text is the water warning:** *"Can't provide water via AE2 so provide it with water somehow and delete the water from the pattern."* Plan a separate water line for any AE2/RS autocrafting setup.
- **The speed multiplier is 1**, so 20 ticks per craft is the real figure here.
- **It is the first rung of the apothecary ladder:** the Basic Apothecary from Botanical Extra Machinery Reforged is built from it. See [[Botanical Machinery]] for the tier table.

> [!info] Sourced
> `config/ftbquests/quests/chapters/botanic.snbt` (chapter id `185D6EBA2956F921`, icon `botanicalmachinery:mechanical_apothecary`, first machine task `botanicalmachinery:mechanical_apothecary`); `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.botanic.quest1.description1`); `config/botanicalmachinery/server.json5` (`mechanicalApothecary: 1`). Quest count and position: [ForgeBase — Botanical Machinery guide](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-machinery). Basic Apothecary recipe: [ForgeBase — Botanical Extra Machinery Reforged](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-extra-machinery-reforged).

## Pitfalls

- **Breaking it destroys everything inside.** Water and all 21 slots are gone; the block's `shouldDropInventory` is `false` and LibX only drops contents when it is `true`. Empty it before moving it.
- **Four output slots are the throughput limit.** With no drain it fills those slots (up to 64 flowers each) and stops; auto-export only reaches the allow-listed blocks.
- **An empty seed slot stops it.** The recipe is not even matched without a reagent.
- **Below 1,000 mB it stops.** The check is `fluid.getAmount() >= BUCKET_VOLUME`; top up before a long run.
- **Water cannot be pumped out.** Do not put it on a network expecting a water source.
- **It is one craft at a time.** The Extramachinery tiers are the parallel versions (4/8/16/32 at once).
- **It only runs apothecary recipes.** Runes, mana infusion, brews and Pure Daisy conversions are different machines.
- **AE2 cannot fill it through a crafting pattern** — the pack's own quest text says to keep water off the pattern.
- **The Wither Aconite token needs its NBT.** `self_aware:1b` is part of the ingredient match.

## Sources

| Source | Supports |
|---|---|
| [`BlockEntityMechanicalApothecary.java`](https://github.com/ChaoticTrials/BotanicalMachinery/blob/1.20.x/src/main/java/de/melanx/botanicalmachinery/blocks/tiles/BlockEntityMechanicalApothecary.java) | Tank, slots, per-craft costs, timing, no-mana behaviour, output handling |
| [`BlockMechanicalApothecary.java`](https://github.com/ChaoticTrials/BotanicalMachinery/blob/1.20.x/src/main/java/de/melanx/botanicalmachinery/blocks/BlockMechanicalApothecary.java) · [`ContainerMenuMechanicalApothecary.java`](https://github.com/ChaoticTrials/BotanicalMachinery/blob/1.20.x/src/main/java/de/melanx/botanicalmachinery/blocks/containers/ContainerMenuMechanicalApothecary.java) | Bucket fill before GUI, facing, slot layout (4×4 input, centre seed, 2×2 output) |
| [`WorkingTile.java`](https://github.com/ChaoticTrials/BotanicalMachinery/blob/1.20.x/src/main/java/de/melanx/botanicalmachinery/blocks/base/WorkingTile.java) · [`RecipeTile.java`](https://github.com/ChaoticTrials/BotanicalMachinery/blob/1.20.x/src/main/java/de/melanx/botanicalmachinery/blocks/base/RecipeTile.java) · [`BotanicalTile.java`](https://github.com/ChaoticTrials/BotanicalMachinery/blob/1.20.x/src/main/java/de/melanx/botanicalmachinery/blocks/base/BotanicalTile.java) | Progress, recipe matching, output space, auto-export, mana capability gate |
| [`mechanical_apothecary.json`](https://github.com/ChaoticTrials/BotanicalMachinery/blob/1.20.x/src/generated/resources/data/botanicalmachinery/recipes/mechanical_apothecary.json) · [catalyst tag](https://github.com/ChaoticTrials/BotanicalMachinery/blob/1.20.x/src/generated/resources/data/botanicalmachinery/tags/items/mechanical_apothecary_catalysts.json) | Crafting recipe and the reagent tag |
| [Lexica entry](https://github.com/ChaoticTrials/BotanicalMachinery/blob/1.20.x/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/botanicalmachinery/mechanical_apothecary.json) · [`en_us.json`](https://github.com/ChaoticTrials/BotanicalMachinery/blob/1.20.x/src/main/resources/assets/botanicalmachinery/lang/en_us.json) | The mod's own description: *"An improved version of the Apothecary that uses water, seeds and ingredients to create all the flowers your heart desires."* |
| [Botania `PetalApothecaryBlockEntity`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/block_entity/PetalApothecaryBlockEntity.java) · [`PetalApothecaryBlock`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/PetalApothecaryBlock.java) · [seed tag](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/tags/items/seed_apothecary_reagent.json) | The hand-fed baseline and the reagent list |
| [LibX `BlockBE`](https://github.com/moddingx/LibX/blob/1.20/src/main/java/org/moddingx/libx/base/tile/BlockBE.java) · [`BaseItemStackHandler`](https://github.com/moddingx/LibX/blob/1.20/src/main/java/org/moddingx/libx/inventory/BaseItemStackHandler.java) · [`RecipeHelper`](https://github.com/moddingx/LibX/blob/1.20/src/main/java/org/moddingx/libx/crafting/RecipeHelper.java) | Drop-on-break rule, 64-item slot limit, item-count matching |
| [0.0.53.2 pack zip](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip) | `botanicalmachinery/server.json5`, `add_pedestal_craft.js`, `remove_recipes.js`, `botanic.snbt`, `ftbquestlocalizer` text |
| [ForgeBase — Mechanical Apothecary](https://forgebase.johnhalls.com/projectinfinity/items/botanicalmachinery/mechanical_apothecary) · [Botanical Machinery guide](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-machinery) | Pack recipe status, quest chapter, version, config values |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `config/botanicalmachinery/server.json5` line 63 has `mechanicalApothecary: 1`; `kubejs/server_scripts/mods_recipes/botania/add_pedestal_craft.js` carries the `botania:hydroangeas`, `botania:pure_daisy` and `mythicbotany:wither_aconite` recipes (Wither Aconite: token with `{self_aware:1b}` + 15 flowers); `kubejs/server_scripts/recipe_change/remove_recipes.js` lines 407/427/428 remove the three default recipes; `config/ftbquests/quests/chapters/botanic.snbt` has id `185D6EBA2956F921` and icon `botanicalmachinery:mechanical_apothecary`.

## Related

- [[Botanical Machinery]] — the mod page and the rest of its machines
- [[Mekanism]] — the Electric Pump's full section
- [[Tips]] — the short version, including the water supply
- [[Flowers]] — how flowers are made and filed
- [[Generating Flowers]] · [[Producing Flowers]] — the recipes it runs
- [[Home]]
