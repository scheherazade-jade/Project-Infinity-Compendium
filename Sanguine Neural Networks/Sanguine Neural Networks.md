---
type: reference
title: Sanguine Neural Networks
summary: "Virtual Sacrificer and Wrench: an HNN data model and FE in, LP into a linked Blood Altar out."
keywords:
  - sanguine neural networks
  - virtual sacrificer
  - wrench
  - lp
  - hnn
  - blood altar
mod: Sanguine Neural Networks
mod_version: 2.0.1
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/sanguine-neural-networks
  - blood-magic
  - automation
---

# Sanguine Neural Networks

> [!abstract] In one line
> Virtual Sacrificer and Wrench: an HNN data model and FE in, LP into a linked Blood Altar out.

The mod adds **one block** and **one item**: the **Virtual Sacrificer** and the **Wrench**. Everything else it adds is two recipe types and one tick loop. It is an addon for **Hostile Neural Networks** and **Blood Magic**: put an HNN data model in, feed it FE, and it fills a linked Blood Altar with LP — no mob, no player, no dagger.

The whole value of the block is the model's tier: the same machine pays 10–300 LP per operation depending only on how much data the model holds.

## On this page

- [[#What the mod adds]]
- [[#The cycle]]
- [[#Slots and automation]]
- [[#Numbers in this pack]]
- [[#Catalysts]]
- [[#Extra HNN combined models]]
- [[#Traps]]
- [[#Sources]]
- [[#Related]]

## What the mod adds

| | |
|---|---|
| **Virtual Sacrificer** (`sanguine_networks:virtual_sacrificer`) | The only block. Horizontal facing, hardness 4, blast resistance 3000, pickaxe, stone sound, no light, no fluid. Two-slot GUI, no output slot. Drops both slots when broken. |
| **Wrench** (`sanguine_networks:wrench`) | The only item. No durability, not consumed. Links an altar to a sacrificer and stores the altar's position **and dimension** in its own NBT. |
| Recipe types | `sanguine_networks:blood` (one per entity) and `sanguine_networks:catalyst`. |
| Config | `config/sanguine_networks-common.toml` — five options: cycle length, energy buffer, data per cycle, faulty-model data, Extra HNN combined models. |

**Crafting**

- **Virtual Sacrificer** — shaped, one output:

```
 D
SOS
BCB
```

D Dagger of Sacrifice · S Imbued Slate · O Obsidian · B Binding Reagent · C Comparator.

- **Wrench** — shaped, one output:

```
 Rs
 SR
S
```

R Redstone · s Blank Slate · S Stick. Its recipe id is `minecraft:wrench`, not `sanguine_networks:wrench` — a datagen namespace slip. Harmless, but it is why the pack's recipe pages file it under `minecraft`.

## The cycle

Each tick, in this order ([`VSBlockEntity.java` L236-L323](https://github.com/MtcLeo05/Sanguine-Neural-Networks/blob/1.20.1/src/main/java/com/luna/sanguine_networks/block/entity/VSBlockEntity.java#L236-L323)):

1. Resolve the linked altar. Missing, unloaded or in another dimension → no altar this tick.
2. Look up the model's blood recipe. No model, unbound model, or no recipe for that entity → **"Missing data model!"** and progress resets to 0.
3. Load a catalyst from slot 1 if the catalyst counter has run out.
4. `blood = recipe.blood[tier] × catalystMultiplier`.
5. Not enough FE for one tick → stop. No progress, no energy spent.
6. No altar → stop.
7. `blood ×= 1 + altar.getSacrificeMultiplier()` — that is **1 + 0.1 per Rune of Sacrifice** ([`BloodAltar.java` L479](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L479)).
8. `currentBlood + blood > altar capacity` → stop. No progress, no energy spent.
9. Otherwise `progress++` and subtract one tick of FE.
10. At `progress == sacrificer_speed`: fill the altar's **main tank**, decrement catalyst uses, reset progress, and give the model `sacrificer_data`.

Three stalls cost nothing and keep progress: no energy, no altar, altar full. One resets it: changing the model in slot 0.

The block also has no redstone control and no comparator output — **My inference** from the block entity and `VSBlock`, which implement neither.

## Slots and automation

- **Slot 0 — model.** Accepts only HNN `DataModelItem`s, or an Extra HNN combined model when the config allows it. The model must be **bound**, and its entity must have a blood recipe.
- **Slot 1 — catalyst.** Accepts only items matching a catalyst recipe, and only while a model is in slot 0. The item is **consumed when loaded**, not when its uses run out.
- Both slots and the energy buffer are exposed on **every face and on the null side** — there is no sided configuration. Energy is **receive-only** (max extract 0), so it cannot pass power on.
- Both slots are ordinary extractable slots, so a hopper or pipe under the block can pull the model or catalyst out — **My inference** from `ItemStackHandler` defaults.

## Numbers in this pack

Config: `sacrificer_speed = 250` ticks (mod default 100), `sacrificer_energy = 15,000,000` FE (default 1,000,000), `sacrificer_data = 1`, `faulty_data = false` (default true), `extra_hnn_models_enabled = true`.

The blood values are **the pack's, not the mod's**. The pack ships 35 four-byte `{}` placeholder files under `kubejs/data/sanguine_networks/recipes/blood/` — one per entity the mod defines — which blank every default, then re-registers everything from `kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js` in four tiers. Anything not on this table has no blood recipe and will not run.

| Tier | FE/t | Blood (faulty → self-aware) | Entities |
|---|---|---|---|
| 1 | 10,000 | 0 / 10 / 22 / 45 / 70 | squid, spider, snow golem, slime, sheep, rabbit, polar bear, pig, mooshroom, glow squid, cow, cod, chicken · Twilight Forest death tome, deer, blockchain goblin, redcap |
| 2 | 15,000 | 0 / 25 / 65 / 95 / 130 | zombie, zombified piglin, wither skeleton, witch, vindicator, skeleton, shulker, phantom, magma cube, hoglin, guardian, ghast, evoker, enderman, drowned, creeper, blaze · Thermal basalz, blizz, blitz · TF minoshroom, skeleton druid, troll |
| 3 | 75,000 | 0 / 40 / 95 / 145 / 180 | iron golem, ender dragon, elder guardian · TF alpha yeti, knight phantom, giant miner, lich, minotaur, naga |
| 4 | 1,500,000 | 0 / 100 / 150 / 195 / 300 | wither, warden · Bosses of Mass Destruction gauntlet, lich, obsidilith, void blossom · Botania doppleganger · Cataclysm ender golem, ancient remnant, harbinger, maledictus · Allthemodium piglich · TF hydra, snow queen |

63 entities in total: 17 / 23 / 9 / 14.

The FE cost is **per tick**, so one operation costs `FE/t × 250`:

| Tier | FE per operation | FE per LP, no catalyst | FE per LP with Infinity 12 (×16.66) | LP per tick with Infinity 12 |
|---|---|---|---|---|
| 1 | 2.5M | 35,714 | **2,144** | 4.66 |
| 2 | 3.75M | 28,846 | **1,732** | 8.66 |
| 3 | 18.75M | 104,167 | 6,253 | 12.0 |
| 4 | 375M | 1,250,000 | 75,030 | 20.0 |

All arithmetic here is **My inference** from the pack's own numbers. The ranking is the point: **tier 2 is the cheapest LP per FE and tier 4 the worst by 43×**; only tier 4 gives a noticeably higher LP per second. The 15M buffer is **10 ticks** of a tier-4 run, so tier 4 needs a sustained 1.5M FE/t feed or it stalls continuously.

> [!warning] Correction — 2026-12-12
> This page previously said the Well of Suffering "pays 2 LP per 25 ticks". That is the ritual's **upkeep per hit**, not its output. Each 1-damage hit pays the mob's sacrifice value into the altar (25 LP/HP default, 100 for listed animals). A 20-HP zombie therefore pays **500 LP over 500 ticks (≈1 LP/tick)** before Runes of Sacrifice, and a 10-HP cow **1,000 LP over 250 ticks (≈3.9 LP/tick)**. The tier-1 sacrificer at self-aware is 70 LP per 250 ticks = **0.28 LP/tick**, so the Well is roughly **3.5× the sacrificer** on one zombie, not the other way around; a farm multiplies it further. Full comparison: [[Generating blood]].

## Catalysts

| Catalyst | Multiplier | Uses | Where it comes from |
|---|---|---|---|
| Overworld Prediction | 1.5× | 10 | mod default |
| Nether Prediction | 1.75× | 25 | mod default |
| Twilight Prediction | 2× | 50 | mod default |
| End Prediction | 2.25× | 50 | mod default |
| Nether Star | 5× | 100 | mod default |
| Barrier | 5× | infinite | mod default, **blanked in this pack** |
| `kubejs:infinity_11` | 6.66× | infinite | added by this pack |
| `kubejs:infinity_12` | 16.66× | infinite | added by this pack |

`uses: -1` means never consumed. The catalyst multiplies **before** the altar's rune bonus, so the two stack: `blood × catalyst × (1 + 0.1 × sacrifice runes)`.

These two catalysts are the only recipes the pack adds to the mod.

## Extra HNN combined models

When `extrahnn` is installed and `extra_hnn_models_enabled` is on (both true here), an Extra HNN combined model works in the sacrificer — **only** in the sacrificer. It needs all four inner models bound, and a blood recipe for each. Then:

- **Blood** is the sum of the four inner models' values at the combined model's extra tier, with the value **extrapolated** past self-aware: each step is `current + 2 × (current − previous)`. A model whose array ends `45, 70` therefore pays 120 / 220 / 420 / 820 / 1620 for AUTONOMOUS → OMNIPOTENT. At AUTONOMOUS, one inner model already beats that model's self-aware value.
- **FE** is `10 ×` the sum of the four recipe energies — 400,000 FE/t for four tier-1 models.
- It consumes one catalyst use per completed cycle, like any other model.

## Traps

- **A faulty model learns nothing here.** At the faulty tier the blood value is 0, and with `faulty_data = false` the model also gets no data per cycle. A brand-new model has to reach BASIC in an HNN Simulation Chamber first; the sacrificer only tops up a model that is already trained.
- **The altar must be drained.** Output goes into the altar's main tank — the **Life Essence reserve**, not the Soul Network — and the machine stops when it would overflow. Charging Runes are never used. Put a bound Blood Orb in the altar to move that LP into the network ([[Soul network#Charging the network]]).
- **Shift is required.** A plain right-click on the sacrificer opens its GUI, and a plain right-click on the Blood Altar is consumed by the altar itself. Only shift-right-click reaches the Wrench ([Forge's `MultiPlayerGameMode` patch](https://github.com/MinecraftForge/MinecraftForge/blob/1.20.x/patches/minecraft/net/minecraft/client/multiplayer/MultiPlayerGameMode.java.patch) skips the block's `use` when sneaking).
- **The link is per-block NBT.** Breaking the sacrificer loses it; a moved altar needs re-linking. Another dimension is refused with *"Saved Blood Altar is missing, unloaded, or in another dimension"*.
- **Changing the model resets progress.** Changing the catalyst does not.

## Sources

| Source | Supports |
|---|---|
| [Mod source, branch `1.20.1`](https://github.com/MtcLeo05/Sanguine-Neural-Networks/tree/1.20.1) (`mod_version=2.0.1`) | Everything below |
| [`VSBlockEntity.java`](https://github.com/MtcLeo05/Sanguine-Neural-Networks/blob/1.20.1/src/main/java/com/luna/sanguine_networks/block/entity/VSBlockEntity.java) | Slots L50-L65, tick order L236-L323, catalyst lookup L330-L342, model lookup L348-L368 |
| [`Config.java`](https://github.com/MtcLeo05/Sanguine-Neural-Networks/blob/1.20.1/src/main/java/com/luna/sanguine_networks/Config.java#L14-L34) | The five options and their defaults |
| [`ModRecipeProvider.java`](https://github.com/MtcLeo05/Sanguine-Neural-Networks/blob/1.20.1/src/main/java/com/luna/sanguine_networks/datagen/ModRecipeProvider.java) | Both crafting recipes (L30-L58), default catalysts (L61-L66), default blood values (L68-L116) |
| [`ModelRecipe.java` L56-L70](https://github.com/MtcLeo05/Sanguine-Neural-Networks/blob/1.20.1/src/main/java/com/luna/sanguine_networks/recipe/ModelRecipe.java#L56-L70) | Tier indexing and the extra-tier extrapolation |
| [`ExtraHnnCompat.java` L29-L56](https://github.com/MtcLeo05/Sanguine-Neural-Networks/blob/1.20.1/src/main/java/com/luna/sanguine_networks/compat/ExtraHnnCompat.java#L29-L56) | Combined models: four models, ×10 energy, extrapolated blood |
| [`WrenchItem.java` L29-L88](https://github.com/MtcLeo05/Sanguine-Neural-Networks/blob/1.20.1/src/main/java/com/luna/sanguine_networks/item/WrenchItem.java#L29-L88) · [`VSBlock.java` L39-L58](https://github.com/MtcLeo05/Sanguine-Neural-Networks/blob/1.20.1/src/main/java/com/luna/sanguine_networks/block/VSBlock.java#L39-L58) | Linking, messages, GUI-on-click, drops |
| [Blood Magic `BloodAltar.java` L479](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L479) | 0.10 sacrifice multiplier per Rune of Sacrifice |
| [HNN `model_tiers/*.json`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/tree/1.20/src/main/resources/data/hostilenetworks/model_tiers) | The 6 / 54 / 354 / 1254 data thresholds; the pack does not override them |
| [Forge `MultiPlayerGameMode` patch](https://github.com/MinecraftForge/MinecraftForge/blob/1.20.x/patches/minecraft/net/minecraft/client/multiplayer/MultiPlayerGameMode.java.patch) | Why shift is needed to reach the Wrench |
| [Pack zip 0.0.53.2](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip) | `overrides/config/sanguine_networks-common.toml`, `overrides/kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js`, the 35 blanked `kubejs/data/sanguine_networks/recipes/blood/*.json` |
| [ForgeBase — Sanguine Neural Networks](https://forgebase.johnhalls.com/projectinfinity/mods/sanguine-neural-networks) | Same tier tables and config values, published independently |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/sanguine_networks-1.20.1-2.0.1.jar` (version matches); `config/sanguine_networks-common.toml` matches the five quoted values (`sacrificer_speed = 250`, `sacrificer_energy = 15000000`, `sacrificer_data = 1`, `faulty_data = false`, `extra_hnn_models_enabled = true`); `kubejs/data/sanguine_networks/recipes/blood/` holds 35 empty `{}` files and `recipes/catalyst/barrier.json` is blanked; `kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js` has the four tiers exactly as tabulated (17 / 23 / 9 / 14 entities; energies 10,000 / 15,000 / 75,000 / 1,500,000) and the two `kubejs:infinity_11` (6.66×, infinite) and `kubejs:infinity_12` (16.66×, infinite) catalysts.

## Related

- [[Hostile Neural Networks]] — the mod whose Data Models feed the Virtual Sacrificer
- [[LP per interval]] — every mob with a blood recipe, ranked least to most LP per operation
- [[Blood Magic]] — the altar the machine fills
- [[Generating blood]] — the other LP sources, for comparison
- [[Soul network]] — where the LP ends up
- [[Alchemical Reaction Chamber]] — the other one-block Blood Magic processor
- [[Elven Gateway Core]] — the other single-block system documented here

Back to [[Home]].
