---
type: index
title: Producing Flowers
summary: "The 29 producing (functional) Botania flowers and what each one does."
keywords:
  - producing flowers
  - functional flowers
  - botania
  - index
  - mana
mod: Botania
mod_version: 1.20.1-456-FORGE
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-26
tags:
  - mod/botania
  - flowers
  - functional-flower
---

# Producing Flowers

> [!abstract] In one line
> The 29 producing (functional) Botania flowers and what each one does.

The flowers in this folder **spend mana to produce something** — a crop, an ore, a mob effect, a moved item. Botania's Lexica calls this chapter **"Functional Flowers"**, and its tagline is *"Flowers that use mana for beneficial powers"*; this vault files them as *Producing*, because that is the useful thing to sort on. Nothing here generates mana — that is [[Generating Flowers]].

There are **29** of them in the shipped build, plus **chibi** variants of several, which do the same job over a smaller range. [[Pollidisiac]] and [[Marimorphosis]] are written up in full; the rest are the map so far.

## On this page

- [[#Growing and resources]]
- [[#Mobs and combat]]
- [[#Items, blocks and utility]]
- [[#Notes]]
- [[#Related]]

## Growing and resources

| Flower | What it produces |
|---|---|
| **Agricarnation** | Grows crops faster |
| **Jaded Amaranthus** | Creates more Mystical Flowers |
| [[Pollidisiac]] | Makes animals breed |
| **Rannuncarpus** | Places blocks down |
| **Clayconia** | Creates clay from sand |
| [[Marimorphosis]] | Creates new stone types |
| **Orechid** | Creates ores from stone |
| **Orechid Ignem** | Creates nether ores from netherrack |
| **Pure Daisy** | Creator of Livingwood and Livingrock, among others |

## Mobs and combat

| Flower | What it produces |
|---|---|
| **Bellethorne** | Damages mobs |
| **Dreadthorne** | Damages adult animals |
| **Heisei Dream** | Turns mobs against each other |
| **Hyacidus** | Poisons mobs |
| **Medumone** | Freezes mobs |
| **Tigerseye** | Scares and repels creepers |
| **Tangleberrie** | Keeps mobs in |
| **Jiyuulia** | Keeps mobs out |
| **Vinculotus** | Intercepts Enderman teleportation |
| **Fallen Kanade** | Powerful, short range regeneration |
| **Loonium** | Conjures dungeon loot |

## Items, blocks and utility

| Flower | What it produces |
|---|---|
| **Hopperhock** | Picks up items |
| **Spectranthemum** | Teleports items |
| **Daffomill** | Moves items with wind |
| **Exoflame** | Ignites and speeds up Furnaces |
| **Bubbell** | Makes underwater bubbles |
| **Bergamute** | Absorbs sound |
| **Solegnolia** | Creates spaces where the Ring of Magnetization doesn't work |
| **Labellia** | Renames things |
| **Manastar** | A flower for checking net mana flow |

## Notes

- **These are the mana sinks.** Every operation they perform draws from the network, so their usefulness is set by what [[Generating Flowers]] can supply; a producing flower with no mana is inert.
- **Chibi variants** exist for several of them (Agricarnation, Bellethorn, Bubbell, Clayconia, Jiyuulia, Hopperhock, Marimorphosis, Rannuncarpus, Solegnolia, Tangleberrie). They are the "Flower Shrinking" line in the Lexica: same effect, smaller working radius.
- **Ranges and costs are per flower** and are not in this index; when a flower gets its note, its radius, mana per operation and cycle go in it.
- **Other mods add flowers too.** This folder is Botania's set only; MythicBotany, Botanical Extramachinery and friends add their own blocks and are filed separately if the vault covers them.

> [!info] Sourced
> The list and every one-liner are the module's own `botania.tagline.*` strings in [`en_us.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/lang/en_us.json), matching the classes in [`common/block/flower/functional`](https://github.com/VazkiiMods/Botania/tree/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/functional) plus `PureDaisyBlockEntity` and `ManastarBlockEntity` in `common/block/flower`. The chibi variants are the `*_chibi` registrations; the Lexica's "Flower Shrinking" entry is `botania.tagline.FlowerShrinking` — *"Smaller flowers with a smaller range"*.

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/Botania-1.20.1-456-FORGE.jar` has 27 block entities under `common/block/flower/functional/` plus `PureDaisyBlockEntity` and `ManastarBlockEntity` (29 flowers) and ten `*_chibi` variants; the `botania.tagline.*` strings are in its `en_us.json`.

## Related

- [[Flowers]] — the parent index and how flowers are made
- [[Generating Flowers]] — the mana side
- [[Home]]

Back to [[Home]].
