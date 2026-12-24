---
type: reference
title: Ether Gas
summary: "How to make Industrial Foregoing's Ether Gas with the Fluid Laser Base — lens, mob and depth — and what the Woot addon's Laser Drill Upgrade actually does (it is not required)."
keywords:
  - ether gas
  - ether_gas
  - industrial foregoing
  - fluid laser base
  - laser drill
  - laser drill upgrade
  - laser lens
  - woot
  - woot revived
  - ifwootaddon
  - wither
  - piglich
  - fluid drill
mod: Industrial Foregoing
mod_version: 1.20.1-3.5.28
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/industrial-foregoing
  - fluid
  - guide
---

# Ether Gas

> [!abstract] In one line
> How to make Industrial Foregoing's Ether Gas with the Fluid Laser Base — lens, mob and depth — and what the Woot addon's Laser Drill Upgrade actually does (it is not required).

**Ether Gas** (`industrialforegoing:ether_gas`) is an Industrial Foregoing fluid. In Project Infinity it comes from a **Fluid Laser Base** draining a **Wither** with a **purple Laser Lens**, or — a pack-added recipe — a **Piglich** with a **blue Laser Lens**. The Woot addon's **Laser Drill Upgrade** is a Woot Revived factory upgrade that produces the same fluids inside Woot; it is **not** needed for the Fluid Laser Base.

## On this page

- [[#At a glance]]
- [[#Fluid Laser Base setup]]
- [[#Woot Laser Drill Upgrade]]
- [[#Lenses and recipes]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Route | Machine | Mob and lens | Output per operation | Conditions |
|---|---|---|---|---|
| **Wither** (Industrial Foregoing recipe) | `industrialforegoing:fluid_laser_base` charged by `industrialforegoing:laser_drill` | `minecraft:wither` + **purple** Laser Lens (`industrialforegoing:laser_lens10`) | **10 mB** Ether Gas | Any biome; drill depth −64 to 256 |
| **Piglich** (pack recipe) | same | `allthemodium:piglich` + **blue** Laser Lens (`industrialforegoing:laser_lens11`) | **25 mB** Ether Gas | Any biome; drill depth 0 to 256 |
| **Woot factory** (optional) | Woot Revived factory + **Laser Drill Upgrade** in an Upgrade Slot | Simulate the Wither or Piglich; set the same lens on the upgrade | Same recipe amount, added to Woot's fluid drops | Woot factory running |

**Short version:** the Laser Drill Upgrade does not go into the Fluid Laser Base and is not required. For the Fluid Laser Base, put a **purple Laser Lens** in its lens slot and put a **Wither** at the base — the IF quest book recommends a **Stasis Chamber** under the Wither. If you have a **Piglich**, a **blue Laser Lens** gives 2.5× the Ether Gas per operation.

## Fluid Laser Base setup

1. Place a **Fluid Laser Base** (`industrialforegoing:fluid_laser_base`).
2. Put the lens in its single **lens** slot (the blue slot in the GUI). The base does nothing with an empty lens slot, and the lens must match a recipe's catalyst; the lens is not consumed. For a Wither that is the **purple Laser Lens** (`industrialforegoing:laser_lens10`) — every coloured lens has the same display name, *Laser Lens*, so match the colour or the item id.
3. Put the mob in the **3×3×3 cube centred on the base** — the mod's guide says *"when placed right on top of a Wither"*. Per operation the base finds a matching `LivingEntity` in its box, checks it has **more than 5 HP**, deals **5 damage** and fills its output tank with the recipe's fluid.
4. Keep the mob there: the pack's Ether Gas quest (`4DE479CF689A5A65`, chapter `industrial_foregoing`) says *"For Ether Gas you need to drain a Wither with a Fluid Drill"* and *"Put a Stasis Chamber under the wither so its not moving and destroys your Base"*. The **Stasis Chamber** (`industrialforegoing:stasis_chamber`) freezes and heals entities in its working area — see [[Stasis Chamber]].
5. Charge the base with **Laser Drill** (`industrialforegoing:laser_drill`) blocks in their working area, supplied with power. The base's operation progress (`MachineResourceProductionConfig.FluidLaserBaseConfig.maxProgress`) is **20** in the pack config, and its output tank holds **32,000 mB**.
6. Pipe the Ether Gas out of the base's output tank.

The base's **drill depth** is set with the two arrow buttons in its GUI (minimum −64, maximum 255) and defaults to the base's own Y level. Both Ether Gas recipes have an empty biome whitelist/blacklist, so the base works in any biome, provided the depth is inside −64..256 (Wither) or 0..256 (Piglich).

For the **Piglich route**, note there is no Piglich spawn egg item in the pack, so the Mob Swab loop cannot make one (see [[Spawn eggs]]). Instead, capture a live Piglich in The Other's **Ancient Pyramid** (`allthemodium:soul_sand_valley` biome) with an Industrial Foregoing **Mob Imprisonment Tool** (`industrialforegoing:mob_imprisonment_tool`), bring it back and release it inside the base's 3×3×3 cube.

> [!info] Sourced
> Piglich has no spawn egg item — see [[Spawn eggs#Which mobs it covers — and the exceptions]]. `allthemodium-1.20.1-47.1.25-2.5.8.jar` registers only the `allthemodium:piglich` entity (`com/thevortex/allthemodium/registry/ModRegistry.class`); it spawns in `allthemodium:ancient_pyramid` (`data/allthemodium/worldgen/structure/ancient_pyramid.json` `spawn_overrides`, biome tag `allthemodium:soul_sand_valley`).

> [!info] Sourced
> `industrial-foregoing-1.20.1-3.5.28.jar` → `data/industrialforegoing/recipes/laser_drill_fluid/ether_gas.json` (catalyst `industrialforegoing:laser_lens10`, entity `minecraft:wither`, output 10 mB `industrialforegoing:ether_gas`, depth −64..256, weight 8, empty whitelist/blacklist); `com/buuz135/industrial/block/resourceproduction/tile/FluidLaserBaseTile.class` (decompiled with `javap`: empty catalyst returns; recipe filtered by catalyst and `getValidRarity`; the entity branch finds a matching `LivingEntity` in `Shapes.box(-1,0,-1,2,3,2)` moved to the base position, requires health > 5, deals 5 damage, then fills 10 mB; the empty-entity branch fills directly; output tank 32,000 mB; depth buttons clamp −64..255; default depth = base Y); `assets/industrialforegoing/patchouli_books/industrial_foregoing/en_us/entries/resource_production/{ether_gas,fluid_laser_base,laser_drill}.json`; `assets/industrialforegoing/lang/en_us.json` (`Fluid Laser Base`, `Laser Lens`, `Ether Gas`).
>
> Pack: `kubejs/server_scripts/mods_recipes/industrialforegoing/add_ether_gas.js` (blue lens `laser_lens11` + `allthemodium:piglich` → 25 mB Ether Gas, depth 0..256); `config/industrialforegoing/machine-resource-production.toml` (`FluidLaserBaseConfig.maxProgress = 20`); `config/ftbquests/quests/chapters/industrial_foregoing.snbt` quest `4DE479CF689A5A65` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.industrial_foregoing.quest30.description1–2`).

## Woot Laser Drill Upgrade

**What it is.** `ifwootaddon:laser_drill_upgrade` (**Laser Drill Upgrade**), from **Industrial Foregoing: Woot Addon** (`ifwootaddon` 20.1.1.2, for **Woot Revived** 20.1.1.11). It is a **Woot Revived factory upgrade**, not an upgrade for the Industrial Foregoing Fluid Laser Base or Laser Drill, and it is **not required to make Ether Gas**.

**What it does.** Put it in a Woot **Upgrade Slot** (`woot_revived:factory_upgrade`; the slot block takes upgrade items by right-click, as the Woot guide describes), then right-click the slot with a **Laser Lens** — the lens is stored on the upgrade and not consumed. While the Woot factory simulates a mob, the upgrade reads Industrial Foregoing's `laser_drill_fluid` recipes and, for every recipe whose **catalyst matches the lens** and whose **`entity` matches the simulated mob**, adds that recipe's output fluid to Woot's fluid drops. The addon's guidebook says: *"Apply the upgrade to the slot, then right-click the slot with a lens to make the upgrade produce all fluids that lens can generate."*

| Lens on the upgrade | Simulated mob | Fluid added to Woot's fluid drops |
|---|---|---|
| Purple Laser Lens (`laser_lens10`) | `minecraft:wither` | 10 mB `industrialforegoing:ether_gas` |
| Blue Laser Lens (`laser_lens11`) | `allthemodium:piglich` | 25 mB `industrialforegoing:ether_gas` (pack recipe) |
| Stygian Laser Lens (`ifwootaddon:stygian_laser_lens`) | any mob with an addon recipe | `woot_revived:mob_tears_fluid` — 15 mobs: zombie 1,000 mB, skeleton 1,000, creeper 1,000, spider 1,000, chicken 500, cow 500, pig 500, sheep 500, blaze 2,000, enderman 5,000, ghast 5,000, wither skeleton 5,000, ender dragon 10,000, wither 20,000, warden 30,000 |

Entity-less fluid recipes — the base Industrial Foregoing **lava** and **oil** laser fluids, which use `entity: "minecraft:empty"` — are **not** produced by the upgrade: `LaserDrill.modifyDrops` skips recipes whose `entity` is the empty id.

**Crafting it (pack recipe).** The addon's own `ifwootaddon:dissolution_chamber/laser_drill_upgrade` recipe is removed by `kubejs/server_scripts/recipe_change/remove_recipes.js` and replaced in `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js`:

| Dissolution Chamber input | Count |
|---|---|
| `woot_revived:upgrade_base` | 2 |
| `industrialforegoing:machine_frame_advanced` | 1 |
| `industrialforegoing:fluid_laser_base` | 2 |
| `thermal:diamond_gear` | 2 |
| `industrialforegoing:laser_drill` | 1 |
| Fluid: `woot_revived:vitality_fuel_fluid` | 2,000 mB |
| Processing time | 200 ticks |

The recipe's output carries the NBT `{UpgradeItemVariant:"default"}`.

> [!info] Sourced
> `ifwootaddon-20.1.1.2.jar` → `assets/ifwootaddon/lang/en_us.json` (`Laser Drill Upgrade`); `assets/woot_revived/guidebook/upgrades/industrial-foregoing.md` (the right-click-with-lens instruction); `wootrevived/ifwootaddon/upgrades/LaserDrill.class` and `LaserDrill$Variant.class` (decompiled with `javap`: `interact` sets the variant from a Laser Lens colour or stores any other lens in `LensStack` with variant `DEFAULT`; `modifyDrops` filters `industrialforegoing:laser_drill_fluid` recipes by `catalyst.test(lens)`, `entity != EMPTY` and `entity == factory mob`, then adds the recipe's output `FluidStack` to `getFluidDrops()`); `data/ifwootaddon/recipes/laser_drill_fluid/*.json` (15 mob-tear recipes, catalyst `ifwootaddon:stygian_laser_lens`); `data/ifwootaddon/recipes/dissolution_chamber/{laser_drill_upgrade,stygian_laser_lens}.json`.
>
> `industrial-foregoing-1.20.1-3.5.28.jar` → `com/buuz135/industrial/recipe/LaserDrillFluidRecipe.class` (fields `catalyst`, `entity`, `output`); `data/industrialforegoing/recipes/laser_drill_fluid/{ether_gas,lava,oil}.json`.
>
> `woot-revived-20.1.1.11.jar` → `assets/woot_revived/guidebook/machines-blocks/upgrade-slot.md`; `assets/woot_revived/lang/en_us.json` (`Upgrade Slot`, `Factory Upgrade`).
>
> Pack: `kubejs/server_scripts/recipe_change/remove_recipes.js` (line 431); `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js` (the replacement recipe); `kubejs/server_scripts/mods_recipes/industrialforegoing/add_ether_gas.js`; `config/ftbquests/quests/chapters/woot.snbt` (Laser Drill Upgrade quest `405320B5E5B9B6AC`).

## Lenses and recipes

Coloured **Laser Lenses** are made in an Industrial Foregoing **Dissolution Chamber**: 4× `forge:glass_panes`, the matching dye, and 250 mB `industrialforegoing:latex`. The two relevant ones:

| Lens | Dye | Used for |
|---|---|---|
| `industrialforegoing:laser_lens10` | `forge:dyes/purple` | Wither → Ether Gas (10 mB) |
| `industrialforegoing:laser_lens11` | `forge:dyes/blue` | Piglich → Ether Gas (25 mB, pack recipe) |

The addon's **Stygian Laser Lens** (`ifwootaddon:stygian_laser_lens`) is also a Dissolution Chamber recipe — 4× `forge:glass_panes`, 1× `woot_revived:stygian_ingot`, 250 mB `industrialforegoing:latex` — and is the catalyst for the addon's `woot_revived:mob_tears_fluid` recipes. The addon also adds shapeless recipes that turn a Stygian Laser Lens plus a dye into the matching coloured Industrial Foregoing lens (e.g. purple dye → `laser_lens10`, blue dye → `laser_lens11`).

> [!info] Sourced
> `industrial-foregoing-1.20.1-3.5.28.jar` → `data/industrialforegoing/recipes/dissolution_chamber/laser_lens{10,11}.json`; `ifwootaddon-20.1.1.2.jar` → `data/ifwootaddon/recipes/dissolution_chamber/stygian_laser_lens.json` and `data/ifwootaddon/recipes/laser_lens_{purple,blue}.json`.

## Project Infinity notes

- `industrialforegoing:ether_gas_bucket` is listed in `config/jei/blacklist.json` (line 4334), so the bucket item is hidden from JEI's item list. The Fluid Laser Base's own JEI category still shows the catalyst lens, mob, depth and biome conditions.
- The pack adds no other Ether Gas recipe and removes none: the only two `laser_drill_fluid` recipes that output `industrialforegoing:ether_gas` are the mod's **Wither** recipe (purple lens, 10 mB) and the pack's **Piglich** recipe (blue lens, 25 mB, `kubejs:industrialforegoing/laser_drill_fluid/ether_gas_piglich`).
- The pack uses Ether Gas as an input elsewhere (AE2 reaction chamber, Industrial Foregoing dissolution chamber, Masterful Machinery Essenceforge and Fire Attuned recipes), but does not add another way to produce it.

> [!info] Sourced
> Pack: `config/jei/blacklist.json` line 4334; `kubejs/server_scripts/mods_recipes/industrialforegoing/add_ether_gas.js`; `kubejs/server_scripts/mods_recipes/ae2/add_reaction.js`; `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js`; `kubejs/server_scripts/mods_recipes/masterfull_machinery/essenceforge/essenceforge_recipes_tier{1,2,3,4}.js`; `kubejs/server_scripts/mods_recipes/masterfull_machinery/fire_attuned/fire_attuned_recipes_{1,2}.js`. Checked against `mods/industrial-foregoing-1.20.1-3.5.28.jar` `data/industrialforegoing/recipes/laser_drill_fluid/` and `mods/ifwootaddon-20.1.1.2.jar` `data/ifwootaddon/recipes/laser_drill_fluid/`.

## Sources

| Source | Supports |
|---|---|
| `industrial-foregoing-1.20.1-3.5.28.jar` (local 0.0.53.3 Prism instance) | `laser_drill_fluid/ether_gas.json`, `FluidLaserBaseTile.class`, `LaserDrillFluidRecipe.class`, `FluidLaserBaseConfig`, IF patchouli entries, lens recipes, lang |
| `ifwootaddon-20.1.1.2.jar` (local 0.0.53.3 Prism instance) | `LaserDrill.class`, `LaserDrill$Variant.class`, `IFItemsRegistry.class`, addon guidebook `upgrades/industrial-foregoing.md`, 15 `laser_drill_fluid/*_mob_tears.json` recipes, `stygian_laser_lens` recipe and lens-colour recipes |
| `woot-revived-20.1.1.11.jar` (local 0.0.53.3 Prism instance) | Woot guidebook `machines-blocks/upgrade-slot.md`, lang, `factory_upgrade` recipe |
| Pack 0.0.53.3 files (local Prism instance) | `kubejs/server_scripts/mods_recipes/industrialforegoing/{add_ether_gas,add_dissolution_chamber}.js`, `kubejs/server_scripts/recipe_change/remove_recipes.js`, `config/industrialforegoing/machine-resource-production.toml`, `config/ftbquests/quests/chapters/{industrial_foregoing,woot}.snbt`, `kubejs/assets/ftbquestlocalizer/lang/en_us.json`, `config/jei/blacklist.json` |

Specific files and classes read for **[[Ether Gas]]**:

- Industrial Foregoing jar: `data/industrialforegoing/recipes/laser_drill_fluid/{ether_gas,lava,oil}.json`; `data/industrialforegoing/recipes/dissolution_chamber/laser_lens{0..15}.json`; `com/buuz135/industrial/block/resourceproduction/tile/FluidLaserBaseTile.class` and its `$1` (decompiled); `com/buuz135/industrial/recipe/LaserDrillFluidRecipe.class`; `com/buuz135/industrial/block/resourceproduction/tile/LaserDrillTile.class`; `assets/industrialforegoing/patchouli_books/industrial_foregoing/en_us/entries/resource_production/{ether_gas,fluid_laser_base,laser_drill}.json` and `misc/stasis_chamber.json`; `assets/industrialforegoing/lang/en_us.json`.
- Woot addon jar: `wootrevived/ifwootaddon/upgrades/LaserDrill.class` and `LaserDrill$Variant.class` (decompiled with `javap -p -c`); `wootrevived/ifwootaddon/mixins/LaserLensItemMixin.class`; `wootrevived/ifwootaddon/registries/IFItemsRegistry.class`; `assets/woot_revived/guidebook/upgrades/industrial-foregoing.md`; `data/ifwootaddon/recipes/laser_drill_fluid/*.json` (15 files); `data/ifwootaddon/recipes/dissolution_chamber/{laser_drill_upgrade,stygian_laser_lens}.json`; `data/ifwootaddon/recipes/laser_lens_*.json`.
- Woot Revived jar: `assets/woot_revived/guidebook/machines-blocks/upgrade-slot.md`; `assets/woot_revived/lang/en_us.json`; `data/woot_revived/recipes/{upgrade_base,factory_upgrade}.json`.
- Pack: the files listed in the Sources table above.

## Related

- [[Sources]] — every source used in the vault
- [[Tips]] — shorter practical answers
- [[Home]] — the vault index and house style

Back to [[Home]].
