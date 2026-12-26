---
type: reference
title: Potion Brewer
summary: "Industrial Foregoing's Potion Brewer: its six-step brewing slot sequence, water, blaze fuel, side configuration, and how to automate it on demand with an AE2 subnet and an Extended Pattern Provider."
keywords:
  - potion brewer
  - potion_brewer
  - industrial foregoing
  - brewing
  - potions
  - programmable potion brewer
  - extended pattern provider
  - pattern provider
  - subnet
  - ae2
  - storage bus
  - import bus
  - autocrafting
mod: Industrial Foregoing
mod_version: 1.20.1-3.5.28
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/industrial-foregoing
  - ae2
  - machine
  - guide
---

# Potion Brewer

> [!abstract] In one line
> Industrial Foregoing's Potion Brewer: its six-step brewing slot sequence, water, blaze fuel, side configuration, and how to automate it on demand with an AE2 subnet and an Extended Pattern Provider.

The **Potion Brewer** (`industrialforegoing:potion_brewer`) is Industrial Foregoing's automatic vanilla brewing stand. It fills glass bottles with water from its own tank, then applies the ingredients in its six **Brewing Input** slots **in order, left to right**, exactly like a brewing stand — one slot per brewing step, applied to up to 3 potions at once. Because its inputs and output live on different faces and the brewing slots are order-sensitive, the clean way to make it **programmable** (request any potion from the ME system on demand) is to put an **Extended Pattern Provider** on the main network and an **Interface + two Storage Buses** on a small subnet. That is what this note sets up.

## On this page

- [[#At a glance]]
- [[#How the brewer works]]
- [[#Side configuration — one component per face]]
- [[#The subnet and Extended Pattern Provider build]]
- [[#Encoding the potion patterns]]
- [[#Why the output needs an Import Bus, not a Storage Bus]]
- [[#Pitfalls and limits]]
- [[#Not observed in a running world]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block | `industrialforegoing:potion_brewer` — **Potion Brewer**, Industrial Foregoing 3.5.28 |
| Craft | shaped `PSP / BMB / GBG`: `P` = `forge:plastic` ×4, `S` = brewing stand, `B` = `forge:gears/gold` ×4, `M` = `industrialforegoing:machine_frame/advanced`, `G` = repeater ×2 → 1 Potion Brewer |
| Progress bar | one operation = **100 ticks (5 s)** at progress increase 1 (`getMaxProgress() = 100`) |
| Power | **80 FE/t** while a stage runs; **10,000 FE** internal buffer (read from `ResourcefulFurnaceConfig.maxStoredPower`) → **8,000 FE** per 100-tick stage |
| Water tank | **1,000 mB**, water only; the machine requires a **full** tank to fill bottles and **never drains it** |
| Blaze fuel | 1 slot, blaze powder only; one powder adds **+20** to a **0–100** bar (consumed while `progress + 20 ≤ 100`); each brew step needs progress > 0 and costs 1 → **1 powder = 20 brew steps** |
| Bottle input | 1 slot, glass bottles only; state 0 fills up to **3** bottles per operation from the tank |
| Brewing input | **6 slots in one row**, applied **left to right**, slot 0 first; one ingredient is consumed per brew step |
| Output | **3 slots**, each limited to **1 item**; max 3 potions held |
| Redstone | runs without a signal by default (Industrial Processing machine default) |
| Quest | *Industrial Foregoing* chapter asks for the block: *"With this machine you can automate brewing Potions"* |

> [!info] Sourced
> `industrial-foregoing-1.20.1-3.5.28.jar` → `com/buuz135/industrial/block/resourceproduction/tile/PotionBrewerTile.class` (constructor components, `canIncrease()`, `onFinish()`, `getTickPower()`, `createEnergyStorage()` referencing `ResourcefulFurnaceConfig.maxStoredPower`), `data/industrialforegoing/recipes/potion_brewer.json` (pattern `PSP/BMB/GBG`, tags `forge:gears/gold`, `industrialforegoing:machine_frame/advanced`, `forge:plastic`), lang `text.industrialforegoing.book.potion_enervator` (the book text quoted), patchouli `assets/industrialforegoing/patchouli_books/industrial_foregoing/en_us/entries/resource_production/potion_brewer.json`. Source read from `github.com/InnovativeOnlineIndustries/Industrial-Foregoing` branch `1.20`: `PotionBrewerTile.java`, `IndustrialProcessingTile.java`, `IndustrialMachineTile.java`. Config: `config/industrialforegoing/machine-resource-production.toml` → `ResourcefulFurnaceConfig.maxStoredPower = 10000`; the pack does not remove or override the recipe. Quest: `config/ftbquests/quests/chapters/industrial_foregoing.snbt` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.industrial_foregoing.quest23.description1`). 8,000 FE/stage is **My inference** (80 FE/t × 100 ticks).

## How the brewer works

The tile is an `IndustrialProcessingTile`: every **operation** runs a progress bar to 100 ticks, charging 80 FE/t, and then calls `onFinish()`. Its `state` field decides what the operation does:

1. **State 0 — fill bottles with water.** `canIncrease` requires the water tank to be **full (1,000 mB)** and at least one **glass bottle** in the bottle input slot. At the press of a button, `onFinish` inserts up to `min(3, bottles)` **Water Bottles** into the output slots (one per glass bottle) and consumes those glass bottles. Then `state` becomes 1. The tank is **checked but never drained** — fill it once to 1,000 mB and it stays full.
2. **States 1–6 — brew one slot each, in order.** State `s` uses **Brewing Input slot `s - 1`** (state 1 → slot 0, …, state 6 → slot 5). `canIncrease` requires `canBrew(state - 1)` — the ingredient in that slot must form a valid vanilla/Forge brewing recipe with the potions currently in the output slots — **and** blaze fuel progress > 0. `onFinish` calls `brewPotions`, which applies the ingredient to **all potions in the output slots** (up to 3), consumes **1** item from that slot, and costs **1** point of blaze fuel. `state` advances; after state 6 it wraps to 1.
3. **Stopping and resetting.** If the next slot is empty or its ingredient cannot brew the current potions, `canIncrease` is false and the machine waits with the potions sitting in the output slots. **Whenever the output slots become empty, `state` resets to 0** — so the next batch starts again with the water-bottle fill. Draining the finished potions is therefore what starts the next batch.

Consequences that shape the automation:

- A **batch is up to 3 potions**: 3 glass bottles in, 1 ingredient per step consumed for all 3, 3 potions out.
- The recipe **is the sequence of ingredients in brewing slots 0, 1, 2…**. The machine is programmable by putting the right ingredients in those six slots in the right order.
- **Blaze fuel is separate from the brewing ingredients.** The blaze input slot accepts only blaze powder, and each powder gives +20 to the bar (5 powders fill it to 100). The bar is topped up while space allows, and each brew step (states 1–6) costs 1; the water-fill step costs no blaze fuel. One powder = 20 brew steps.
- **Blaze Powder is also a brewing ingredient** (Awkward Potion → Potion of Strength). That is fine as long as the fuel slot is not part of the automated ingredient path — the build below keeps the fuel slot off the subnet.

### The lock button on the brewing slots

The six brewing slots sit in a `LockableInventoryBundle` with a lock button in the GUI. When locked, the machine snapshots the six slots as a **per-slot ghost filter**: each slot accepts only the exact same item (and tags) that was in it when locked, and empty locked slots accept nothing. That is useful for a **dedicated single-recipe brewer** (put one ingredient in each slot, lock, and the machine can never take an ingredient in the wrong slot), but it is fixed to that one sequence and is **not** what the programmable build uses — leave it **unlocked**.

> [!info] Sourced
> `PotionBrewerTile.java` (`canIncrease`, `onFinish`, `brewPotions`, `canBrew`, `state` handling, `blazeInput` filter `Items.BLAZE_POWDER`, `bottleInput` filter `Items.GLASS_BOTTLE`, `water` tank validator `Fluids.WATER` capacity 1000 with `Action.FILL`, `output` 3 slots `setSlotLimit(1)` and `setOutputFilter(... -> true)`), `IndustrialProcessingTile.java` (100-tick progress bar, 80 FE/t extraction via `getTickPower()`, addon handling), `IndustrialMachineTile.java` (`canAcceptAugment` accepts Speed / Efficiency / Processing / Range addons, one of each). Titanium `LockableInventoryBundle.java` (`updateFilter`: locked → `inventory.setInputFilter` matching `ItemStack.isSameItemSameTags(filter[slot], stack)`; unlocked → clears filter and restores the cached insert predicate). Lock button position and overlay (`LockableOverlayAddon`) in `PotionBrewerTile` constructor. `state` wrap: `if (state >= 7) state = 1` in both `canIncrease` and `onFinish`.

## Side configuration — one component per face

Industrial Foregoing machines use **Titanium** sided components. The Potion Brewer has five of them, colour-coded in its GUI:

| Component (GUI colour) | Slots | What it accepts / gives |
|---|---|---|
| **Brewing Input** (blue) | 6 in one row | any item going in; **cannot be extracted** by automation |
| **Blaze Input** (orange) | 1 | blaze powder only; **cannot be extracted** |
| **Bottle Input** (yellow) | 1 | glass bottles only; **cannot be extracted** |
| **Output** (magenta) | 3 (limit 1 each) | nothing can be inserted; **extractable** |
| **Water** tank (cyan) | 1,000 mB fluid | water only; fillable from outside |

By default **every component is enabled on every face**, and a face exposes all the components left enabled on it as **one combined item handler** in the order the components are registered: Brewing Input (6) → Blaze Input (1) → Bottle Input (1) → Output (3). An automation item inserted into a face therefore hits the 6-slot Brewing Input **first**, which accepts anything — including glass bottles and blaze powder, which you meant for other slots.

Each component has **six face buttons** in the GUI (front, back, left, right, top, bottom — relative to the block's facing direction). Clicking a button cycles that component's mode for that face: **Disabled** (red), **Enabled** (green), **Push** (yellow, the machine pushes out that side), **Pull** (blue, the machine pulls in from that side). The tooltips name the face and the action, and the component's tooltip uses the names above (`Brewing Input`, `Blaze Input`, `Bottle Input`, `Output`, `Water`).

**The rule for this build: give each component its own face.** On each face, set the four components you do not want there to **Disabled**, and keep the one you want **Enabled** (green). Do not use Push/Pull for the AE2 connections; they are the machine's own automatic transfer modes.

Then:

| Face (relative to the brewer) | Leave **Enabled** | Set all others to Disabled |
|---|---|---|
| Brewing face | **Brewing Input** | Blaze Input, Bottle Input, Output, Water |
| Bottle face | **Bottle Input** | Brewing Input, Blaze Input, Output, Water |
| Output face | **Output** | Brewing Input, Blaze Input, Bottle Input, Water |
| Blaze face | **Blaze Input** | Brewing Input, Bottle Input, Output, Water |
| Water face | **Water** | all item components |
| sixth face | nothing in particular | all components Disabled (the FE energy capability still accepts power on any side) |

> [!info] Sourced
> `PotionBrewerTile.java` constructor (`SidedInventoryComponent`s and `SidedFluidTankComponent`, their order of addition via `addBundle`/`addInventory`/`addTank`, input/output filters and predicates); `titanium-1.20.1-3.8.37.jar` → `SidedInventoryComponent` / `MultiInventoryComponent` (`getHandlersForSide` returns the face's enabled components in insertion order; `MultiInvCapabilityHandler` concatenates their slots in that order), `FacingUtil.Sideness` (`FRONT, BACK, LEFT, RIGHT, TOP, BOTTOM`), `IFacingComponent.FaceMode` (`NONE`, `ENABLED`, `PUSH`, `PULL`), lang tooltips `tooltip.titanium.facing_handler.{brewinginput,blazeinput,bottleinput,output,water}` and `{top,bottom,left,right,front,back}`. Titanium source read from `github.com/InnovativeOnlineIndustries/Titanium` branch `1.20`.

## The subnet and Extended Pattern Provider build

### Why this design

- The Potion Brewer needs **different items on different faces** (brewing ingredients in sequence on one face, glass bottles on another) and its **finished potions pulled from a third face**.
- A pattern provider pushes **all of one pattern's inputs together to a single adjacent target** — it cannot split one pattern across several faces. Pointed straight at the brewer it would put every input into whichever face it touches; with the brewing face enabled it would put glass bottles and blaze powder into brewing slots too.
- An **unconfigured ME Interface on a subnet** solves the routing: an Extended Pattern Provider on the main network pushes the pattern into the interface, and the provider **skips the interface and inserts into the subnet's storage**. The subnet's **storage buses** (each one on a different face of the brewer, with the face configuration above) are that storage, so each ingredient is routed by its filter and the machine's own slot predicates to the right face and slot.
- An **Extended Pattern Provider** holds up to **36 potion patterns** in one block on the main network, so any potion it has a pattern for can be requested from the ME terminal.

This is the subnet + Extended Pattern Provider route; the general rules are on [[Subnets]] and [[Extended Pattern Provider]].

### Parts list

**Main network**

| Part | Placement | Settings |
|---|---|---|
| **Extended Pattern Provider** (block or `ex_pattern_provider_part`) | On the main network cable, facing the subnet Interface | Push face set toward the interface with a **certus quartz wrench** (or use the flat part facing it); **Blocking Mode ON**; Lock Crafting = Never; holds the potion patterns |
| **ME Import Bus** | On the **Output face** of the brewer (face exposes only **Output**) | Filter = **only the finished potions you brew on this brewer**, exact entries, **no Fuzzy Card** |
| **ME Export Bus** (optional) | On the **Blaze face** of the brewer (face exposes only **Blaze Input**) | Filter = **blaze powder**; keeps the 1-slot fuel buffer topped up. Or simply keep blaze powder stacked there by hand |
| **Quartz Fiber** | Between a main-network cable and the subnet cable | Supplies AE power to the subnet without connecting the grids |
| FE power | Any face of the brewer (for example the sixth face, with all its components Disabled) | ≥ **80 FE/t** supply; the brewer's buffer is 10,000 FE |

**Subnet (ad-hoc, 3 channel-using devices — well under the 8-device limit)**

| Part | Placement | Settings |
|---|---|---|
| **ME Interface** (`ae2:interface` or the flat `ae2:cable_interface`) | On the subnet cable, with its face at the Extended Pattern Provider | **Leave all stock slots empty** — unconfigured is required for the provider to bypass it |
| **ME Storage Bus #1** | On the subnet cable, facing the brewer's **Brewing face** | **Inverter Card** + **1× glass bottle** in the filter (this turns the filter into a blacklist: everything is accepted *except* glass bottles); **Report Inaccessible Items: Yes**; access Bi-Directional (default); priority default |
| **ME Storage Bus #2** | On the subnet cable, facing the brewer's **Bottle face** | No filter needed (the machine's Bottle Input accepts only glass bottles); **Report Inaccessible Items: Yes**; access Bi-Directional (default) |

**Not on the subnet:** the Output face (main Import Bus pulls from it directly), the Blaze face (main Export Bus or manual), and the Water face (filled once).

### Step-by-step

1. **Place and configure the brewer.** Rotate it so the front faces you. In its GUI, use the six face buttons per component to leave **only Brewing Input on one face**, **only Bottle Input on another**, **only Output on another**, **only Blaze Input on another**, and **only Water on another** (see [[#Side configuration — one component per face]]).
2. **Fill the water tank to 1,000 mB once.** Use the Water face with a water bucket/fluid pipe or the tank's GUI interaction. It is never consumed; the assembly will not start while it is below 1,000 mB.
3. **Power the brewer** with an FE cable carrying at least 80 FE/t.
4. **Prepare the blaze fuel.** Put blaze powder into the Blaze Input slot (GUI or a main-network Export Bus filtered to blaze powder on the Blaze face). One powder is 20 brew steps.
5. **Build the subnet.** Run a subnet cable (different colour from your main cable) to the three brewer faces: Brewing face, Bottle face, and Interface position. Place the **flat ME Interface** on the subnet cable so its face touches where the Extended Pattern Provider will go, or use a full-block Interface touching only subnet cable and subnet devices. Place **Storage Bus #1** on the subnet cable facing the Brewing face and **Storage Bus #2** facing the Bottle face. Configure both: **Report Inaccessible Items: Yes**; on #1 add the **Inverter Card** and put **one glass bottle** in a filter slot.
6. **Power the subnet** with a **Quartz Fiber** from a main-network cable to the subnet cable (or give it its own energy acceptor). The subnet now uses 3 channels (interface + 2 storage buses).
7. **Place the Extended Pattern Provider on the main network** facing the Interface. Use a **certus quartz wrench** on the face that points at the interface so that is its only push face — this also stops it connecting the two networks on that face. (Using the flat `ex_pattern_provider_part` on a main cable achieves the same.)
8. **Place the ME Import Bus on the Output face** of the brewer, with its filter set to the finished potions (see [[#Why the output needs an Import Bus, not a Storage Bus]] and [[#Pitfalls and limits]] for the filter rule). Optionally place the Export Bus for blaze powder on the Blaze face.
9. **Encode the potion patterns** (see [[#Encoding the potion patterns]]) and put them in the Extended Pattern Provider. Switch the provider's **Blocking Mode ON**.
10. **Request a potion in the ME terminal.** The crafting CPU takes the pattern's inputs from the ME network, the Extended Pattern Provider pushes them into the interface, the subnet's storage buses place them on the brewer's faces, the brewer fills 3 water bottles and brews slot by slot, and the Import Bus pulls the finished potions into the ME network, where the waiting crafting CPU takes them and completes the craft.

> [!info] Sourced
> AE2 guide `items-blocks-machines/interface.md` (unconfigured interface bypass; "Make sure the provider is in directional or flat subpart mode and/or the interface is in flat subpart mode"), `items-blocks-machines/pattern_provider.md` (directional/flat variants, blocking mode, priority, one target per pattern), `items-blocks-machines/storage_bus.md` (filtering, inverter card, Report Inaccessible Items, cable subpart), `items-blocks-machines/quartz_fiber.md`; `PatternProviderLogic.java` (`pushPattern` picks one target that accepts all inputs; `getActiveSides` skips same-grid interfaces); `InterfaceLogic.java` (`getInventory` returns subnet storage only while unconfigured); `StorageBusPart.java` and `MEInventoryHandler.java` (`Report Inaccessible Items` controls whether unextractable machine slots are reported in `getAvailableStacks`). Blocking Mode's dependence on those reported slots is **My inference** from `PatternProviderLogic`'s blocking check (`adapter.containsPatternInput(patternInputs)`) and `MEInventoryHandler.getAvailableStacks`.

## Encoding the potion patterns

Every potion is one **Processing Pattern** encoded in a **Pattern Encoding Terminal**, placed in the Extended Pattern Provider. The pattern's **input order is the brewing order**: AE2 pushes processing-pattern inputs in the order of the input slots, and the subnet's brewing Storage Bus inserts them into the Brewing Input's slot 0, 1, 2… in that order. Put the ingredients in the input slots **in the order they are brewed**, and put the **3 glass bottles** anywhere after them (they are routed to the Bottle face, not the brewing slots — putting them last keeps the pattern easy to read).

| Field | Value |
|---|---|
| Pattern type | **Processing Pattern** |
| Inputs — brewing ingredients | **1×** each, in brewing order: step 1 in the first input slot, step 2 in the next, and so on. Order = the processing-pattern input slots in slot index order |
| Inputs — bottles | **3× glass bottle** (one stack of 3 in an input slot; the Bottle face accepts glass bottles only, and the brewer turns them into up to 3 water bottles at state 0) |
| Output | **3× the finished potion** (the Potion item with its potion NBT, dragged from JEI into the output slot; count 3) |
| Blank patterns | One encoded pattern per potion, inserted into the Extended Pattern Provider's 36 slots |

**Example patterns** (vanilla 1.20.1 brewing recipes — the same `BrewingRecipeRegistry` the Potion Brewer uses; the list is illustrative, not exhaustive):

| Potion to make | Brewing inputs, in this order | Inputs on the pattern | Output |
|---|---|---|---|
| **Awkward Potion** | Nether Wart | Nether Wart ×1, Glass Bottle ×3 | Awkward Potion ×3 |
| **Potion of Fire Resistance** | Nether Wart → Magma Cream | Nether Wart, Magma Cream, Glass Bottle ×3 | Fire Resistance ×3 |
| **Potion of Strength** | Nether Wart → Blaze Powder | Nether Wart, Blaze Powder, Glass Bottle ×3 | Strength ×3 |
| **Potion of Night Vision** | Nether Wart → Golden Carrot | Nether Wart, Golden Carrot, Glass Bottle ×3 | Night Vision ×3 |
| **Potion of Invisibility** | Nether Wart → Golden Carrot → Fermented Spider Eye | Nether Wart, Golden Carrot, Fermented Spider Eye, Glass Bottle ×3 | Invisibility ×3 |
| **Potion of Weakness** | Fermented Spider Eye (from the water bottles directly — no Nether Wart step) | Fermented Spider Eye, Glass Bottle ×3 | Weakness ×3 |
| **Extended Potion of Night Vision** | Nether Wart → Golden Carrot → Redstone Dust | Nether Wart, Golden Carrot, Redstone Dust, Glass Bottle ×3 | Night Vision (8:00) ×3 |
| **Splash Potion of Night Vision** | Nether Wart → Golden Carrot → Gunpowder | Nether Wart, Golden Carrot, Gunpowder, Glass Bottle ×3 | Splash Night Vision ×3 |
| **Lingering Potion of Night Vision** | Nether Wart → Golden Carrot → Gunpowder → Dragon's Breath | Nether Wart, Golden Carrot, Gunpowder, Dragon's Breath, Glass Bottle ×3 | Lingering Night Vision ×3 |

- **Maximum length:** vanilla potion chains top out at **5 brewing steps** (base ingredient + redstone/glowstone + gunpowder + Dragon's Breath), which fits the brewer's 6 input slots. A sixth slot exists but no vanilla chain needs it.
- **Batch size:** 3 bottles → 3 potions per craft request. If you prefer 1 potion per request, use 1 glass bottle and output 1 potion; the machine handles `min(3, bottles)`. The standard build uses 3.
- **NBT on outputs:** the output must be the exact potion variant (type and duration/level), which is why potions are dragged from JEI rather than typed by name.
- **`Blaze Powder` on Strength:** the pattern pushes 1 blaze powder as a brewing ingredient. It is routed to the **brewing face** (the brewing bus blacklist only rejects glass bottles; the bottle bus accepts only bottles) and lands in the next brewing slot. The **blaze fuel** slot is separate, kept stocked from the Blaze face outside the subnet.
- **How long a craft takes (base, no addons):** one 100-tick stage for the water-bottle fill, plus one 100-tick stage per brewing ingredient. Fire Resistance (2 ingredients) = 3 stages = **15 s** and **24,000 FE** for 3 potions; Lingering Night Vision (4 ingredients) = 5 stages = 25 s and 40,000 FE. **My inference** from the 100-tick progress bar and 80 FE/t draw in `PotionBrewerTile` / `IndustrialProcessingTile`. Speed/Efficiency addons shorten stages; the machine accepts one of each addon type (Speed, Efficiency, Processing, Range).

> [!info] Sourced
> Pattern order: AE2 source `appeng/crafting/pattern/AEProcessingPattern.java` (`pushInputsToExternalInventory` pushes in sparse-input order) and `appeng/menu/me/items/PatternEncodingTermMenu.java` (`encodeProcessingPattern` reads input slots in order). Potion brewer stages and bottle count: `PotionBrewerTile.java` (`onFinish`, `canIncrease`). Vanilla chains: Minecraft 1.20.1 `PotionBrewing` brewing recipes, called through Forge `BrewingRecipeRegistry` in `PotionBrewerTile.canBrew` / `brewPotions`. Addons: `IndustrialMachineTile.canAcceptAugment`.

## Why the output needs an Import Bus, not a Storage Bus

A processing pattern's result must be **inserted into the ME network** for the crafting CPU to accept it. AE2's autocrafting guide says so directly: *"The result of the craft is returned to the system somehow, be it by import bus, interface, or pushing the result back into a pattern provider. Note that an 'item entering system' event must occur, you can't just pipe the result into a chest with a storage bus on it."*

In AE2 15.4.12 the crafting service mounts a storage provider at the highest priority that intercepts **insert** calls and forwards matching items to any CPU waiting for them (`CraftingServiceStorage.insert` → `CraftingService.insertIntoCpus` → `CraftingCpuLogic.insert`). Making the potions *visible* through a storage bus (for example, a subnet Storage Bus on the Output face and a main-network Storage Bus on the subnet Interface) does not insert anything, so it does **not** finish the craft. The **main-network ME Import Bus on the Output face** does: it pulls the potions out of the Output slots and inserts them into the main network, where the waiting CPU takes them. That also drains the Output slots, which empties the output and resets the brewer to state 0 for the next batch.

> [!info] Sourced
> AE2 guide `assets/ae2/ae2guide/ae2-mechanics/autocrafting.md` (step 4, and processing patterns). AE2 source, branch `forge/1.20.1`: `appeng/me/service/helpers/CraftingServiceStorage.java` (`insert` → `craftingService.insertIntoCpus`), `appeng/me/service/CraftingService.java` (`insertIntoCpus` loop), `appeng/crafting/execution/CraftingCpuLogic.java` (`insert` checks `job.waitingFor`). Import bus pulling from a Forge item handler: `ImportBusPart.java` → `StackWorldBehaviors.createImportFacade` (Forge item handler strategy).

## Pitfalls and limits

- **The Import Bus filter is per potion, and intermediate potions pass through the Output slots.** While a craft runs, the Output slots hold **Water Bottles**, then **Awkward Potions**, then the potion after each brewing step. The Import Bus must import only the **finished potions** for this brewer; otherwise it pulls an intermediate out, empties the Output, resets the brewer to state 0 mid-craft and the craft stalls (the bottles are already used). So: **no Fuzzy Card** on that Import Bus (ignoring NBT would match every potion, including Water Bottles), and list only exact finished potions.
- **Do not brew a potion and a longer potion that passes through it on the same brewer.** If the filter contains a potion that is also an intermediate of another potion brewed on that same brewer — e.g. **Night Vision** and **Extended/Splash/Lingering Night Vision**, or **Awkward Potion** and anything — the Import Bus pulls the shorter potion the moment it appears during the longer craft, breaking the longer craft. Potions at the **same number of brewing steps** are never intermediates of one another, so the safe grouping is one brewer (or one Import Bus/filter set) per **depth**: e.g. all 2-step base potions together, all 3-step variants together (long/strong and splash base), all 4-step together, all 5-step together. If you want the whole family of one potion on demand, give each depth its own brewer. **My inference** from the machine's output-slot state machine and the Import Bus behaviour; not tested in game.
- **Blocking Mode is required.** Without it, a second batch's ingredients are pushed into the next free Brewing Input slots while the first batch is still waiting or brewing, mixing the slot sequences. With **Blocking Mode ON**, the Extended Pattern Provider checks the subnet storage for any of its pattern inputs and waits until the previous batch's ingredients and bottles are consumed. This only works because both subnet Storage Buses have **Report Inaccessible Items: Yes** — the machine does not allow extraction from those slots, and with the default setting the storage bus would not report their contents to the blocking check. **My inference** from AE2 source (`StorageBusPart`, `MEInventoryHandler`) and `PatternProviderLogic`.
- **Keep the Blaze face off the subnet.** The fuel slot is not consumable by the pattern route and stays topped up; if it were exposed to subnet storage, the pattern input **Blaze Powder** (for Potion of Strength) would be seen sitting there forever and blocking mode would never release. Keeping blaze fuel on the Blaze face outside the subnet avoids this.
- **Keep the Water tank off the subnet too.** Fill it once to 1,000 mB; it never drains, so it needs no automation and no storage bus.
- **Keep the Interface unconfigured.** Setting a stock item in the Interface disables both special interactions: the Extended Pattern Provider stops bypassing it and a Storage Bus on it would see only the Interface's own slots.
- **Make the provider directional or flat.** A normal (all-sides) Extended Pattern Provider touching the full-block Interface joins the main and subnet grids. Use the certus quartz wrench on the face pointing at the interface, or use the flat part / flat interface.
- **Requests overlapping across different-length recipes.** A single crafting CPU handles one request at a time, so queued potion requests run one after another and the next request only starts once the previous craft's potions have been imported (which empties the Output and resets the brewer). Sharing the brewer between many CPUs lets a request for a longer-chain potion overlap a shorter one and can leave the machine in the wrong state. Keep the potion brewer on a single CPU (or serialise requests) and respect the depth rule above. **My inference** from `CraftingCpuLogic` and the brewer's `state` machine.
- **No potion is crafted just by having its ingredients.** Like any processing pattern, the system only produces the potion when you request the encoded potion (and the output must come back through an Import Bus). The Extended Pattern Provider has 36 slots; add a pattern for each potion, and more providers if you exceed 36 patterns or need more parallel brewers.

## Not observed in a running world

The recipe, slot and face layout, state machine, power/timing, filters, pattern-order mechanics and AE2 subnet behaviour above come from reading the installed 0.0.53.3 jars, the mods' source code on GitHub, and AE2's and ExtendedAE's in-game guides. None of this build was placed or run in a world yet. In particular the Import Bus filter rule (same-depth grouping, no Fuzzy Card), the blocking-mode dependence on **Report Inaccessible Items: Yes**, and the single-CPU serialisation advice are **My inference** from the code and guide, not measurements.

## Sources

| Source | Supports |
|---|---|
| `industrial-foregoing-1.20.1-3.5.28.jar` (local 0.0.53.3 Prism instance) | `PotionBrewerTile.class`, `PotionBrewerBlock.class`; recipes `data/industrialforegoing/recipes/potion_brewer.json`; patchouli `resource_production/potion_brewer.json`; lang (`text.industrialforegoing.book.potion_enervator`, block name) |
| `titanium-1.20.1-3.8.37.jar` (local instance) | `SidedInventoryComponent`, `MultiInventoryComponent`, `SidedFluidTankComponent`, `LockableInventoryBundle`, `FacingUtil`, `IFacingComponent.FaceMode`, lang tooltips |
| `github.com/InnovativeOnlineIndustries/Industrial-Foregoing`, branch `1.20` | `PotionBrewerTile.java`, `IndustrialProcessingTile.java`, `IndustrialMachineTile.java` |
| `github.com/InnovativeOnlineIndustries/Titanium`, branch `1.20` | `SidedInventoryComponent.java` / `MultiInventoryComponent.java` / `LockableInventoryBundle.java` / `FacingUtil.java` (face modes, additive handler, lock filter) |
| `appliedenergistics2-forge-15.4.12.jar` (local instance) + AE2 source branch `forge/1.20.1` | `ae2guide/ae2-mechanics/autocrafting.md`, `items-blocks-machines/{interface,pattern_provider,storage_bus,quartz_fiber}.md`; `PatternProviderLogic.java`, `PatternProviderTargetCache.java`, `InterfaceLogic.java`, `StorageBusPart.java`, `MEInventoryHandler.java`, `AEProcessingPattern.java`, `ProcessingPatternEncoding.java`, `PatternEncodingTermMenu.java`, `CraftingCpuLogic.java`, `CraftingServiceStorage.java`, `CraftingService.java`, `ImportBusPart.java`, `IOBusPart.java` |
| `config/industrialforegoing/machine-resource-production.toml` (local instance) | `ResourcefulFurnaceConfig.maxStoredPower = 10000`; no `[PotionBrewerConfig]` section |
| Pack 0.0.53.3 files (local instance) | `config/ftbquests/quests/chapters/industrial_foregoing.snbt` (Potion Brewer task `industrialforegoing:potion_brewer`), `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (quest 23 description), `kubejs/server_scripts/recipe_change/remove_recipes.js` (no potion brewer entry) |
| Vanilla Minecraft 1.20.1 | `PotionBrewing` brewing recipes (via Forge `BrewingRecipeRegistry` used by `PotionBrewerTile`) |

## Related

- [[Applied Energistics]] — AE2 hub note for this pack
- [[Subnets]] — subnet rules, interface bypass, quartz fiber, channel budget
- [[Extended Pattern Provider]] — the 36-slot pattern provider used on the main side
- [[Stasis Chamber]] — another Industrial Foregoing machine in the pack
- [[Index for agents]] — where answers live in the vault
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
