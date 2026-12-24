---
type: reference
title: Alchemical Reaction Chamber
summary: "ARC block: 200-tick processor, five output slots, two tanks, tools, crafting and feeding it with routing nodes."
keywords:
  - arc
  - alchemical reaction chamber
  - processor
  - hydration cell
  - tool
  - fluid
mod: Blood Magic
mod_version: 3.3.8-50
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/blood-magic
  - arc
---

# Alchemical Reaction Chamber

> [!abstract] In one line
> ARC block: 200-tick processor, five output slots, two tanks, tools, crafting and feeding it with routing nodes.

The **Alchemical Reaction Chamber** (ARC) is Blood Magic's one-block processor: an input item, a **tool**, and optionally a fluid go in; items and sometimes fluid come out. It has five output slots and two internal 20-bucket tanks, and it runs on a 200-tick cycle at ×1 speed.

It is not the [[Alchemy arrays|Alchemy Array]]; the ARC is a machine block, the array is a drawn circle.

**Craft:** 3 stone across the top; Imbued Slate + a **Blood Orb of tier 3 or higher** (Magician's, Master or Archmage) + Imbued Slate; Iron Block + Furnace + Iron Block. The orb is a **crafting remainder** and is returned.

## On this page

- [[#The two JEI categories]]
- [[#How the ARC chooses]]
- [[#Slot and face layout]]
- [[#Tools]]
- [[#Pack notes]]
- [[#Recipe anatomy]]
- [[#Sources]]
- [[#Related]]

## The two JEI categories

JEI lists the ARC twice, and they are different things:

| | **ARC Recipe** | **ARC Furnace Recipe** |
|---|---|---|
| What it is | a custom `bloodmagic:arc` recipe | a view of **vanilla `minecraft:smelting`** recipes |
| Tool required | the recipe's ARC tool tag — cutting fluid, explosive, resonator, reverter or hydrate | a **furnace-tagged** tool — Lava Crystal or Primitive Fuel Cell |
| Fluid | optional input and/or output | none |
| Outputs | main output + up to **3 bonus rolls**, plus optional fluid | the single smelting result |
| Time | 200 ticks × tool speed | 200 ticks × tool speed |
| Tool cost | 1 durability per craft | 1 durability (fuel cell) or **50 LP** (Lava Crystal) per smelt |
| Example | Iron Ore + Cutting Fluid → **3 Iron Sand** | Iron Ore → **1 Iron Ingot** |

The **ARC Furnace** category is not a separate recipe file or machine. It is the vanilla smelting list, shown because the ARC can run those recipes when you give it a furnace tool.

## How the ARC chooses

Each tick the block does this, in order:

1. Look for an **ARC recipe** matching the input, the tool and the tank fluid. If one is craftable, run it.
2. If no ARC recipe matches, and the tool is in `#bloodmagic:arc/furnace`, look up a **vanilla smelting** recipe for the input and run that.
3. If neither matches, progress resets to 0.

That order matters: if an item has both an ARC recipe and a smelting recipe, the ARC recipe wins when the right tool is in the slot. The furnace fallback is for items with no ARC recipe — or for when you deliberately fit a furnace tool.

## Slot and face layout

```
              TOP: tool only
                 ┌────────────────┐
   SIDES ───────▶│ 0  TOOL        │
   input +       │ 6  INPUT       │
   bucket slots  │ 7  INPUT BUCKET│
                 │ 8  OUTPUT BUCKET│
                 ├────────────────┤
                 │ 1..5 OUTPUTS   │──────▶ BOTTOM: extract only
                 └────────────────┘
```

- **Five output slots.** The craft checks that **every possible bonus output** fits, not just the guaranteed one, so a nearly full output area stalls the machine.
- **Tanks:** 20,000 mB in and 20,000 mB out; pipes can use the fluid capability, and slots 7/8 handle buckets.
- **Progress resets** the moment the recipe stops matching — pulling the input mid-craft wastes the work.
- **Tool durability:** 1 point per craft; Unbreaking can skip it. The code only reads Unbreaking — the guide's mention of Mending does not apply here (**My inference**). At max damage the tool is deleted.

### Feeding it from an item pipe (Flowline)

The face rules above are hardcoded, not configurable — unlike the Alchemy Table, the ARC has no face buttons. That makes piping mistakes look like a broken machine:

| Where the pipe meets the ARC | What happens to items |
|---|---|
| **Top** | They must be an ARC tool to enter slot 0. Ore, dust and buckets are refused, so nothing moves. |
| **Bottom** | Outputs only, and insertion there is refused outright. |
| **Any side** | Accepted into slot 6 (the input), or 7/8 if the item is a fluid container. This is the only working feed. |

On the Flowline side, every pipe face starts as **Insert**; the wrench cycles **Insert → Extract → disconnected**. A face that has been wrenched to Extract is a pull face, so it will never feed the input. Note that a side face cannot pull items from the ARC at all — only the bottom does (next section). An insert filter, a low **Max ≤** or **Overflow** on that face all read the same way — nothing arrives.

Which symptom you have says which half is wrong:

- **Items still in the pipe or the source** — the face is wrong, or the pipe side is not Insert.
- **Items sitting in the ARC's input slot, no craft** — the recipe is missing a piece (a tool of the right tag, the fluid) or the output area cannot fit every bonus roll.

The quick test is to shift-click an item straight into the input slot by hand: if the machine takes it and the pipe will not, the pipe is pointing at the top or the bottom.

> [!info] Sourced
> [`TileAlchemicalReactionChamber.java` L466-L505](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemicalReactionChamber.java#L466-L505) — `getSlotsForFace`, `canPlaceItemThroughFace` and `canTakeItemThroughFace`. The handlers really are per-face: [`TileInventory.java` L265-L312](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileInventory.java#L265-L312) builds a `SidedInvWrapper` for each direction. Flowline's side model and wrench cycling are from its in-game guide ([Patchouli text, English original](https://piglinmine.com/mod/flowline/book/flowline/guide/basics/first_network), a third-party mirror) and the [CurseForge project page](https://www.curseforge.com/minecraft/mc-mods/flowline). Flowline is not documented on Modrinth and has no public source repository.

### Collecting outputs from an item pipe (Flowline)

Outputs can only be pulled from the **bottom face**. There the item handler exposes slots 1–5, the five output slots. On the sides it exposes slots 6–8 (input and buckets), and on the top only slot 0 (the tool); none of those slots allow extraction. A pipe attached to a side or the top therefore sees an inventory it cannot pull from, whatever the pipe face is set to.

- Connect the pipe to the **bottom** of the ARC and sneak-right-click that pipe face with the Flowline Wrench until it is **Extract** (every face starts as Insert).
- Check that Extract side's screen: redstone mode (a "needs signal" mode with no signal stops it), **Keep ≥** at 0 so it leaves none of the outputs behind, and an extract filter, if any, that matches the outputs. The header shows whether the side is Working, Asleep, Waiting, Stuck or Idle.
- The pipe's destination faces elsewhere in the network still need to be **Insert** (the default) to accept the items.

> [!info] Sourced
> [`TileAlchemicalReactionChamber.java` L466-L505](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemicalReactionChamber.java#L466-L505) — `getSlotsForFace` returns `{1..5}` for `DOWN`, `{0}` for `UP` and `{6,7,8}` otherwise; `canTakeItemThroughFace` is true only for slots 1–5. [`TileInventory.java` L265-L312](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileInventory.java#L265-L312) wraps each direction in a `SidedInvWrapper`, whose slot list is `getSlotsForFace(side)`. Extract-side controls and status text: Flowline's in-game guide ([Extract and Insert](https://piglinmine.com/mod/flowline/book/flowline/guide/sides/modes), [Pacing](https://piglinmine.com/mod/flowline/book/flowline/guide/sides/pacing)).

### Feeding it with Blood Magic routing nodes

The same face rules decide where a [[Routing nodes|routing network]] node has to sit:

- **Output Routing Node in the block directly above the ARC** — filter on its **Down** side (the side whose button shows the ARC) holding a Standard Item Filter with the tool. For the **Primitive Hydration Cell**, the top face accepts it: `bloodmagic:primitive_hydration_cell` is in `#bloodmagic:arc/hydrate`, which `#bloodmagic:arc/tool` includes.
- **Input Routing Node beside the source chest** — filter on the side facing the chest.
- A node on a **side** of the ARC sends the tool to slot 6 (the input), not slot 0; a node **below** cannot insert at all. A side with no filter moves nothing, and every node must be linked to the Master with the Node Router.

> [!info] Sourced
> The face table above is [`TileAlchemicalReactionChamber.java` L466-L505](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemicalReactionChamber.java#L466-L505). The tag chain: [`arc/tool.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/tags/items/arc/tool.json) lists `#bloodmagic:arc/hydrate`, and [`arc/hydrate.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/tags/items/arc/hydrate.json) lists `bloodmagic:primitive_hydration_cell`. Node filters and linking: [[Routing nodes]].

## Tools

| Tool | Uses | Speed | Bonus-output multiplier | Recipe tag |
|---|---|---|---|---|
| Basic Cutting Fluid | 64 | ×1 | ×1 | `arc/cuttingfluid` |
| Intermediate Cutting Fluid | 256 | ×1.5 | ×1 | `arc/cuttingfluid` |
| Advanced Cutting Fluid | 1024 | ×2 | ×2 | `arc/cuttingfluid` |
| Explosive Powder | 64 | ×1 | ×1 | `arc/explosive` |
| Reinforced Explosive Cell | 256 | ×1.5 | ×1 | `arc/explosive` |
| Hellforged Explosive Cell | 1024 | ×2 | ×2 | `arc/explosive` |
| Crystal Resonator | 64 | ×1 | ×1 | `arc/resonator` |
| Reinforced Resonator | 256 | ×1.5 | ×1 | `arc/resonator` |
| Hellforged Resonator | 1024 | ×2 | ×2 | `arc/resonator` |
| Sanguine Reverter | 32 | ×2 | ×1 | `arc/reverter` |
| Primitive Hydration Cell | 128 | ×1.5 | ×1 | `arc/hydrate` |
| Lava Crystal | — | ×1 | ×1 | `arc/furnace` |

The tool's **Demon Will type** only changes the block's front texture; it costs no will. The **Lava Crystal** in furnace mode is the one place the ARC touches LP: each smelt syphons **50 LP** from its bound network, and it refuses when the network cannot pay (nausea).

> [!info] Sourced
> Slots and tanks: [`TileAlchemicalReactionChamber.java` L54-L67](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemicalReactionChamber.java#L54-L67). The ARC-then-furnace branch is the tick loop at [L226-L300](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemicalReactionChamber.java#L226-L300); the furnace lookup is [L258-L290](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemicalReactionChamber.java#L258-L290). Progress is `DEFAULT_SPEED = 0.005` per tick ([L75](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemicalReactionChamber.java#L75)). Tool stats: [`BloodMagicItems.java` L277-L293](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BloodMagicItems.java#L277-L293). The two JEI categories are [`ARCRecipeCategory.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/compat/jei/arc/ARCRecipeCategory.java) and [`ARCFurnaceRecipeCategory.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/compat/jei/arc/ARCFurnaceRecipeCategory.java) (the latter builds its list from `SmeltingRecipe`).

## Pack notes

- **No ARC recipe override exists in the pack files.** ForgeBase's changes page lists several `arc/dustsfrom_*` recipes and one copper oxidation as rewritten, but the 0.0.53.2 zip contains no `bloodmagic:arc` recipe file and no KubeJS ARC recipe. **My inference:** the dump comparison is flagging tag/ingredient normalisation, not a real override.
- **Netherite reversion is removed** (`bloodmagic:arc/reversion/netherite_ingot`), so the Sanguine Reverter will not turn a Netherite Ingot back into scrap here.
- The pack's `remove_recipes.js` lists `bloodmagic:arcfurnace` under `removeRecipebyType`. That is the **JEI category id**, not a registered recipe type — there is no `bloodmagic:arcfurnace` recipe type for KubeJS to remove, so the vanilla smelting fallback still works (**My inference**).
- The **Primitive Fuel Cell** (128 uses, ×3) is in the furnace tag but has **no recipe** in this build; the practical furnace tool is the Lava Crystal.

## Recipe anatomy

An ARC recipe has: **input** (item or tag, with a count), **tool tag**, optional **input fluid**, a main output, optional **fluid output**, and up to three **bonus outputs** each with a chance and a `mainchance` that the tool's multiplier can improve. The block matches on the input count, the tool and the tank fluid.

Examples in this build: ore → 3 dust with cutting fluid; ore → 4 fragments with explosive; fragments → gravel with a resonator; netherrack → sulfur + 50 mB lava; wool → white wool with 333 mB water; copper → exposed copper; concrete powder → concrete.

## Sources

| Source | Supports |
|---|---|
| [Guide: Alchemical Reaction Chamber](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/utility/alchemical_reaction_chamber.json) | Uses, sidedness, tools |
| [`TileAlchemicalReactionChamber.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemicalReactionChamber.java) | Slots, tanks, tick order, furnace fallback, tool damage |
| [`RecipeARC.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/recipe/RecipeARC.java) | Recipe fields, bonus outputs |
| [`ARCFurnaceRecipeCategory.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/compat/jei/arc/ARCFurnaceRecipeCategory.java) | The furnace category is vanilla smelting |
| [`ItemLavaCrystal.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemLavaCrystal.java) | 50 LP per smelt |
| ForgeBase — [Blood Magic guide](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic) · [Alchemical Reaction Chamber](https://forgebase.johnhalls.com/projectinfinity/items/bloodmagic/alchemicalreactionchamber) | Pack recipes and changes |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/BloodMagic-1.18-1.20.1-3.3.8-50.jar` holds 101 `data/bloodmagic/recipes/arc/` recipes and `TileAlchemicalReactionChamber`; the instance's `kubejs/data/bloodmagic/recipes/` contains only `altar/` and `meteor/` (no ARC recipe override); `kubejs/server_scripts/recipe_change/remove_recipes.js` line 604 lists `bloodmagic:arc/reversion/netherite_ingot` and line 698 lists `bloodmagic:arcfurnace`.

## Related

- [[Blood Magic]] — the mod's systems
- [[Soul network]] — the LP the Lava Crystal spends
- [[Alchemy arrays]] — the drawn circle, not the machine
- [[Demon Will crystals]] — another Blood Magic resource

Back to [[Blood Magic]] · [[Home]].
