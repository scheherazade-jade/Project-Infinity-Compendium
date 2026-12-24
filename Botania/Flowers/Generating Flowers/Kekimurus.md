---
type: block
subtype: generating-flower
title: Kekimurus
summary: "Kekimurus: placed cake, 1,800 mana per slice, 4 s per slice, 11x11x11 range."
keywords:
  - kekimurus
  - cake
  - mana
  - botania
  - slice
mod: Botania
mod_version: 1.20.1-456-FORGE
block_id: botania:kekimurus
block_ids:
  - botania:kekimurus
  - botania:floating_kekimurus
world: Overworld
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/botania
  - generating-flower
  - mana
---

# Kekimurus

> [!abstract] In one line
> Kekimurus: placed cake, 1,800 mana per slice, 4 s per slice, 11x11x11 range.

The **Kekimurus** eats **placed cake**, one slice at a time, and is the steadiest of the simple mana generators: **1,800 mana per slice**, one slice every four seconds, seven slices to a cake. It is also the least fussy about *where* the cake is — any cake in an 11×11×11 box is food, including the one on your table.

## On this page

- [[#At a glance]]
- [[#How it eats]]
- [[#Cake economics]]
- [[#Making one]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block / item id | `botania:kekimurus` · floating: `botania:floating_kekimurus` |
| Kind | Generating flower — mana buffer, needs a spreader |
| Mana buffer | **9,001** |
| Fuel | **Cake blocks** (not cake items) |
| Payout | **1,800** per slice; **12,600** per full cake |
| Rate | One slice per **80 ticks (4 s)** → **450 mana/s** while cake lasts |
| Range | **5 blocks** in every direction — an 11×11×11 box |
| Gate | It only eats while the buffer has room for **1,800** |
| Per cake | **7 slices**, then the block is removed |

## How it eats

Every 80 ticks it scans the 11×11×11 box for a `CakeBlock`, takes **one slice**, and stops for that cycle:

1. The cake's **bites** counter goes up by one; on the seventh slice (`bites + 1 > 6`) the block is removed.
2. It plays an eat sound and a block-break particle effect at the cake's position.
3. **1,800 mana** is added to the buffer.
4. If the buffer had less than 1,800 of free space, the flower **waits** — the cake is untouched, and no slice is wasted.

Two consequences worth internalising:

- **The cake must be a block in the world.** A cake item in a chest or on the floor is invisible to it.
- **It takes the first cake it finds**, in the scan order, one slice at a time. Several cakes in range do not increase the rate — the flower is limited by the 80-tick cycle, not by the cake supply.

> [!info] Sourced
> [`KekimurusBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/KekimurusBlockEntity.java): `RANGE = 5`, `mana = 1800`, `ticksExisted % 80 == 0`, the `getMaxMana() - getMana() >= mana` gate, the `CakeBlock.BITES` increment and `removeBlock` past six, `getMaxMana() = 9001`. The Lexica's `botania.page.kekimurus0` is the "will eat any placed in its vicinity" line.

## Cake economics

| | Value |
|---|---|
| One slice | 1,800 mana |
| One cake (7 slices) | **12,600 mana** over **28 s** |
| Sustained rate | **450 mana/s** per flower |
| Cakes per hour at full tilt | ~128 |
| With Enchanted Soil | ~**900/s**, a cake every 14 s |

The cake itself is the vanilla shaped recipe — **3 milk buckets, 2 sugar, 1 egg, 3 wheat** — so a Kekimurus farm is really a cow-and-chicken operation with a sugar-cane and wheat farm behind it. The buckets come back, which is the only mercy in the chain.

**Enchanted Soil doubles it**, and for a slightly unusual reason: the soil makes the flower tick twice per game tick, and `ticksExisted` is incremented inside `tickFlower`, so 80 ticks pass in 40 real ticks. The slice still costs the same and still takes 80 ticks of the flower's own clock — the clock just runs twice as fast.

## Making one

**Petal Apothecary** (any seed reagent in the bowl):

| Ingredient | Count |
|---|---|
| Any **white** petal | 2 |
| Any **orange** petal | 2 |
| Any **brown** petal | 2 |
| **Rune of Gluttony** | 1 |
| **Pixie Dust** | 1 |

The Rune of Gluttony makes this a mid-tier flower, and the Pixie Dust puts it behind the Alfheim portal — see [[Elven Gateway Core]]. The Floating Kekimurus is the usual shapeless craft, and the pack adds the reverse (floating → normal) for every flower.

> [!info] Sourced
> Recipe: [`petal_apothecary/kekimurus.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/kekimurus.json). In-pack: ForgeBase's [Kekimurus page](https://forgebase.johnhalls.com/projectinfinity/items/botania/kekimurus) reports the petal recipe as the mod's own at 0.0.53.2; the floating reversal comes from `reverse_floating.js`. ProjectE gives it **EMC 16**, and no quest asks for it.

## Pitfalls

- **It eats decorative cake.** Any cake block in the box is fuel, including a display cake in a kitchen. Keep cakes out of range unless they are feed.
- **Cake items are not food.** It only eats placed blocks, so a dropper cannot feed it and neither can a chest.
- **The buffer has to have room.** With 9,001 mana stored it stops at five slices and waits; a bound spreader keeps it going.
- **More cakes does not mean more mana.** The 80-tick cycle is the limit; extra cakes just sit there.
- **The cake disappears slice by slice.** Seven slices, then the block is gone — do not build the farm expecting the cake to be reused.
- **Enchanted Soil doubles the speed, not the payout.** Use it for rate, not for efficiency.
- **The Greenhouse is the lossy alternative.** `botanicalextramachinery:greenhouse` pays **7,200 per full cake** — less than half what this flower gets out of one; see [[Mana generation]].

## Sources

| Source | Supports |
|---|---|
| Lexica: [Kekimurus](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/generating_flowers/kekimurus.json) | The cake-eating premise |
| [`KekimurusBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/KekimurusBlockEntity.java) | 1,800 per slice, the 80-tick cycle, range 5, the 9,001 buffer, the bite logic |
| [`petal_apothecary/kekimurus.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/kekimurus.json) | The recipe |
| [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) | `ticksExisted++` inside `tickFlower`, which is why Enchanted Soil doubles the clock |
| Project Infinity 0.0.53.2 pack zip | No recipe rewrite; EMC 16; no quest |
| [Greenhouse config and guide](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-extra-machinery-reforged) | The 7,200-per-cake machine comparison |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/Botania-1.20.1-456-FORGE.jar` has `petal_apothecary/kekimurus.json`; `config/ProjectE/pregenerated_emc.json` gives `botania:kekimurus` 16; `config/botanicalextramachinery/server.json5` sets `Flowers.kekimurus = 7200`; no quest in `config/ftbquests/quests/chapters/` names `kekimurus`.

## Related

- [[Mana generation]] — where 450/s sits, and the Greenhouse alternative
- [[Generating Flowers]] — the whole family
- [[Gourmaryllis]] — the other food flower, for contrast
- [[Flowers]] — how flowers are made and filed
- [[Home]]

Back to [[Home]].
