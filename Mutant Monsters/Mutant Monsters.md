---
type: reference
title: Mutant Monsters
summary: "Mutant mobs, Creeper Minion Egg, minions and tracker, the name clash and the pack's recipes."
keywords:
  - mutant monsters
  - mutant creeper
  - creeper minion egg
  - minion
  - tracker
mod: Mutant Monsters
mod_version: 8.0.8
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-14
tags:
  - mod/mutant-monsters
  - mobs
  - items
---

# Mutant Monsters

> [!abstract] In one line
> Mutant mobs, Creeper Minion Egg, minions and tracker, the name clash and the pack's recipes.

Mutant Monsters adds stronger versions of vanilla mobs and the gear they drop. This page covers the **Creeper Minion Egg** — what it is, how to hatch it, and what the minion and its tracker do — plus the item/entity name clash and the pack's recipes that use these items.

The version in this pack is **8.0.8** ([`gradle.properties`](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/gradle.properties): `modVersion=8.0.8`; [ForgeBase — Mutant Monsters](https://forgebase.johnhalls.com/projectinfinity/mods/mutant-monsters) lists 8.0.8 in 0.0.53.3).

## On this page

- [[#The Creeper Minion Egg]]
- [[#The Creeper Minion]]
- [[#Two things called almost the same]]
- [[#Creeper Minion Tracker]]
- [[#Pack uses]]
- [[#Sources]]
- [[#Related]]

## The Creeper Minion Egg

The **Creeper Minion Egg** is an **entity, not an inventory item** — an egg that appears on the ground when a **Mutant Creeper** dies. It is the mod's route to a tamed **Creeper Minion**.

| Fact | Value |
|---|---|
| Source | A dying Mutant Creeper spawns it 100 ticks into its death animation, only if a player hit it recently (`lastHurtByPlayer` / `lastHurtByPlayerTime > 0`) and `doMobLoot` is on |
| Owner | The player who last hurt the Mutant Creeper |
| Charged | A charged Mutant Creeper drops a charged egg |
| Hatch timer | `(60 + random 0–39) × 1200` ticks = **60–99 minutes** (**My inference**: arithmetic on the constant) |
| Hatch condition | Timer expired, **and** the owner is online and within **64 blocks** (`distanceToSqr < 4096`) |
| Pick up | Right-click it while standing and not sneaking — it mounts on your head; it does not enter your inventory |
| Put down | Press **Shift** to dismount it |
| Health | 8, heals 1 every 4 s after 4 s without damage |

> [!info] Sourced
> [`CreeperMinionEgg.java`](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinionEgg.java): `health = 8` and `age = (60 + random.nextInt(40)) * 1200` [L44-L45](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinionEgg.java#L44-L45); owner and charged state in the constructor [L49-L55](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinionEgg.java#L49-L55); `hatch()` [L115-L133](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinionEgg.java#L115-L133); heal and hatch check [L167-L176](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinionEgg.java#L167-L176); `interact()` mounts it on the player's top passenger [L182-L193](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinionEgg.java#L182-L193); Shift dismount [L158-L165](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinionEgg.java#L158-L165). The drop is [`MutantCreeper.java` `tickDeath()` L332-L335](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/mutant/MutantCreeper.java#L332-L335). Entity registration is [`ModRegistry.java` L63](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/init/ModRegistry.java#L63).

### Hatching it

When the timer runs out and the owner is within 64 blocks, the egg hatches into a Creeper Minion that is **tamed to the owner and ordered to sit**. A charged egg hatches a charged minion. The egg also becomes charged if lightning strikes it.

**Explosions speed the hatch up instead of hurting it:** explosion damage reduces the timer by `amount × 80` ticks (4 s per point of damage — **My inference** from 20 ticks/s) and spawns heart particles; the egg takes no damage from it. **My inference:** a point-blank TNT blast therefore cuts several minutes off the wait.

### Destroying it

Killing the egg instead gives drops, and it **explodes at power 2 if it was charged**:

| Drop | Chance |
|---|---|
| **5–10 gunpowder** (`5 + random(0–5)`) | 2/3 of the time on a normal egg |
| **Creeper Shard** | 1/3 of the time on a normal egg, **or always on a charged egg** |

> [!info] Sourced
> `CreeperMinionEgg.hurt()` [L205-L233](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinionEgg.java#L205-L233): explosion branch subtracts `amount * 80` from `age` and returns false; otherwise the death branch drops gunpowder when `!isCharged() && random.nextInt(3) != 0`, else `CREEPER_SHARD_ITEM`, and creates `MutatedExplosion` at power `2.0` if charged. `thunderHit()` sets charged at [L136-L139](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinionEgg.java#L136-L139).

> [!warning] Correction to ForgeBase — 2026-12-14
> ForgeBase's [Step 3: Creeper Minions and the tracker](https://forgebase.johnhalls.com/projectinfinity/mods/mutant-monsters#guide-getting_started--step-3-creeper-minions-and-the-tracker) says destroying an egg gives you a Creeper Shard, and the Modrinth description says the same. In the 8.0.8 code that is only a **1/3 roll** (guaranteed on a charged egg); **2/3 is 5–10 gunpowder**. The code is the primary source here.

## The Creeper Minion

A hatched minion starts **tamed and sitting**, with **4 max health** (raised with gunpowder), a **2.0 blast radius** and a **26-tick fuse**. It destroys blocks by default; shoulder riding starts off and is turned on with the tracker.

| Interaction (tamed minion) | Effect |
|---|---|
| Right-click with **Creeper Minion Tracker** | Opens the tracker GUI — only the owner can toggle the buttons |
| Right-click with an empty hand (or anything except gunpowder/TNT) | Toggles **sit / follow**, and clears its target |
| Right-click with **Gunpowder** | Heals 1 HP; at full health, raises max health by 1 (up to **20**) |
| Right-click with **TNT** | First TNT turns on **continuous explosions**; each later TNT adds **0.11** blast radius, up to **4.0** |
| **Flint and steel / fire charge** on a **wild** minion | Ignites it (`#minecraft:creeper_igniters`) |

**Tracker GUI:** Health, Explosion mode (Continuous / One-time), Blast Radius, and toggle buttons **Destroys Blocks**, **Always Show Name**, **Ride On Shoulder**, plus a name box. A tamed minion ignores explosions.

**Wild minions cannot be tamed in survival.** A minion spawned by a Mutant Creeper's `SpawnMinionsGoal` is owned by the Mutant Creeper's UUID, and its target is the Mutant Creeper's target; the tracker only tames an ownerless minion when the player is in **creative**. In survival the egg hatching is the way to get a tamed minion.

> [!info] Sourced
> [`CreeperMinion.java`](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinion.java): `mobInteract()` [L282-L368](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinion.java#L282-L368) — tracker GUI L285, gunpowder L292-L311, sit toggle L316-L325, TNT continuous L327-L330 and radius +0.11 L332-L338, creative-only taming L360-L367. Defaults: `MAX_HEALTH` 4.0 [L94](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinion.java#L94), explosion radius 2.0 [L102](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinion.java#L102), fuse 26 [L58](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinion.java#L58). Tracker GUI: [`CreeperMinionTrackerScreen.java` L57-L87](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/client/gui/screens/CreeperMinionTrackerScreen.java#L57-L87). Wild minions: [`MutantCreeper.java` `SpawnMinionsGoal` L500-L543](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/mutant/MutantCreeper.java#L500-L543) sets `setOwnerUUID(MutantCreeper.this.uuid)` at L538.

## Two things called almost the same

| | Creeper Minion **Egg** | Creeper Minion **Spawn Egg** |
|---|---|---|
| What it is | An **entity** dropped by a Mutant Creeper | A normal spawn-egg **item** (`mutantmonsters:creeper_minion_spawn_egg`) |
| Where it comes from | Mutant Creeper death | Creative mode / pick-block; no recipe in this pack |
| What it gives | A **tamed** minion (if hatched by its owner) | An **untamed** minion |
| In recipes | None (not an item) | None in Project Infinity 0.1 |

> [!info] Sourced
> [`ModRegistry.java` L69](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/init/ModRegistry.java#L69) registers `creeper_minion_spawn_egg` as an ordinary spawn egg; registration of the egg and minion entities is at [L55](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/init/ModRegistry.java#L55) and [L63](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/init/ModRegistry.java#L63). ForgeBase's [Creeper Minion Spawn Egg page](https://forgebase.johnhalls.com/projectinfinity/items/mutantmonsters/creeper_minion_spawn_egg) says no Project Infinity 0.1 recipe makes it or uses it.

## Creeper Minion Tracker

Crafted from **4 iron ingots and 1 Creeper Shard** in a cross:

```
 I
ISI
 I
```

> [!note] Source conflict — tracker recipe
> ForgeBase's [Mutant Monsters recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/mutantmonsters) lists `mutantmonsters:creeper_minion_tracker` as one recipe the pack rewrote, and its [tracker page](https://forgebase.johnhalls.com/projectinfinity/items/mutantmonsters/creeper_minion_tracker) shows the 4-iron + shard cross. But the mod's own 1.20.1 source ships the **same** recipe ([`creeper_minion_tracker.json`](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Forge/src/main/resources/data/mutantmonsters/recipes/creeper_minion_tracker.json): `I / ISI / I`, 4 iron ingots + `mutantmonsters:creeper_shard`). Both agree on the recipe; only ForgeBase's "rewritten" flag differs. **My inference:** the pack may ship an identical override or change a field not visible in the recipe layout — the recipe result is the same either way.

## Pack uses

- **Unobtainium Seeds** (Mystical Agriculture, Extended Crafting table) use a **Creeper Minion Tracker**, a **Hulk Hammer**, an **Endersoul Hand** and a **Creeper Shard** among their ingredients — so keep at least one egg for hatching and the tracker, not gunpowder.
- **Energy Condenser MK2** (ProjectE) also uses a **Creeper Shard**.
- The **Gateways** mutant-monsters gate pearl recipe uses the **Endersoul Hand**.
- **Woot** factories put the Mutant Creeper, Enderman, Skeleton, Snow Golem, Zombie and Spider-Pig in **tier 4**.

> [!info] Sourced
> ForgeBase — [Creeper Minion Tracker](https://forgebase.johnhalls.com/projectinfinity/items/mutantmonsters/creeper_minion_tracker) (Unobtainium Seeds recipe) and [Mutant Monsters guide](https://forgebase.johnhalls.com/projectinfinity/mods/mutant-monsters) (Creeper Shard uses, Gateways, Woot tiers). Not verified in game.

## Sources

| Source | Supports |
|---|---|
| [Mutant Monsters source, branch `1.20.1`](https://github.com/Fuzss/mutantmonsters/tree/1.20.1) (`modVersion=8.0.8`) | Everything about the egg, minion, tracker and drops |
| [`CreeperMinionEgg.java`](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinionEgg.java) | Egg health, timer, owner, carrying, hatching, explosion speed-up, drops |
| [`CreeperMinion.java`](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinion.java) | Minion stats, tracker/gunpowder/TNT/sit interactions, creative-only taming |
| [`MutantCreeper.java`](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/world/entity/mutant/MutantCreeper.java) | Egg drop on death and owner; wild minions from `SpawnMinionsGoal` |
| [`CreeperMinionTrackerScreen.java`](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/client/gui/screens/CreeperMinionTrackerScreen.java) | Tracker GUI controls and owner-only restriction |
| [`ModRegistry.java`](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Common/src/main/java/fuzs/mutantmonsters/init/ModRegistry.java) | Entity/item ids, spawn egg vs egg entity, tracker/shard registration |
| [`creeper_minion_tracker.json`](https://github.com/Fuzss/mutantmonsters/blob/1.20.1/Forge/src/main/resources/data/mutantmonsters/recipes/creeper_minion_tracker.json) | Mod-default tracker recipe |
| [ForgeBase — Mutant Monsters](https://forgebase.johnhalls.com/projectinfinity/mods/mutant-monsters) · [tracker page](https://forgebase.johnhalls.com/projectinfinity/items/mutantmonsters/creeper_minion_tracker) · [spawn egg page](https://forgebase.johnhalls.com/projectinfinity/items/mutantmonsters/creeper_minion_spawn_egg) · [recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/mutantmonsters) | Pack version 8.0.8, tracker recipe, pack uses, spawn egg has no recipe |
| [Modrinth — Mutant Monsters](https://modrinth.com/mod/mutant-monsters) | Mod description: Mutant Creeper drops a Creeper Minion Egg; destroying an egg gives a Creeper Shard (oversimplified — see correction) |

## Related

- [[Tips]] — the short answer to "what do I do with a Creeper Minion Egg?"
- [[Home]]

Back to [[Home]].
