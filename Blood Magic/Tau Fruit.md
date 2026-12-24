---
type: reference
title: Tau Fruit
summary: "Tau Fruit dungeon crop: Simple Dungeon chest source, the farm, Saturated Tau and the Blood Altar Tier 4 gate."
keywords:
  - tau fruit
  - saturated tau
  - weak blood shard
  - tier 4
  - dungeon
  - farm
  - crop
mod: Blood Magic
mod_version: 3.3.8-50
block_id: bloodmagic:weak_tau
block_ids:
  - bloodmagic:weak_tau
  - bloodmagic:strong_tau
item_id: bloodmagic:weak_tau
world: Demon Realm
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-14
tags:
  - mod/blood-magic
  - crop
  - dungeon-loot
---

# Tau Fruit

> [!abstract] In one line
> Tau Fruit dungeon crop: Simple Dungeon chest source, the farm, Saturated Tau and the Blood Altar Tier 4 gate.

**Tau Fruit** is Blood Magic's dungeon crop: one item and two blocks. **Nothing in this pack crafts it** — the first fruit comes out of a Simple Dungeon chest, and every fruit after that comes from a farm you plant yourself. It is also the gate on **Blood Altar Tier 4**: Saturated Tau is the only recipe route to Weak Blood Shards, and those shards are what the Tier-4 capstones and the Master Blood Orb need.

| | Tau Fruit | Saturated Tau |
|---|---|---|
| Block / item id | `bloodmagic:weak_tau` | `bloodmagic:strong_tau` |
| How you get it | Dungeon chests, then a farm | A mob growing on a weak plant, or an ARC recipe |
| What it is for | Tau Oil, lengthening catalysts, explosive cell | Weak Blood Shards |

## On this page

- [[#1. The first fruit: Simple Dungeons]]
- [[#2. Farming it]]
- [[#3. Saturated Tau]]
- [[#4. What Tau Fruit is for]]
- [[#5. Pitfalls]]
- [[#Sources]]
- [[#Related]]

## 1. The first fruit: Simple Dungeons

Build **Edge of the Hidden Realm** and right-click the Inversion Pillar it summons.

| Requirement | Value |
|---|---|
| Activation | **80,000 LP** |
| Activation Crystal | crystal level **0** — a **Weak Activation Crystal** is enough |
| Runes | **Air, Earth, Fire, Water** only |
| Ritual Diviner | the **base** Diviner places all of them — no Dusk runes, no Tier IV altar |
| Result | an **Inversion Pillar**; right-click it to enter the Antechamber |

The Antechamber holds one chest and several **Dungeon Seal** doorways; a key opens the next room. Tau Fruit is in the **farm** chests:

| Chest | What a roll can give |
|---|---|
| `simple_dungeon/farm_parts` and `farm_tools` | **2–3 rolls**; each roll is Tau Fruit (**weight 15**, count 2–5) at **50%**, Tau Oil (weight 10, count 3–7) or Saturated Tau (weight 5, count 2–5) |
| `standard_dungeon/poor_loot` and `great_loot` (deeper rooms) | `poor_loot` carries both fruits; `great_loot` carries Saturated Tau only |

So one farm chest averages about **4–5 Tau Fruit** — and a roll can miss entirely (**my inference**: the weights are sourced, the average is arithmetic on them). That is enough to start a farm several times over. It is worth taking the Saturated Tau too: the pack's own quest for the ritual asks for one.

> [!info] Sourced
> Ritual: [`RitualSimpleDungeon.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualSimpleDungeon.java) (`super(..., 0, 80000, ...)`; the four elemental rune types in `gatherComponents`). [`Ritual.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/Ritual.java#L50) names the third argument `activationCost`. [`RitualHelper.canCrystalActivate`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/util/helper/RitualHelper.java) is `ritualLevel <= crystalLevel`, and [`ItemActivationCrystal.getCrystalLevel`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemActivationCrystal.java) gives WEAK 1, so any crystal passes a level-0 ritual. [`ItemRitualDiviner.canPlaceRitualStone`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemRitualDiviner.java) lets the base Diviner place `BLANK`, `AIR`, `EARTH`, `FIRE`, `WATER` and nothing higher.
>
> Loot: [`simple_dungeon/farm_parts.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/loot_tables/chests/simple_dungeon/farm_parts.json) and `farm_tools.json` (weights and counts above; total pool weight 30). The mod's guide pages are [`dungeons/tau_fruit.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/dungeons/tau_fruit.json) and [`dungeons/lobby.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/dungeons/lobby.json).

> [!info] Sourced — the pack says the same
> The pack's quest **Edge of the Hidden Realm** requires `bloodmagic:strong_tau` and its description reads *"In this dungeon you can find Saturated Tau which is what we'll be using to make the blood stones for the next tier of the blood altar."* The step that unlocks the dungeon quest asks for a **Master Ritual Stone and a Weak Activation Crystal**, which agrees with the crystal level in the code, and the **Blood Altar Tier 4** quest asks for **Large Bloodstone Bricks** — the block that needs the shard. The pack's rewritten Blood Altar guide page points at the same place: *"you'll need Tau Fruit, found via the Edge of the Hidden Realm ritual."* All read from `overrides/config/ftbquests/quests/chapters/blood_magic.snbt`, its localiser `overrides/kubejs/assets/ftbquestlocalizer/lang/en_us.json`, and `overrides/kubejs/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_altar.json` in the 0.0.53.2 pack zip.

> [!warning] Correction — 2026-12-14
> 0.0.53.3 removed the pack's Blood Altar guide overrides (`overrides/kubejs/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_altar.json` and its `kubejs/data/...` copy). The quoted wording is still in the game because it is the mod's own text: `assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_altar.json` inside `BloodMagic-1.18-1.20.1-3.3.8-50.jar` carries the same *"Tau Fruit, found via the Edge of the Hidden Realm ritual"* line. The quest chapter `blood_magic.snbt` and `config/bloodmagic-common.toml` are unchanged.

## 2. Farming it

The fruit **is** the seed: `weak_tau` is registered as a `BlockItem` for the crop, so right-click farmland with it.

| Fact | Value |
|---|---|
| Soil | **Farmland only** |
| Light | **≥ 9** raw brightness |
| Growth stages | **8** (age 0–7), like wheat |
| Break at age 7 | **2 fruits** base — one always, one from the maturity roll — plus Fortune |
| Break before age 7 | **1 fruit** back, never zero |
| Bone meal | **one stage per application**, and the mob check still runs |

> [!info] Sourced
> [`BlockTau.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BlockTau.java) — `mayPlaceOn` (farmland), the light-9 check, `getBonemealAgeIncrease` returning 1. Loot: [`blocks/weak_tau.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/loot_tables/blocks/weak_tau.json) (an unconditional first fruit, then a second one gated on `age: 7`, with `binomial_with_bonus_count` extra 3 at p ≈ 0.571 for Fortune). Registration as a `BlockItem` is [`BloodMagicItems.java` L126](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BloodMagicItems.java#L126).

> [!warning] Bone meal works, but not by design
> The class defines `isBonemealSuccess(Level, Random, BlockPos, BlockState)` with `java.util.Random`, which does not match the 1.20.1 signature (`RandomSource`) — so it never overrides anything, and the mod's own source carries a `//REVIEW: method not called` note on it. Vanilla's success roll therefore decides, and `growCrops` then adds exactly **one** stage. **My inference:** the method returning `false` reads as an intention to block bone meal entirely; the code does the opposite.

## 3. Saturated Tau

The same plant makes the strong variant, by blood. While a weak plant grows, it looks for a **LivingEntity in the 3×1×3 columns around itself**; if one is there it deals **2** damage of the cactus type, and then:

| Check | Result |
|---|---|
| Entity was damaged, plant is **weak** Tau Fruit | **20%** chance per growth tick to become **Saturated Tau** at the same age |
| Entity was damaged, plant is **already** Saturated Tau | it grows one stage |
| No entity damaged | **no growth at all** — strong Tau stalls |

| How to raise it | Notes |
|---|---|
| **Mob pen** | pen a cow (or anything living) on the plant's own cell; it stands on the farmland at the base of the crop, which is the height the check uses. It takes **2 damage** per growth step, so bring spares or a healing source |
| **Alchemical Reaction Chamber** | **1 Saturated Tau** from **1 Tau Fruit + 1,600 mB Life Essence** with the **hydrate** tool; no mob needed |

Breaking a Saturated plant **before age 7 drops plain Tau Fruit** — the strong drop is gated on maturity. Harvest it grown.

> [!info] Sourced
> [`BlockTau.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BlockTau.java) — `TRANSFORM_CHANCE = 0.2`, the `damageSources().cactus()` hit for 2, the `inflate(1, 0, 1)` box on random ticks, and `doGrow = !isStrong` (a strong plant only advances when it lands a hit). ARC recipe: [`arc/strengthen_tau.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/arc/strengthen_tau.json). Drops: [`blocks/strong_tau.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/loot_tables/blocks/strong_tau.json) — below age 7 the inverted condition drops `weak_tau` instead.

> [!warning] My inference — the guide is looser than the code
> The in-game guide says the plant must mature *"while a Mob is standing atop it"*. The code rolls the transform on **every** growth step, at any age, and the box for bone-meal growth is the crop's own block rather than the 3×3. Practically: a pen with the plant and a mob in it works, the mob does not have to be present only at the last stage, and a mob standing one block **above** the crop's base (on a raised block) does not reach it.

## 4. What Tau Fruit is for

| Product | Recipe | Machine cost | Orb tier |
|---|---|---|---|
| **Tau Oil** | 3 Tau Fruit + bone meal | Alchemy Table, 500 LP, 200 ticks | Magician's |
| **Small Lengthening Catalyst** | Tau Fruit + Simple Catalyst + 2 redstone dust | Alchemy Table, 1,000 LP, 100 ticks | Master's |
| **Standard Lengthening Catalyst** | Tau Fruit + Strengthened Catalyst + redstone dust + hellforged dust | Alchemy Table, 2,000 LP, 100 ticks | Master's |
| **Reinforced Explosive Cell** | Tau Fruit + coal dust + redstone dust + gunpowder | Alchemy Table, 1,000 LP, 200 ticks | Magician's |
| **Saturated Tau** | Tau Fruit + 1,600 mB Life Essence + hydrate tool | Alchemical Reaction Chamber | — |
| **Weak Blood Shard** | Saturated Tau + Sanguine Reverter | Alchemical Reaction Chamber (1 shard, **20%** bonus shard) | — |

Tau Oil is the one the Demon Will chain wants: it is an input to the aspect **Will Catalysts** (with nether wart, sulfur dust and a crop) and it extends any anointment's duration **×4**. The shard line is the altar gate: **8 Large Bloodstone Bricks** per stone block + **1 Weak Blood Shard**, and Bloodstone Bricks are the Tier-4 capstones. The Master Blood Orb also asks for one shard.

> [!info] Sourced
> Recipe files: [`alchemytable/tau_oil.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/tau_oil.json), [`mundane_lengthening.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/mundane_lengthening.json), [`average_lengthening.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/average_lengthening.json), [`explosive_cell.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/explosive_cell.json), [`arc/weakbloodshard_tau.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/arc/weakbloodshard_tau.json), [`largebloodstonebrick.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/largebloodstonebrick.json).
>
> Orb tiers are `BloodOrb` registrations in [`BloodMagicItems.java` L57-L61](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BloodMagicItems.java#L57-L61) — Weak 1, Apprentice 2, Magician 3, Master 4, Archmage 5 — compared against each recipe's `upgradeLevel` in `TileAlchemyTable`.

## 5. Pitfalls

- **There is no recipe.** Searched the 0.0.53.2 pack: no KubeJS script references `weak_tau`, `strong_tau` or `tauoil`, and ForgeBase's recipe dump agrees that nothing produces Tau Fruit. A dungeon trip is unavoidable.
- **Saturated Tau will not grow on its own.** Without a mob taking damage it stays at its current age forever.
- **Breaking it early downgrades it.** A Saturated plant harvested below age 7 gives Tau Fruit back.
- **The pen is a health drain.** A cow loses 2 HP per growth step; a fast-growing plant kills it.
- **Do not spend every fruit on oil.** The shard line is the Tier-4 gate, and the shards come only from Saturated Tau — plan both.
- **Bone meal is a slow route to Saturated Tau.** One stage per use, so the 20% transform has at most seven chances, and only while a mob is in reach.
- **A farm chest is not guaranteed Tau Fruit.** Each roll is a 50/50 between Tau Fruit and the other two entries — Tau Oil (weight 10) or Saturated Tau (weight 5) — but the counts are generous.

## Sources

| Source | Supports |
|---|---|
| [Guide: Tau Fruit](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/dungeons/tau_fruit.json) | Where it is found, farming, both varieties, Tau Oil uses |
| [Guide: The Antechamber](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/dungeons/lobby.json) | Dungeon entrance, keys, loot list |
| [Guide: Bloodstone Bricks](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/utility/bloodstone_bricks.json) | Saturated Tau → shard → Tier-4 capstones |
| [`RitualSimpleDungeon.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualSimpleDungeon.java) · [`Ritual.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/Ritual.java) | 80,000 LP activation, crystal level 0, rune types |
| [`ItemRitualDiviner.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemRitualDiviner.java) | Base Diviner places elemental runes |
| [`BlockTau.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BlockTau.java) | Farmland, light, growth, transform chance, mob box |
| [`BloodMagicItems.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BloodMagicItems.java) | Item and block ids, BlockItem registration, orb tiers |
| Loot tables `blocks/weak_tau`, `blocks/strong_tau`, `chests/simple_dungeon/farm_parts`, `farm_tools`, `chests/standard_dungeon/*` | Drops, counts, weights |
| Recipes `alchemytable/{tau_oil,mundane_lengthening,average_lengthening,explosive_cell}`, `arc/{strengthen_tau,weakbloodshard_tau}`, `largebloodstonebrick` | Every input, cost and orb tier |
| Project Infinity 0.0.53.2 pack zip: `ftbquests/quests/chapters/blood_magic.snbt`, `ftbquestlocalizer/lang/en_us.json`, `kubejs/assets/bloodmagic/.../altar/blood_altar.json`, `kubejs/server_scripts/` | Pack quest text, the pack's own guide wording, and that no KubeJS script touches a tau recipe |
| [ForgeBase — Tau Fruit](https://forgebase.johnhalls.com/projectinfinity/items/bloodmagic/weak_tau) | Pack recipe dump: nothing produces it. Its "not an ingredient in any recipe" summary line contradicts its own table, which lists Tau Oil and the lengthening catalysts |

## Related

- [[Demon Will crystals]] — Tau Oil goes into Will Catalysts
- [[Rituals]] — Edge of the Hidden Realm in the full list
- [[Building and activating rituals]] — building and switching the dungeon ritual on
- [[Alchemical Reaction Chamber]] — the two ARC recipes above
- [[Soul network]] — Weak Blood Shards and the Master Blood Orb
- [[Blood Magic]] — the mod's systems

Back to [[Blood Magic]] · [[Home]].
