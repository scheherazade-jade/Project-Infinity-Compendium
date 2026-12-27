---
type: mod
title: Mystical Agriculture
summary: "Mystical Agriculture overview, starting with where the Mystical Flower crop can be planted."
keywords:
  - mystical agriculture
  - crops
  - mystical flower
  - essences
  - infusion crystal
  - master infusion crystal
  - essence tiers
mod: Mystical Agriculture
mod_version: 7.0.24
mod_id: mysticalagriculture
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-26
tags:
  - mod/mysticalagriculture
---

# Mystical Agriculture

> [!abstract] In one line
> Mystical Agriculture overview, starting with where the Mystical Flower crop can be planted.

Mystical Agriculture is the pack's crop mod: grow resources as crops, harvest essences, and turn them into materials, mob drops, tools and armour. This page starts with where its **Mystical Flower** crop can be planted and grows as other systems are written up.

## Where the Mystical Flower crop can be planted

The **Mystical Flower** is the mod's flower crop (`mysticalagriculture:mystical_flower_crop`, grown from `mysticalagriculture:mystical_flower_seeds`). Like every Mystical Agriculture crop, it can be planted only on a block that extends vanilla `FarmBlock`: `MysticalCropBlock.mayPlaceOn` returns `state.getBlock() instanceof FarmBlock`. Being in `#minecraft:dirt`, or merely looking like farmland, is not enough.

| Block | Id | Where it comes from |
|---|---|---|
| Farmland | `minecraft:farmland` | Vanilla |
| Inferium Farmland | `mysticalagriculture:inferium_farmland` | Mystical Agriculture — tier 1 Essence Farmland |
| Prudentium Farmland | `mysticalagriculture:prudentium_farmland` | Mystical Agriculture — tier 2 Essence Farmland |
| Tertium Farmland | `mysticalagriculture:tertium_farmland` | Mystical Agriculture — tier 3 Essence Farmland |
| Imperium Farmland | `mysticalagriculture:imperium_farmland` | Mystical Agriculture — tier 4 Essence Farmland |
| Supremium Farmland | `mysticalagriculture:supremium_farmland` | Mystical Agriculture — tier 5 Essence Farmland |
| Insanium Farmland | `mysticalagradditions:insanium_farmland` | Mystical Agradditions |
| Primogel Soil | `justdirethings:goosoil_tier1` | Just Dire Things |
| Blazebloom Soil | `justdirethings:goosoil_tier2` | Just Dire Things |
| VoidShimmer Soil | `justdirethings:goosoil_tier3` | Just Dire Things |
| Shadowpulse Soil | `justdirethings:goosoil_tier4` | Just Dire Things |

All 11 pass the check: the five Mystical Agriculture farmlands and Insanium Farmland use `InfusedFarmlandBlock`, which extends `FarmBlock`, and the four Just Dire Things soils extend `GooSoilBase`, which extends `FarmBlock`. The tier only changes the harvest — Essence Farmland raises the second-seed chance and high-tier farmland boosts Inferium Seed essence drops — not whether the crop can be planted.

**Not valid:**

- **`#minecraft:dirt` blocks** — dirt, grass block, podzol, coarse dirt, mycelium, rooted dirt, moss block, mud, muddy mangrove roots and all the modded dirt variants (see [[Flowers]] for the full list). The check is `instanceof FarmBlock`, not the dirt tag.
- **`avaritia:soul_farmland`** — despite its name, `SoulFarmLandBlock` extends `BaseBlock`, not `FarmBlock`, so the check rejects it.
- **Rechiseled's top-face mixin does not change this.** Rechiseled 1.2.6 edits `BushBlock.mayPlaceOn`, but `MysticalCropBlock` overrides `mayPlaceOn` without calling `super`, so Mystical Agriculture crops still plant on the 15/16-high farmlands above. (Botania's flowers are affected — see [[Flowers]].)

> [!info] Sourced
> - `MysticalCropBlock.mayPlaceOn` is `return state.getBlock() instanceof FarmBlock;` — [`MysticalCropBlock.java`](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.20/src/main/java/com/blakebr0/mysticalagriculture/block/MysticalCropBlock.java#L123), branch `1.20`; the 7.0.24 jar's bytecode is the same `instanceof FarmBlock`. Every Mystical Agriculture crop uses this class or its only subclass, `InferiumCropBlock`.
> - `InfusedFarmlandBlock extends FarmBlock` in both Mystical Agriculture 7.0.24 and Mystical Agradditions 7.0.12; Just Dire Things 1.2.1's `GooSoilBase extends FarmBlock` with `GooSoilTier1`–`GooSoilTier4` under it. Read from the 0.0.53.3 instance's mods folder.
> - The pack's `config/mysticalagriculture-common.toml` sets `essenceFarmlandConversion = true`; the mod's guide (`book.mysticalagriculture.entry.essence_farmland`) says Essence Farmland is made by right-clicking Farmland with an essence or by crafting it, and the tier rules are in its page text.
> - `SoulFarmLandBlock extends BaseBlock` in Re-Avaritia 1.4.5; Rechiseled's `BushBlockMixin` targets `BushBlock.mayPlaceOn` and does not touch the `MysticalCropBlock` override.

## The Infusion Crystal

The **Infusion Crystal** (`mysticalagriculture:infusion_crystal`) is the reusable catalyst of the essence tier recipes; the **Master Infusion Crystal** (`mysticalagriculture:master_infusion_crystal`) is its unlimited-use counterpart.

| Fact | Value |
|---|---|
| Uses | **1000** — `config/mysticalagriculture-common.toml` sets `infusionCrystalUses = 1000`, and the item's max damage is `infusionCrystalUses - 1` = **999** |
| Returned after a craft | A copy of the same item at **damage + 1** (`BaseReusableItem.getCraftingRemainingItem`); when the new damage would pass the maximum the remainder is empty, so the crystal breaks on its last use. This damaged, returned crystal is what players call a "spent" crystal |
| Master Infusion Crystal | `MasterInfusionCrystalItem` is `BaseReusableItem(0)` — it returns itself undamaged and never wears out (guide: "has infinite durability") |
| Recipes that use it | The essence tier recipes take the **item tag** `mysticalagriculture:infusion_crystals` in the middle of 4 lower-tier essences: Prudentium ← 4 Inferium, Tertium ← 4 Prudentium, Imperium ← 4 Tertium, Supremium ← 4 Imperium (Mystical Agriculture), Insanium ← 4 Supremium (Mystical Agradditions), Etherium / Extremium / Divinium (Mystical Expansion) |
| Its own recipe | Unchanged: 4 × Inferium Essence + 4 × Prosperity Shard around a diamond |

> [!warning] The basic Infusion Crystal is not accepted by the tier recipes in this pack
> The mod's own tag holds both crystals, but `kubejs/server_scripts/tags.js` removes `mysticalagriculture:infusion_crystal` from `mysticalagriculture:infusion_crystals`, leaving only `master_infusion_crystal` in the tag. As Project Infinity installs it, the essence tier recipes above are therefore satisfied **only by the Master Infusion Crystal**; the 1000-use Infusion Crystal is not accepted by them. (`logs/kubejs/server.log` shows 301/301 KubeJS server scripts loaded with 0 errors, so the removal is in effect.) The Master Infusion Crystal's own recipe is removed by `remove_recipes.js` and re-added in `misc.js` as a 3×3: 4 × `kubejs:infinity_4` and 4 × `mysticalagriculture:prosperity_shard` around `#matc:supremium`.

> [!info] Sourced
> - `MysticalAgriculture-1.20.1-7.0.24.jar` → `com/blakebr0/mysticalagriculture/item/InfusionCrystalItem.class` (`extends BaseReusableItem`, constructed with `1000`, `getMaxDamage` returns `ModConfigs.INFUSION_CRYSTAL_USES.get() - 1`), `com/blakebr0/mysticalagriculture/item/MasterInfusionCrystalItem.class` (`BaseReusableItem(0)`); `com/blakebr0/mysticalagriculture/config/ModConfigs.class` (`infusionCrystalUses`); `assets/mysticalagriculture/lang/en_us.json` (guide pages); `data/mysticalagriculture/recipes/{prudentium,tertium,imperium,supremium}_essence.json` and `infusion_crystal.json`; `data/mysticalagriculture/tags/items/infusion_crystals.json` (both crystals).
> - `Cucumber-1.20.1-7.0.16.jar` → `com/blakebr0/cucumber/item/BaseReusableItem.class` (`hasCraftingRemainingItem` true; `getCraftingRemainingItem` copies the stack, sets count 1, applies Unbreaking then damage + 1; empty when damage exceeds max).
> - `MysticalAgradditions-1.20.1-7.0.12.jar` → `data/mysticalagradditions/recipes/insanium_essence.json`; `MysticalExpansion-1.20.1-1.0.0.jar` → `data/mysticalexpansion/recipes/{etherium,extremium,divinium}_essence_recipe.json` — all `"tag": "mysticalagriculture:infusion_crystals"`.
> - Pack: `config/mysticalagriculture-common.toml` (`infusionCrystalUses = 1000`); `kubejs/server_scripts/tags.js` (the tag removal, inside `ServerEvents.tags('item', …)`); `kubejs/server_scripts/recipe_change/remove_recipes.js` (`mysticalagriculture:master_infusion_crystal` in the by-output removal list); `kubejs/server_scripts/misc.js` (the re-added 3×3 Master Infusion Crystal recipe); `logs/kubejs/server.log` (301/301 scripts, 0 errors).

## Sources

| Source | Supports |
|---|---|
| [`MysticalCropBlock.java`](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.20/src/main/java/com/blakebr0/mysticalagriculture/block/MysticalCropBlock.java) | `mayPlaceOn` — `instanceof FarmBlock` |
| [`InfusedFarmlandBlock.java`](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.20/src/main/java/com/blakebr0/mysticalagriculture/block/InfusedFarmlandBlock.java) | `extends FarmBlock`, the five Essence Farmland tiers |
| [ForgeBase — Mystical Agriculture guide](https://forgebase.johnhalls.com/projectinfinity/mods/mystical-agriculture) | Mod version 7.0.24 in this pack; `essenceFarmlandConversion`, seed and Essence Farmland basics |
| [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) | `config/mysticalagriculture-common.toml`; checked against the local 0.0.53.3 instance's jars |
| Mystical Agriculture 7.0.24 and Mystical Agradditions 7.0.12 jars | Lang names, guide text, class hierarchy |
| Just Dire Things 1.2.1, Re-Avaritia 1.4.5, Rechiseled 1.2.6 jars | `GooSoilBase`, `SoulFarmLandBlock`, and the `BushBlock.mayPlaceOn` mixin |

## Related

- [[Flowers]] — Botania's flowers and where they can be planted
- [[Crafter]] — the RFTools Utility Crafter: its slots and craft modes decide where a returned Infusion Crystal goes
- [[Home]]
