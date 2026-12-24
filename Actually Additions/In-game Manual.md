---
type: reference
title: In-game Manual
summary: "The six-entry Actually Additions Manual (WIP): what it covers, why nothing unlocks and how to get it."
keywords:
  - manual
  - booklet
  - patchouli
  - guidebook
mod: Actually Subtractions (Actually Additions backport)
mod_version: 1.2.14.20+mc1.20.1
mod_id: actuallyadditions
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-21
tags:
  - mod/actuallyadditions
  - guidebook
  - patchouli
---

# In-game Manual

> [!abstract] In one line
> The six-entry Actually Additions Manual (WIP): what it covers, why nothing unlocks and how to get it.

The **Actually Additions Manual (WIP)** (`actuallyadditions:booklet`) is a Patchouli book with **one category and six entries**. There is no unlock progression in it: what you see on first open is the entire book.

Project Infinity sets `other.giveBookletOnFirstCraft = true`, so the manual is handed to you the first time you craft anything from the mod. You can also craft it directly: shapeless **1 Canola Seeds + 1 Paper → 1 Manual**.

> [!info] Sourced — book definition and pack override
> Jar `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1`: `data/actuallyadditions/patchouli_books/booklet/book.json` (`custom_book_item: actuallyadditions:booklet`, `show_progress: false`, `i18n: true`, `version: 153`), `assets/actuallyadditions/patchouli_books/booklet/en_us/categories/getting_started.json`, and the six files in `.../entries/`. Recipe: `data/actuallyadditions/recipes/booklet.json` (canola_seeds + paper). Pack config: `overrides/config/actuallyadditions-common.toml` `[other] giveBookletOnFirstCraft = true`. The pack does not override any booklet page — the only override file mentioning the booklet is that config.

## On this page

- [[#Why "Getting Started" and "Entry Index" show the same list]]
- [[#Why nothing unlocks later]]
- [[#The six entries]]
- [[#The 99 leftover chapter names]]
- [[#Where to read instead]]
- [[#Sources]]
- [[#Related]]

## Why "Getting Started" and "Entry Index" show the same list

- **Getting Started** is the book's only category (`actuallyadditions:getting_started`).
- **Entry Index** is Patchouli's built-in button (`patchouli.gui.lexicon.index`). Its own tooltip says it is *"An index of every chapter available in this book."*
- With one category in the book, the Entry Index has no second category to show; it lists the same six entries. It is not a separate table of contents, and nothing is hidden behind it.

> [!info] Sourced
> Patchouli 1.20.1-85 (the version in 0.0.53.3) language file: `patchouli.gui.lexicon.index = "Entry Index"` and `patchouli.gui.lexicon.index.info = "An index of every chapter available in this book..."` — [Patchouli `en_us.json`](https://github.com/VazkiiMods/Patchouli/blob/1.20.1/Xplat/src/main/resources/assets/patchouli/lang/en_us.json). The Actually Subtractions jar contains exactly one category JSON (`getting_started.json`).

## Why nothing unlocks later

Patchouli only locks an entry when that entry's JSON names an `advancement`. None of the six entries has an `advancement` field (their only keys are `category`, `icon`, `name`, `pages`), so every entry is visible and unlocked from the start. The book's `show_progress: false` only hides the progress meter, not any entries.

> [!info] Sourced
> Patchouli's lock logic is in [`BookEntry.java`](https://github.com/VazkiiMods/Patchouli/blob/1.20.1/Xplat/src/main/java/vazkii/patchouli/client/book/BookEntry.java): `locked = advancement != null && !ClientAdvancements.hasDone(...)`. The pack's `overrides/config/patchouli-client.toml` leaves `disableAdvancementLocking = false`, but the book has no advancement fields to lock. The jar's six entry JSONs and `PatchouliGenerator.java` were read directly.

## The six entries

| Entry name | File | Pages | What is in it |
|---|---|---:|---|
| **Intro to the Manual** | `tutorial.json` | 4 | How the manual works, plus the booklet's own shapeless recipe (Canola Seeds + Paper) |
| **A Video Guide** | `guide.json` | 4 | Two external links: BootyToast's video and Direwolf's playlist |
| **A story about ActAdd** | `intro.json` | 4 | Flavour text about the mod |
| **A visit to the Engineers** | `engineer_house.json` | 2 | Engineer houses in villages, with a screenshot |
| **Empowerer** | `empowerer.json` | 3 | The Empowerer's layout and use, with a screenshot |
| **Crystals and Reconstructor** | `crystals.json` | 18 | The Atomic Reconstructor, then all crystal conversion recipes (blocks and items) and the Crystallized Canola Seed recipe |

> [!info] Sourced
> Jar entries `assets/actuallyadditions/patchouli_books/booklet/en_us/entries/{tutorial,guide,intro,engineer_house,empowerer,crystals}.json`; reader-facing names from `assets/actuallyadditions/lang/en_us.json` (`booklet.actuallyadditions.chapter.*`). Page counts are the lengths of each JSON's `pages` array.

## The 99 leftover chapter names

The mod's language file still contains **99** `booklet.actuallyadditions.chapter.*` chapter names from the pre-1.20 book (Black Quartz, Crusher, Laser Relays, Trials, "A list of everything", and so on). They are dead strings: the Patchouli generator never creates entries for them, and most of their old code in `InitBooklet.java` is commented out. Seeing them in a lang dump, wiki or old video does not mean those pages exist in this port.

> [!info] Sourced
> `assets/actuallyadditions/lang/en_us.json` in the jar has 99 keys of the form `booklet.actuallyadditions.chapter.<name>` without `.text.*`; `src/main/java/de/ellpeck/actuallyadditions/data/patchouli/PatchouliGenerator.java` only calls `addEntry` for `tutorial`, `guide`, `intro`, `engineer_house`, `empowerer` and `crystals`; [`InitBooklet.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/booklet/InitBooklet.java) is commented out.

## Where to read instead

Use [[Actually Additions]] as the index for this section. [[Getting Started]] covers the first steps, [[Crystals and Lenses]] covers the Reconstructor and every conversion, and [[Empowerer]] covers the four-stand multiblock.

## Sources

> [!info] Sourced
> - `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` — `data/actuallyadditions/patchouli_books/booklet/book.json`, `assets/actuallyadditions/patchouli_books/booklet/en_us/{categories,entries}/…json`, `assets/actuallyadditions/lang/en_us.json`, `data/actuallyadditions/recipes/booklet.json`
> - [Patchouli 1.20.1 source — `BookEntry.java`](https://github.com/VazkiiMods/Patchouli/blob/1.20.1/Xplat/src/main/java/vazkii/patchouli/client/book/BookEntry.java) and [`en_us.json`](https://github.com/VazkiiMods/Patchouli/blob/1.20.1/Xplat/src/main/resources/assets/patchouli/lang/en_us.json)
> - Project Infinity 0.0.53.3 pack zip — `overrides/config/actuallyadditions-common.toml`, `overrides/config/patchouli-client.toml`
> - [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions) (0.0.53.3)
> - Full source list: [[Sources]]

## Related

- [[Actually Additions]] · [[Getting Started]] · [[Crystals and Lenses]] · [[Empowerer]]
- [[Home]]

Back to [[Home]].
