---
type: guide
title: Building and activating rituals
summary: "How a ritual is built and switched on: Master Ritual Stone, painted stones, Ritual Diviner, Activation Crystal."
keywords:
  - ritual
  - master ritual stone
  - activation crystal
  - ritual diviner
  - building
mod: Blood Magic
mod_version: 3.3.8-50
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/blood-magic
  - rituals
---

# Building and activating rituals

> [!abstract] In one line
> How a ritual is built and switched on: Master Ritual Stone, painted stones, Ritual Diviner, Activation Crystal.

A ritual is a **Master Ritual Stone** in the middle, surrounded by **Ritual Stones** painted with the right elements, switched on with an **Activation Crystal**. The **Ritual Diviner** builds the pattern for you and paints the stones; the tools that paint Ritual Stones by hand and go into the Diviner recipes are on [[Inscription tools]].

The order is: **select** the ritual on the Diviner, **build** the pattern, **bind and use** the Activation Crystal. It then runs continuously in a loaded chunk until a redstone signal stops it. Those three stages are below.

## On this page

- [[#What you need]]
- [[#Selecting the ritual]]
- [[#Building it]]
- [[#When it does not start]]
- [[#Executing it]]
- [[#Pack notes]]
- [[#Related]]

## What you need

| Piece | How you get it in this pack |
|---|---|
| **Tier III Blood Altar** | Prerequisite; rituals unlock at tier 3 |
| **Master Ritual Stone** | 3 Ritual Stone + 3 obsidian in a checkerboard → 1 |
| **Ritual Stones** | 3×3 of Reinforced Slate + obsidian → **4** per craft |
| **Ritual Diviner** (recommended) | 4 Inscription Tools (Air, Earth, Fire, Water) + 4 diamonds + 1 stick |
| **Weak Activation Crystal** | Blood Altar recipe from a Lava Crystal |
| **Ritual Diviner [Dusk]** (advanced) | Diviner + 2 Demonic Slate + 2 Inscription Tool: Dusk |

> [!info] Sourced
> Recipes from the pack's 0.0.53.2 dump: [Master Ritual Stone](https://forgebase.johnhalls.com/projectinfinity/items/bloodmagic/masterritualstone) · [Ritual Stone](https://forgebase.johnhalls.com/projectinfinity/items/bloodmagic/ritualstone) · [Ritual Diviner](https://forgebase.johnhalls.com/projectinfinity/items/bloodmagic/ritualdiviner) · [Weak Activation Crystal](https://forgebase.johnhalls.com/projectinfinity/items/bloodmagic/activationcrystalweak). The Dusk Diviner needs Demonic Slate, which puts it behind a Tier IV altar.

> [!warning] The Awakened Activation Crystal has no recipe here
> The pack's dump has no recipe producing the **Awakened Activation Crystal**; only the Weak and Creative crystals exist as items, and the Creative one has no survival recipe. The mod's guide documents only the Weak crystal and says it is what you get at altar tier 3. **My inference:** in 3.3.8 the Weak crystal is the intended tool for the documented rituals, and the Awakened crystal is a leftover.

## Selecting the ritual

The Diviner remembers one ritual at a time; its tooltip names it as **Current Ritual**.

| Action | Keys | Result |
|---|---|---|
| Next ritual | **sneak + right-click** | Steps forward one entry in the available list |
| Previous ritual | — | Not wired in this build; cycle forward instead (**My inference**) |
| Rune counts | Hold **sneak** over the Diviner in the inventory | Air / Earth / Fire / Water / Dusk / Dawn / Blank / Total |
| Augmentation info | **sneak + alt** | Extra ritual information |
| Facing | **right-click** (not sneaking) | Rotates the pattern; only matters for asymmetric rituals such as Ritual of Speed |

Only rituals the Diviner can actually paint appear in the cycle. The **Ritual Diviner** paints Blank, Air, Earth, Fire and Water; the **Ritual Diviner [Dusk]** adds Dusk. Nothing in this build paints Dawn — no Diviner reaches that tier — but no ritual uses Dawn runes either, so it never matters. A ritual that never shows up is one with Dusk runes while you are holding the base Diviner. The Diviner never wears out.

> [!info] Sourced
> Cycling, facing and the rune tooltip are from [`ritual_diviner.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/rituals/ritual_diviner.json). The tier rule is `canPlaceRitualStone` in [`ItemRitualDiviner.java` L582-L600](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemRitualDiviner.java#L582-L600): Dusk needs Diviner tier 1, Dawn tier 2, and only tiers 0 and 1 exist. The book says **use or attack** cycles the list in either direction; in the 1.20.1 code only right-click is handled, and the reverse path in `onUseTick` needs an item use duration the Diviner does not have, so **My inference:** only forward cycling works here.

## Building it

1. Place the **Master Ritual Stone**.
2. **Hold right-click** with the Diviner on it. Each use places **one** Ritual Stone and paints it with the correct element; keep clicking until it stops building.
3. The Diviner consumes one **Ritual Stone** item from your inventory per placement — any ritual-stone block item, painted or blank. It repaints a wrong-coloured stone in place and can clear replaceable blocks such as grass or snow, but a solid block stops it with *"Unable to replace block at x, y, z."*
4. **Sneak + right-click** the Master Ritual Stone to preview the ritual as a hologram before committing stones.
5. **Right-click the Master Ritual Stone with a bound Activation Crystal.** You should get *"A rush of energy flows through the ritual!"*

> [!info] Sourced
> The steps and the success message are from `rituals/ritual_basics.json`. The one-stone-per-use behaviour, repainting, replaceable-block clearing and the blocked message are [`ItemRitualDiviner.java` L154-L268](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemRitualDiviner.java#L154-L268).

## When it does not start

| Message | Meaning |
|---|---|
| *"You feel a push, but are too weak to perform this ritual."* | Not enough LP in the Soul Network for the activation cost |
| *"You feel that these runes are not configured correctly..."* | A stone is missing, blocked or painted wrong — rebuild |
| Nothing at all | Crystal not bound to you (right-click it once to bind) |

Binding matters: a crystal is tied to a player's Soul Network, and using **someone else's crystal spends their LP**, not yours. The guide says so plainly — guard your crystal.

## Executing it

1. **Bind the crystal.** Right-click in the air while holding it — the same binding step as any Blood Magic item, explained on [[Soul network]]. Its tooltip then shows the owner; an unbound crystal makes the Master Ritual Stone do nothing at all.
2. **Right-click the Master Ritual Stone with it.** The activation cost is syphoned once, from the network the crystal is bound to.
3. **It keeps running.** A ritual is not a one-shot: every refresh interval it performs its operation and syphons its upkeep. If the network cannot pay, it stops and gives you nausea.

Crystal tiers matter only on paper in this build. The **Weak Activation Crystal** is level 1, the **Awakened** level 2, the **Creative** unlimited; a ritual needs its own crystal level to be equal or lower. Every one of the 32 rituals on this branch is level 0, and none uses Dawn runes, so the Weak crystal activates all of them. (The Awakened crystal also has no recipe in this pack.)

| Situation | What happens |
|---|---|
| Right-click an active ritual with the crystal | It stops and restarts, and **charges the activation cost again** — do not click to "check" it |
| Redstone signal on the Master Ritual Stone | The ritual stops |
| Signal removed | It switches itself back on, and the automatic restart **does not charge** the activation cost |
| Break the Master Ritual Stone | The ritual ends; the pattern is left behind |

The ritual's **type is read from the built stone pattern**, not from whatever the Diviner was set to. The Diviner only decides what gets placed.

### Ritual Tinkerer

Sneak + right-click **in the air** cycles its three modes; its tooltip names the current one.

| Mode | Use |
|---|---|
| **Information** | Right-click an active Master Ritual Stone to print what the ritual does |
| **Define Area** | Sneak + right-click the Master Ritual Stone to cycle its zones, then right-click the first corner and right-click the second |
| **Set Will Consumed** | Right-click with Demon Will Crystals in the **hotbar** (slots 0–8), one per type — the ritual will only spend those aspects |

Sneak + right-click the Master Ritual Stone with a **Blood Orb in the off hand** resets every zone back to its default. Some rituals can be enlarged far past their default zone; that raises the LP cost to match, so a bigger Crusher or Well of Suffering drains the network faster.

> [!info] Sourced
> Binding, activation, the Weak/level rule and the error messages: `rituals/ritual_basics.json` and [`TileMasterRitualStone.java` L162-L210](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileMasterRitualStone.java#L162-L210). The restart and free re-activation behaviour is the redstone block at [L69-L82](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileMasterRitualStone.java#L69-L82). The three Tinkerer modes are `rituals/ritual_tinkerer.json` and [`ItemRitualReader.java` L79-L175](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemRitualReader.java#L79-L175). The all-level-0 claim comes from the 32 constructor calls in `ritual/types`.

## Pack notes

- **Dungeon rituals are not Creative-only.** `makeDungeonRitualCreativeOnly = false`, so Edge of the Hidden Realm and Pathway to the Endless Realm can be opened by any player who builds them.
- **Geode ritual settings** in this pack: activation **50,000 LP**, max budding blocks **7** (range 1–15), max harmed **8**, hurt damage **2**, and each of the five Will minimums **50**.

Source: [ForgeBase — Blood Magic guide](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic).

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/BloodMagic-1.18-1.20.1-3.3.8-50.jar` has `ritual_stone_blank.json` (reinforced slate + obsidian + Tier-2 orb), `ritual_stone_master.json` (Ritual Stone + obsidian + Tier-3 orb) and `weak_activation_crystal.json` (altar recipe, 10,000 LP, level 2), and no Awakened crystal recipe; `config/bloodmagic-common.toml` `[Geode Ritual]` reads `activation_cost = 50000`, `max_budding_blocks = 7`, `max_harmed = 8`, `hurt_damage = 2` and all five `min_*_will = 50.0`.

## Related

- [[Rituals]] — all 32 rituals
- [[Well of Suffering]] — the full build, pattern and activation
- [[Ritual will upgrades]]
- [[Blood Magic]]

Back to [[Blood Magic]] · [[Home]].
