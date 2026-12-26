---
type: reference
title: Spawn eggs
summary: "How to get spawn eggs in survival: the Apotheosis Capturing enchantment, the Mob Swab loop, and every mob in the pack that has no spawn egg item."
keywords:
  - spawn egg
  - capturing
  - apotheosis
  - mob swab
  - gm chicken feed
  - mob grinding utils
  - piglich
  - allthemodium
  - no spawn egg
  - spawn egg list
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mobs
  - spawn-eggs
  - guide
---

# Spawn eggs

> [!abstract] In one line
> How to get spawn eggs in survival: the Apotheosis Capturing enchantment, the Mob Swab loop, and every mob in the pack that has no spawn egg item.

A **spawn egg** spawns one mob of its entity type. In Project Infinity 0.1 there are two ways to make one without creative: the **Capturing** enchantment (Apotheosis — a chance on a kill) and the **Mob Swab → GM Chicken Feed → chicken** loop (Mob Grinding Utils — deterministic). Both end at the same lookup: the mob's entity type must have a spawn egg item, so neither route can make an egg for a mob that has none.

| Route | Needs | Chance / cost | Works on |
|---|---|---|---|
| **Capturing** (Apotheosis) | A sword or axe with Capturing; a kill | `level / 250` per kill — **0.4 %** per level, **2 %** at level V | Mobs with a spawn egg item |
| **Mob Swab loop** (Mob Grinding Utils) | A **Mob Swab** used on the living mob, **GM Chicken Feed**, a chicken | One swab and one feed per egg; a **20-tick** fuse | Every living mob not in `no_swab` that lets the click through and has a spawn egg item — exceptions below |

Nothing on this page was measured in a running world; the code behaviour comes from the 0.0.53.3 jars plus the Forge 47.4.29 and vanilla 1.20.1 jars, read 23 Dec 2026.

## On this page

- [[#Capturing — the Apotheosis enchantment]]
- [[#The Mob Swab loop — Mob Grinding Utils]]
- [[#Which mobs it covers — and the exceptions]]
- [[#Mobs with no spawn egg item]]
- [[#Where to get liquid XP]]
- [[#Sources]]
- [[#Related]]

## Capturing — the Apotheosis enchantment

Apotheosis adds the **Capturing** enchantment for swords (and axes): each level gives a `level / 250` chance — **0.4% per level, 2% at level V** — to drop the killed mob's spawn egg, and only for mobs that have a spawn egg item. It is Very Rare, max level **5**, main-hand only, with an enchanting-table minimum cost of `28 + 15 × (level − 1)`.

## The Mob Swab loop — Mob Grinding Utils

The pack's deterministic route is **Mob Grinding Utils**:

1. **Swab a living mob.** Craft a **Mob Swab** (wool – stick – wool) and right-click a living non-player mob that is not in the mod's `no_swab` tag. The swab in your hand becomes a **Used Mob Swab** (`mob_grinding_utils:mob_swab_used`) carrying the mob's registry id in its `mguMobName` tag. Only the id is stored — the mob's NBT, name, baby state and variant are not copied, so the egg is always the plain entity type.
2. **Craft GM Chicken Feed** from the Used Mob Swab, any `forge:seeds` item and a **bucket** of any accepted liquid XP (`forge:experience` fluid) — see [[#Where to get liquid XP]] below. The feed copies the id from the swab.
3. **Feed a chicken.** Right-click an adult chicken with the GM Chicken Feed. After a **20-tick fuse** the chicken is discarded and drops **4 feathers** plus **one spawn egg of that mob** — the code does no explosion damage. If the mob has no spawn egg item, the egg is skipped and you get the 4 feathers only. The feed is single-use (not consumed in creative).
4. **Use the egg** like any spawn egg: place it on a block, or feed it to an Apotheosis spawner to set its mob ([[Mob spawners]]).

This is the route the pack's quest book takes: quest 63 in the *Mob Grinding Utilities* chapter ends with "this spawn egg can be placed in an Apotheosis mob spawner for easy mob farms".

> [!info] Sourced
> Capturing: [`CapturingEnchant.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/spawn/enchantment/CapturingEnchant.java) (`level / 250F`, max 5, `WEAPON` + axes, cost `28 + (level - 1) * 15`) and [`capturing.json`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/resources/assets/apotheosis/patchouli_books/apoth_chronicle/en_us/entries/spawner/capturing.json). Swab and feed: [`ItemMobSwab.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/items/ItemMobSwab.java), [`ChickenFuseEvent.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/events/ChickenFuseEvent.java), `gm_chicken_feed.json` and `recipe_mob_swab.json` (Mob Grinding Utils 1.20.1-1.1.0, source branch `MC1.20.1-forge`); pack quest text: `config/ftbquests/quests/chapters/mob_grinding.snbt` and `ftbquestlocalizer/lang/en_us.json` in the [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip). Jar checks (23 Dec 2026): `mob_grinding_utils-1.20.1-1.1.0.jar` — `ItemMobSwab` (stores `mguMobName` on the used swab; the entity's saved NBT is written to a local tag and not kept on the item), `ChickenFuseEvent` (`countDown` ≥ 20; `EntityType.byString` → `ForgeSpawnEggItem.fromEntityType`; 4 feathers; the chicken is `DISCARDED`), `EntityInteractionEvent` (`countDown` starts at 0; adult chickens only; `mguMobName` copied from the feed; feed shrinks by 1 unless creative); `Apotheosis-1.20.1-7.4.8.jar` — `CapturingEnchant.handleCapturing` calls `ForgeSpawnEggItem.fromEntityType`.

## Which mobs it covers — and the exceptions

`ItemMobSwab` itself is simple: it refuses a target that is a **Player** or whose entity type is in `mob_grinding_utils:no_swab`. There is no boss check. The other limits come from the interaction order and from the spawn-egg lookup.

| Excluded or special | Mobs | Why |
|---|---|---|
| `mob_grinding_utils:no_swab` tag | `minecraft:wither`, `minecraft:ender_dragon` | The swab checks `entityType.is(NO_SWAB)`. Those two are the whole shipped tag, and 0.0.53.3 adds no override. Both **do** have vanilla spawn egg items (`minecraft:wither_spawn_egg`, `minecraft:ender_dragon_spawn_egg`), so Capturing is the route for their eggs; only the swab refuses them. |
| Players | any `Player` | `ItemMobSwab` checks `!(entity instanceof Player)`. |
| Non-living entities | boats, minecarts, item frames, paintings, … | Forge calls `ItemStack.interactLivingEntity` only when the target is a `LivingEntity`. (An armor stand is a `LivingEntity`, so it can be swabbed — but it has no spawn egg item either.) |
| Mobs that take the right-click first | **villagers** (trade screen), **saddled pigs / striders** (mount) | Forge runs the mob's own `interact`/`mobInteract` before the held item, and only a `PASS` reaches the swab. **Crouch-right-click** skips both checks — the villager or saddled pig/strider falls through to `PASS`, so the swab runs. **Wandering traders** work while standing: Mob Grinding Utils calls the swab directly for a `WanderingTrader` target in its `EntityInteract` handler. |
| Mobs with no spawn egg item | vanilla **Giant** (`minecraft:giant`) and **Illusioner** (`minecraft:illusioner`); **Piglich** (`allthemodium:piglich`, Allthemodium); and the other modded mobs in [[#Mobs with no spawn egg item]] | The swab and feed succeed, but `ForgeSpawnEggItem.fromEntityType` returns null, so the chicken drops no egg — just the 4 feathers. |

**Piglich (Allthemodium) — why the Mob Swab gives no egg.** Allthemodium registers `allthemodium:piglich` as an entity but **no spawn egg item**: there is no `*_spawn_egg` item or language key in the jar, and `ModRegistry.SPAWN_EGGS` is created as an empty list and never filled. So the swab itself works (Piglich is not in `no_swab`), GM Chicken Feed is made and fed, the 20-tick fuse runs — but `ChickenFuseEvent.getSpawnEgg` gets `null` from `ForgeSpawnEggItem.fromEntityType` and returns `ItemStack.EMPTY`, which the fuse does not drop. The chicken still drops **4 feathers** and is discarded. Apotheosis **Capturing** uses the same spawn-egg lookup, so it cannot drop a Piglich egg either.

**What works instead for a Piglich.** Capture a **living Piglich** and move it with you:

- **Industrial Foregoing Mob Imprisonment Tool** (`industrialforegoing:mob_imprisonment_tool`) — right-click a living, non-player mob; `MobImprisonmentToolItem.capture` only refuses a player, a dead mob, an already-full tool, or an entity type in `industrialforegoing:mob_imprisonment_tool_blacklist`, which is **empty** in 0.0.53.3 and has no pack override.
- **Ender IO Soul Vial** (`enderio:empty_soul_vial`) — `EntityCaptureUtils.getCapturableStatus` requires `EntityType.canSerialize()`, the type not in `enderio:soul_vial_blacklist` (only `minecraft:warden`) and not in `#forge:bosses`; Piglich is in neither, and the pack overrides neither.

Piglich spawns in **The Other**, in the **Ancient Pyramid** structure (`allthemodium:ancient_pyramid`): the structure JSON overrides monster spawns to `allthemodium:piglich` (weight 4500, 1 per piece), and its biome tag is only `allthemodium:soul_sand_valley`. Capture one there and take it to your Fluid Laser Base for the blue-lens Ether Gas recipe in [[Ether Gas]].

> [!info] Sourced
> Allthemodium: `allthemodium-1.20.1-47.1.25-2.5.8.jar` — `com/thevortex/allthemodium/registry/ModRegistry.class` (`PIGLICH` registered with `createMonsterEntity("piglich", …)`; `SPAWN_EGGS` is an empty `ArrayList` and is never added to), `com/thevortex/allthemodium/registry/ItemRegistry.class` (only four bucket items), `assets/allthemodium/lang/en_us.json` (no spawn-egg key; `entity.allthemodium.piglich` only), `data/allthemodium/worldgen/structure/ancient_pyramid.json` (`spawn_overrides.monster` → `allthemodium:piglich`, weight 4500, minCount 1, maxCount 1, `bounding_box: "piece"`), `data/allthemodium/tags/worldgen/biome/has_structure/ancient_pyramid_biomes.json` (`allthemodium:soul_sand_valley`), `data/allthemodium/worldgen/structure_set/ancient_pyramid.json` (spacing 15, separation 10).
>
> Mob Grinding Utils: `mob_grinding_utils-1.20.1-1.1.0.jar` — `ChickenFuseEvent.getSpawnEgg` returns `ItemStack.EMPTY` when `ForgeSpawnEggItem.fromEntityType` is null, and `lambda$startChickenFuse$0` skips the drop when the stack is `ItemStack.EMPTY`; `data/mob_grinding_utils/tags/entity_types/no_swab.json` lists only `minecraft:wither` and `minecraft:ender_dragon`.
>
> Industrial Foregoing: `industrial-foregoing-1.20.1-3.5.28.jar` — `com/buuz135/industrial/item/MobImprisonmentToolItem.class` (`capture`: rejects `Player`, dead mobs, `containsEntity`, and `isBlacklisted(EntityType)`); `data/industrialforegoing/tags/entity_types/mob_imprisonment_tool_blacklist.json` is empty; `data/industrialforegoing/recipes/mob_imprisonment_tool.json` (ghast tear + 4× `forge:plastic`).
>
> Ender IO: `EnderIO-1.20.1-6.2.18-beta-all.jar` — `com/enderio/base/common/util/EntityCaptureUtils.class` (`getCapturableStatus`: `canSerialize()`, `SOUL_VIAL_BLACKLIST`, `isBlacklistedBoss` = `forge:bosses`), `com/enderio/base/common/item/tool/SoulVialItem.class`; `data/enderio/tags/entity_types/soul_vial_blacklist.json` (`minecraft:warden`). No jar in 0.0.53.3 `mods/` has `allthemodium:piglich` in a `forge:bosses` entity tag, and `kubejs/data/` overrides neither blacklist.

Everything with a spawn egg item works, including bosses. **No boss check exists**: the Twilight Forest's eight bosses all carry Forge spawn eggs (`twilightforest:naga_spawn_egg` and the other seven), so a living **Naga** swabs into a Naga Spawn Egg — a rematch after its courtyard spawner has been used (see [[Bosses]]). The spawned Naga is a plain one, with no courtyard home point: it drops the normal 6–11 Naga Scale and Naga Trophy, but the Reviving Ancient Buildings addon's `CourtEvents.nagaDefeated` ignores it, so that courtyard's sealed niches stay sealed.

> [!info] Sourced
> Spawn-egg lookup: `ForgeSpawnEggItem.fromEntityType` (`net.minecraftforge.common.ForgeSpawnEggItem` in `forge-1.20.1-47.4.29-universal.jar`) returns a `ForgeSpawnEggItem` from `TYPE_MAP` (filled in `CommonHandler.onCommonSetup`) or falls back to vanilla `SpawnEggItem.byId` (the `BY_ID` map populated by `SpawnEggItem`'s constructor; `client-1.20.1-20230612.114412-srg.jar`). Interaction order: `Player.m_36157_` (`interactOn`) in `forge-1.20.1-47.4.29-client.jar` — spectator check, `ForgeHooks.onInteractEntity`, then `entity.interact` (`Mob.m_6096_` → `m_6071_` `mobInteract`); only a `PASS` reaches `ItemStack.interactLivingEntity`, and that branch requires `entity instanceof LivingEntity`. `Mob.m_6071_` returns `PASS`. Villager: `Villager.mobInteract` opens the trade screen unless the player is crouching (`isSecondaryUseActive()`) or the held item is `Items.VILLAGER_SPAWN_EGG` (`Items.f_42601_`), then falls to `Mob.m_6071_`; `WanderingTrader.mobInteract` checks the same item but not crouching; `mob_grinding_utils` `EntityInteractionEvent.clickOnEntity` gives a `WanderingTrader` target its own `itemStack.interactLivingEntity` call. Saddled mount: `Pig.mobInteract`, `Strider.mobInteract` (`isSaddled` and `!isSecondaryUseActive()` → `startRiding`). No egg: vanilla `Items` / `en_us.json` have no Giant or Illusioner spawn egg (`entity.minecraft.giant`, `entity.minecraft.illusioner` are the entity names). Tag: `data/mob_grinding_utils/tags/entity_types/no_swab.json` in `mob_grinding_utils-1.20.1-1.1.0.jar` (`minecraft:wither`, `minecraft:ender_dragon`); the pack adds no `no_swab.json` (`kubejs/data/mob_grinding_utils/tags/entity_types/` holds only `no_spawn.json` and `no_dreadful_spawn.json`). Naga: `twilightforest-1.20.1-4.3.2508-universal.jar` `TFEntities` (Forge spawn eggs), `twilight-forest-reviving-ancient-buildings-1.20.1-forge-5.0.jar` `CourtEvents.nagaDefeated` / `CourtProgress` / `NicheBlockEntity`.

## Mobs with no spawn egg item

This is the full list for 0.0.53.3: real, registered mobs (`LivingEntity`) that have **no spawn egg item**. The Mob Swab and GM Chicken Feed succeed, the 20-tick fuse runs, and the chicken drops only **4 feathers**; Apotheosis Capturing also drops nothing because it uses the same `ForgeSpawnEggItem.fromEntityType` lookup. Unless a mob is noted otherwise below, there is no egg item, no JEI entry and no craft for one.

| Mod | Mob (entity id) | Detail |
|---|---|---|
| **Minecraft** (vanilla) | **Giant** (`minecraft:giant`), **Illusioner** (`minecraft:illusioner`) | The only vanilla living mobs with no spawn egg item. (`minecraft:wither` and `minecraft:ender_dragon` do have vanilla eggs; only the swab refuses them — see `no_swab` above.) |
| **Allthemodium** | **Piglich** (`allthemodium:piglich`) | Allthemodium's only registered entity; no spawn egg item. Capture a live one with a Mob Imprisonment Tool or Soul Vial (see above). |
| **Bosses of Mass Destruction** | **Night Lich** (`bosses_of_mass_destruction:lich`), **Obsidilith** (`bosses_of_mass_destruction:obsidilith`), **Nether Gauntlet** (`bosses_of_mass_destruction:gauntlet`), **Void Blossom** (`bosses_of_mass_destruction:void_blossom`) | The mod registers **no spawn egg items at all**: zero `*_spawn_egg` models and no `ForgeSpawnEggItem` use. |
| **Botania** | **Guardian of Gaia** (`botania:doppleganger`), **Pink Wither** (`botania:pink_wither`), **Pixie** (`botania:pixie`) | Botania's three living mob types; Botania registers **no spawn egg items at all**. |
| **L_Ender's Cataclysm** | **Drowned Host** (`cataclysm:drowned_host`) | The one Cataclysm mob without an egg: the jar has 40 `*_spawn_egg` item models for its other mobs and none for Drowned Host. |
| **Draconic Evolution** | **Chaos Guardian** (`draconicevolution:draconic_guardian`), **Guardian Wither** (`draconicevolution:guardian_wither`) | The mod registers **no spawn egg items at all**. |
| **Mutant Monsters** | **Endersoul Clone** (`mutantmonsters:endersoul_clone`) | Summoned clone (extends `Monster`); the other Mutant Monsters mobs have spawn eggs (`mutant_creeper`, `mutant_enderman`, `mutant_skeleton`, `mutant_snow_golem`, `mutant_zombie`, `creeper_minion`, `spider_pig`). |
| **NuclearCraft** | **Boss of the Wasteland** (`nuclearcraft:feral_ghoul_boss`), **Thermal Anomaly** (`nuclearcraft:burning_anomaly`), **Electrical Anomaly** (`nuclearcraft:electric_anomaly`), **Gravitational Anomaly** (`nuclearcraft:gravitational_anomaly`), **Psi Anomaly** (`nuclearcraft:psycho_anomaly`), **Radioactive Anomaly** (`nuclearcraft:radioactive_anomaly`), **Spatial Anomaly** (`nuclearcraft:teleporting_anomaly`) | All extend `Mob`; NuclearCraft's only spawn egg item is `nuclearcraft:feral_ghoul_spawn_egg` (for the ordinary Feral Ghoul). |
| **Twilight Forest** | **Lich Minion** (`twilightforest:lich_minion`), **Loyal Zombie** (`twilightforest:loyal_zombie`), **Rising Zombie** (`twilightforest:rising_zombie`), **Upper Goblin Knight** (`twilightforest:upper_goblin_knight`), **Roving Cube** (`twilightforest:roving_cube`), **Plateau Boss** (`twilightforest:plateau_boss`) | Registered with no egg colours (`make(…, 0, 0)`), so `TFEntities.build` never registers a spawn egg item; the jar has 53 other `*_spawn_egg` models. |
| **Twilight Forest: Reviving Ancient Buildings** | **Minotaur Scholar** (`twilight_forest_reviving_ancient_buildings:minotaur_scholar`) | A villager-like `AbstractVillager` NPC; the addon's only spawn egg item is `end_cube_spawn_egg`. Crouch-right-click to swab it, as with a villager. |
| **Aether Dragon** (`aether_dragon`) | **Tamed Aether Dragon** (`aether_dragon:tamed_aetherdragon`) | Registered mob with no egg item; the mod's other 14 mob egg items cover its other mobs. (`aether_dragon:shalkbbbb` is registered as a projectile, not a mob.) |

Every other registered mob in the pack has a spawn egg item (or is in the exceptions table above — for example Cataclysm's other mobs, Void Lords, The Outer End, Bygone Nether, Mutant Monsters' mutants, Thunder Relics' Thunder King and Mythic Botany's Alfheim Pixie all have eggs).

### Living entities that are not ordinary mobs

These are `LivingEntity` types too, and none has a spawn egg item — but they are robots, drones, decoys or helpers rather than creatures you would normally swab. A swab may reach them (or their GUI may take the right-click first); either way, there is no egg to get.

| Entity id | Mod | What it is |
|---|---|---|
| `minecraft:armor_stand` | Minecraft | Armor Stand — a `LivingEntity` with no spawn egg item |
| `mekanism:robit` | Mekanism | Robit (`EntityRobit extends PathfinderMob`); obtained as the `mekanism:robit` item |
| `pneumaticcraft:drone`, `pneumaticcraft:collector_drone`, `pneumaticcraft:guard_drone`, `pneumaticcraft:harvesting_drone`, `pneumaticcraft:logistics_drone`, `pneumaticcraft:amadrone`, `pneumaticcraft:programmable_controller` | PneumaticCraft: Repressurized | The drone entities extend `PathfinderMob`; deployed from their items; no spawn egg items |
| `justdirethings:decoy_entity` | Just Dire Things | Decoy Entity (`extends LivingEntity`); no spawn egg item |
| `endlessbiomes:falling_frisbee`, `endlessbiomes:block_ticker` | Endless Biomes | Registered as `PathfinderMob` / `Monster` classes but have no spawn egg items; the mod's 6 real mobs (`shiftling`, `perished_shiftling`, `anklor`, `radon_sentinel`, `riftite_sentinel`, `resistive_sentinel`) all have eggs |

> [!info] Sourced
> Found by scanning every `.class` in `mods/*.jar` and the vanilla `client-1.20.1-20230612.114412-srg.jar` for ancestry ending at `net/minecraft/world/entity/LivingEntity`, then checking each entity's registration and its jar's `*_spawn_egg` item models and `ForgeSpawnEggItem` references (23 Dec 2026). Key evidence:
>
> - **BOMD** `BOMD-Forge-1.20.1-1.1.2.jar` — `com/cerbon/bosses_of_mass_destruction/entity/BMDEntities.class` registers `lich`, `obsidilith`, `gauntlet`, `void_blossom`; all four extend `BaseEntity extends PathfinderMob`; 0 `*_spawn_egg` models, 0 `ForgeSpawnEggItem` references.
> - **Botania** `Botania-1.20.1-456-FORGE.jar` — `vazkii/botania/common/entity/BotaniaEntities.class` (`PIXIE` → `PixieEntity extends FlyingMob`, `DOPPLEGANGER` → `GaiaGuardianEntity extends Mob`, `PINK_WITHER` → `PinkWitherEntity extends WitherBoss`); 0 `*_spawn_egg` models, 0 `ForgeSpawnEggItem` references.
> - **Cataclysm** `L_Enders_Cataclysm-3.31.jar` — `com/github/L_Ender/cataclysm/init/ModEntities.class` registers `drowned_host` (`Drowned_Host_Entity extends Zombie`); the jar has 40 `*_spawn_egg` item models and none is `drowned_host_spawn_egg`.
> - **Draconic Evolution** `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar` — `com/brandon3055/draconicevolution/init/DEContent.class` registers `ENTITY_DRACONIC_GUARDIAN` (`DraconicGuardianEntity extends Mob`) and `ENTITY_GUARDIAN_WITHER` (`GuardianWither extends WitherBoss`); 0 `*_spawn_egg` models, 0 `ForgeSpawnEggItem` references.
> - **Mutant Monsters** `MutantMonsters-v8.0.8-1.20.1-Forge.jar` — `fuzs/mutantmonsters/init/ModRegistry.class` registers `ENDERSOUL_CLONE_ENTITY_TYPE` (`EndersoulClone extends Monster`) and 7 spawn egg items (no egg for the clone); `fuzs/mutantmonsters/world/entity/EndersoulClone.class`.
> - **NuclearCraft** `NuclearCraft-1.20.1-1.2.40.jar` — `igentuman/nc/setup/registration/Entities.class` registers `feral_ghoul_boss` (`EntityWastelandBoss extends EntityFeralGhoul extends Zombie`) and the six `*_anomaly` types (`AnomalyEntity extends Mob`); the jar's only spawn egg model is `feral_ghoul_spawn_egg.json`.
> - **Twilight Forest** `twilightforest-1.20.1-4.3.2508-universal.jar` — `twilightforest/init/TFEntities.class`: `build(ResourceLocation, EntityType$Builder, boolean, int, int)` registers a spawn-egg item only when both colour ints are non-zero; `lich_minion`, `loyal_zombie`, `rising_zombie`, `upper_goblin_knight`, `roving_cube` and `plateau_boss` are built with `(0, 0)` colours; `TFEntityNames` resolves those six ids; the jar has 53 `*_spawn_egg` models and none for these six.
> - **Twilight Forest: Reviving Ancient Buildings** `twilight-forest-reviving-ancient-buildings-1.20.1-forge-5.0.jar` — `ScholarContent` registers `minotaur_scholar` (`MinotaurScholar extends AbstractVillager`); `EndCubeContent` registers `end_cube` and the technical field entities; only `end_cube_spawn_egg.json` exists.
> - **Aether Dragon** `aether_dragon-1.4.3.jar` — `com/aetherdragon/registry/ModEntities.class` registers `TAMED_DRAGON` as `tamed_aetherdragon` (`TamedAetherDragonEntity extends PathfinderMob`); `shalkbbbb` is registered via `registerProjectile`, not `registerMob`; no `tamed_aetherdragon_spawn_egg` model or lang key.
> - **Vanilla** `client-1.20.1-20230612.114412-srg.jar` — `net/minecraft/world/item/Items.class` has no `giant_spawn_egg` or `illusioner_spawn_egg`, and does have `wither_spawn_egg` and `ender_dragon_spawn_egg`.
> - **Technical living entities** — `Forge-justdirethings-1.2.1.jar` `DecoyEntity extends LivingEntity`; `Mekanism-1.20.1-10.4.16.80.jar` `EntityRobit extends PathfinderMob`, `ItemRobit`, `MekanismItems.ROBIT`; `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar` `ModEntityTypes` / `AbstractDroneEntity extends PathfinderMob` and the drone subclasses; `EndlessBiomes 1.6.1 - 1.20.1.jar` `EndlessbiomesModEntities` (`falling_frisbee` → `FallingFrisbeeEntity extends PathfinderMob`, `block_ticker` → `BlockTickerEntity extends Monster`) and only 6 spawn egg items in `EndlessbiomesModItems`.
> - **Swab/feed behaviour for the no-egg mobs**: `mob_grinding_utils-1.20.1-1.1.0.jar` `ChickenFuseEvent.getSpawnEgg` returns `ItemStack.EMPTY` when `ForgeSpawnEggItem.fromEntityType` is null, and its fuse lambda drops the egg only when the stack is non-empty. No jar in 0.0.53.3 `mods/` adds entries to `mob_grinding_utils:no_swab` beyond `minecraft:wither` and `minecraft:ender_dragon`.
>
> Not tested in a running world: this is a static scan of the 0.0.53.3 jars, not a swabbing test of each mob.

## Where to get liquid XP

GM Chicken Feed accepts **any bucket** holding at least **1,000 mB** of a fluid in the `forge:experience` tag. The recipe's fluid ingredient is declared with `advanced: false`, which in Mob Grinding Utils means the item must be a `BucketItem`: a canister or a pipe of fluid will not craft it. In 0.0.53.3 the pack's jars put these bucketable fluids in that tag:

| Fluid | Bucket item |
|---|---|
| Fluid XP (Mob Grinding Utils) | `mob_grinding_utils:fluid_xp_bucket` — the quest's requested item |
| Liquid Experience (Cyclic) | `cyclic:xpjuice_bucket` ("Experience Bucket") |
| XP Juice (Ender IO) | `enderio:xp_juice_bucket` |
| XP Fluid (Just Dire Things) | `justdirethings:xp_fluid_bucket` |
| Essence (Industrial Foregoing) | `industrialforegoing:essence_bucket` |
| Memory Essence (PneumaticCraft) | `pneumaticcraft:memory_essence_bucket` |
| Experience (Sophisticated Core) | `sophisticatedcore:xp_bucket` ("Bucket of Experience") |

The quickest ways to fill one, roughly easiest first:

1. **XP Drain Singularity Tank — the player-XP route.** Craft one from **1 iron bars + 2 ender eyes + 1 hopper + 1 Singularity Tank** (the tank itself is 4 iron ingots + 5 glass). Place it and stand on top: every tick it converts **1 XP point** into **20 mB** of `mob_grinding_utils:fluid_xp`. The tank holds **32,000 mB (32 buckets)**, so **50 XP points = 1,000 mB = one bucket** (about the XP in levels 4–5 — **My inference**). Right-click the tank with a bucket to fill it; an empty hand prints the stored fluid and amount.
2. **Absorption Hopper under a kill point — the farm route.** The hopper collects XP orbs in **7×7×7** and turns each orb's XP value into **20 mB** of Fluid XP in a **16,000 mB** tank; set a side to output fluid into a tank. A Mob Masher makes real player-kill XP orbs, so this turns a spawner farm into buckets without a player standing on anything.
3. **Cyclic Experience Pylon.** Collects nearby XP orbs and drains players who crouch on it, storing **Liquid Experience** (`cyclic:xpjuice`) at **20 mB per XP**; pump it out. Recipe: 2 vines, 1 hopper, 2 lime dye, 1 Cyclic amber gem, 1 Cyclic fireball, 2 nether bricks.
4. **Just Dire Things Experience Holder.** The GUI transfers player levels (+/−; Shift = 10, Ctrl = all), the **Collect Experience** button absorbs nearby orbs, and the block converts stored XP to **XP Fluid** at **20 mB per point**; bucket, Fluid Canister or pipe it out.
5. **Thermal Crucible (pack recipe).** The pack adds `thermal:solidified_experience_to_xp`: **1 Actually Additions Solidified Experience → 50 mB `mob_grinding_utils:fluid_xp`**. Solidified Experience comes from Actually Additions' **Experience Solidifier** (using player XP, or absorbing orbs when one is placed in it) and occasional mob drops; at 50 mB per item that is **20 items per bucket** (**My inference**) — a slow fallback, not the quick route.

The reverse direction is the **XP Tap** (Mob Grinding Utils): attach it to the side of a tank of Fluid XP, right-click to switch it on, and it turns the fluid back into XP orbs. The **XP Solidifier** turns Fluid XP + a mould into XP Jelly Babies (the Entity Spawner's fuel).

> [!info] Sourced
> Mob Grinding Utils: [`TileEntitySinkTank.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/tile/TileEntitySinkTank.java) (20 mB / 1 XP per tick, box above tank), [`TileEntityTank.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/tile/TileEntityTank.java) (32,000 mB), [`TileEntityAbsorptionHopper.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/tile/TileEntityAbsorptionHopper.java) (16,000 mB, `xpAmount * 20`), [`FluidIngredient.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/recipe/FluidIngredient.java) (`advanced: false` → `BucketItem`, ≥ 1,000 mB), and the jar's `recipe_tank.json`, `recipe_tank_sink.json`, `gm_chicken_feed.json`. Pack recipe and tags: `kubejs/server_scripts/mods_recipes/thermal/add.js` (`thermal:solidified_experience_to_xp`) and `kubejs/server_scripts/tags.js`; `forge:experience` tag files in the 0.0.53.3 jars (`mob_grinding_utils`, `cyclic`, `enderio`, `justdirethings`, `industrial_foregoing`, `pneumaticcraft`, `sophisticatedcore`, `cofh_core`). Cyclic pylon: `TileExpPylon.class` constants (`FLUID_PER_EXP = 20`) and `data/cyclic/recipes/experience_pylon.json`. Just Dire Things: `mach_experienceholder.json` in the 1.2.1 jar. Ender IO XP Juice and Industrial Foregoing Essence: local 0.0.53.3 jars and [ForgeBase — Industrial Foregoing](https://forgebase.johnhalls.com/projectinfinity/mods/industrial-foregoing). Actually Additions' Experience Solidifier text: `assets/actuallyadditions/lang/en_us.json` in `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar`. Not tested in a running world.

## Sources

| Source | Supports |
|---|---|
| [Project Infinity 0.1 0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) | Quest 63 (`config/ftbquests/quests/chapters/mob_grinding.snbt`, `kubejs/assets/ftbquestlocalizer/lang/en_us.json`); `kubejs/data/mob_grinding_utils/tags/entity_types/{no_spawn,no_dreadful_spawn}.json`; `kubejs/server_scripts/tags.js`; `kubejs/server_scripts/mods_recipes/thermal/add.js`; `config/apotheosis/{apotheosis,spawner}.cfg` |
| Local 0.0.53.3 instance jars | `mob_grinding_utils-1.20.1-1.1.0.jar`, `Apotheosis-1.20.1-7.4.8.jar`, `twilightforest-1.20.1-4.3.2508-universal.jar`, `twilight-forest-reviving-ancient-buildings-1.20.1-forge-5.0.jar`; liquid-XP jars `Cyclic-1.20.1-1.13.7.jar`, `Forge-justdirethings-1.2.1.jar`, `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar`, `sophisticatedcore-1.20.1-1.5.47.2523.jar`, `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar`, `cofh_core-1.20.1-11.0.2.56.jar`, `EnderIO-1.20.1-6.2.18-beta-all.jar`, `industrial-foregoing-1.20.1-3.5.28.jar` |
| [Apotheosis source, branch `1.20`](https://github.com/Shadows-of-Fire/Apotheosis/tree/1.20) | `CapturingEnchant.java`; `capturing.json` |
| [Mob Grinding Utils source, branch `MC1.20.1-forge`](https://github.com/vadis365/Mob-Grinding-Utils/tree/MC1.20.1-forge) | `ItemMobSwab.java`, `ChickenFuseEvent.java`, `FluidIngredient.java`, `TileEntitySinkTank.java`, `TileEntityTank.java`, `TileEntityAbsorptionHopper.java` |
| Forge 47.4.29 (`forge-1.20.1-47.4.29-client.jar` / `-universal.jar`, local Prism libraries) | `Player.m_36157_` (`interactOn`), `Mob.m_6096_` / `m_6071_`, `ForgeSpawnEggItem` (`fromEntityType`, `TYPE_MAP`, `CommonHandler.onCommonSetup`), `Villager` / `WanderingTrader` / `Pig` / `Strider` `mobInteract` |
| Minecraft 1.20.1 client jars (`client-1.20.1-20230612.114412-srg.jar` / `-extra.jar`, local Prism libraries) | `SpawnEggItem` (`BY_ID`, `byId`), `Items` spawn-egg items (none for Giant or Illusioner), `Villager` / `WanderingTrader` / `AbstractHorse` / `Pig` / `Strider` `mobInteract`, `en_us.json` entity names |
| [ForgeBase — Apotheosis](https://forgebase.johnhalls.com/projectinfinity/mods/apotheosis) · [Mob Grinding Utils](https://forgebase.johnhalls.com/projectinfinity/mods/mob-grinding-utils) | Mod versions, recipes, and the pack recipe dump quoted above |

Specific files read for this note are listed in [[Sources#Spawn eggs]].

## Related

- [[Mob spawners]] — the spawners and farms the egg feeds, including Apotheosis spawner retyping
- [[Bosses]] — the Naga and the other Twilight Forest bosses a swab can bring back
- [[Bestiary]] — the monster index; [[NPCs]] — the non-hostile NPC index; individual mob pages start there
- [[Experience farms]] — where the XP for the feed comes from
- [[Ether Gas]] — the Piglich's blue-lens route needs a live Piglich, since there is no spawn egg
- [[Sources]] — every source used in the vault

Back to [[Bestiary]] · [[Home]] · [[Sources]]
