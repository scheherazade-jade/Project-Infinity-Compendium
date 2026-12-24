---
type: reference
title: Crops and Food
summary: "Canola, Flax, Rice and Coffee crops, coffee effects, Solidified Experience and the mod's loot drops."
keywords:
  - canola
  - flax
  - rice
  - coffee
  - solidified experience
  - crops
  - food
  - loot
mod: Actually Subtractions (Actually Additions backport)
mod_version: 1.2.14.20+mc1.20.1
mod_id: actuallyadditions
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-21
tags:
  - mod/actuallyadditions
  - crops
  - food
  - coffee
---

# Crops and Food

> [!abstract] In one line
> Canola, Flax, Rice and Coffee crops, coffee effects, Solidified Experience and the mod's loot drops.

Actually Additions adds four crops — **Canola**, **Flax**, **Rice** and **Coffee** — plus the Coffee Maker and Cup with Coffee, Solidified Experience, and the mob/chest loot injected by its loot modifiers. Most of the mod's old 1.12 food list (cheese, jams, pizzas, etc.) is not present in this 1.20.1 port; only the items listed here exist.

> [!info] Sourced
> Block/item registrations in `ActuallyBlocks.java` / `ActuallyItems.java` and the jar's `assets/actuallyadditions/lang/en_us.json` block list show only `canola`, `flax`, `rice`, `coffee` crop blocks; the old `TheFoods`/`TheJams` enums are marked `@Deprecated` and their items are not registered. Everything below comes from the jar and the `MelnCat/ActuallyAdditions` `port/1.20.1` source at `da2c776`.

## On this page

- [[#The four crops]]
- [[#Coffee]]
- [[#Solidified Experience]]
- [[#Bat wings and dungeon chest loot]]
- [[#Sources]]
- [[#Related]]

## The four crops

All four are standard `CropBlock`s with age 0–7. At age 7, breaking the plant drops **1 produce** plus **Canola Seeds / Flax Seeds / Rice Seeds / Coffee Beans** with the vanilla Fortune bonus; before age 7 it drops **1 seed**. They all grow on farmland.

| Crop | Produce | Seeds | Main uses |
|---|---|---|---|
| **Canola** (`canola` block, `canola` item) | Canola | Canola Seeds | Canola Seeds → Canola Oil ([[Power Generation and Oil]]); Canola Seeds + Paper = the book; Canola is the plant produce used in the Canola Press and in recipe crafts |
| **Flax** (`flax` block, `flax_seeds`) | **String** (at age 7) | Flax Seeds | Flax is the mod's renewable string source; no other recipe |
| **Rice** (`rice` block, `rice` item) | Rice | Rice Seeds | Rice food/crafting: 3 Rice → 2 Rice Dough; shapeless 1 Rice → 1 Rice Seeds; 3 Rice diagonally → 3 Paper; Rice Dough smelts to Bread; 4 Rice Dough + Water Bucket (or any Potion) → 1 Rice Slimeball; crushing Rice → 2 Sugar |
| **Coffee** (`coffee` block, `coffee_beans`) | Coffee Beans | Coffee Beans | Coffee Beans → Coffee Maker and Empty Cup recipe |

**Where seeds come from:** breaking **grass** or **tall grass** runs the mod's `grass_loot` modifier. With `doSeedsDrops = true` (the pack value), for each of the four seed items independently there is a **`1/18` chance** (`nextInt(18) <= looting * 2`) to drop **1 to (1 + looting)** seeds. At Looting 0 that is a 5.56% chance per seed type per grass block. There is no finding them in chests as seeds; dungeon chests can contain other mod loot (below).

**Botany Pots (pack-added):** `overrides/kubejs/data/botanypots/recipes/actuallysubtration/crop/{canola_seeds,flax_seeds,rice_seeds}.json` add Canola, Flax and Rice as Botany Pots crops on the **dirt** category, growth time **1,200 ticks**. Each harvest has a **50% chance** of 1–2 produce (Canola / Rice; Flax gives String) and a **1% chance** of 1 seed. Display blocks are the corresponding crop blocks. Coffee is not added to Botany Pots.

> [!info] Sourced
> `data/actuallyadditions/loot_tables/blocks/{canola,flax,rice,coffee}.json` (age-7 alternatives and Fortune bonus `binomial_with_bonus_count extra 3 probability 0.5714286`), `AACrops.java` (`CropBlock`), [`GrassLootModifier.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/lootmodifier/GrassLootModifier.java) (the four seed items, `nextInt(18) <= looting * 2`, `nextInt(1 + looting) + 1`), jar recipes `rice_dough.json`, `rice_seeds.json`, `rice_paper.json`, `rice_dough_smelting.json`, `rice_slime.json`, `rice_slime_potion.json`, `crushing/rice.json`, `canola_seeds.json`; pack `actuallyadditions-common.toml` (`doSeedsDrops = true`) and the three Botany Pots recipe JSONs.

## Coffee

### Coffee beans and the cup

- **Empty Cup** (`empty_cup`): shaped `S _ S / S C S / S S S` — **8 any `forge:stone` (S) and 1 Coffee Beans (C)** → 1 Empty Cup. *(The stone ring pattern is the jar's recipe.)*
- **Coffee Maker** (`coffee_machine`): shaped `_ C _ / _ I _ / X V X` — 1 Coffee Beans, 1 Iron Casing, 2 Basic Coil, 1 Void Crystal. Machine stats on [[Machines and Automation]]: buffer 300,000 FE, 250 FE/t input; per cup **150 FE/t for 500 ticks = 75,000 FE**, **500 mB water**, **35 coffee cache**, and 1 Empty Cup. **Coffee Beans** in slot 0 give **2 cache each** (cap 300); Empty Cups in slot 1; output in slot 2; **8 ingredient slots (3–10)**.
- **Cup with Coffee** (`coffee_cup`, also listed in [[Foods]]): food with **8 nutrition, saturation modifier 5.0, always edible**, and **durability 3** (a multi-use cup that leaves an Empty Cup when drained). Its potion effects come from the ingredient slots used in the brew.

### Coffee ingredients and their effects

Put the ingredient item in any of the eight ingredient slots of the Coffee Maker for the cup to carry its effect. Recipe IDs are `actuallyadditions:coffee_ingredient/<name>`.

| Ingredient | Effect | Duration (seconds) | `maxAmplifier` field |
|---|---|---:|---:|
| Sugar | Speed | 30 | 4 |
| Blaze Powder | Strength | 15 | 4 |
| Fermented Spider Eye | Invisibility | 25 | 2 |
| Ghast Tear | Regeneration | 5 | 3 |
| Golden Carrot | Night Vision | 30 | 2 |
| Magma Cream | Fire Resistance | 20 | 2 |
| Pufferfish | Water Breathing | 10 | 2 |
| Milk Bucket / any `forge:milk` | No potion effect (JEI extra text `+01:00, -1 Level`) | — | 0 |

- The JSON's `duration` is in **seconds**; `ItemCoffee.applyPotionEffectsFromStack` multiplies duration by 20 ticks when it gives the effect.
- Repeating the same ingredient in several slots raises the effect's amplifier when the cup is brewed (up to the recipe's `maxAmplifier` cap), rather than adding duration. The exact amplifier build-up is in `MethodHandler.addRecipeEffectToStack` / `addEffectProperties`; the display tooltip shows the effect's level and duration.
- Coffee is drunk with the drinking animation; the cup wears on each drink (durability 3) and returns an Empty Cup when it runs out. The pack sets `other.doUpdateCheck = true`, etc.; no coffee-specific pack toggle.

> [!info] Sourced
> `ItemCoffee.java` (`FoodProperties` nutrition 8, saturationMod 5.0, alwaysEat, durability 3, `finishUsingItem`, `applyPotionEffectsFromStack` duration × 20), `TileEntityCoffeeMachine.java` (constants and slot logic), `MethodHandler.java` (`addRecipeEffectToStack`, `addEffectProperties`, `getEffectsFromStack`), `CoffeeIngredientRecipe.java`; jar recipes `coffee_ingredient/{sugar,blaze_powder,fermented_spider_eye,ghast_tear,golden_carrot,magma_cream,pufferfish,milk_bucket,milk_tagged}.json` and `coffee_machine.json`, `empty_cup.json`; `Foods.md` row for `actuallyadditions:coffee_cup`; pack `actuallyadditions-common.toml`. The "seconds" unit is from `effect.duration * 20` in the code.

## Solidified Experience

- **Item** `actuallyadditions:solidified_experience`: **8 XP** per item. Right-click gives **8 XP** and consumes 1; sneak + right-click gives **8 × stack count** XP and consumes the whole stack. On a fake player or with `other.solidXPOrbs = true` it spawns XP orbs instead; the pack uses `solidXPOrbs = false`, so players get XP directly.
- **Drops from mobs** (`doXpDrops = true`): every mob killed by a player has `nextInt(10) <= looting * 2` chance to drop `nextInt(2 + looting) + 1` Solidified Experience (1–2 at Looting 0; 1–12 at Looting 10, guaranteed to pass at Looting 5+). This is separate from vanilla XP.
- **XP Solidifier** block has **no recipe** in 0.0.53.3; its behaviour is on [[Machines and Automation]]. The pack's Thermal Crucible recipe converts 1 Solidified Experience → 50 mB `mob_grinding_utils:fluid_xp`; see [[Experience farms]] for the full XP system comparison.

> [!info] Sourced
> [`ItemSolidifiedExperience.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemSolidifiedExperience.java) (`SOLID_XP_AMOUNT = 8`, sneak branch, `SOLID_XP_ALWAYS_ORBS`), [`SolidXpLootModifier.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/lootmodifier/SolidXpLootModifier.java) (`nextInt(10) <= looting * 2`, `nextInt(2 + looting) + 1`), pack `actuallyadditions-common.toml` (`doXpDrops = true`, `solidXPOrbs = false`), `kubejs/server_scripts/mods_recipes/thermal/add.js` (`thermal:solidified_experience_to_xp`), ForgeBase [Solidified Experience](https://forgebase.johnhalls.com/projectinfinity/items/actuallyadditions/solidified_experience).

## Bat wings and dungeon chest loot

- **Bat's Wing** (`bats_wing`): bats killed by a player have a `nextInt(15) <= looting * 2` chance (1/15 at Looting 0) to drop `nextInt(2 + looting) + 1` wings (1–2 at Looting 0). A sword renamed **"the bat bat"** adds +3 Looting for this roll.
- **Dungeon/chest loot** (`villageAndDungeonLoot = true`): the `dungeon_loot` modifier adds items to specific vanilla chest loot tables when opened:

| Loot table | Added items (chance) |
|---|---|
| Simple Dungeon | 1–3 random crystal (1/5), 1–3 random crystal block (1/15), 1 Drill Core (1/10), 1–5 Black Quartz (1/5) |
| Abandoned Mineshaft | 1–3 crystal (1/5), 1–3 crystal block (1/15), 1 Drill Core (1/10) |
| Village Weaponsmith | 1 Drill Core (1/10), 1–5 Black Quartz (1/5) |
| Stronghold Library, Igloo Chest | 1–2 Bat's Wings (1/10) |
| Desert Pyramid | 1 Drill Core (1/10), 1–2 Bat's Wings (1/10) |
| Nether Bridge | 1–3 crystal (1/5), 1–3 crystal block (1/15), 1 Drill Core (1/10), 1–2 Bat's Wings (1/10) |
| End City Treasure, Woodland Mansion | crystal (1/5), crystal block (1/15), Drill Core (1/10), 1–5 Black Quartz (1/5), 1–2 Bat's Wings (1/10) |

The modifier's loot tables list is in `data/actuallyadditions/loot_modifiers/dungeon_loot.json`; the roll logic is in `DungeonLootModifier.doApply`. `villageAndDungeonLoot` is the pack's value `true`.

> [!info] Sourced
> `BatLootModifier.java` (`nextInt(15) <= looting * 2`, `nextInt(2 + looting) + 1`; `THE_BAT_BAT` check in `ItemWingsOfTheBats.onEntityDropEvent`), [`DungeonLootModifier.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/lootmodifier/DungeonLootModifier.java) (`nextInt(5) == 0` crystal, `nextInt(15) == 0` crystal block, `nextInt(10) == 0` drill core, `nextInt(5) == 0` black quartz, `nextInt(10) == 0` bat wings; per-table flags), jar `data/actuallyadditions/loot_modifiers/{bat_loot,dungeon_loot,grass_loot,solid_xp_loot}.json`, pack `actuallyadditions-common.toml` (`doBatDrops = true`, `villageAndDungeonLoot = true`).

## Sources

> [!info] Sourced
> - `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` — `data/actuallyadditions/loot_tables/blocks/*`, `loot_modifiers/*`, `recipes/{coffee_ingredient,rice*,canola_seeds,empty_cup,crushing/rice}.json`, `assets/actuallyadditions/lang/en_us.json`
> - [MelnCat/ActuallyAdditions at `da2c776`](https://github.com/MelnCat/ActuallyAdditions/tree/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13) — `AACrops.java`, `lootmodifier/*`, `items/{ItemCoffee,ItemSolidifiedExperience,ItemWingsOfTheBats}.java`, `tile/{TileEntityCoffeeMachine,TileEntityXPSolidifier}.java`, `crafting/CoffeeIngredientRecipe.java`, `MethodHandler.java`
> - Project Infinity 0.0.53.3 pack zip — `overrides/config/actuallyadditions-common.toml`, `overrides/kubejs/data/botanypots/recipes/actuallysubtration/crop/{canola_seeds,flax_seeds,rice_seeds}.json`, `overrides/kubejs/server_scripts/mods_recipes/thermal/add.js`, `overrides/kubejs/server_scripts/mods_recipes/extendedcrafting/seed_crafting/tier4/add_crafting_core_recipes.js`
> - [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions), [Solidified Experience](https://forgebase.johnhalls.com/projectinfinity/items/actuallyadditions/solidified_experience)
> - Full source list: [[Sources]]

## Related

- [[Power Generation and Oil]] · [[Machines and Automation]] · [[Tools and Gear]]
- [[Foods]] · [[Experience farms]] · [[Project Infinity Changes]]
- [[Home]]

Back to [[Home]].
