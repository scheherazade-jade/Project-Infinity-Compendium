---
type: reference
title: Elven Gateway Core
summary: "Alfheim portal: 5x5 Livingwood frame, Elven Gateway Pylons, mana cost, opening and elven trades."
keywords:
  - elven gateway core
  - alfheim portal
  - pylons
  - livingwood
  - gaia ingot
  - trade
  - botania
mod: Botania
mod_version: 1.20.1-456-FORGE
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/botania
  - alfheim
---

# Elven Gateway Core

> [!abstract] In one line
> Alfheim portal: 5x5 Livingwood frame, Elven Gateway Pylons, mana cost, opening and elven trades.

The **Elven Gateway Core** is the block at the bottom of the **Alfheim Portal** — the 5×5 Livingwood frame that opens a trading link to Alfheim. The Lexica calls the whole thing "The Portal to Alfheim"; the block itself is named Elven Gateway Core (`botania:alfheim_portal`).

```
.  L  G  L  .
L  .  .  .  L
G  .  .  .  G
L  .  .  .  L
.  L  C  L  .
```

| Symbol | Block |
|---|---|
| **C** | Elven Gateway Core |
| **L** | Livingwood Log — any variant (log, wood, stripped) |
| **G** | Glimmering Livingwood Log |
| **.** | Air |

The frame is **5 wide × 5 tall**. The top and bottom outer corners stay empty, the inner **3×3** is the portal opening, and the core sits at the bottom centre. The horizontal/vertical split in the pattern is cosmetic — the multiblock accepts any `botania:livingwood_logs` block in the `L` slots and any glimmering variant in the `G` slots.

## On this page

- [[#What it needs]]
- [[#Activating it]]
- [[#Using it]]
- [[#Pitfalls]]
- [[#Project Infinity notes]]
- [[#Related]]

## What it needs

| Piece | Amount | Recipe |
|---|---|---|
| Elven Gateway Core | 1 | 6 Livingwood Logs + 3 Terrasteel Nuggets (`WTW` ×3) |
| Glimmering Livingwood | 3 | Livingwood + Glowstone Dust (shapeless) |
| Livingwood | 8 | Pure Daisy on logs |
| Natura Pylon | **at least 2** | 4 Terrasteel Nuggets + 1 Mana Pylon + 1 Ender Eye |
| Mana Pylon | 1 per Natura Pylon | 2 Gold Ingots + 2 Manasteel Ingots + 1 Mana Diamond |
| Mana Pool | 1 per Natura Pylon | 5 Livingrock |
| Wand of the Forest | 1 | 2 Mystical Petals + 3 Livingwood Twigs |

Each **Natura Pylon must stand directly on top of a Mana Pool**. The pylons can be anywhere within an **11×11×11** box around the core — they do not have to touch the frame.

## Activating it

1. Build the 5×5 frame and place the core at the bottom centre.
2. Put a **Mana Pool** down and a **Natura Pylon** on top of it. Do this at least twice.
3. Fill the pools. Opening costs **200,000 mana**, split **equally** between the pylon pools — so with exactly two pylons, **100,000 in each pool**. The check is **per pool**: 200,000 in one pool and 0 in the other fails even though the total is enough. More pylons split the share further — 3 pylons ≈ 66,666 each, 4 pylons = 50,000 each. A regular Mana Pool holds 1,000,000; a Diluted Mana Pool holds only 10,000 and cannot pay its share.
4. **Right-click the core with a Wand of the Forest.**
5. The core checks the frame and the pylons, takes the mana at **2.5 s** (tick 50), and the portal opens at **3 s** (tick 60).

Per elven trade the portal takes another **500 mana**, split the same way (250 per pool with two pylons, 125 with four). If a pool cannot pay for a trade, that trade simply does not happen; if a pool cannot pay the **opening**, the portal shuts off.

## Using it

Throw the trade items into the **3×3 opening**. The portal picks them up, checks the elven trade recipes, and after a moment pops the result out **at the core — in the portal's own plane, 1.5 blocks up, so it can sit hidden behind the portal face**. On Botania alone it does **not** transport players — items only; this pack adds MythicBotany, whose hook turns the portal into a route to Alfheim (see the correction under [[#Project Infinity notes]]).

Two hard rules:

- **Anything that is not a valid elven trade input is destroyed.** The portal discards what it cannot use; it does not give it back.
- **Never throw bread in.** Bread is an easter egg: the portal explodes with a strength-3 blast.

Typical trades are Dreamwood, Elementium, Pixie Dust, Dragonstone, Elf Quartz and Alfglass; the full list is in the Lexica's Alfheim chapter and in JEI.

## Pitfalls

- **The pylon must be *directly above* a Mana Pool.** A pylon on the ground does nothing.
- **The opening cost is per pool, not pooled.** 200,000 in one pool and none in the other fails; each pool needs its equal share.
- **More pylons split the cost further** — four pylons means 50,000 per pool for opening and 125 per trade.
- **The frame is 5×5, not a 3×3 door.** Eight livingwood blocks and three glimmering ones, with all four outer corners empty.
- **The core is a Terrasteel recipe**; the portal is gated behind Terrasteel and the Terrestrial Agglomeration Plate.
- **Invalid items vanish**, and bread blows the structure up.
- **The result lands inside the portal, not in front of it.** It spawns at the core's centre and is exempt from the deletion scan while its `elvenPortalSpawned` flag is set, so it waits behind the frame — look there before assuming it was destroyed. Re-dropped into the opening, that exemption is gone (**my inference**: the flag is runtime state, not saved NBT), and the portal eats it.
- **A pool that cannot pay the opening shuts the portal off**; a pool that cannot pay a trade stalls that trade until it has mana again.

> [!info] Sourced
> The frame and the 3×3 opening: the multiblock in [`AlfheimPortalBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/1.20.x/Xplat/src/main/java/vazkii/botania/common/block/block_entity/AlfheimPortalBlockEntity.java) — `MULTIBLOCK` is the 5×5 pattern, `MIN_REQUIRED_PYLONS = 2`, `MANA_COST_OPENING = 200000`, `MANA_COST = 500`, and `consumeMana` splits the cost equally across the pylon pools. Activation is `onUsedByWand` on the same class. The trade scan in `commonTick` discards every item entity in `getPortalAABB` that no elven-trade recipe's `containsItem` accepts, and `spawnItem` puts the output at the core's centre 1.5 blocks up with `elvenPortalSpawned = true` so the scan skips it. The Lexica entry is [`alfhomancy/intro.json`](https://github.com/VazkiiMods/Botania/blob/1.20.x/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/alfhomancy/intro.json); the page text is `botania.page.aIntro1` and `aIntro5`. Recipes: [`alfheim_portal.json`](https://github.com/VazkiiMods/Botania/blob/1.20.x/Xplat/src/generated/resources/data/botania/recipes/alfheim_portal.json), [`natura_pylon.json`](https://github.com/VazkiiMods/Botania/blob/1.20.x/Xplat/src/generated/resources/data/botania/recipes/natura_pylon.json), [`mana_pylon.json`](https://github.com/VazkiiMods/Botania/blob/1.20.x/Xplat/src/generated/resources/data/botania/recipes/mana_pylon.json), [`mana_pool.json`](https://github.com/VazkiiMods/Botania/blob/1.20.x/Xplat/src/generated/resources/data/botania/recipes/mana_pool.json), [`glimmering_livingwood_log.json`](https://github.com/VazkiiMods/Botania/blob/1.20.x/Xplat/src/generated/resources/data/botania/recipes/glimmering_livingwood_log.json), [`twig_wand.json`](https://github.com/VazkiiMods/Botania/blob/1.20.x/Xplat/src/generated/resources/data/botania/recipes/twig_wand.json).

## Project Infinity notes

- The pack ships **Botania 1.20.1-456-FORGE**.
- The **Mana Pylon** recipe is marked as changed by the pack on ForgeBase; the shape is still the mod's (2 gold, 2 manasteel, 1 mana diamond), so check JEI for the exact tags in use.
- The **Elven Gateway Core** and **Natura Pylon** recipes are the mod's own ([ForgeBase — Elven Gateway Core](https://forgebase.johnhalls.com/projectinfinity/items/botania/alfheim_portal), [Natura Pylon](https://forgebase.johnhalls.com/projectinfinity/items/botania/natura_pylon)).
- Two Project Infinity quests ask for the Elven Gateway Core (`botania.snbt` and `endgame.snbt`); the Botania chapter has **80** quests in the 0.0.53.3 instance, and Alfheim is its Tier 4 step.

> [!warning] Correction — 2026-12-23
> This line previously said the Botania chapter is 79 quests long (ForgeBase's count). The instance's `config/ftbquests/quests/chapters/botania.snbt` has 80 top-level quests.

> [!warning] Correction — 2026-12-26
> "Using it" previously said the portal "does **not** transport players — items only." That describes Botania on its own. In this pack **MythicBotany 1.20.1-4.0.4** (`mods/MythicBotany-1.20.1-4.0.4.jar`) hooks the same open portal to send players to the **Alfheim** dimension: in `EventListener.alfPortalUpdate` an Overworld portal that is open teleports any player in its box who has `KvasirKnowledge` (has drunk the **Mead of Kvasir**) after `AlfheimPortalHandler.setInPortal` has counted **120 ticks** in the portal; `AlfheimTeleporter.teleportToAlfheim` does the move. `config/mythicbotany.json5` has `enableAlfheim: true` and `lockAlfheim: true` (players in Alfheim without the Mead — e.g. arriving by another mod — get Blindness). Source: MythicBotany jar classes `mythicbotany/EventListener`, `mythicbotany/alfheim/teleporter/AlfheimPortalHandler`, `AlfheimTeleporter`; [noeppi-noeppi/MythicBotany](https://github.com/noeppi-noeppi/MythicBotany) branch `master` (1.20.1); `config/mythicbotany.json5`.

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/Botania-1.20.1-456-FORGE.jar` holds the `alfheim_portal`, `natura_pylon`, `mana_pylon`, `mana_pool`, `glimmering_livingwood_log` and `twig_wand` recipes and `AlfheimPortalBlockEntity`; no `kubejs` file in the instance touches the pylon or portal recipes; `config/ftbquests/quests/chapters/botania.snbt` and `endgame.snbt` each contain an `alfheim_portal` item task.

## Related

- [[Blood Magic]] — the other big magic system in the pack
- [[Spectrolus]] — the mana flower that needs this portal's Pixie Dust
- [[Home]] — the rest of the compendium

Back to [[Home]].
