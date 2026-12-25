---
type: reference
title: Ranged weapons
summary: "Bows, crossbows and tridents in Project Infinity 0.1 by mod, with the special arrow abilities that attach to them."
keywords:
  - bow
  - bows
  - crossbow
  - crossbows
  - trident
  - ranged
  - potion arrow
  - homing arrow
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - guide
  - tools
  - ranged
---

# Ranged weapons

> [!abstract] In one line
> Bows, crossbows and tridents in Project Infinity 0.1 by mod, with the special arrow abilities that attach to them.

Bows whose damage is a vanilla value (bow damage is set by the **arrow**, not the bow) carry only the tier's extra values; where a mod gives its bow an ability, it is listed. Conventions for tier values are in [[Tools]].

## On this page

- [[#Minecraft (vanilla)]]
- [[#Botania]]
- [[#Just Dire Things]]
- [[#Redstone Arsenal]]
- [[#Draconic Evolution]]
- [[#Mystical Agriculture and Mystical Adaptations]]
- [[#Twilight Forest]]
- [[#ArmorPlus]]
- [[#Re-Avaritia and Avaritia Expand]]
- [[#Cataclysm]]
- [[#Mekanism]]
- [[#ProjectE and Project Extended]]
- [[#Industrial Foregoing]]
- [[#Apotheosis Inert Trident]]
- [[#Sources]]

## Minecraft (vanilla)

**Bow**, **Crossbow**, **Trident** — standard 1.20.1 behaviour. Trident enchantments: Loyalty, Riptide, Channeling, Impaling.

## Botania

- **Livingwood Bow** (`botania:livingwood_bow`) — mana per shot; 40 mana per durability in the [[Mana spending tools]] table.
- **Crystal Bow** (`botania:crystal_bow`) — enhanced; arrow cost 200 mana per shot (100 with the Infinity enchantment); it is a mana-consuming weapon — see [[Mana spending tools]].

**What makes them special:** both bows draw on your carried mana instead of needing arrows. The Livingwood Bow repairs at 40 mana per durability point; the **Crystal Bow** conjures an arrow whenever it can see 200 mana (100 with Infinity) — the shot still costs 1 durability, and paying that durability is what spends the mana.

> [!info] Sourced
> [[Mana spending tools]] — `LivingwoodBowItem`, `CrystalBowItem`.

## Just Dire Things

Four bows (`justdirethings:bow_ferricore`, `bow_blazegold`, `bow_celestigem`, `bow_eclipsealloy`) with a 20-tick full draw and **two Potion Canister slots** (apply potion effects to enemies).

| Bow | Tier bonus | Durability | Abilities (registered) |
|---|---:|---:|---|
| Ferricore Bow | 2.5 | 500 | Potion Arrow |
| Blazegold Bow | 3.0 | 1440 | Potion Arrow, Splash, Lava Repair |
| Celestigem Bow | 4.0 | 1561 | Potion Arrow, Splash, Lingering, Homing Arrow |
| Eclipse Alloy Bow | 5.0 | 2561 | Potion Arrow, Splash, Lingering, Homing Arrow, Yondu Arrow, Phase |

Lang names: `POTIONARROW` "Potion Arrow" ("Insert a Potion Canister to apply effects to enemies"), `SPLASH` "Splash", `LINGERING` "Lingering", `HOMING` "Homing Arrow", `EPICARROW` "Yondu Arrow", `PHASE` "Phase".

**What the abilities do** (installed in a smithing table; Shift-right-click a held bow to configure it):

- **Potion Arrow** — the bow takes **Potion Canisters** in its two slots; arrows carry the potion's effect to the enemies they hit.
- **Splash** — arrow impacts become a splash effect, spreading the potion over a wider area.
- **Lingering** — the potion leaves a lingering cloud like a lingering potion.
- **Homing Arrow** — arrows seek nearby targets.
- **Yondu Arrow** — activated ability: the next arrow chains from one mob to the next, up to 10 times.
- **Phase** — walk through walls and obstacles while active (the floor and blocks such as bedrock stay solid).

> [!info] Sourced
> `Forge-justdirethings-1.2.1.jar`: `FerricoreBow`, `BlazegoldBow`, `CelestigemBow`, `EclipseAlloyBow` (constructor + `registerAbility`), `basetools.BaseBow` (`getMaxDraw` 20.0, `CANISTER_SLOTS` 2), lang `justdirethings.ability.*` and `justdirethings.*.detailtext`, patchouli `entries/upgrade_{potionarrow,splash,lingering,homing,epicarrow,phase}.json`.

## Redstone Arsenal

`flux_bow`, `flux_crossbow`, `flux_trident` — Flux-Infused tier; FE-powered (800,000 FE, 10,000 FE/t) with Quelled / Empowered modes and the `flux_trident` entity. `FluxBowItem`/`FluxCrossbowItem`/`FluxTridentItem` are `IMultiModeFluxItem`. **Empowered** is the state that spends FE for the flux effect (`Flux Arrow`); **Quelled** turns that effect off.

> [!info] Sourced
> `redstone_arsenal-1.20.1-8.0.1.24.jar`: `ModItems`, `FluxBowItem`, `FluxCrossbowItem`, `FluxTridentItem`, lang.

## Draconic Evolution

`draconicevolution:wyvern_bow`, `draconic_bow`, `chaotic_bow` — energy-powered bows on the Wyvern, Draconic and Chaotic tiers; `EquipCfg` defaults: bow base damage 1.25 / 1.75 / 2.5, bow draw speed and energy per shot from the same config; modules apply. See [[Draconic Evolution]].

> [!info] Sourced
> `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar`: `EquipCfg`, `ModularBow`, lang `item.draconicevolution.item_*_aoe` / `proj_*` modules; `config/brandon3055/DraconicEvolution.cfg`.

## Mystical Agriculture and Mystical Adaptations

A **bow** and a **crossbow** for each tier (`mysticalagriculture:<tier>_bow`, `<tier>_crossbow`): Inferium, Prudentium, Tertium, Imperium, Supremium, Awakened Supremium, plus `mysticaladaptations:insanium_bow` / `insanium_crossbow`. They use the tier's enchantability and durability (2000 / 2800 / 4000 / 6000 / −1 / −1 / −1).

**What makes them special:**

- **Infinite durability on Supremium, Awakened Supremium and Insanium** — `getUses()` is −1 → `maxDamage` −1 → `canBeDepleted()` false → the bow/crossbow cannot be damaged (no durability bar).
- **Augments.** Bows and crossbows are `ITinkerable` (types `WEAPON` + `BOW`/`CROSSBOW`) with 1 slot, or 2 on Awakened Supremium and Insanium; **no augment in the pack accepts `BOW`, `CROSSBOW` or `WEAPON`**, so no Tinkering Table augment can be installed. They can be repaired in an Anvil with their Essence Ingot (mod guide).
- **Tier bonuses.** Each bow/crossbow adds a **draw-speed multiplier** and **bonus arrow damage** (`EssenceBowItem`/`EssenceCrossbowItem`):

| Tier | Augment slots | Draw-speed multiplier | Bonus damage |
|---|---:|---:|---:|
| Inferium | 1 | 1.1 | 1.0 |
| Prudentium | 1 | 1.2 | 1.5 |
| Tertium | 1 | 1.35 | 2.0 |
| Imperium | 1 | 1.55 | 2.5 |
| Supremium | 1 | 1.8 | 3.0 |
| Awakened Supremium | 2 | 2.1 | 4.0 |
| Insanium (Adaptations) | 2 | 2.0 | 3.5 |

The multiplier scales how fast the shot charges (higher = faster draw); the bonus is added directly to the arrow's base damage. **Sourced** — `Cucumber` `BaseBowItem`/`BaseCrossbowItem` applies `getDrawSpeedMulti` to the draw progress and adds `getBonusDamage` to the arrow.

> [!info] Sourced
> `MysticalAgriculture-1.20.1-7.0.24.jar`: `ModItemTier` (SUPREMIUM/AWAKENED_SUPREMIUM uses −1), `ModItems` bow/crossbow registrations (slots 1 or 2; multipliers and bonus damage listed above), `EssenceBowItem`/`EssenceCrossbowItem` (TYPES `WEAPON` + `BOW`/`CROSSBOW`, `getDrawSpeedMulti`, `getBonusDamage`); `Cucumber-1.20.1-7.0.16.jar`: `BaseBowItem`/`BaseCrossbowItem` (draw multiplier and added arrow damage); `mysticaladaptations-1.20.1-1.0.1.jar`: `insanium_bow`/`insanium_crossbow` (`ModItems$8`/`$9`: slots 2, tinkerable tier 6, multiplier 2.0, bonus 3.5), `ModItemTier.INSANIUM` (uses −1); augment type lists from the augment classes in both jars.

## Twilight Forest

| Bow | Note |
|---|---|
| Ender Bow (`twilightforest:ender_bow`) | teleports you to the arrow's landing spot (Ender Pearl style) |
| Ice Bow (`twilightforest:ice_bow`) | fires an Ice Arrow |
| Seeker Bow (`twilightforest:seeker_bow`) | homing arrows |
| Tri-Bow (`twilightforest:triple_bow`) | fires three arrows at once |

> [!info] Sourced
> `twilightforest-1.20.1-4.3.2508-universal.jar`: `twilightforest.item.EnderBowItem`, `IceBowItem`, `SeekerBowItem`, `TripleBowItem`.

## ArmorPlus

Bows on the ArmorPlus tiers (`armorplus:coal_bow`, `emerald_bow`, `infused_lava_bow`, `lapis_bow`, `obsidian_bow`, `redstone_bow`, `super_star_bow` "Skeletal King's Bow", plus base items). Stats use the `APToolProperties` tiers (see [[Tools#Tier tables at a glance]]). **Special ability:** none beyond the tier stats.

> [!info] Sourced
> `armorplus-1.20.1-20.2.3.jar` item/lang registrations (`*_bow`, `*_bow_base`), `APToolProperties`.

## Re-Avaritia and Avaritia Expand

| Item | Mod | What makes it special |
|---|---|---|
| Longbow of the Heavens (`avaritia:infinity_bow`) | Re-Avaritia | infinity bow; **Trace Attack** mode (`tooltip.avaritia.tool.infinity_bow_tracer`); advancement title "Heaven falls" |
| Blaze Shining Bow (`avaritia:blaze_bow`) | Re-Avaritia | blaze tier bow; **Area Burning** mode (`tooltip.avaritia.tool.blaze_bow_burning`); switchable |
| Crystal Bow (`avaritia:crystal_bow`) | Re-Avaritia | crystal tier bow |
| Crossbow of the Inferno (`avaritia:infinity_crossbow`) | Re-Avaritia | infinity crossbow; **MultiShoot** mode (`tooltip.avaritia.tool.infinity_crossbow_multi`) |
| Trident of the Sea Abyss (`avaritia:infinity_trident`) | Re-Avaritia | infinity trident; modes **Normal**, **Loyalty** and **Riptide** (`infinity_trident_normal/loyalty/riptide`) |
| Blaze Bow (`avaritia_expand:blaze_bow`) | Avaritia Expand | separate low-tier bow |
| Crystal Matrix Bow (`avaritia_expand:crystal_bow`) | Avaritia Expand | separate crystal-tier bow |

**Indestructible Infinity tier:** the Longbow of the Heavens, Crossbow of the Inferno and Trident of the Sea Abyss all implement `IUndamageable`; Re-Avaritia's `ItemStackMixin` cancels `hurtAndBreak` for any such item, so they cannot be damaged.

> [!info] Sourced
> `Re-Avaritia-forge-1.20.1-1.4.5.jar` item registration/lang (`blaze_bow`, `crystal_bow`, `infinity_bow` "Longbow of the Heavens", `infinity_crossbow`, `infinity_trident`; mode labels `tooltip.avaritia.tool.*`); `avaritia_expand-*.jar` item/lang.

## Cataclysm

**Cursed Bow** (`cataclysm:cursed_bow`) — fires three Phantom Arrows; its special arrow fires two shots. See the Cataclysm sections of [[Armor and weapon upgrades]].

> [!info] Sourced
> `L_Enders_Cataclysm-3.31.jar`: item registration, lang `item.cataclysm.cursed_bow.desc`.

## Mekanism

**Electric Bow** (`mekanism:electric_bow`), config `config/Mekanism/gear.toml`:

| Setting | Value |
|---|---:|
| Max energy | 120,000 J |
| Charge rate | 600 J/t |
| Energy per arrow | 120 J |
| Energy per fire arrow | 1,200 J |

**Special ability:** the bow is energy-powered (Joules): each arrow costs 120 J and each fire arrow 1,200 J; charge rate 600 J/t. It also has a fire mode (`setFireState`/`getFireState`, toggled through `IModeItem`).

> [!info] Sourced
> `config/Mekanism/gear.toml` `[gear.electric_bow]`; `mekanism:electric_bow` item.

## ProjectE and Project Extended

- **Dark Matter Shears / Red Matter Shears** are the ProjectE cutting tools (not ranged).
- **Project Extended** adds **Dark Matter Trident** (`projectextended:dark_matter_trident`) and **Red Matter Trident** (`projectextended:red_matter_trident`). `PETrident` extends `TridentItem` and is **chargeable** (`IItemCharge`, charge bar like the other ProjectE tools) with four modes (`IItemMode`): **Normal**, **Channeling**, **Riptide** and **Shockwave**.

> [!info] Sourced
> `ProjectExtended-1.20.1-1.5.0.jar`: `gg.galaxygaming.projectextended.common.items.PETrident` (`TridentItem`, `IItemCharge`, `IItemMode`; constants `NORMAL`, `CHANNELING`, `RIPTIDE`, `SHOCKWAVE`), lang `mode.projectextended.trident.1–4`; `ProjectE-1.20.1-PE1.0.1.jar` items.

## Industrial Foregoing

**Infinity Trident** (`industrialforegoing:infinity_trident`), seven tiers Poor → Artifact (energy values in the table on [[Drills#Industrial Foregoing Infinity Drill]]); tier perks add **Loyalty**, **Riptide** and **Channeling**, with AoE channeling and hit damage.

> [!info] Sourced
> Industrial Foregoing Patchouli `entries/tools/infinity_trident.json`; item registration; `config/jei/blacklist.json`.

## Apotheosis Inert Trident

`apotheosis:inert_trident` is the unenchanted trident base item — the full trident is made by **Infusion Enchanting** (see [[Armor and weapon upgrades]] for the infusion mechanics).

> [!info] Sourced
> `Apotheosis-1.20.1-7.4.8.jar`: item registration, `inert_trident` recipes.

## Sources

| Source | What it supports | Trust |
|---|---|---|
| Local 0.0.53.3 `mods/` jars and `config/` (24 Dec 2026) | Bow ids, abilities, config numbers | Primary pack/mod files via `javap` / `unzip`; not measured in game |
| [[Mana spending tools]], [[Armor and weapon upgrades]], [[Draconic Evolution]] | Botania costs, infusion, DE tiers | Vault notes |

## Related

- [[Tools]] · [[Swords]] · [[Pickaxes]] · [[Shovels]] · [[Axes]] · [[Hoes]] · [[Paxels and multi-tools]] · [[Hammers and excavators]] · [[Sickles and scythes]] · [[Drills]] · [[Wrenches and utility tools]]

Back to [[Home]].
