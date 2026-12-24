---
type: block
subtype: generating-flower
title: Narslimmus
summary: "Narslimmus: natural slime-chunk slimes only, 2,400 small or 19,200 big, and the setup it needs."
keywords:
  - narslimmus
  - slime
  - slime chunk
  - natural spawn
  - mana
  - botania
mod: Botania
mod_version: 1.20.1-456-FORGE
block_id: botania:narslimmus
block_ids:
  - botania:narslimmus
  - botania:floating_narslimmus
world: Overworld
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/botania
  - generating-flower
  - mana
---

# Narslimmus

> [!abstract] In one line
> Narslimmus: natural slime-chunk slimes only, 2,400 small or 19,200 big, and the setup it needs.

The **Narslimmus** eats slimes that the world spawned by itself in a **slime chunk** and pays by size: **2,400** for a small one, **19,200** for a big one. It is the fastest per-slime generator in Botania and the fussiest about *provenance* — a slime from a spawner, a spawn egg or another slime splitting is not food, and the flower will sit next to it doing nothing.

## On this page

- [[#At a glance]]
- [[#What counts as a slime]]
- [[#The payouts]]
- [[#Making one]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block / item id | `botania:narslimmus` · floating: `botania:floating_narslimmus` |
| Kind | Generating flower — mana buffer, needs a spreader |
| Mana buffer | **19,200** — exactly one big slime |
| Fuel | **Naturally spawned slimes only**, in a **slime chunk** |
| Payout | **1,200 × 2^size** — 2,400 / 4,800 / 19,200 for sizes 1 / 2 / 4 |
| Cycle | One slime per **5 ticks (0.25 s)** |
| Range | **2 blocks** — a 5×5×5 box |
| Drops | **None** — the slime is discarded, not killed for loot |

## What counts as a slime

The flag is set by a mixin on vanilla's **`NaturalSpawner.spawnCategoryForPosition`** — the natural mob spawner — and only if the slime lands in a **slime chunk** (`seedSlimeChunk(x, z, seed, 987234911L).nextInt(10) == 0`). Everything else is invisible to the flower:

| Slime from | Eaten? |
|---|---|
| Natural spawner, inside a slime chunk | **Yes** |
| Swamp night spawns (outside a slime chunk) | No — the flower's check is the chunk, not the biome |
| A spawner, spawn egg, `/summon` | No |
| **Splitting** from a bigger slime | No — children come from `Slime.spawnChild`, not the natural spawner |

That last one matters: a big natural slime is worth 19,200 *only while it is whole*. Kill it yourself and the flower refuses the four children; leave it and the flower eats the parent. The flag is stored on the slime and saved, so it survives a reload.

**Slime in a Bottle** (Botania's own item) keeps an internal `active` flag set while its holder stands in a slime chunk — it runs the same `isSlimeChunk` test as the flower, which is the cheap way to find one.

> [!info] Sourced
> [`NarslimmusBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/NarslimmusBlockEntity.java): `RANGE = 2`, `MANA_BASE = 1200`, `manaForSize` = `1200 × 2^size` capped at size 4, `ticksExisted % 5 == 0`, `slime.discard()`, and `onSpawn` setting the flag only when `isSlimeChunk` passes. The hook is [`NaturalSpawnerMixin.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/mixin/NaturalSpawnerMixin.java) — a `@ModifyArg` on `spawnCategoryForPosition`. The saved flag is [`ForgeInternalEntityCapabilities.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Forge/src/main/java/vazkii/botania/forge/internal_caps/ForgeInternalEntityCapabilities.java) (`makeSavedProvider`). The slime-chunk query is also used by [`SlimeInABottleItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/SlimeInABottleItem.java).

## The payouts

| Slime size | Mana | Note |
|---|---|---|
| 1 (small) | **2,400** | The common natural spawn |
| 2 (medium) | **4,800** | |
| 4 (big) | **19,200** | Fills the buffer by itself |

Natural slimes come in sizes **1, 2 and 4** (`1 << random.nextInt(3)`), not every integer. On **Garden of Glass** the base drops to **300**, so the same sizes pay 600 / 1,200 / 4,800 — a quarter.

**Rate:** the flower checks every **5 ticks** and eats **one** slime per check, so the theoretical ceiling is four slimes a second. The buffer is the real limit: **19,200 is exactly one big slime**, so without a drain the flower eats one and sits full. With a spreader on it, the slime supply and the spreader throughput decide the rate — see [[Mana generation]] for the drain maths.

**Enchanted Soil** doubles the check's clock (the flower ticks twice per game tick), so it can eat every 2.5 ticks — but the buffer still caps it at 19,200 until drained.

## Making one

**Petal Apothecary** (any seed reagent in the bowl):

| Ingredient | Count |
|---|---|
| Any **lime** petal | 2 |
| Any **green** petal | 2 |
| Any **black** petal | 1 |
| **Rune of Summer** | 1 |
| **Rune of Water** | 1 |

No Alfheim materials, which makes this one of the cheaper generating flowers to reach. The Floating Narslimmus is the usual shapeless craft, and the pack adds the reverse (floating → normal) for every flower.

> [!info] Sourced
> Recipe: [`petal_apothecary/narslimmus.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/narslimmus.json). In-pack: ForgeBase's [Narslimmus page](https://forgebase.johnhalls.com/projectinfinity/items/botania/narslimmus) reports the petal recipe as the mod's own at 0.0.53.2; the floating reversal is `minecraft:kjs/botania_narslimmus`. ProjectE gives it **EMC 16**, and no quest asks for it.

## Pitfalls

- **Only the natural spawner counts.** A slime farm built on a spawner, or slimes from a spawn egg, produce no mana at all. The farm has to be a **slime chunk**.
- **Swamp slimes are not slime-chunk slimes.** The flag is set by the chunk check, not the biome, so a swamp farm gives nothing.
- **Splitting destroys the value.** A killed big slime leaves four children the flower will not eat; let it eat the parent whole.
- **No slimeballs.** It discards the slime, so the usual drops never happen — the mana is the whole return.
- **The buffer holds one big slime.** Without a spreader the flower stops at 19,200; with only a small-slime supply it stops at 2,400.
- **Big slimes need room.** A low room only produces the small sizes, which pay an eighth of the big one.
- **The 5×5×5 box is small.** Site the flower at the spawn floor, not at the edge of the farm.
- **The Greenhouse is not a substitute.** `botanicalextramachinery:greenhouse` pays **100 per slime ball**, so a big slime's 19,200 becomes at most a few hundred if you grind it into balls first.

## Sources

| Source | Supports |
|---|---|
| Lexica: [Narslimmus](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/generating_flowers/narslimmus.json) | Slime chunks, "created by that power", size scaling |
| [`NarslimmusBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/NarslimmusBlockEntity.java) | Values, range, cycle, the discard, the chunk test |
| [`NaturalSpawnerMixin.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/mixin/NaturalSpawnerMixin.java) | The natural-spawner hook — why other slimes do not count |
| [`petal_apothecary/narslimmus.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/narslimmus.json) | The recipe |
| [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) | `ticksExisted++` in `tickFlower`, and the Enchanted Soil double tick |
| Project Infinity 0.0.53.2 pack zip | No recipe rewrite; EMC 16; no quest |
| [Greenhouse config](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-extra-machinery-reforged) | The 100-per-slime-ball machine comparison |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/Botania-1.20.1-456-FORGE.jar` has `petal_apothecary/narslimmus.json`; `config/ProjectE/pregenerated_emc.json` gives `botania:narslimmus` 16; `config/botanicalextramachinery/server.json5` sets `Flowers.narslimmus = 100`; no quest in `config/ftbquests/quests/chapters/` names `narslimmus`.

## Related

- [[Mana generation]] — the drain maths, and why this flower is pipe-limited
- [[Generating Flowers]] — the whole family
- [[Kekimurus]] — the other "feed it a farm" generator
- [[Flowers]] — how flowers are made and filed
- [[Home]]

Back to [[Home]].
