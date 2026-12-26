---
type: reference
title: Blitz
summary: "Thermal's lightning elemental: stats, warm-biome spawns, Ball Lightning, Shocked, drops, strats and pack routes."
keywords:
  - blitz
  - thermal
  - thermal foundation
  - thermal core
  - blitz mote
  - blitz rod
  - blitz powder
  - ball lightning
  - shocked
  - mob
  - strats
mob_id: thermal:blitz
mod: Thermal Foundation
mod_version: "11.0.6"
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-26
tags:
  - mobs
  - hostile-mob
  - mod/thermal
---

# Blitz

> [!abstract] In one line
> Thermal's lightning elemental: stats, warm-biome spawns, Ball Lightning, Shocked, drops, strats and pack routes.

The **Blitz** (`thermal:blitz`) is Thermal's lightning elemental: a hostile, flying mob that spawns in warm, dry biomes and fights at range. Within 2–24 blocks it fires **Ball Lightning** once a second and backs away to keep about 20 blocks between you; inside 2 blocks it swipes with a melee hit. Its projectile deals **5 damage** — **8** if you are in water or rain — and applies **Shocked** (−3 attack damage per level).

The Blitz is one of Thermal Foundation's three elementals: the **Basalz** (barren and mountain biomes; frontal melee), the **Blizz** (snowy biomes; overhead ice), and the Blitz. Only the Blitz has a Bestiary entry so far.

## On this page

- [[#At a glance]]
- [[#Spawns]]
- [[#Behaviour and attacks]]
- [[#Drops]]
- [[#Strats]]
- [[#Pack notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Entity id | `thermal:blitz` |
| Behaviour | **Hostile** — targets the nearest player on sight (`NearestAttackableTargetGoal<Player>`) |
| Health | **20** (10 hearts) |
| Attack damage | **6.0** (3 hearts) melee — the Guidebook says 1.5 hearts (see the conflict below) |
| Movement / flying speed, follow range | 0.23 / 0.6, **48** blocks |
| Size | **0.6 × 1.8** blocks (`MobCategory.MONSTER`) |
| Movement | Flying (`FlyingMoveControl`, `FlyingPathNavigation`); falls at 0.6× vertical speed; cannot path through water or lava |
| Experience | **10** |
| Natural spawn | Overworld: badlands (weight 35, 1–3), sandy (25, 1–3), savanna (50, 2–4); [[The Other]]: `allthemodium:desert` and `allthemodium:desert_hills` (100, 4) |
| Drops | **0–1 Blitz Mote** (`thermal:blitz_rod`) from a player kill; up to **0–4 at Looting III** |
| Projectile | **Ball Lightning** (`thermal:blitz_projectile`): 5.0 damage (8.0 on a wet target); **Shocked I** for 5 s |
| Resistances | Immune to lightning damage and fall damage; cannot receive Shocked; earth-tagged damage hits for **+3.0** |

> [!info] Sourced — entity, attributes and XP
> `thermal_core-1.20.1-11.0.6.24.jar` (nested in `thermal_foundation-1.20.1-11.0.6.70.jar`): `TCoreEntities` registers `BLITZ` as `EntityType.Builder.of(Blitz::new, MobCategory.MONSTER).sized(0.6f, 1.8f).build("blitz")` — no `fireImmune()` call (the Basalz has one, the Blitz does not); `ThermalCore` registers `Blitz.registerAttributes().build()` and a `SpawnPlacements` entry `(BLITZ, ON_GROUND, MOTION_BLOCKING_NO_LEAVES, Blitz::canSpawn)`. `Blitz.registerAttributes()` is `Monster.createMonsterAttributes()` (max health 20) `.add(ATTACK_DAMAGE, 6.0).add(MOVEMENT_SPEED, 0.23).add(FLYING_SPEED, 0.6).add(FOLLOW_RANGE, 48.0)`; the attribute names come from decompiled vanilla `Attributes` (`generic.attack_damage`, `generic.movement_speed`, `generic.flying_speed`, `generic.follow_range`). The constructor sets `FlyingMoveControl(this, 20, true)`, `FlyingPathNavigation`, a pathfinding malus of **−1.0** for `WATER` and `LAVA`, and `xpReward = 10`. `Blitz` extends `Monster`; its target goals are `HurtByTargetGoal` (priority 1) and `NearestAttackableTargetGoal<Player>` (2). Vanilla jar: `client-1.20.1-20230612.114412-srg.jar`.

> [!warning] Source conflict — the Guidebook's two damage numbers are swapped against the code
> Thermal's bundled Guidebook (`assets/thermal/patchouli_books/guidebook/en_us/entries/world/mobs/blitz.json` in the same `thermal_core` jar) says the Blitz "has 10 hearts and deals **1.5 hearts** of damage at close range" and that Shocked "Decreases attack damage by **3 hearts** per level." The code carries the two values the other way round: `Blitz.registerAttributes()` sets `ATTACK_DAMAGE` to **6.0** (= 3 hearts) and `CoreMobEffects.SHOCKED` (`cofh_core-1.20.1-11.0.2.56.jar`) is registered with an `ATTACK_DAMAGE` modifier of **−3.0** per level (= 1.5 hearts). The Guidebook's health (10 hearts) and projectile damage (2.5 hearts = 5.0) do match the code. **My inference:** the two Guidebook lines are swapped or stale from an older version; this note uses the code values.

## Spawns

| Source | Biomes | Weight | Group |
|---|---|---:|---:|
| Thermal biome modifiers | `#minecraft:is_badlands` | 35 | 1–3 |
| Thermal biome modifiers | `#forge:is_sandy` | 25 | 1–3 |
| Thermal biome modifiers | `#minecraft:is_savanna` | 50 | 2–4 |
| Allthemodium biome files ([[The Other]]) | `allthemodium:desert`, `allthemodium:desert_hills` | 100 | 4 |

- **Where:** warm, dry Overworld biomes — the pack's own endgame quest puts it as *"Blitz spawns in Savannas, Badlands and sandy biomes"* — plus two Allthemodium biomes in [[The Other]], which list `thermal:blitz` at weight **100** with 4 per spawn. The Overworld entries are Thermal's three biome modifiers; the entries from [[The Other]] come from Allthemodium's biome JSON, not from Thermal.
- **Conditions:** `Blitz.canSpawn` requires Thermal's `FLAG_MOB_BLITZ` flag (config `ThermalCoreConfig` → `[Mobs] Blitz`, default **true**) **and** vanilla `Monster.checkMonsterSpawnRules` (not Peaceful, dark enough to spawn, the base monster spawn rules). The spawn placement is **ON_GROUND** on `MOTION_BLOCKING_NO_LEAVES` — it needs a solid surface like a ground mob even though it flies.
- **What the pack changed:** nothing — the 0.0.53.3 pack has no biome-modifier override for Thermal (`kubejs/data/thermal` holds only recipes), and `defaultconfigs/thermal-server.toml` sets nothing under `[Mobs]`, so Thermal's defaults stand. **My inference:** keys absent from a Forge server config fall back to the spec default; not tested in a running world.
- **Spawn egg:** `thermal:blitz_spawn_egg` exists (`getPickedResult` returns it). The pack hides every spawn egg from JEI via `kubejs/client_scripts/jei/hide_spawn_eggs.js` (`kubejs/config/jei_config.json` has `spawn_eggs: true`). It is in no spawner ban list — `mob_grinding_utils:no_spawn` is empty and `no_dreadful_spawn` lists only three Mutant Monsters mobs and four BOMD bosses — so it can be set in an Apotheosis spawner once you have the egg ([[Spawn eggs]]).
- **Gateway:** the pack adds a [[Gateways|Gateway of the Blitz]] — see [[#Pack notes]].

> [!info] Sourced — biome modifiers and spawn rules
> `data/thermal/forge/biome_modifier/blitz_spawn_{badlands,sandy,savanna}.json` in `thermal_core`: type `forge:add_spawns`, `thermal:blitz` — `#minecraft:is_badlands` weight 35, min 1, max 3; `#forge:is_sandy` weight 25, min 1, max 3; `#minecraft:is_savanna` weight 50, min 2, max 4. `allthemodium-1.20.1-47.1.25-2.5.8.jar`: `data/allthemodium/worldgen/biome/{desert,desert_hills}.json`, monster spawner `thermal:blitz` weight 100, minCount 4, maxCount 4; both biomes are in `data/allthemodium/dimension/the_other.json`. `Blitz.canSpawn` = `ThermalFlags.getFlag(FLAG_MOB_BLITZ) && Monster.checkMonsterSpawnRules(...)`; `ThermalCoreConfig` defines `[Mobs] Blitz` and `[Mobs] Blitz Lightning`, both `Constants.TRUE`. Pack files: no `kubejs/data/thermal/forge/biome_modifier/`; `defaultconfigs/thermal-server.toml` holds only `[Recipes.Bottler]`; `kubejs/data/mob_grinding_utils/tags/entity_types/no_spawn.json` = `{"values": []}`; `no_dreadful_spawn.json` = 7 ids; `kubejs/assets/ftbquestlocalizer/lang/en_us.json` lines 2064–2067 (endgame quest 69: "Infinity 2 requires you to get Blizz, Blitz, and Basalz Rods", "Blitz spawns in Savannas, Badlands and sandy biomes").

## Behaviour and attacks

| Attack | When | Damage | Effect |
|---|---|---|---|
| **Melee** | target closer than **2 blocks** (`distSqr < 4`), one swipe per second | **6.0** (3 hearts) | — |
| **Ball Lightning** | target **2–24 blocks** away, one shot per second | **5.0** (2.5 hearts); **8.0** (4 hearts) if the target is in water or rain | **Shocked I** for **100 ticks** (5 s) |

**Positioning** — the attack goal runs every tick and resets a 20-tick (1 s) attack timer:

- **Farther than 24 blocks:** flies towards the target and does not shoot.
- **2–24 blocks:** fires one Ball Lightning. If the target is more than **20 blocks** away, it flies closer; if the target is **20 blocks or closer**, it steers to a point **30 blocks beyond the target, away from it** — it backs off, re-aiming every 15 ticks.
- **Closer than 2 blocks:** melee only — it stops shooting while that close.

**Ball Lightning** (`thermal:blitz_projectile`) is a ballistic projectile: horizontal speed 0.8, gravity 0.05, flight time 1.25 × horizontal distance. On an **entity** hit it deals 5.0 damage, or **8.0** when the target `isInWaterOrRain()`, and applies **Shocked I** for 100 ticks (ambient off, particles hidden). On **any hit** — after an entity hit resolves, or when it strikes a block — the projectile is discarded and, if `Blitz Lightning` is on (default true) and the impact position can see sky, a roll under **20 %** (raining there and thundering), **10 %** (raining there) or **4 %** (dry) calls down a real **lightning bolt** at the impact block; otherwise it only shows an arc/plasma particle effect.

**Shocked** is CoFH Core's custom effect: an `ATTACK_DAMAGE` modifier of **−3.0 per level** (`ADDITION`; vanilla multiplies an effect's modifier value by `amplifier + 1`). **My inference:** Shocked I is −3.0 attack damage (1.5 hearts), II −6.0, and so on. It shows spark particles. The Blitz itself **cannot receive Shocked** — its `canBeAffected` rejects the effect.

**Difficulty scaling — player targets only.** Both of the Blitz's damage types carry `scaling: when_caused_by_living_non_player`, and vanilla `Player.hurt` scales them: Easy `min(d/2 + 1, d)`, Normal `d`, Hard `d × 1.5`. Against a non-player target (iron golem, wolf, another mob) the base damage applies unscaled.

| Attack (base) | Easy | Normal | Hard |
|---|---|---|---|
| Melee (6.0) | 4.0 (2 hearts) | 6.0 (3 hearts) | 9.0 (4.5 hearts) |
| Ball Lightning (5.0) | 3.5 (1.75 hearts) | 5.0 (2.5 hearts) | 7.5 (3.75 hearts) |
| Ball Lightning, wet (8.0) | 5.0 (2.5 hearts) | 8.0 (4 hearts) | 12.0 (6 hearts) |

The Easy / Normal / Hard columns are **My inference** (arithmetic on the two base values and the `Player.hurt` formula).

**Resistances:**

- **Lightning** — `isInvulnerableTo` rejects any damage source tagged `#minecraft:is_lightning`.
- **No fall damage** — `causeFallDamage` returns false.
- **Earth** — any damage source tagged `forge:is_earth` hits for **+3.0** (`hurt` adds 3.0 to the amount). In 0.0.53.3 the only damage type in that tag is **`thermal:basalz_projectile`**, the Basalz's own projectile — **My inference:** the Basalz is the other elemental that hurts a Blitz harder.
- **Shocked** — cannot be applied to it.
- No fire immunity (unlike the Basalz), and no armour or knockback-resistance attribute.

> [!info] Sourced — AI, projectile, effect and resistances
> `Blitz$BlitzAttackGoal`: 20-tick attack timer; `distSqr < 4` → `doHurtTarget`; `distSqr < 576` → fires `BlitzProjectile`; inside that branch `distSqr > 400` → `navigateTo(target)`, otherwise navigate to `target + (pos − target).normalize() × 30` with `navTime = 15`; `distSqr >= 576` → `navigateTo(target)`. The shot: horizontal speed 0.8, `gravity = 0.05f`, `time = 1.25 × horizontal distance`, velocity `(horzVel.x, gravity × time + dy / time, horzVel.z)`. `BlitzProjectile.getDamage` = `target.isInWaterOrRain() ? 8.0f : 5.0f`; `onHitEntity` applies `new MobEffectInstance(SHOCKED, getEffectDuration(target), getEffectAmplifier(target), false, false)`; `ElementalProjectile.getEffectDuration` returns **100**, `getEffectAmplifier` returns **0**; `onHit` calls `super.onHit`, `discard()`s the projectile, and with `ThermalCoreConfig.mobBlitzLightning` true and `level.canSeeSky(pos)` spawns a lightning bolt when `random.nextFloat() < chance`, where `chance = level.isRainingAt(pos) ? (level.isThundering() ? 0.2f : 0.1f) : 0.04f`. `CoreMobEffects` (`cofh_core-1.20.1-11.0.2.56.jar`): `SHOCKED = register("shocked", () -> new ShockedMobEffect(HARMFUL, 16774309).addAttributeModifier(ATTACK_DAMAGE, UUID_EFFECT_SHOCKED_ATTACK_DAMAGE, -3.0, ADDITION))`; `ShockedMobEffect` only overrides the particle (`CoreParticles.SPARK`). `Blitz.isInvulnerableTo`: `source.is(DamageTypeTags.IS_LIGHTNING) || super`; `causeFallDamage` returns false; `canBeAffected`: `super && !SHOCKED`; `hurt`: `source.is(IS_EARTH) ? amount + 3.0f : amount`. `data/forge/tags/damage_type/is_earth.json` (in `thermal_core`) lists only `thermal:basalz_projectile`; a scan of every 0.0.53.3 jar and the pack's `kubejs/data` found no other `forge:is_earth` entry. `data/thermal/damage_type/blitz_projectile.json`: `exhaustion: 0.1`, `message_id: blitz_projectile`, `scaling: when_caused_by_living_non_player`; lang `death.attack.blitz_projectile` = "%1$s was tragically enlightened!". Vanilla jar: `Player.hurt` (difficulty scaling only when `DamageSource.scalesWithDifficulty()`, i.e. a non-player living attacker), `MobEffect.getAttributeModifierValue` = `amount × (amplifier + 1)`, `Entity.isInWaterOrRain`, `Monster.checkMonsterSpawnRules`.

## Drops

| Drop | Count | Chance and notes |
|---|---:|---|
| **Blitz Mote** (`thermal:blitz_rod`) | **0–1** base; +0–1 × Looting level, rounded — **0–4** at Looting III | One pool, 1 roll, gated by `killed_by_player`: only a player kill drops it. `set_count` uniform `0.0–1.0`; `looting_enchant` uniform `0.0–1.0` per Looting level, rounded |

- **Display name:** `thermal:blitz_rod` is named **Blitz Mote** in `en_us.json`; the Guidebook's "Blitz Motes" are these rods. 1 Blitz Mote → 2 **Blitz Powder** (`thermal:blitz_powder`), shapeless and uncapped.
- **Experience:** **10** (`xpReward = 10`; the Blitz wears no equipment, so the Mob XP equipment bonus adds nothing).
- **Pack-added drops (LootJS — `kubejs/server_scripts/lootjs/lootjs_add.js`):**
  - Any `MobCategory.MONSTER` killed by a player also rolls the pack's three coins: `kubejs:apotheotic_coin` **0.25 %** (`randomChance(0.0025)`), `kubejs:infused_coin` **0.025 %** (`0.00025`), `kubejs:ascended_coin` **0.0001 %** (`0.000001`). `thermal:blitz` is registered as `MobCategory.MONSTER`, and LootJS's `isMonster` check is `category == MobCategory.MONSTER`, so the Blitz qualifies.
  - Any entity killed in the **Overworld** also gets one `bosses_of_mass_destruction:soul_star` at **1 %** (`addLootTypeModifier(LootType.ENTITY).anyDimension("minecraft:overworld").randomChance(0.01)`). This one has no `killedByPlayer` condition — **My inference:** it can fire even if the Blitz dies to something else in the Overworld.

**Luck effect:** the Blitz's own loot table has **no `quality`** on its single entry and **no `bonus_rolls`** on its single pool (both default 0) — **luck has no effect** on the Blitz Mote drop. The pack's LootJS additions use `randomChance` and do not read the luck attribute, so luck does not change them either.

> [!info] Sourced — loot table, LootJS and luck
> `data/thermal/loot_tables/entities/blitz.json` in `thermal_core`: type `minecraft:entity`; **1 pool** — `rolls: 1` (no `bonus_rolls`), one entry `thermal:blitz_rod` (`weight` omitted → default 1, no `quality`), functions `set_count` (`uniform` `min: 0.0`, `max: 1.0`) then `looting_enchant` (`min: 0.0`, `max: 1.0`), condition `minecraft:killed_by_player`. Vanilla `SetItemCountFunction` clamps the uniform roll to the stack; `LootingEnchantFunction` adds `Math.round(killerLootingLevel × uniform(0,1))` — **My inference:** 0–4 total at Looting III (1 base + 3 Looting). `xpReward = 10` in the `Blitz` constructor. LootJS: `kubejs/server_scripts/lootjs/lootjs_add.js` (the three coin entries + `.matchEntity(entity => entity.isMonster(true)).killedByPlayer()` at the top, and the `.anyDimension("minecraft:overworld").randomChance(0.01)` soul-star modifier); `lootjs-forge-1.20.1-2.13.1.jar` `ExtendedEntityFlagsPredicate.matchesMonster` = `entity.getType().getCategory() == MobCategory.MONSTER`. `thermal_core` `assets/thermal/lang/en_us.json`: `item.thermal.blitz_rod` = "Blitz Mote", `item.thermal.blitz_powder` = "Blitz Powder"; `data/thermal/recipes/blitz_powder.json` = 1 rod → 2 powder.

## Strats

| Goal | Strat | Why it works |
|---|---|---|
| **Use a ranged weapon** | Shoot from beyond 2 blocks and strafe sideways | It only melees inside 2 blocks, and Ball Lightning has travel time (1.25 × horizontal distance), so a moving target is harder to hit. Its Guidebook tip is a ranged weapon |
| **Do not let it back into a crowd** | Fight at the edge of the mob pack or against a wall | Within 20 blocks the attack goal sends it to a point **30 blocks beyond** its target, away from you — it can pull other mobs into the fight |
| **Avoid water and rain** | Fight in dry weather and stay out of water | A wet target takes **8.0** instead of 5.0 from every Ball Lightning (`isInWaterOrRain`) |
| **Fight under a roof** | Stay under blocks or a tree canopy | The lightning-bolt roll happens on any impact whose position **can see sky** (20 % thunder, 10 % rain, 4 % dry); without sky view there is no bolt |
| **Do not rely on lightning** | A lightning-based attack does nothing to it | `isInvulnerableTo` rejects `#minecraft:is_lightning` |
| **Use earth-tagged damage** | Hit it with a Basalz projectile (in this pack the only `forge:is_earth` source) | Earth-tagged damage hits for an extra **+3.0** |
| **Do not bother with Shocked** | Shocked does not stick to it | `canBeAffected` rejects `SHOCKED` |
| **Bring Looting** | Kill it yourself with a Looting sword | Only a player kill drops Blitz Motes, and Looting can raise 0–1 to 0–4 at level III |
| **Do not rely on fall damage** | Knock it off a ledge and it survives | It flies and `causeFallDamage` returns false |

> [!info] Sourced — strats and the code behind them
> Every row comes from the `Blitz$BlitzAttackGoal`, `BlitzProjectile`, `Blitz` or `data/thermal/loot_tables/entities/blitz.json` code and JSON cited above, plus the Guidebook's Strategy page ("The easiest way to deal with the Blitz is with a ranged weapon. Additionally, the projectiles have travel time, so they have a harder time hitting moving/strafing targets."). The lightning chances and difficulty table are **My inference** from the code arithmetic. Not tested in a running world.

## Pack notes

### Gateway of the Blitz

The pack adds a Gateways to Eternity gate, **Gateway of the Blitz** (`gateways:blitz_gate`, `kubejs/data/gateways/gateways/blitz_gate.json`), that spawns only Blitz:

- **5 waves** — 3 → 3 → 5 → 6 → 7 (24 Blitz), medium gate, the same ladder as the other 25 five-wave ladder gates (max health ×1.33 → ×2.25, armour +2.5 → +6, attack damage ×1.33 → ×1.85, knockback resistance +0.05 → +0.2, movement speed ×1.05 → ×1.20; 150 / 750 ticks per wave).
- **Rewards:** entity-loot rolls of `thermal:blitz` — 5 / 10 / 15 / 20 / 25 per wave and **60** on completion.
- **Gate pearl:** a shaped 3×3 recipe — **obsidian** at the four corners, **crying obsidian** at the four edge centres, a **Blitz Rod** in the centre → `gateways:gate_pearl{gateway:"gateways:blitz_gate"}`. That means the pearl needs a Blitz Mote first, so the gate is a way to farm Blitz and rolls, not to get your first one.
- **The loot table's player condition:** the gate's `entity_loot` reward creates a temporary Blitz, hits it for 1.0 with a `playerAttack(summoner)` damage source and calls `dropLoot` with `hitByPlayer` true, so the Blitz loot table's `killed_by_player` pool is reached (**My inference** from the decompiled `Reward$EntityLootReward` plus vanilla `LivingEntity.dropFromLootTable`).

### Hostile Neural Networks and Sanguine Neural Networks

- **HNN model:** `hostilenetworks:thermal/blitz` — sim cost **512 FE/t**, tier data **6 / 54 / 354 / 1254** (Basic / Advanced / Superior / Self Aware), data per kill **1 / 4 / 10 / 18**, base drop **Generalized Overworld Prediction ×1**, Loot Fabricator drop **Blitz Rod ×16** per Prediction. The model comes from the HNN jar (`data/hostilenetworks/data_models/thermal/blitz.json`); the pack has no `kubejs/data/hostilenetworks/data_models/thermal/` override. See [[Hostile Neural Networks]] and the HNN quest task for a `thermal/blitz` prediction.
- **Sanguine Neural Networks:** tier **2** — blood per interval (Faulty → Self Aware) **0 / 25 / 65 / 95 / 130**, 15,000 FE/t. On [[LP per interval]] the Blitz is rank **20** of 63 (130 LP per interval self-aware, 0.52 LP/t). See [[Sanguine Neural Networks]].
- **Masterful Machinery:** `kubejs/server_scripts/mods_recipes/masterfull_machinery/` includes the Blitz in the Loot Fabrication Plant recipe map (`'thermal/blitz': [{ item: 'thermal:blitz_rod', outCount: 16 }]`, scaled by the script's `MULT = 512`) and in the Prediction Chamber's `dataModelsMiscArray`; see [[Masterful Machinery]].

### Spawn egg and JEI

- `thermal:blitz_spawn_egg` is a real item, hidden from JEI only (spawn eggs toggle true in `kubejs/config/jei_config.json`). In JEI blacklist: Ender IO broken/filled spawner, the Obtrophies `thermal:blitz` trophy and the RFTools syringe for `thermal:blitz` are hidden in `config/jei/blacklist.json` too (still obtainable outside JEI).
- Make an egg from a living Blitz with a **Mob Swab → GM Chicken Feed → chicken**, or from a kill with an Apotheosis **Capturing** sword/axe — both routes and the 20-tick fuse are in [[Spawn eggs]]. The egg can then be fed to an Apotheosis spawner for a farm ([[Mob spawners]]).
- The pack's `mob_grinding_utils:no_spawn` is empty and `no_dreadful_spawn` does not list the Blitz, so it is allowed in spawner-style blocks that read those tags.

### Blitz Mote and Blitz Powder uses

- **Blitz Mote (rod):** 1 → 2 **Blitz Powder** (shapeless). Pulverizer: `pulverizer_blitz_rod` (Thermal Expansion) gives Blitz Powder ×3 (chance 3.0) + Niter ×1 (chance 0.25); NuclearCraft Manufactory `thermal_blitz_rod` gives 3 Blitz Powder; NuclearCraft Melter melts it to 1000 mB **Molten Blitz** (`kubejs:molten_blitz`).
- **Molten Blitz** feeds Nuclearcraft's Fluid Infuser recipe `kubejs:infinity_1 + 1000 mB molten_blitz → kubejs:infinity_1_999999` — the pack's "Infinity 1.999" chain; the pack removed Thermal's own Blitz machine crafts in an earlier release (`kubejs/changelog.md` lines 55, 423 — "removed molter blizz, basalz and blitz crafts from Thermal machines"; later "fixed ... blitz ... recipe in the melter (nuclearcraft)"). The Blitz rod is also used by the Gateway pearl and the HNN model above.
- **Blitz Powder:** 1 gunpowder + 1 Blitz Powder + 1 coal/charcoal → **3 Lightning Charge** (`thermal:lightning_charge`; the vanilla Thermal recipe `lightning_charge_3.json`). Lightning Charge turns a villager spawn egg into a witch spawn egg and a pig spawn egg into a zombified piglin spawn egg (`data/thermal/recipes/lightning_charge/*.json`). Thermal's **lightning grenade** and **lightning TNT** recipes are **removed by the pack** (`kubejs/server_scripts/recipe_change/remove_recipes.js` lines 107, 121), so those outputs are not a use for Blitz Powder here.
- **Mystical Agriculture:** the pack adds a Botania **Runic Altar** recipe for `mysticalagriculture:blitz_seeds`: `mysticalagriculture:soulium_seed_base` + 4× `mysticalagriculture:tertium_essence` + 1 Terrasteel Ingot + 1 Dragonsteel Ingot + 1 Twinite Ingot + **4 Blitz soul jars** (`mysticalagriculture:soul_jar` with `Souls:6.0d, Type:"mysticalagriculture:blitz"`), 5000 mana (`kubejs/server_scripts/mods_recipes/botania/add_runic_altar_tier_3_seeds.js` lines 278–293). The crop is MA's Tier 3 **Blitz** crop (material: a Blitz soul jar; mob soul type `mysticalagriculture:blitz` from `thermal:blitz`, 6.0 souls per jar). Mystical Agriculture's own crafting-seed recipes are off in the pack (`config/mysticalagriculture-common.toml` `seedCraftingRecipes = false`), and its **Shaped essence recipe** turns **9 Blitz Essence → 6 Blitz Rods** (`data/mysticalagriculture/recipes/essence/thermal/blitz_rod.json`), so a Blitz crop is a renewable route to Blitz Motes. A Blitz Rod also extracts to `mysticalagriculture:blitz` souls at 0.5 per rod (`recipes/souls/blitz_rod.json`).
- **Other pack lists:** `mysticalagriculture:blitz_seeds` is in the Essenceforge's `tier3Seeds` list (`essenceforge_recipes_tier4.js` line 81), and `mysticalagriculture:blitz_essence` is an ingredient in the Extended Crafting **Tier 3 Super Essence** recipe (`tier3_super_essence.js`, output `kubejs:tier3_super_essence`). The Endgame quest for **Infinity 2** requires Blitz, Blizz and Basalz Rods; the Mystical Agriculture chapter has a Blitz Seeds task and the Hostile Neural Networks chapter a Blitz prediction task.

> [!info] Sourced — pack files
> Read from the 0.0.53.3 Prism instance on 26 Dec 2026: `kubejs/data/gateways/gateways/blitz_gate.json`; `kubejs/server_scripts/mods_recipes/gateway/add.js` lines 6–7 and the shaped recipe loop; `kubejs/assets/gateways/lang/en_us.json` ("Gateway of the Blitz"); `HostileNeuralNetworks-1.20.1-5.3.3.jar` `data/hostilenetworks/data_models/thermal/blitz.json`; no `kubejs/data/hostilenetworks/data_models/thermal/`; `kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js` line 32; `kubejs/server_scripts/mods_recipes/masterfull_machinery/loot_fabrication_plant/loot_fabrication_plant_recipe.js` lines 362, 365–410 and `prediction_chamber_recipe.js` line 65; `thermal_expansion-1.20.1-11.0.1.29.jar` `data/thermal/recipes/machines/pulverizer/pulverizer_blitz_rod.json`; `NuclearCraft-1.20.1-1.2.40.jar` `data/nuclearcraft/recipes/manufactory/thermal_blitz_rod.json`; `kubejs/server_scripts/mods_recipes/nuclearcraft/{add_melter.js:40,add_fluid_infuser.js:58}`; `kubejs/startup_scripts/kubejs/add_fluids.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js` lines 107, 121; `kubejs/client_scripts/jei/hide_spawn_eggs.js`; `kubejs/config/jei_config.json`; `config/jei/blacklist.json`; `MysticalAgriculture-1.20.1-7.0.24.jar` (`ModCrops.BLITZ` = Tier THREE, `MOB`, material = Blitz soul jar; `ModMobSoulTypes.BLITZ` = `thermal:blitz`, 6.0 souls, colour 0xECFEFC; recipes `essence/thermal/blitz_rod.json`, `souls/blitz_rod.json`); `kubejs/server_scripts/mods_recipes/botania/add_runic_altar_tier_3_seeds.js`; `config/mysticalagriculture-common.toml`; `kubejs/server_scripts/mods_recipes/masterfull_machinery/essenceforge/essenceforge_recipes_tier4.js`; `kubejs/server_scripts/mods_recipes/extendedcrafting/seed_crafting/essence_craft/tier3_super_essence.js`; `config/ftbquests/quests/chapters/{endgame,hostile_neural_networks,mystical_agriculture}.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json`; `kubejs/changelog.md`; `GatewaysToEternity-1.20.1-4.2.6.jar` `Reward$EntityLootReward`. `OpenBlocksTrophies-1.20.1-5.1.5.jar` `data/thermal/trophies/blitz.json` adds a Blitz trophy (`"entity": "thermal:blitz"`).

## Sources

| Source | Supports |
|---|---|
| `thermal_foundation-1.20.1-11.0.6.70.jar` → nested `thermal_core-1.20.1-11.0.6.24.jar` (local 0.0.53.3 Prism instance) | `Blitz` / `Blitz$BlitzAttackGoal` / `BlitzProjectile` / `ElementalProjectile` / `TCoreEntities` / `ThermalCore` / `ThermalCoreConfig` classes (CFR 0.152), biome modifiers, loot table, damage type, recipes, Guidebook entry, lang |
| `cofh_core-1.20.1-11.0.2.56.jar` (local instance) | `CoreMobEffects` (Shocked modifier −3.0 per level), `ShockedMobEffect` |
| `client-1.20.1-20230612.114412-srg.jar` (local Prism libraries) | `Attributes`, `Mob.doHurtTarget` / `xpReward`, `Monster.checkMonsterSpawnRules`, `Entity.isInWaterOrRain` / `isInvulnerableTo`, `Player.hurt` difficulty scaling, `MobEffect.getAttributeModifierValue`, `LootingEnchantFunction`, `SetItemCountFunction`, `DamageSource.scalesWithDifficulty` |
| Other local mod jars | `allthemodium-1.20.1-47.1.25-2.5.8.jar` (The Other desert biomes), `HostileNeuralNetworks-1.20.1-5.3.3.jar` (data model), `GatewaysToEternity-1.20.1-4.2.6.jar` (`Reward$EntityLootReward`), `MysticalAgriculture-1.20.1-7.0.24.jar` (crop, soul type, recipes), `thermal_expansion-1.20.1-11.0.1.29.jar`, `NuclearCraft-1.20.1-1.2.40.jar`, `lootjs-forge-1.20.1-2.13.1.jar`, `OpenBlocksTrophies-1.20.1-5.1.5.jar`, `BotanyPots-Forge-1.20.1-13.0.0.jar`, `thermal_integration-1.20.1-11.0.1.27.jar` |
| Local 0.0.53.3 Prism instance: pack files | `kubejs/` scripts and data listed above, `config/`, `defaultconfigs/thermal-server.toml`, quest chapters, `ftbquestlocalizer` lang |

> [!info] Sourced — what was read
> All jar classes were decompiled with CFR 0.152 and all JSON, lang and pack files were read directly on 26 Dec 2026. Nothing was measured in a running world. The full file list and the local-instance rows are in [[Sources]].

## Related

- [[Thermal Bestiary]] — the mod index this note belongs to
- [[Bestiary]] — the monster index
- [[Gateways]] — the Gateway of the Blitz, wave by wave
- [[Hostile Neural Networks]] — the `thermal/blitz` data model and Loot Fabricator drop
- [[Sanguine Neural Networks]] — its tier-2 blood model; [[LP per interval]] — rank 20
- [[Spawn eggs]] — Mob Swab, GM Chicken Feed and Capturing for the spawn egg
- [[Mob spawners]] — Apotheosis and the other spawner routes
- [[The Other]] — the Allthemodium dimension whose desert biomes also spawn Blitz
- [[Sources]] — the jar and pack-file records

Back to [[Bestiary]] · [[Home]].
