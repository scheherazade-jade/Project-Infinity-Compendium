---
type: reference
title: Soul network
summary: "Soul Network (LP network): per-player LP pool created by binding a Blood Orb, distinct from the altar's Life Essence reserve — capacity, tiers, how to charge it and how items draw from it."
keywords:
  - soul network
  - lp network
  - lp
  - life essence reserve
  - blood orb
  - capacity
  - binding
  - living armour
  - network
mod: Blood Magic
mod_version: 3.3.8-50
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/blood-magic
  - soul-network
---

# Soul network

> [!abstract] In one line
> Soul Network (LP network): per-player LP pool created by binding a Blood Orb, distinct from the altar's Life Essence reserve — capacity, tiers, how to charge it and how items draw from it.

The **Soul Network** is not a block. It is a pool of **LP** stored per player in the world save, and the thing that connects every bound Blood Magic item to that pool: sigils, rituals, the Alchemy Table, Living Armour. You do not build it — you **create it by binding a Blood Orb**, then fill it.

```
health / mobs ──▶ Blood Altar (LP tank) ──▶ Blood Orb (bound to you) ──▶ Soul Network
                                                                          │
                                    ┌─────────────────────────────────────┤
                                    ▼                                     ▼
                              rituals, sigils                    Alchemy Table, Living Armour
```

## On this page

- [[#LP network vs Life Essence reserve]]
- [[#Charging the network]]
- [[#What you need]]
- [[#Setting it up]]
- [[#The altar fills orbs; it does not drain them]]
- [[#The five orbs]]
- [[#Upgrading]]
- [[#Higher orbs in place of lower ones]]
- [[#Spending from it]]
- [[#Checking the balance]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## LP network vs Life Essence reserve

The Soul Network is the **LP network**. It is not the **Life Essence reserve** — the tank of Life Essence fluid in a Blood Altar. Both are counted in LP (the fluid at **1 mB = 1 LP**) and the Divination Sigil calls both "Essence", but they are separate stores:

| | **LP network (Soul Network)** | **Life Essence reserve** |
|---|---|---|
| What it is | Per-player LP pool saved with the player | Life Essence fluid in a Blood Altar's tank, or in a tank / ME storage it is piped to |
| Created by | Binding a **Blood Orb** to yourself | A **Blood Altar** (10,000 LP base tank; Capacity and Augmented Capacity runes enlarge it) |
| Capacity | The orb's capacity: 5,000–10,000,000 LP | The altar's tank capacity (10,000 LP base) |
| Spent by | Sigils, rituals, Alchemy Table (orb in side slot), Living Armour, Activation Crystals | Blood Altar crafting and machine recipes that use Life Essence fluid |
| Read with | Divination or Seer's Sigil aimed at air or a plain block (`Current Essence: N LP`); `/bloodmagic network <player> query` | Divination or Seer's Sigil aimed at the Blood Altar (`Current Essence` / `Current Capacity`) |
| Charged by | A bound Blood Orb in an altar's orb slot, or a bound orb right-click | Self-sacrifice, mob sacrifice, Well of Suffering, Feathered Knife, Sanguine Neural Networks, piped Life Essence fluid |

The link runs **one way only**: an altar with a bound orb in its orb slot drains its reserve into your network. The network never refills an altar. The full comparison is on [[Blood Magic#The LP network and the Life Essence reserve]].

## Charging the network

There are **two** ways to put LP into the Soul Network, and both need a **Blood Orb bound to you**:

| Method | What it does | Needs |
|---|---|---|
| **Bound orb in a Blood Altar's orb slot** | The altar drains LP from its Life Essence reserve into your network at the orb's fill rate (**2–50 LP/tick**), up to the orb's capacity (**5,000–10,000,000 LP**). Speed Runes add +20% fill rate per level; Runes of the Orb add +2% to the capacity the altar fills to per level while the orb is in that altar. | A Blood Altar with Life Essence in its tank and the bound orb in its item slot |
| **Right-click a bound orb in the air** | Adds **200 LP** to the network and costs **one heart** (2 damage). No altar, no rune bonus, and no 10% health floor — it can kill you. | A bound Blood Orb in your hand |

Nothing else charges the network. Every sacrifice, ritual, machine or pipe on [[Generating blood]] fills the **Life Essence reserve** first; the altar→orb step is what turns it into network LP. The orb statistics are [[#The five orbs]] below, and the step-by-step setup is [[#Setting it up]].

## What you need

| Piece | How to make it |
|---|---|
| **Blood Altar** | 4 stone, 1 furnace, 3 gold ingots |
| **Sacrificial Knife** | 5 glass, 1 gold ingot, 1 iron ingot |
| **Weak Blood Orb** | 1 diamond + 2,000 LP in a Tier 1 altar |

The altar has to be within **2 blocks horizontally and 2 below / 1 above** you when you use the knife — `getAltar` scans a 5×4×5 box around the player.

> [!info] Sourced
> The recipes are the mod's own generated recipes: [`blood_altar.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/blood_altar.json), [`sacrificial_dagger.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/sacrificial_dagger.json), and [`altar/weakbloodorb.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/altar/weakbloodorb.json). The knife's search box is [`PlayerSacrificeHelper.getAltar`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/util/helper/PlayerSacrificeHelper.java).

## Setting it up

1. **Place the altar** and stand next to it.
2. **Fill the altar.** Right-click with the **Sacrificial Knife**: **200 LP for one heart** (100 LP per HP). Once you have an Incense Altar and incense, the knife turns **ceremonial** — then holding and releasing drains you to **10% of max health** and pays 100 LP per HP, which is **1,800 LP** at full health. Runes of Self Sacrifice add 10% each. Do this against a safe spot; the ceremonial mode leaves you on 2 HP. The two modes are compared on [[Generating blood]].
3. **Insert a diamond** into the altar (right-click the altar with it) and wait. The altar consumes **2,000 LP** and produces the **Weak Blood Orb**.
4. **Bind the orb.** Right-click in the air with it. This is the moment the Soul Network is created: the orb takes your name, and the network exists from then on even if the orb is lost. The same click adds **200 LP** but costs **1 heart**.
5. **Fill the network.** Put the orb back into the altar and let it drain the altar's LP. A Weak orb absorbs **2 LP per tick**, up to its **5,000** capacity, so 5,000 LP takes about **2 minutes**. Speed Runes raise the rate by 20% per level. Alternatively, right-click the orb repeatedly for 200 LP a heart.

The altar starts with a **10,000 LP** tank; Runes of Capacity raise it. You do not need 10,000 stored to make the orb, only enough LP flowing through while it crafts.

From **Tier 2**, the **Dagger of Sacrifice** is the better filler: it kills a mob standing within 2 blocks of the altar and pays that mob's value — 100 LP per HP for villagers, cows, chickens, horses, sheep, wolves, ocelots, pigs and rabbits; 25 for anything unlisted; 0 for the target dummy. The full table is on [[Blood Magic]].

## The altar fills orbs; it does not drain them

The orb slot is a **one-way exit** from the altar to the network. With a bound orb in the altar, the altar takes LP from its own tank, adds it to the orb's Soul Network, and subtracts the same amount from the tank:

```java
int drain = NetworkHelper.getSoulNetwork(binding).add(liquidDrained, capacity);
fluid.setAmount(fluid.getAmount() - drain);
```

There is no reverse path. The altar cannot pull LP out of the network, and an orb cannot refill the altar. To fill the altar, sacrifice at it, let a Well of Suffering feed it, or pipe Life Essence into it.

The block that **spends** the network through an orb is the **Alchemy Table**: `TileAlchemyTable.consumeLp` calls `NetworkHelper.syphonFromContainer(orbStack, ...)`. Sigils and rituals spend the network directly, not through an altar.

> [!info] Sourced
> [`BloodAltar.java` L417-L433](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L417-L433) — the orb branch calls `NetworkHelper.getSoulNetwork(binding).add(...)` and subtracts `drain` from the altar's fluid. The only other network read is the comparator at L790-L808. [`TileAlchemyTable.java` L603-L619](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemyTable.java#L603-L619) — `consumeLp` calls `NetworkHelper.syphonFromContainer`. The altar's internal Life Essence tank is described in the [Blood Altar guide](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_altar.json).

## The five orbs

Each orb is crafted at the altar from one item plus LP, and each needs the matching altar tier:

| Orb | Tier | Capacity | Fill rate | Altar | Input | LP syphon |
|---|---|---|---|---|---|---|
| **Weak Blood Orb** | 1 | 5,000 | 2/tick | Tier 1 | Diamond | 2,000 |
| **Apprentice Blood Orb** | 2 | 25,000 | 5/tick | Tier 2 | Block of Redstone | 5,000 |
| **Magician's Blood Orb** | 3 | 150,000 | 15/tick | Tier 3 | Block of Gold | 25,000 |
| **Master Blood Orb** | 4 | 1,000,000 | 25/tick | Tier 4 | Weak Blood Shard | 40,000 |
| **Archmage's Blood Orb** | 5 | 10,000,000 | 50/tick | Tier 5 | Hellforged Block | 80,000 |

Filling from empty at the base rate:

| Orb | Time |
|---|---|
| Weak | ~2 min |
| Apprentice | ~4 min |
| Magician's | ~8 min |
| Master | ~33 min |
| Archmage's | ~2.8 h |

Speed Runes raise the fill rate by **20% per level** (additive, so ×(1 + 0.2 × Speed levels)); each time above is divided by that multiplier. **Runes of the Orb** are different: each adds **2%** to the capacity the altar fills the orb to. The full rune list — effects, stacking, recipes and which altar slots count — is on [[Runes]].

> [!info] Sourced
> Tier, capacity and fill rate are the registrations in [`BloodMagicItems.java` L57-L61](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BloodMagicItems.java#L57-L61). The recipes, `upgradeLevel` and syphon values are the five `altar/*bloodorb.json` files. The two multipliers are [`BloodAltar.java` L431-L432](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L431-L432) and [L483-L486](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L483-L486).

> [!warning] Correction — 2026-12-25
> This section previously said "Speed Runes cut all of that by 20% per level." Speed Runes raise the fill rate by 20% per level (additive), so fill time is divided by that multiplier, not cut by a flat 20% per level.

## Upgrading

Craft the next orb, then **right-click it once** (bind it if it is new), then fill it. The old orb is not consumed and the LP already in the network stays where it is — a bigger orb only raises the **cap for future filling**.

Altar tiers and their rune counts are the mod's own: Tier 2 needs **8** Blank Runes, Tier 3 **28** total, Tier 4 **56**, Tier 5 **108**. The Master orb also needs a **Weak Blood Shard** (Sanguine Reverter, from [[Tau Fruit|Saturated Tau]]), and the Archmage orb needs a **Hellforged Block** from the Demon Realm.

Two capacity multipliers matter when you are filling:

- **Runes of the Orb** — +2% capacity each, so 5 runes on a Magician's orb take it from 150,000 to 165,000.
- **Runes of Speed** — +20% fill rate each, not capacity.

## Higher orbs in place of lower ones

Every orb requirement in the mod is a **minimum**, not an exact tier. `IngredientBloodOrb` resolves to "that tier and above" (`getOrbsDownToTier`), and the Alchemy Table compares the inserted orb's tier against the recipe's `minimumTier`. So:

| Requirement | Weak (1) | Apprentice (2) | Magician's (3) | Master (4) | Archmage's (5) |
|---|---|---|---|---|---|
| Alchemy Table recipe tier 1 | yes | yes | yes | yes | yes |
| ARC block (`orb_tier 3`) | no | no | yes | yes | yes |
| Ritual Tinkerer (`orb_tier 4`) | no | no | no | yes | yes |
| Path: obsidian (`orb_tier 5`) | no | no | no | no | yes |

The rule is one-way: **a higher orb can stand in for a lower one, never the reverse.**

Two things make that cheap to use:

- In shaped recipes — the ARC block, the Blood Runes, the path blocks — the orb is a **crafting remainder**: it is returned to you, not consumed.
- In the **Alchemy Table**, the orb in the side slot is not consumed either; its tier only sets which recipes the table may run. A higher orb unlocks more, never fewer.

Capacity and fill rate belong to the orb, not to the network. A higher orb fills faster and to a higher cap, but the LP already sitting in the network is unaffected; swapping back to a lower orb only lowers how much *more* can be added.

> [!warning] My inference
> The network stores a "last orb tier", and right-clicking an orb can lower it if it is weaker than the previous one. Nothing in 3.3.8 reads that stored value to gate a recipe — the blocks read the orb in their own slot — so it is cosmetic. Treat the orb **item** as what matters.

## Spending from it

- **Sigils** draw LP per use. If the network cannot pay, some take the cost from your health instead (the Lava Sigil costs 5 hearts when short).
- **Rituals** check the network at activation and then syphon upkeep. If it runs dry, the ritual stops and gives you nausea.
- **The Alchemy Table** reads the orb in its side slot: that orb picks the network and the highest recipe tier the table may run.
- **Activation Crystals and every sigil** are bound items. A bound item always spends its owner's network, whoever is holding it. (Tartaric Gems are not part of this — they store Demon Will, not LP.)

> [!warning] Do not cash in your best orb
> The network's LP is not stored in the orb. Losing, storing or lending the orb does not lose the LP; a bound orb is just a key to the pool. What *does* matter is that the orb you use to fill sets the cap — a Weak orb cannot push the pool past 5,000.

## Checking the balance

| Method | What it shows |
|---|---|
| **Divination Sigil** — right-click while aiming at **air** (or any block that is not an altar) | Chat line: `Current Essence: N LP.` If the sigil is bound to someone else, `Peering into the soul of <name>.` comes first — see [[Divination sigil]] |
| **Seer's Sigil** — same | Same network chat line; its **HUD panel** adds the altar's tier, stored LP, capacity, crafting progress, LP/tick and charging-rune storage |
| **Command** (permission level 2) | `/bloodmagic network <player> query` → `<name> has N LP in their Soul Network` |
| **HUD** | Sneak + right-click a sigil opens the HUD editor; its element shows **altar** information while you look at an altar — not the network balance |

Two things that do **not** show it: the Blood Orb tooltip (only "Stores raw Life Essence" and the owner) and the Alchemy Table GUI (only a warning icon when the orb's network cannot pay).

**Aiming matters.** Aiming at a Blood Altar makes the sigil read the *altar's* LP, tier and capacity instead of the network. Aim at the sky or a plain block for the network figure, and do not sneak — sneak + right-click opens the HUD editor.

**Recipes:** the Divination Sigil is an Alchemy Array of **Redstone Dust** (base) + **Blank Slate** (catalyst). The Seer's Sigil is a second array: **Sight Reagent** (Alchemy Table — glowstone dust + 2 glass + 1 Divination Sigil, 500 LP, 200 ticks, needs a Weak Blood Orb; it consumes the sigil) as the base + **Reinforced Slate** as the catalyst.

> [!info] Sourced
> The readout is [`ItemSigilDivination.use`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/sigil/ItemSigilDivination.java): air/non-altar → `currentEssence`; altar → altar fields; sneak → HUD editor. The strings are `tooltip.bloodmagic.sigil.divination.currentEssence` and `.otherNetwork` in the lang file. The command is [`SoulNetworkCommand.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/command/sub/SoulNetworkCommand.java), registered as `/bloodmagic`. Recipes: [`array/divinationsigil.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/array/divinationsigil.json), [`array/seersigil.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/array/seersigil.json) and [`alchemytable/reagent_sight.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/reagent_sight.json).

## Pitfalls

> [!warning] Correction — 2026-12-12
> This page previously said the knife "is not a 1-heart tap" and treated the 10%-health drain as the only behaviour. Both modes exist. The **normal** right-click is **200 LP for one heart** (1.998 damage); the **ceremonial** knife — enabled by incense from an Incense Altar — drains to 10% of max and pays 100 LP per HP. The altar guide's "200 LP for one heart" is the normal mode. Full comparison: [[Generating blood#The Sacrificial Knife has two modes]].
- **Right-clicking a full orb still hurts you.** The orb adds 200 LP and then damages you whether or not there was room under the cap.
- **The orb's cost is flat damage, not a percentage of max health.** Each use adds 200 LP and takes **2 × 1.0 damage — one heart** — with the invulnerability timer reset before each hit. Armour and Resistance do not reduce it. Unlike the **ceremonial** knife, the orb has **no 10%-health floor**: at one heart or less it kills you (*"… sacrificed a bit too much LP"*). Creative players take no damage but the LP is still added.
- **An unbound orb will not fill from the altar.** Binding is the step that creates the network; the altar skips unbound orbs.
- **The orb slot is an output, not a fuel slot.** An orb in the altar fills from the altar; it never refills the altar from the network.
- **The altar must be close.** If no altar is in the 2-block box, the knife does nothing and you lose no health.
- **LP is per player.** Orbs bound to someone else fill and spend *their* network. On a shared server, a stolen bound orb is a stolen key — the guide says to guard it.
- **The pack's sacrifice values** are the mod's defaults: a Villager, cow, chicken, horse, sheep, wolf, ocelot, pig or rabbit gives **100 LP per HP** when killed with the Dagger of Sacrifice; anything unlisted gives **25**; the target dummy gives **0**.

## Sources

| Source | Supports |
|---|---|
| [Guide: Soul Network](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/soul_network.json) | Orb capacities, both filling routes, bound-item behaviour |
| [Guide: The Blood Altar](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_altar.json) | Altar recipe, knife, tiers and rune counts |
| [`SoulNetwork.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/core/data/SoulNetwork.java) · [`NetworkHelper.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/util/helper/NetworkHelper.java) | Per-player storage, add/syphon, damage on shortfall |
| [`ItemBloodOrb.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemBloodOrb.java) | 200 LP per right-click, 1 heart, capacity cap |
| [`PlayerSacrificeHelper.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/util/helper/PlayerSacrificeHelper.java) | Knife drains to 10%, 100 LP per HP, altar search radius |
| [`BloodAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java) | Orb absorption, fill rate, capacity and rune multipliers |
| [`TileAlchemyTable.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemyTable.java#L540-L612) | Orb in the side slot picks the network and recipe tier |
| Pack `config/bloodmagic-common.toml` | `sacrificialDaggerConversion = 100`, `defaultSacrificeValue = 25`, per-entity values |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `config/bloodmagic-common.toml` confirms `sacrificialDaggerConversion = 100`, `defaultSacrificeValue = 25` and the entity list (`villager;100`, `slime;15`, `enderman;10`, the nine 100-value animals and `dummmmmmy:target_dummy;0`).

## Related

- [[Blood Magic]] — the LP systems the network feeds
- [[Runes]] — the altar upgrades that change capacity, speed and LP gain
- [[Divination sigil]] — the readout tool in detail
- [[Rituals]] — what the network pays for
- [[Building and activating rituals]] — binding an Activation Crystal to the network
- [[Demon Will crystals]] — a separate resource: will, not LP

Back to [[Blood Magic]] · [[Home]].
