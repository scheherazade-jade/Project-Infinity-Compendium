---
type: guide
title: Well of Suffering
summary: "Well of Suffering ritual: 36 painted stones around a Master Ritual Stone, the damage zone and LP into a nearby Blood Altar."
keywords:
  - well of suffering
  - ritual
  - blood altar
  - mobs
  - lp
  - build
mod: Blood Magic
mod_version: 3.3.8-50
ritual: well_of_suffering
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/blood-magic
  - rituals
  - lp
---

# Well of Suffering

> [!abstract] In one line
> Well of Suffering ritual: 36 painted stones around a Master Ritual Stone, the damage zone and LP into a nearby Blood Altar.

**There is no altar shape for the Well of Suffering.** It is a **ritual**, not an altar: a **Master Ritual Stone** surrounded by **36 painted Ritual Stones**. The **Blood Altar is a separate block** placed nearby; the ritual damages mobs and puts the LP into that altar.

Two structures are involved, and only one of them is the Well:

| Structure | What it is | Role |
|---|---|---|
| **Blood Altar** | The normal altar multiblock, Tier III or better | **Receives** the LP; the ritual only finds it |
| **Well ritual** | Master Ritual Stone + 36 Ritual Stones | Damages mobs and calls the altar's sacrifice |

## On this page

- [[#What you need]]
- [[#The rune pattern]]
- [[#Building it]]
- [[#Running it]]
- [[#If it does not work]]
- [[#Related]]

## What you need

| Piece | Notes |
|---|---|
| **Blood Altar** | Tier III or better; within **5 blocks horizontally, 10 below / 10 above** of the Master Ritual Stone (an 11×21×11 box) |
| **Network with 40,000 LP** | The activation cost. A Weak orb's 5,000 cap cannot hold it; use at least a **Magician's orb** (150,000 cap) |
| **Master Ritual Stone** | 3 Ritual Stones + 3 obsidian in a checkerboard |
| **36 Ritual Stones** | For the pattern. Craft Ritual Stones in batches of 4; the Master Ritual Stone consumes 3 more, so **10 crafts** covers it with a spare |
| **Ritual Diviner [Dusk]** | Mandatory: the Well uses **Dusk** runes, and the base Diviner cannot paint Dusk. The Dusk Diviner needs Demonic Slate, which puts its recipe behind a **Tier IV altar** |
| **Weak Activation Crystal** | Enough — every ritual in 3.3.8 is level 0 |

> [!info] Sourced
> Components and counts: [`RitualWellOfSuffering.gatherComponents`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualWellOfSuffering.java). The Diviner's Dusk restriction: [`ItemRitualDiviner.canPlaceRitualStone`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemRitualDiviner.java#L582-L600). Recipes and activation basics: [[Building and activating rituals]].

## The rune pattern

The pattern is symmetric, so facing does not matter. It occupies **x/z −4…+4** and **y −1, 0, +1** around the Master Ritual Stone:

- **y = +1:** 4 Air runes
- **y = 0:** 4 Fire + 8 Water
- **y = −1:** 4 Fire + 4 Earth + 4 Dusk + 8 Water

**Total: 36 runes** — Fire 8, Earth 4, Water 16, Air 4, Dusk 4, Blank 0.

The Diviner builds this for you. The diagrams are for checking or repairing it:

```text
y = +1 (one above the Master Ritual Stone)
        x=-4 -3 -2 -1  0 +1 +2 +3 +4
z=-4     .   .  .  .  A  .  .  .  .
z=-3     .   .  .  .  .  .  .  .  .
z=-2     .   .  .  .  .  .  .  .  .
z=-1     .   .  .  .  .  .  .  .  .
z= 0     A   .  .  .  .  .  .  .  A
z=+1     .   .  .  .  .  .  .  .  .
z=+2     .   .  .  .  .  .  .  .  .
z=+3     .   .  .  .  .  .  .  .  .
z=+4     .   .  .  .  A  .  .  .  .
```

```text
y = 0 (Master Ritual Stone level)
        x=-4 -3 -2 -1  0 +1 +2 +3 +4
z=-4     .   .  .  W  .  W  .  .  .
z=-3     .   .  .  .  .  .  .  .  .
z=-2     .   .  .  .  .  .  .  .  .
z=-1     W   .  .  F  .  F  .  .  W
z= 0     .   .  .  .  M  .  .  .  .
z=+1     W   .  .  F  .  F  .  .  W
z=+2     .   .  .  .  .  .  .  .  .
z=+3     .   .  .  .  .  .  .  .  .
z=+4     .   .  .  W  .  W  .  .  .
```

```text
y = -1 (one below the Master Ritual Stone)
        x=-4 -3 -2 -1  0 +1 +2 +3 +4
z=-4     .   .  W  .  .  .  W  .  .
z=-3     .   D  .  .  .  .  .  D  .
z=-2     W   .  F  .  E  .  F  .  W
z=-1     .   .  .  .  .  .  .  .  .
z= 0     .   .  E  .  .  .  E  .  .
z=+1     .   .  .  .  .  .  .  .  .
z=+2     W   .  F  .  E  .  F  .  W
z=+3     .   D  .  .  .  .  .  D  .
z=+4     .   .  W  .  .  .  W  .  .
```

`M` is the Master Ritual Stone · `A` Air · `F` Fire · `E` Earth · `W` Water · `D` Dusk · `.` empty.

> [!info] Sourced
> The three layers are the coordinates produced by the `addCornerRunes`, `addParallelRunes` and `addOffsetRunes` calls in [`RitualWellOfSuffering.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualWellOfSuffering.java), using the helper offsets in [`Ritual.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/Ritual.java#L300-L326). **My inference** from the constructor, not a guide picture.

## Building it

1. **Place the Blood Altar** within 5 blocks horizontally of where the Master Ritual Stone will go. It can be any altar tier, but the network must hold **40,000 LP**, so a Magician's orb or better is needed.
2. **Place the Master Ritual Stone** at the centre of the pattern.
3. **Select the ritual.** With the **Ritual Diviner [Dusk]**, sneak + right-click in the air until the tooltip says **Well of Suffering**. The base Diviner will not list it.
4. **Build the pattern.** Hold right-click on the Master Ritual Stone with the Dusk Diviner. Each use places **one** Ritual Stone and paints it; keep using until it stops. It consumes Ritual Stones from your inventory and repaints wrong stones in place. A solid block stops it with *"Unable to replace block at x, y, z."*
5. **Preview if you want.** Sneak + right-click the Master Ritual Stone to see the ritual as a hologram before committing stones.
6. **Activate it.** Bind the **Weak Activation Crystal** (right-click in the air), then right-click the Master Ritual Stone. With 40,000 LP in the network you get *"A rush of energy flows through the ritual!"*

> [!info] Sourced
> Selection, one-stone-per-use, repainting and the blocked message: [`ItemRitualDiviner.java` L154-L268](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemRitualDiviner.java#L154-L268) and the [Diviner guide](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/rituals/ritual_diviner.json). Activation and the success message: the [ritual basics guide](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/rituals/ritual_basics.json) and [`TileMasterRitualStone.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileMasterRitualStone.java).

## Running it

- **Mobs go in the damage box:** **21×21×21** around the Master Ritual Stone (10 blocks in every direction). Any living **non-player** entity is hit; it does not have to be hostile.
- **The altar goes in its own box:** **11×21×11** around the Master Ritual Stone. If the ritual cannot find an altar, it does nothing.
- Every **25 ticks** it deals **1 damage** to each mob in range and pays that mob's sacrifice value into the altar — **25 LP per HP** by default, **100 LP per HP** for villagers, cows, chickens, horses, sheep, wolves, ocelots, pigs and rabbits; babies pay half.
- The ritual costs **2 LP per hit** from your **network**. If the network cannot pay, it stops and gives you nausea. The 2 LP is **upkeep**, not the output.
- **Keep the altar drained.** The LP goes into the altar's main tank; if it is full the LP is wasted. Put a Blood Orb in the altar so it fills your network, or pipe the Life Essence out.
- It runs continuously. A redstone signal stops it; removing the signal restarts it **without** recharging the 40,000 activation. Right-clicking an active ritual with the crystal restarts it and **does** charge again.
- The **Ritual Tinkerer** can enlarge the altar or damage zone; a bigger damage zone means more hits and a higher network upkeep per operation.

Throughput examples (before Runes of Sacrifice):

| Farm | LP | Time | Upkeep | Net |
|---|---:|---:|---:|---:|
| 1 zombie (20 HP) | 500 | 500 ticks | 40 | 460 |
| 1 cow (10 HP) | 1,000 | 250 ticks | 20 | 980 |
| 10 zombies | 5,000 | 500 ticks | 400 | 4,600 |

A cow farm pays more per mob; a large zombie/spawner farm pays more per tick. The ritual's own damage kills the mobs, so the farm only has to keep them **arriving**.

> [!info] Sourced
> Damage and altar ranges, the 1-damage hit, per-hit sacrifice value, baby halving and the 2-LP `maxEffects` cap: [`RitualWellOfSuffering.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualWellOfSuffering.java) (`ALTAR_RANGE` 11×21×11, `DAMAGE_RANGE` 21×21×21, `getRefreshTime() = 25`, `getRefreshCost() = 2`). Altar filling: [`BloodAltar.sacrificialDaggerCall`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L515-L527). The per-hit value is explained on [[Generating blood]].

## If it does not work

| Symptom | Cause |
|---|---|
| The Well never appears in the Diviner's list | You are holding the **base** Diviner; the Well has Dusk runes and needs the **[Dusk]** Diviner |
| *"You feel a push, but are too weak..."* | Fewer than **40,000 LP** in the network — or your orb's cap is below 40,000 (Weak/Apprentice) |
| *"You feel that these runes are not configured correctly..."* | A rune is missing, blocked or painted wrong; rebuild |
| Nothing at all on activation | Crystal not bound; right-click it in the air first |
| Runs but no LP | Altar more than 5 blocks horizontally away, altar full, or no mobs in the 21³ box |
| Stops on its own with nausea | Network cannot pay the 2 LP per hit |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `wayoftime/bloodmagic/ritual/types/RitualWellOfSuffering.class` is in `mods/BloodMagic-1.18-1.20.1-3.3.8-50.jar`; `config/bloodmagic-common.toml` has no Well of Suffering entry (the ritual uses the mod's defaults), and no `kubejs` file references `well_of_suffering`.

## Related

- [[Building and activating rituals]] — the Diviner, crystals, redstone and Tinkerer
- [[Rituals]] — all 32 rituals
- [[Generating blood]] — where the LP comes from and what the altar does with it
- [[Runes]] — Runes of Sacrifice multiply the altar's gain
- [[Blood Magic]] · [[Home]]

Back to [[Blood Magic]] · [[Home]].
