---
type: block
subtype: producing-flower
title: Pollidisiac
summary: "Pollidisiac: animal-breeding producing flower that feeds food to animals for 12 mana per item."
keywords:
  - pollidisiac
  - breeding
  - animals
  - mana
  - producing flower
  - botania
mod: Botania
mod_version: 1.20.1-456-FORGE
block_id: botania:pollidisiac
block_ids:
  - botania:pollidisiac
  - botania:floating_pollidisiac
world: Overworld
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-18
tags:
  - mod/botania
  - producing-flower
---

# Pollidisiac

> [!abstract] In one line
> Pollidisiac: animal-breeding producing flower that feeds food to animals for 12 mana per item.

The **Pollidisiac** is Botania's animal-breeding flower: a **producing (functional) flower** that picks food off the ground and feeds it to animals in range, putting adults in love so they breed and speeding up babies. It spends **12 mana per item**, holds **120 mana**, and works in a **13×13×13 box** around itself.

It is the flower the [[Producing Flowers]] index lists as *"Makes animals breed"* — the item that lets animals reproduce in Botania.

## On this page

- [[#At a glance]]
- [[#Getting one]]
- [[#Feeding animals]]
- [[#In this pack]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block / item id | `botania:pollidisiac` · floating: `botania:floating_pollidisiac` |
| Kind | Producing (functional) flower — spends mana |
| Mana buffer | **120** |
| Mana per feed | **12** per item — ten feeds on a full buffer |
| Range | **6 blocks** in every direction: a **13×13×13** box |
| Feed rate | One item to one animal per pass; up to **10 feeds per pass** (a pass runs every tick, twice per tick on Enchanted Soil) |
| Modes | **Feed adults** (default) → **feed babies** → **feed all animals** |
| Food | Anything the animal eats (`Animal.isFood`): wheat, carrots, seeds, etc. |
| Items | Stack safe — **one item is taken per feed** |
| Mana source | A **Mana Pool** within **10 blocks** (binds to the nearest on placement) |
| Item delay | **60 ticks (3 s)** on the ground before a dropped item can be taken; +5 on podzol, +10 on mycelium |
| Mode toggle | **Wand of the Forest** in function mode — sneak-right-click, or a dispenser |
| Petite variant | **None** — there is no chibi Pollidisiac |

> [!info] Sourced
> [`PollidisiacBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/PollidisiacBlockEntity.java): `RANGE = 6`, `MANA_COST = 12`, `getMaxMana() = 120`, the three `Mode`s (`feed_adults`, `feed_babies`, `feed_all`), `onUsedByWand` (a null player or sneaking advances the mode), `getRadius()` = `RadiusDescriptor.Rectangle.square(getEffectivePos(), RANGE)`, and the `botaniamisc.pollidisiac.*` HUD strings in [`en_us.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/lang/en_us.json). Mana-pool binding: [`FunctionalFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/FunctionalFlowerBlockEntity.java) (`LINK_RANGE = 10`, `drawManaFromPool()` every tick) and [`BindableSpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/BindableSpecialFlowerBlockEntity.java) (auto-binds to the nearest pool when placed). Item delay: [`DelayHelper.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/helper/DelayHelper.java) `FUNCTIONAL_INHERENT_DELAY = 60`, [`ItemFlagsComponent.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/internal_caps/ItemFlagsComponent.java) (`timeCounter` rises by 1 per tick), and [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) `getModulatedDelay()` (0 normal, 5 podzol, 10 mycelium) and the Enchanted Soil second `tickFlower()` call. No chibi: [`BotaniaFlowerBlocks.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/BotaniaFlowerBlocks.java) registers `pollidisiac`, `pollidisiacFloating` and `pollidisiacPotted` only.

## Getting one

### The recipe

**Petal Apothecary** — water, any seed reagent, and:

| Ingredient | Count |
|---|---|
| Any **red** petal | 2 |
| Any **pink** petal | 2 |
| Any **orange** petal | 1 |
| **Rune of Lust** | 1 |
| **Rune of Fire** | 1 |
| Any **seed reagent** | 1 |

- A colour's "any petal" tag also accepts that colour's **Shimmering Mushroom** (`botania:red_mushroom`, `botania:pink_mushroom`, `botania:orange_mushroom`).
- The **seed reagent** tag holds `minecraft:wheat_seeds`, `minecraft:beetroot_seeds`, `minecraft:melon_seeds`, `minecraft:pumpkin_seeds` and anything in `#forge:seeds`.
- Petals come from plucking Botania's 16 **Mystical Flowers**; the Lexica's *Mystical Flowers* entry notes **Floral Fertilizer** grows more of them. The apothecary process itself is on [[Flowers]].
- **No Alfheim materials** — nothing here needs the Elven Gateway (unlike [[Spectrolus]]'s Pixie Dust).

The **Floating Pollidisiac** is the usual Botania shapeless craft: a Pollidisiac plus any floating flower. This pack also adds the reverse (floating → normal) for every flower, Pollidisiac included.

> [!info] Sourced
> Recipe: [`petal_apothecary/pollidisiac.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/pollidisiac.json). Petal tags: [`tags/items/petals/red.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/tags/items/petals/red.json), [`pink.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/tags/items/petals/pink.json), [`orange.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/tags/items/petals/orange.json). Seed reagents: [`tags/items/seed_apothecary_reagent.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/tags/items/seed_apothecary_reagent.json). Floating recipe: [`floating_pollidisiac.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/floating_pollidisiac.json). ForgeBase's [Pollidisiac page](https://forgebase.johnhalls.com/projectinfinity/items/botania/pollidisiac) (0.0.53.3 dump) lists `botania:petal_apothecary/pollidisiac` as the mod's own recipe and the floating reversal (`minecraft:kjs/botania_pollidisiac`) as pack-added, from `overrides/kubejs/server_scripts/mods_recipes/botania/reverse_floating.js`. The Lexica's [Pollidisiac entry](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/functional_flowers/pollidisiac.json) names the petal recipe.

### What the ingredients need

The two runes are **Runic Altar** recipes, and the Rune of Lust pulls in three more runes and two Mana Diamonds:

| Rune | Runic Altar ingredients | Mana* | Output |
|---|---|---|---|
| **Rune of Fire** | Gunpowder, nether brick, nether wart, any mana dust, any manasteel ingot | 5,200 | **2** |
| **Rune of Air** | Feather, string, any wool carpet, any mana dust, any manasteel ingot | 5,200 | **2** |
| **Rune of Earth** | Brown mushroom, red mushroom, stone, any mana dust, any manasteel ingot, any coal storage block | 5,200 | **2** |
| **Rune of Summer** | Rune of Air, Rune of Earth, melon slice, slime ball, 2× sand | 8,000 | 1 |
| **Rune of Lust** | 2× Mana Diamond, Rune of Air, Rune of Summer | 12,000 | 1 |

*Mana figures are the mod recipe's. The pack's recipe-change list marks **Rune of Earth**, **Mana Diamond** and **Manasteel Ingot** as changed by the pack; the 0.0.53.3 dump shows the ingredients above, with tag inputs ("any mana dust", "any manasteel ingot", "any coal storage block", "any diamond gem", "any iron ingot"). **My inference:** the flag is probably about tag unification in the dump (the Mana Diamond and Manasteel inputs are shown as "any…"), not a different chain — but the Rune of Earth page lists **both** mushrooms and a coal storage block where the mod's recipe asks for either mushroom, so treat that row as the dump's wording rather than the mod JSON's.

The rest of the chain in one place:

| Item | How to get it |
|---|---|
| **Mana Powder** (mana dust) | **Mana Infusion**: gunpowder, redstone, glowstone dust or sugar → Mana Powder (mod recipe, 500 mana) |
| **Manasteel Ingot** | **Mana Infusion**: any iron ingot → Manasteel Ingot; or **Mystical Agriculture**: 8 Manasteel Essence → 5 Manasteel Ingot |
| **Mana Diamond** | **Mana Infusion**: any diamond gem → Mana Diamond (mod: 1 diamond, 10,000 mana) |
| **Runic Altar + mana** | Runes are made on a **Runic Altar** and need mana fed in by a **Mana Spreader** — see [[Mana generation]] |

> [!info] Sourced
> Runes: generated [`runic_altar/fire.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/runic_altar/fire.json), [`air.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/runic_altar/air.json), [`earth.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/runic_altar/earth.json), [`summer.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/runic_altar/summer.json), [`lust.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/runic_altar/lust.json); pack dump at 0.0.53.3: ForgeBase [Rune of Fire](https://forgebase.johnhalls.com/projectinfinity/items/botania/rune_fire), [Rune of Air](https://forgebase.johnhalls.com/projectinfinity/items/botania/rune_air), [Rune of Earth](https://forgebase.johnhalls.com/projectinfinity/items/botania/rune_earth), [Rune of Summer](https://forgebase.johnhalls.com/projectinfinity/items/botania/rune_summer), [Rune of Lust](https://forgebase.johnhalls.com/projectinfinity/items/botania/rune_lust). Mana Infusion: [`mana_powder_dust.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/mana_infusion/mana_powder_dust.json), [`manasteel.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/mana_infusion/manasteel.json), [`mana_diamond.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/mana_infusion/mana_diamond.json); ForgeBase [Mana Powder](https://forgebase.johnhalls.com/projectinfinity/items/botania/mana_powder), [Manasteel Ingot](https://forgebase.johnhalls.com/projectinfinity/items/botania/manasteel_ingot), [Mana Diamond](https://forgebase.johnhalls.com/projectinfinity/items/botania/mana_diamond). Pack-changed list: [ForgeBase — Botania recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/botania).

## Feeding animals

Every pass, if the flower has at least **12 mana** and there is a dropped item in range, it sorts the animals it found (adults first, then babies youngest-first, shuffled within an age) and walks them:

| Animal | Fed? | What happens |
|---|---|---|
| **Adult**, `age == 0`, not already in love | Yes | 1 food item (−1 from the stack) + 12 mana → **in love for 1,200 ticks (60 s)**; the love cause is cleared, so **no player is credited**; heart particles play |
| Adult already in love, or counting down the breeding cooldown (`age > 0`) | No | Skipped entirely — no mana, no item |
| **Baby**, more than 30 s of growth left (`age < −600`) and the timer a multiple of 100 | Yes, in **feed babies** or **feed all** mode | 1 food item + 12 mana → grows up by **10 % of the time remaining** (vanilla `getSpeedUpSecondsWhenFeeding`) |
| Baby with 30 s or less of growth left (`age ≥ −600`), or on another tick | No | Waits — it will never be fed once its timer reaches −600 |
| **Brown mooshroom** with no stew effect | Yes, if no breeding food applies | A **small flower** carrying a suspicious-stew effect is consumed instead (1 flower + 12 mana) and its effect is set on the cow; breeding food is tried first |
| Any animal the item is not food for | No | Item ignored |

- **Mode:** the default is **feed adults**. Using a **Wand of the Forest** in function mode — sneak-right-click on the flower, or a dispenser — cycles **feed adults → feed babies → feed all animals → feed adults**. The wand's HUD prints the current mode.
- **Stacks are fine:** `EntityHelper.shrinkItem` takes one item, not the whole entity — a stack of 64 wheat is 64 feeds.
- **One item per animal per pass**, but a pass walks every animal: a full 120 buffer is **10 feeds**; a **Mana Pool** refills the buffer each tick, so a supplied flower can feed ten animals per tick (twenty on Enchanted Soil).
- **Mana first:** unlike a Spectrolus, it checks `getMana() >= 12` before touching an item and stops the moment the buffer is under 12 — it does not eat food it cannot pay for.
- **Red Stringed Spoofer:** with a spoofing Red Stringed Spoofer directly below, the flower's **effective position** moves to the spoofer's target — animals are searched around there, while items are still collected around the flower's own block.
- **Enchanted Soil** doubles the flower's clock (the default `isOvergrowthAffected()` is true): two passes per game tick.

> [!info] Sourced
> [`PollidisiacBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/PollidisiacBlockEntity.java): `tickFlower` gate `getMana() >= MANA_COST`; `getItems()` searches `new AABB(getBlockPos()).inflate(RANGE)` with `DelayHelper.canInteractWith`; `getAnimals()` searches `new AABB(getEffectivePos()).inflate(RANGE)` filtered by the mode predicate; `feedAnimal` sorts `Comparator.comparing(Animal::isBaby).thenComparingInt(a -> Math.min(a.getAge(), 0))`, tests `animal.getAge() == 0 && !animal.isInLove()` for adults and `age < -600 && -age % 100 == 0` for babies, calls `setInLoveTime(1200)`, `((AnimalAccessor) animal).botania_setLoveCause(null)`, `ageUp(AgeableMob.getSpeedUpSecondsWhenFeeding(-age), true)`, `isBrownMooshroomWithoutEffect` / `ItemTags.SMALL_FLOWERS` / `SuspiciousEffectHolder.tryGet`, and `consumeFoodItemAndMana` (`EntityHelper.shrinkItem` + `addMana(-12)`). `getSecondaryRadius()` returns the block position's square radius when the two differ. Enchanted Soil: [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) `commonTick`.

## In this pack

- **Recipe: the mod's own.** No KubeJS override touches the Pollidisiac petal recipe in 0.0.53.3; the only pack script naming it is `reverse_floating.js` (floating → normal), and ForgeBase's dump confirms the petal recipe as the mod's.
- **ProjectE EMC 16** (`overrides/config/ProjectE/pregenerated_emc.json`) — cheap to transmute on a ProjectE world.
- **No quest asks for it** — `overrides/config/ftbquests/quests/chapters/botania.snbt` has no Pollidisiac task, and no other quest chapter or reward table names it.
- **No chibi variant.** Botania's ten chibi producing flowers are listed in `reverse_floating.js`; Pollidisiac is not among them.
- **Suspicious stew:** the block is a vanilla `FlowerBlock` with **Haste** (`MobEffects.DIG_SPEED`, 369 s); a suspicious stew brewed with a Pollidisiac gives Haste. (Source: [`BotaniaFlowerBlocks.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/BotaniaFlowerBlocks.java), [`ForgeSpecialFlowerBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Forge/src/main/java/vazkii/botania/forge/block/ForgeSpecialFlowerBlock.java).)

## Pitfalls

- **Items must sit for 3 s.** A dropped item is ignored until its `timeCounter` passes 60 ticks (+5 on podzol, +10 on mycelium) — a **hopper** under the pen can steal the food in that window, and standing on the pile picks it up first.
- **Only ready adults are fed.** An animal that is already in love or still on its vanilla breeding cooldown (`age > 0`) is skipped, so its food is safe until it is ready again.
- **Default mode ignores babies.** Switch the flower to **feed babies** or **feed all animals** with the Wand of the Forest.
- **Babies stop being fed at 30 s remaining.** The check is `age < -600` and `-age % 100 == 0`; the flower waits out the last 30 s and skips the ticks in between.
- **It needs a Mana Pool, not a Spreader.** Functional flowers bind to a Mana Pool within **10 blocks** and draw from it each tick; a spreader alone powers nothing. With no pool in range the flower stays empty.
- **120 mana is ten feeds.** An empty pool stops it at the tenth item; a supplied pool lets it feed up to ten animals per tick.
- **Feed-all on a mooshroom pen eats flowers.** Brown mooshrooms with no effect take small suspicious-effect flowers (12 mana each) when no breeding food is offered.
- **Don't plant it on farmland in this pack.** Vanilla flower placement allows dirt and farmland, but Rechiseled's top-face mixin rejects farmland and mud — the full floor list is on [[Flowers]]. Dirt or grass beside the pen works.
- **No player is credited for the breeding.** The flower clears the love cause (`botania_setLoveCause(null)`).
- **`Animal`s only.** The search is `getEntitiesOfClass(Animal.class, ...)`; non-`Animal` mobs are never touched.

## Sources

| Source | Supports |
|---|---|
| Lexica: [Pollidisiac](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/functional_flowers/pollidisiac.json) | Entry text: feeds dropped food to animals, the petal recipe, wand mode toggle |
| [`PollidisiacBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/PollidisiacBlockEntity.java) | Range 6, 12 mana per feed, 120 buffer, modes, feeding rules, HUD |
| [`FunctionalFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/FunctionalFlowerBlockEntity.java) · [`BindableSpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/BindableSpecialFlowerBlockEntity.java) | Mana Pool binding, `LINK_RANGE = 10`, per-tick draw |
| [`DelayHelper.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/helper/DelayHelper.java) · [`ItemFlagsComponent.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/internal_caps/ItemFlagsComponent.java) · [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) | 60-tick item delay and soil modulation, Enchanted Soil double tick |
| [`petal_apothecary/pollidisiac.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/pollidisiac.json) · [`floating_pollidisiac.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/floating_pollidisiac.json) | The recipe and floating craft |
| Generated [`runic_altar/*.json`](https://github.com/VazkiiMods/Botania/tree/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/runic_altar) · [`mana_infusion/*.json`](https://github.com/VazkiiMods/Botania/tree/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/mana_infusion) · [`tags/items/*`](https://github.com/VazkiiMods/Botania/tree/release-1.20.1-456/Xplat/src/generated/resources/data/botania/tags/items) | Rune and Mana Infusion recipes, petal and seed-reagent tags |
| [ForgeBase — Pollidisiac](https://forgebase.johnhalls.com/projectinfinity/items/botania/pollidisiac) and its rune / Mana Powder / Manasteel / Mana Diamond pages | 0.0.53.3 pack recipe dump; petal recipe mod's own; floating reversal pack-added; Rune of Earth, Manasteel, Mana Diamond flagged changed by the pack |
| Pack 0.0.53.3 zip: `overrides/kubejs/server_scripts/mods_recipes/botania/reverse_floating.js`, `overrides/config/ProjectE/pregenerated_emc.json`, `overrides/config/ftbquests/quests/chapters/botania.snbt` | Pack-added reverse recipe, EMC 16, no quest |

## Related

- [[Producing Flowers]] — the family it belongs to, with every sibling's one-liner
- [[Flowers]] — how flowers are made and where they can be planted
- [[Generating Flowers]] — the mana side, including [[Spectrolus]]
- [[Mana generation]] — the pools and spreaders that feed it
- [[Home]] — the rest of the compendium

Back to [[Home]].
