---
type: reference
title: Enderman
summary: "Enderman: stats, teleportation, drops and strategies to stop teleporting or kill it safely."
keywords:
  - enderman
  - ender pearl
  - teleport
  - mob
  - strats
mob_id: minecraft:enderman
mod: Minecraft
mod_version: 1.20.1
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-17
tags:
  - mobs
  - neutral-mob
  - vanilla
---

# Enderman

> [!abstract] In one line
> Enderman: stats, teleportation, drops and strategies to stop teleporting or kill it safely.

The **Enderman** is a tall neutral mob that spawns in all three dimensions and drops **Ender Pearls**. It ignores you until you hit it or meet its eyes. Its defining trick is **teleportation**: it dodges projectiles, escapes damage and wanders off at random. Every strat below is either a way to **stop the teleport** or a way to kill it without giving it the chance.

The base mob is vanilla `minecraft:enderman` at Minecraft 1.20.1; the mechanics below are the vanilla ones. Project Infinity adds the Botania **Vinculotus**, which hijacks Enderman teleports, and several modded routes to its drops — see **Pack notes** below.

## On this page

- [[#At a glance]]
- [[#Strats]]
- [[#Pack notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Entity id | `minecraft:enderman` |
| Behavior | **Neutral** — passive until provoked |
| Health | **40** (20 hearts) |
| Attack damage | Easy **4.5** · Normal **7** · Hard **10.5** |
| Size | **2.9** blocks tall × **0.6** wide |
| Spawn | Overworld and End: light level **0**; Nether: light level **7 or less**; solid surface with **3 empty blocks** above; not in mushroom fields or deep dark |
| Drops | **0–1 Ender Pearl** — maximum rises by 1 per Looting level, **0–4 at Looting III**; **5 XP**; and any block it is holding |
| Weaknesses | Water, rain and splash water bottles deal **1 damage**; it can drown. Sunlight does not damage it |
| Immune to | Most projectiles — it teleports before the hit lands |
| Boat / minecart | Yes — and while riding one it **cannot teleport** |

> [!info] Sourced — vanilla 1.20.1
> Stats, spawning, drops, provocation and teleport rules come from the Minecraft Wiki's [Enderman page as of 12 July 2023](https://minecraft.wiki/w/Enderman?oldid=2290752) (the 1.20.1-era text), re-checked against the [current page](https://minecraft.wiki/w/Enderman) on 17 Dec 2026. Vanilla specifics:
> - Health 40, damage 4.5 / 7 / 10.5, height 2.9, width 0.6, neutral — [infobox](https://minecraft.wiki/w/Enderman?oldid=2290752).
> - Spawn levels and 3 empty blocks above — [Spawning](https://minecraft.wiki/w/Enderman?oldid=2290752#Spawning).
> - Ender Pearl 0–1 with Looting increasing the maximum by 1 per level (0–4 at Looting III), 5 XP, held block on death — [Drops](https://minecraft.wiki/w/Enderman?oldid=2290752#Drops).
> - Provoked by attack or by eye contact for 5 game ticks (0.25 s) from up to 64 blocks; transparent blocks and carved pumpkins stop it — [Behavior](https://minecraft.wiki/w/Enderman?oldid=2290752#Behavior).
> - Water, rain, lava, fire and splash water bottles harm it; a filled cauldron does **not** in Java — [Behavior](https://minecraft.wiki/w/Enderman?oldid=2290752#Behavior).
> - Not immune to drowning — [current Water section](https://minecraft.wiki/w/Enderman#Water).

## Strats

| Goal | Strat | Why it works |
|---|---|---|
| **Stop every teleport** | Put it in a **boat or minecart** | In Java an Enderman cannot teleport while riding one; it keeps trying in water or rain but cannot leave. Melee hits land freely; leave the vehicle in the open in rain and the Enderman takes water damage with no way out. Arrows and tridents bounce off a riding Enderman in Java |
| **Take away every landing spot** | Build or stand in **2-block-high** space; flood or waterlog the floor | A teleport needs **3 non-solid, non-liquid blocks** above the destination, a hitbox free of blocks and liquid, and not a waterlogged block underneath. A 2-high ceiling fails every landing check |
| **Drown it** | Push it into water where no valid dry landing exists | Water deals 1 damage, and with nowhere valid to teleport it sinks, cannot swim and drowns |
| **Bring it to you** | Botania **Vinculotus** (below) | Every teleport whose destination is within 64 blocks of the flower is redirected to the flower itself, at 50 mana per intercept |
| **Freeze it** | Keep **staring at an aggravated Enderman's eyes** | While you hold eye contact it does not move — though it may still teleport away. When you look away it comes at you |
| **Avoid a fight altogether** | Wear a **carved pumpkin**, or look at it through **glass** | Neither blocks provoke it by eye contact; sneaking or Invisibility also shrinks its 64-block aggression range. Hitting it still provokes it |
| **Kill it in melee** | Back to a **wall**, or stand in a **2-high opening** | A damaged Enderman makes 64 attempts to teleport, usually a few blocks behind its attacker if there is room. Block the space behind you and it cannot escape that way |
| **Don't waste a bow** | Use melee or water | A projectile triggers a dodge teleport before impact: no damage, no provocation. Snowballs are absorbed |
| **Don't use a cauldron** | Use flowing/placed water instead | A filled cauldron does not damage an Enderman in Java |

### Teleportation — what you are actually stopping

- **Triggers:** chasing a target; dodging a projectile; taking damage from natural sources (water, rain and the like), suffocation or potion effects; taking a melee hit; and random daytime teleports when it stands in bright sky light, typically dumping it in a cave. Each attempt caused by damage picks a random destination within **32 blocks along each axis** — a 64×64×64 cube — and damage causes **64 attempts**.
- **Destination checks:** the game searches downward for a block it can stand on, then fails the teleport if the spot is on top of a block tagged "enderman does not teleport to", if its hitbox would contain liquid, collide with a block, or intersect such a block, or if it would stand on a **waterlogged** block. That is where the "3 non-solid, non-liquid blocks above" rule comes from.
- **Collision without movement-blocking:** carpet (not above a movement-blocking block), snow layers 10 or more deep, and azalea have a collision box without blocking movement and can spoil a landing; a 2-high ceiling is simpler and covers every spot.
- **Boat or minecart:** in Java the Enderman cannot teleport while in a minecart or boat at all. In rain or water it still tries, and keeps failing until it dies.
- **Staring:** the 1.20.1-era wiki says maintaining eye contact makes an aggravated Enderman **not move**, although it may teleport away, and it attacks again once you look away. Staring at a calm one is what provokes it in the first place.

> [!info] Sourced — teleport rules and staring
> [Teleportation](https://minecraft.wiki/w/Enderman?oldid=2290752#Teleportation) and [Behavior](https://minecraft.wiki/w/Enderman?oldid=2290752#Behavior) on the 12 July 2023 revision. The "arrows and tridents bounce off an Enderman riding a vehicle" line is from the [current page's Projectiles section](https://minecraft.wiki/w/Enderman#Projectiles). Snowballs are absorbed even when the Enderman teleports away ([Projectiles](https://minecraft.wiki/w/Enderman#Projectiles)).

### Water, rain and drowning

Water, rain and splash water bottles each deal **1 damage**. In rain an Enderman teleports continuously until it finds a dry spot or dies. When it is in water and has no valid destination, it stays there, sinks, cannot swim, and drowns. A **splash water bottle** also provokes it, unlike environmental water damage.

> [!info] Sourced
> Water, rain, splash bottle and cauldron behaviour: [Behavior](https://minecraft.wiki/w/Enderman?oldid=2290752#Behavior) and the history entry for the water-bottle aggro (`20w10a`); sinking and drowning: [current Water section](https://minecraft.wiki/w/Enderman#Water).

### Provoking it

- **Attacking it** — melee or splash water bottle — turns it hostile.
- **Eye contact** for 5 game ticks (**0.25 s**) from up to **64 blocks** turns it hostile.
- It is **not** provoked by eye contact through a **transparent block** (glass) or while you wear a **carved pumpkin**; sneaking or Invisibility reduces the range.
- Any **endermite within 64 blocks** also makes it hostile — keep endermites away from a spot you want calm.
- A threatened/angry Enderman does not burn in sunlight; instead, when it is under bright daytime sky, it teleports randomly, typically ending up in caves.

> [!info] Sourced
> [Behavior](https://minecraft.wiki/w/Enderman?oldid=2290752#Behavior) on the 12 July 2023 revision (provocation, day teleports, endermite aggression).

### Projectiles

- Most projectiles never land: the Enderman teleports away on the attempt and takes **no damage**, and a projectile hit **does not provoke** it.
- **Snowballs** are absorbed even if it teleports away.
- If the Enderman cannot teleport (riding a boat or minecart), **arrows and tridents bounce off it** in Java.
- If all destinations in range are unavailable, a projectile can land in Java, but arrows may still bounce off for no damage.

> [!info] Sourced
> [Behavior](https://minecraft.wiki/w/Enderman?oldid=2290752#Behavior) (projectile dodge, no aggro, bounce-off), [current Projectiles section](https://minecraft.wiki/w/Enderman#Projectiles) (vehicle bounce, snowballs, unavailable destinations).

### Killing it

- **40 HP**; no armour and no knockback resistance.
- Every hit while it is free causes a teleport attempt; the usual result is a teleport a few blocks behind you if there is space. Back against a wall or stand in a 2-high opening so there is no room behind you.
- Water, rain, splash water bottles, fire and lava all hurt it; in a boat or minecart it cannot escape, so expose it to rain or finish it with melee.
- Looting is worth it: the pearl cap goes 0–1 → **0–4 at Looting III**.
- Killing it gives **5 XP**.

> [!info] Sourced
> Damage behaviour and 64 attempts: [Teleportation](https://minecraft.wiki/w/Enderman?oldid=2290752#Teleportation). Health, Looting cap and XP: [infobox](https://minecraft.wiki/w/Enderman?oldid=2290752) and [Drops](https://minecraft.wiki/w/Enderman?oldid=2290752#Drops); 0 armour and 0% knockback resistance: [current infobox](https://minecraft.wiki/w/Enderman). The rain-on-a-trapped-Enderman kill is **My inference** from the two sourced rules (cannot teleport while riding + rain damages it).

### Block griefing

Endermen pick up and place certain blocks, even while angry. Every tick there is a 1-in-20 chance to grab a holdable block it can see in a 4×3×4 region around itself; it cannot pick one up from a completely flat floor. Holdable blocks in 1.20.1 include grass, dirt, sand, red sand, gravel, clay, coarse/rooted dirt, mud, moss, mycelium, nylium, podzol, small flowers, fungi, roots, mushrooms, pumpkins, melons, cactus and **TNT**. A carrying Enderman **does not despawn**, and on death it drops the block it holds. With the game rule `mobGriefing` set to `false` it can neither pick up nor place blocks.

> [!info] Sourced
> [Moving blocks](https://minecraft.wiki/w/Enderman?oldid=2290752#Moving_blocks) on the 12 July 2023 revision (region, holdable list, `mobGriefing`); the 1-in-20 tick chance and the "can still pick up and place while sitting in a boat" detail are on the [current page](https://minecraft.wiki/w/Enderman#Moving_blocks).

## Pack notes

### Vinculotus

The **Vinculotus** (`botania:vinculotus`) is Botania's Enderman-teleport trap. Whenever an Enderman attempts to teleport — random, chasing, damage or projectile — and the **destination** is within **64 blocks** of the flower, the teleport is rewritten to land the Enderman at the flower instead.

| Fact | Value |
|---|---|
| Kind | Functional flower (spends mana per intercept) |
| Mana buffer | **500** |
| Cost per intercept | **50 mana** — the flower must have **more than 50** |
| Intercept trigger | Teleport **destination** within **64 blocks** of the flower |
| New landing spot | Within **±1.2 blocks** of the flower's centre, **1.5 blocks** above its block |
| Redstone | A redstone signal disables the flower |
| Multiple Vinculotuses | One eligible flower is chosen at random |
| Block / item ids | `botania:vinculotus` · `botania:floating_vinculotus` |

**Recipe** — Petal Apothecary, with a seed reagent:

| Ingredient | Count |
|---|---|
| Any black petal | 2 |
| Any purple petal | 2 |
| Any green petal | 1 |
| Rune of Water | 1 |
| Rune of Sloth | 1 |
| Rune of Lust | 1 |
| Redstone Root | 1 |

The pack adds its usual shapeless **Floating Vinculotus → Vinculotus** recipe (`reverse_floating.js`).

**How to use it as a trap:** put the Vinculotus where you want every Enderman to arrive — a kill box, or a spot with water and/or a 2-high clear space — and keep it supplied with mana. It must hold **more than 50** mana to intercept, so a full buffer (500) pays for **nine** intercepts (500 → 50) (**My inference**: arithmetic on the buffer, cost and `<=` check). Each intercept pulls the Enderman out of its dodge and drops it back at the flower. Redstone turns it off when you want them to teleport normally again.

> [!info] Sourced — Botania source and pack file
> [`VinculotusBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/VinculotusBlockEntity.java): `RANGE = 64` and `TARGET_RANGE = 1` [L27-L28](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/VinculotusBlockEntity.java#L27-L28); mana buffer 500 [L63-L66](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/VinculotusBlockEntity.java#L63-L66); cost 50 [L70](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/VinculotusBlockEntity.java#L70); redstone / mana / same-level checks [L76-L79](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/VinculotusBlockEntity.java#L76-L79); destination-distance check [L86](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/VinculotusBlockEntity.java#L86); random flower choice [L92](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/VinculotusBlockEntity.java#L92); landing offset [L101-L102](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional/VinculotusBlockEntity.java#L101-L102). The Forge hook is `EntityTeleportEvent.EnderEntity` in [`ForgeCommonInitializer.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Forge/src/main/java/vazkii/botania/forge/ForgeCommonInitializer.java) (L371-L378), which rewrites the teleport target before `randomTeleport`. The Lexica text is `botania.page.vinculotus0` in [`en_us.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/lang/en_us.json): *"Whenever an Enderman attempts a teleport within said radius, it's instead forced to the location of the Vinculotus."* Recipe: [`petal_apothecary/vinculotus.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/vinculotus.json). Pack reverse recipe: `overrides/kubejs/server_scripts/mods_recipes/botania/reverse_floating.js` in the [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip). Not tested in a running world.

### Hostile Neural Networks — Enderman data model

The pack overrides the Enderman data model (`kubejs/data/hostilenetworks/data_models/enderman.json`):

| Field | Value |
|---|---|
| `sim_cost` | **512** |
| `input` | `hostilenetworks:prediction_matrix` |
| `base_drop` | `hostilenetworks:end_prediction` |
| Fabricator outputs | **16 × Ender Pearl**, **1 × End Crystal**, **1 × Ender IO Enderman Head** (`enderio:enderman_head`), **32 × Outer End Stalker Meat** (`outer_end:stalker_meat`) |

> [!info] Sourced
> `overrides/kubejs/data/hostilenetworks/data_models/enderman.json` in the [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip), read directly 17 Dec 2026. Once the model is trained this is a passive route to Ender Pearls (and three other drops) that needs no Endermen killed afterwards.

### Sanguine Neural Networks — blood

On [[Sanguine Neural Networks]] the Enderman is a **tier-2** blood model:

| Fact | Value |
|---|---|
| Tier | 2 |
| Energy | **15,000 FE/t** → **3.75M FE per operation** (15,000 × 250 ticks) |
| Blood per operation, faulty → self-aware | **0 / 25 / 65 / 95 / 130 LP** |
| At self-aware | **130 LP** per operation before catalysts and Runes of Sacrifice |

> [!info] Sourced
> Tier list and values: `overrides/kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js` in the [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) and the tables on [[Sanguine Neural Networks]]. The FE-per-operation figure is **My inference** (arithmetic on 15,000 FE/t × 250 ticks); the cycle and multipliers are on that note.

### Blood Magic — dagger value

As a Blood Magic sacrifice target, an Enderman is worth **10 LP per HP** — **400 LP at full 40 HP** before runes or catalysts. That is below the 25 LP/HP default for unlisted mobs, so it is a poor dagger target; use its data model instead.

> [!info] Sourced
> `sacrificialValues` for Enderman = 10 in `overrides/config/bloodmagic-common.toml`, quoted on [[Blood Magic]]; 40 × 10 = 400 LP is **My inference** (arithmetic).

### Mutant Enderman

Mutant Monsters adds a separate **hostile** mob, `mutantmonsters:mutant_enderman`, not a variant of this neutral entry. In the pack its spawn weight is **0.05%** of the vanilla Enderman weight (`mutant_enderman_spawn_weight = 0.05`), and the Mutant X potion converts a `minecraft:enderman` into it (`mutant_x_conversions`). See [[Mutant Monsters]] and [[Bestiary]].

> [!info] Sourced
> `overrides/config/mutantmonsters-common.toml` (spawn weight 0.05) and `overrides/config/mutantmonsters-server.toml` (`mutant_x_conversions`) in the [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip).

## Sources

| Source | Supports |
|---|---|
| [Minecraft Wiki — Enderman (12 July 2023 revision)](https://minecraft.wiki/w/Enderman?oldid=2290752) | 1.20.1-era stats, spawning, drops, behavior, teleport rules, moving blocks |
| [Minecraft Wiki — Enderman (current)](https://minecraft.wiki/w/Enderman) | Cross-check; drowning, vehicle projectile bounce, current section links |
| [Botania source, branch `release-1.20.1-456`](https://github.com/VazkiiMods/Botania/tree/release-1.20.1-456) | Vinculotus mechanics, hook, recipe, Lexica text |
| [Project Infinity 0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) | HNN Enderman model, Sanguine blood tier, Blood Magic config, Mutant Monsters config, Botania reverse-floating recipe |

## Related

- [[Minecraft Bestiary]] — the mod Bestiary this note belongs to
- [[NPCs]] — the non-hostile NPC index
- [[Producing Flowers]] — Botania's functional flowers, including the Vinculotus (no flower note yet)
- [[Mutant Monsters]] — the hostile Mutant Enderman
- [[Sanguine Neural Networks]] — turns the Enderman data model into LP

Back to [[Home]].
