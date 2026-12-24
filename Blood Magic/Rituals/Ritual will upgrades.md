---
type: reference
title: Ritual will upgrades
summary: "The five Demon Will types and what each makes a ritual do differently."
keywords:
  - will
  - raw
  - steadfast
  - corrosive
  - destructive
  - vengeful
  - ritual
  - upgrades
mod: Blood Magic
mod_version: 3.3.8-50
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/blood-magic
  - rituals
---
6
# Ritual will upgrades

> [!abstract] In one line
> The five Demon Will types and what each makes a ritual do differently.

Blood Magic has **five** Demon Will types, and many rituals behave differently depending on which ones they are allowed to consume.

| Will | Code name | Theme |
|---|---|---|
| **Raw** | `DEFAULT` | speed, cheaper operation, utility |
| **Steadfast** | `STEADFAST` | protection and gentleness — Silk Touch, no fall damage, keep mobs alive |
| **Corrosive** | `CORROSIVE` | decay — cutting fluid, leaching life, disabling gravity |
| **Destructive** | `DESTRUCTIVE` | force — Fortune, explosions, heavier gravity |
| **Vengeful** | `VENGEFUL` | punishment — Levitation, Fire Fuse, harsher self-sacrifice |

> [!info] Sourced
> The five types are the complete `EnumDemonWillType` enum on the 1.20.1 branch: `DEFAULT`, `CORROSIVE`, `DESTRUCTIVE`, `VENGEFUL`, `STEADFAST`. Rituals read Will from the aura around the Master Ritual Stone, and the Ritual Tinkerer's **Set Will Consumed** mode decides which types a ritual may use. Effect text below is the mod's English lang (`ritual.bloodmagic.*`).

## On this page

- [[#Raw Will]]
- [[#Steadfast Will]]
- [[#Corrosive Will]]
- [[#Destructive Will]]
- [[#Vengeful Will]]
- [[#Mixing them]]
- [[#Related]]

## Raw Will

- **Ritual of the Shepherd** — the ritual runs faster, scaled by the Raw Will in the aura.
- **Ritual of the Crusher** — runs faster.
- **Ritual of the Green Grove** — speeds up every ritual operation.
- **Ritual of the Feathered Knife** — runs faster.
- **Ritual of the Geode's Bounty** — harvested items go into a chest instead of dropping in the world.
- **Serenade of the Nether** — lowers the LP cost of placing lava and allows lava to go straight into a tank.
- **Ritual of the Full Spring** — lets the ritual fill a fluid tank directly (the tank range only works with Raw Will).
- **The Sinner's Burden** — the ritual affects players.
- **Ritual of Speed** — launch velocity scales with total Will.
- **Yawning of the Void** — runs faster.

## Steadfast Will

- **Ritual of the Shepherd** — auto-breeds adults in range using breeding items from the connected chest.
- **Ritual of the Crusher** — all broken blocks are picked up with **Silk Touch**; overrides Fortune.
- **Rhythm of the Beating Anvil** — crafts with a linked **Hellfire Forge** instead.
- **Ritual of the Feathered Knife** — raises the minimum health for sacrificing from 30% to **70%**.
- **Ritual of the Geode's Bounty** — **Silk Touch** on broken blocks.
- **Ritual of the Green Grove** — replants seeds and rehydrates blocks to farmland.
- **The Sinner's Burden** — affects bosses, except those immune to motion changes or potions (Wither and Ender Dragon are still affected).
- **Serenade of the Nether** — applies **Fire Resistance** to players in range.
- **Ritual of Speed** — applies **Soft Fall**, so transported entities take no fall damage.
- **Yawning of the Void** — non-destroyed blocks are placed in a separate region; with no filter, everything is moved.

## Corrosive Will

- **Ritual of the Shepherd** — unimplemented.
- **Rhythm of the Beating Anvil** — crafts with a linked **Alchemy Table** instead.
- **Ritual of the Crusher** — processes every broken block with **cutting fluid**; overrides Silk Touch.
- **Ritual of the Feathered Knife** — uses your current **Incense Bonus** to raise the yield.
- **Ritual of the Geode's Bounty** — accelerates nearby budding blocks.
- **Ritual of the Green Grove** — nearby plants attack entities and leech their life to grow.
- **The Sinner's Burden** — disables gravity.
- **Serenade of the Nether** — damages fire-immune entities in its fire-damage range, scaled by Corrosive Will.
- **Ritual of Regeneration** — steals health from non-players and heals players directly.
- **Ritual of Speed** — further increases horizontal velocity.
- **Yawning of the Void** — destroys only blocks matching the chest filter; everything else survives.

## Destructive Will

- **Ritual of the Shepherd** — adults that have not bred recently run at mobs and explode.
- **Ritual of the Crusher** — **Fortune III** on every broken block.
- **Ritual of the Feathered Knife** — increases yield based on total Destructive Will.
- **Ritual of the Geode's Bounty** — **Fortune III** on broken blocks.
- **Ritual of the Green Grove** — increases the ritual's maximum growth range.
- **The Sinner's Burden** — applies **Heavy Heart**.
- **Serenade of the Nether** — increases the lava placement range.
- **Ritual of Speed** — stops child mobs from being transported; players are stopped too if paired with Vengeful.

## Vengeful Will

- **Ritual of the Shepherd** — shortens the time before adults can breed again.
- **Ritual of the Crusher** — compresses the output inventory (one compression per operation).
- **Ritual of the Feathered Knife** — lowers the sacrifice threshold to **10%** health; Steadfast overrides this for the owner.
- **Ritual of the Geode's Bounty** — drains the life of entities in its range to accelerate budding blocks.
- **Ritual of the Green Grove** — increases the chance a growth tick succeeds.
- **The Sinner's Burden** — applies **Levitation**.
- **Serenade of the Nether** — applies **Fire Fuse** to entities in range.
- **Ritual of Speed** — stops adult mobs from being transported; players are stopped too if paired with Destructive.

## Mixing them

A ritual can be configured for more than one type; the effects stack where they do not conflict. The obvious pairings in this pack:

- **Crusher + Steadfast** for ore silk-touching, **+ Destructive** for raw yield.
- **Well of Suffering** has no Will variants — its job is fixed.
- **Shepherd + Steadfast** is the only combination that breeds animals for you, which makes it the one to use with a chest of wheat.

> [!note] My inference
> The pairing advice is mine; the individual effects are the mod's own text.

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/BloodMagic-1.18-1.20.1-3.3.8-50.jar` is the 3.3.8-50 build with the 32 ritual classes; the only will settings in `config/bloodmagic-common.toml` are the Geode Ritual minimums.

## Related

- [[Rituals]] — the full ritual list
- [[Building and activating rituals]] — selecting, building and running a ritual
- [[Demon Will crystals]] — where the crystals come from
- [[Blood Magic]]

Back to [[Blood Magic]] · [[Home]].
