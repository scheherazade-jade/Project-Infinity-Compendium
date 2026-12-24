---
type: reference
title: Alchemy arrays
summary: "Alchemy Array drawn with Arcane Ashes: base plus catalyst, transmutations and functional pads."
keywords:
  - alchemy array
  - arcane ashes
  - base
  - catalyst
  - sigil
  - teleposition
  - updraft
mod: Blood Magic
mod_version: 3.3.8-50
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/blood-magic
  - alchemy-arrays
---

# Alchemy arrays

> [!abstract] In one line
> Alchemy Array drawn with Arcane Ashes: base plus catalyst, transmutations and functional pads.

An **Alchemy Array** is a flat, one-block circle drawn on the ground with **Arcane Ashes**. You feed it two items — a **base** and a **catalyst** — and it either transmutes them into a result or becomes a permanent functional pad (movement, spikes, time control).

This is not the **[[Alchemical Reaction Chamber]]**. The ARC is a block machine with slots and tanks; the array is a drawn circle that consumes itself when it crafts.

```
Arcane Ashes ──use on a block face──▶ [ array block ]
                                            │ right-click with the base item
                                            ▼
                                     the design changes
                                            │ right-click with the catalyst
                                            ▼
                              200 ticks ──▶ output drops, array vanishes
```

## On this page

- [[#Getting the ashes]]
- [[#Drawing and using one]]
- [[#Crafting arrays (one-shot transmutations)]]
- [[#Functional arrays (permanent)]]
- [[#Pack notes]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## Getting the ashes

**Arcane Ashes** are made in the **Alchemy Table**: any redstone dust + any white dye + any gunpowder + any coal, **500 LP**, **200 ticks**, with a **Weak Blood Orb** in the table.

The ashes are a **20-use tool**. Each array you draw spends **1 durability**.

> [!info] Sourced
> [`alchemytable/arcane_ash.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/arcane_ash.json); the 20 uses are `ItemArcaneAshes`'s durability.

## Drawing and using one

1. **Draw it.** Right-click the **face of a block** with Arcane Ashes. The array is placed in the empty block next to that face, flat at the bottom of that block — click a wall face and it hangs in the air. It is set to face the direction you were looking; that matters for the movement arrays.
2. **Place the base.** Right-click the array with the **base item**. One item is taken from the stack and held in the array; if the base is part of a valid recipe, the circle's design changes to that recipe's pattern.
3. **Place the catalyst.** Right-click with the **catalyst item**. The array activates.
4. **Wait.** A crafting array takes **200 ticks (10 s)**. The output then drops at the centre of the array, the array block disappears, and one of each input is consumed. The binding array (Living Armour) takes **300 ticks (15 s)** and spawns visual-only lightning while it works.

If the pair is wrong, nothing happens — the items stay in the array. **Break the array** to get them back; breaking it at any point cancels the craft and drops the stored inputs. **Sneak + right-click does nothing**, so you cannot retrieve items that way.

## Crafting arrays (one-shot transmutations)

These consume the array when they finish and drop the result:

| Result | Base | Catalyst |
|---|---|---|
| **Divination Sigil** | Redstone Dust | Blank Slate |
| **Water Sigil** | Water Reagent | Blank Slate |
| **Lava Sigil** | Lava Reagent | Blank Slate |
| **Air Sigil** | Air Reagent | Reinforced Slate |
| **Mining Sigil** | Fast Miner Reagent | Reinforced Slate |
| **Sigil of Holding** | Holding Reagent | Infused Slate |
| **Living Helmet / Plate / Legs / Boots** | Binding Reagent | the matching **iron** armour piece |

The Living Armour pieces use the **binding array** — the same circle, but it runs for 15 seconds and calls lightning. The reagents themselves come from the **Alchemy Table** (the water, lava, air, holding, binding and sight reagents), so the LP cost sits in making the reagent, not in the array.

> [!info] Sourced
> The Divination Sigil's array is [`array/divinationsigil.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/array/divinationsigil.json) (base redstone, catalyst blank slate); the Living Armour pieces are [`array/living_helmet.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/array/living_helmet.json) and siblings, all using `bindingarray.png`. The 200/300-tick split is [`AlchemyArrayEffectCrafting.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/alchemyarray/AlchemyArrayEffectCrafting.java) and [`AlchemyArrayEffectBinding.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/alchemyarray/AlchemyArrayEffectBinding.java).

## Functional arrays (permanent)

These do not produce an item. Once the base and catalyst are in, the array stays and acts on whatever touches it. The items stay locked in the array until you break it.

| Array | Base | Catalyst | Effect |
|---|---|---|---|
| **Speed Array** | Feather | Redstone Dust | Throws entities horizontally in the array's facing direction |
| **Spike Array** | Cobblestone | Iron Ingot | **1 heart** of cactus-type damage to any living thing that steps in |
| **New Dawn** (day) | Coal | Coal | Advances time to the next sunrise, then vanishes |
| **True Twilight** (night) | Lapis Lazuli | Lapis Lazuli | Advances time to the next sunset, then vanishes |

The day and night arrays behave like slow one-shots: at tick 100 they stop dropping their ingredients and start moving the time, and at tick 200 they finish and remove themselves. The movement and spike arrays persist.

> [!info] Sourced
> Movement, spike, day and night effects: [`AlchemyArrayEffectMovement.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/alchemyarray/AlchemyArrayEffectMovement.java), `AlchemyArrayEffectSpike.java`, `AlchemyArrayEffectDay.java`, `AlchemyArrayEffectNight.java`. The registration that keeps functional arrays permanent is [`AlchemyArrayRegistry.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/core/registry/AlchemyArrayRegistry.java).

## Pack notes

- **The Updraft array is removed in this pack.** `bloodmagic:array/updraft` is deleted by the pack's `remove_recipes.js` (line 545), so Feather + Glowstone Dust does nothing here. The guide still documents it.
- **Arcane Ashes are unchanged** — the pack's alchemy-table recipe for them is the mod's own ([ForgeBase](https://forgebase.johnhalls.com/projectinfinity/items/bloodmagic/arcaneashes)).
- **JEI is the recipe list.** The Alchemy Array category shows every base/catalyst pair; you do not have to guess from this page.

## Pitfalls

- **Order matters.** The first item is the base, the second is the catalyst. Reversing them usually produces no match.
- **The output drops into the world**, at the array — pick it up before a hopper or a mob does.
- **The array is consumed on a successful craft.** Every craft costs another 1/20 of an Arcane Ashes.
- **Breaking the array returns the inputs**; there is no other way to take them out.
- **The facing is fixed when you draw it.** Movement arrays throw the way you were looking; redraw to change it.
- **The array has no LP cost of its own.** LP is spent making the ashes and the reagents, and later when a sigil is used.
- **It has no collision** — you can walk over it, which is exactly how the spike array catches you.

## Sources

| Source | Supports |
|---|---|
| [Guide: Alchemy Array Basics](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/alchemy_array/functional_arrays/arcane_ash.json) | Drawing, base, catalyst, design change |
| [Guide: Crafting with Arrays](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/alchemy_array/functional_arrays/crafting_array.json) | The transmutation behaviour |
| [Guide: Movement](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/alchemy_array/functional_arrays/movement_arrays.json) · [Spike](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/alchemy_array/functional_arrays/spike_array.json) · [Day/Night](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/alchemy_array/functional_arrays/time_arrays.json) | The functional arrays |
| [`ItemArcaneAshes.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemArcaneAshes.java) | Placing the array, 20 durability |
| [`BlockAlchemyArray.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BlockAlchemyArray.java) · [`TileAlchemyArray.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemyArray.java) | Base/catalyst slots, craft trigger, drops |
| [`BloodMagicRecipeRegistrar.getAlchemyArray`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/impl/BloodMagicRecipeRegistrar.java) | Partial match that changes the design on the base item |
| Pack `remove_recipes.js` | Updraft array removed |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `kubejs/server_scripts/recipe_change/remove_recipes.js` line 545 is `'bloodmagic:array/updraft'`; the jar still ships `data/bloodmagic/recipes/array/updraft.json`, and `remove_recipes.js` is the only file in the instance's `kubejs` tree that mentions `bloodmagic:array/`.

## Related

- [[Blood Magic]] — the mod's systems
- [[Soul network]] — where the LP comes from
- [[Building and activating rituals]] — the larger, structured cousin of the array
- [[Demon Will crystals]] — the other Blood Magic resource

Back to [[Blood Magic]] · [[Home]].
