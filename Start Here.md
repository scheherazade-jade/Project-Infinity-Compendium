---
type: guide
title: Start Here
summary: "How the Project Infinity 0.1 quest log works: how to open it, its chapters and groups, how quests complete and how rewards and coins work."
keywords:
  - start here
  - quest log
  - quest book
  - quests
  - quest screen
  - quest chapter
  - ftb quests
  - ftbquests
  - chapters
  - chapter groups
  - rewards
  - apotheotic coins
  - shop
  - getting started
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-24
tags:
  - guide
  - quests
  - start here
---

# Start Here

> [!abstract] In one line
> How the Project Infinity 0.1 quest log works: how to open it, its chapters and groups, how quests complete and how rewards and coins work.

The **quest log** is Project Infinity 0.1's in-game guide: a tree of **FTB Quests** chapters (`ftb-quests-forge-2001.4.22.jar`) that leads you through the mods and pays out rewards as you go. It holds **43 chapters** and **2,766 quests** in five named chapter groups, plus three chapters that belong to no group. The **Welcome !** chapter states the pack's goal: get all 12 custom Infinity Ingots.

> [!info] Sourced — the quest system
> `mods/ftb-quests-forge-2001.4.22.jar` → `META-INF/mods.toml` (mod id `ftbquests`, version `2001.4.22`, display name `FTB Quests`, author FTB Team); `assets/ftbquests/lang/en_us.json` (`ftbquests` = `FTB Quests`). Local 0.0.53.3 Prism instance → `config/ftbquests/quests/data.snbt` (`title: "Project Infinity 0.1"`, `icon: "avaritia:infinity_catalyst"`); `config/ftbquests/quests/chapter_groups.snbt`; `config/ftbquests/quests/chapters/` (43 `.snbt` files); `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.welcome_2.title` = `Welcome !`, `ftbquests.chapter.welcome_2.quest1.description2` = `Get all 12 custom Infinity Ingots !`). The figures **43 chapters** and **2,766 quests** are **My inference**: a count of the chapter files and of the quest entries in each file's `quests:` list.

## On this page

- [[#How to open the quest log]]
- [[#What is in the quest log]]
- [[#How a quest completes]]
- [[#Rewards, coins and the Shop]]
- [[#Where to start]]
- [[#Sources]]
- [[#Related]]

## How to open the quest log

There are three ways into the same quest screen:

1. **The Quests sidebar button.** FTB Quests registers a **Quests** button in FTB Library's sidebar panel, and the pack enables it in `config/sidebar_buttons.json` (`"ftbquests": { "quests": true }`). FTB Library draws the sidebar on container screens once you are in a world, so it sits beside your inventory.
2. **A keybind.** The action is **Open Quests** (`key.ftbquests.quests`) in the **FTB Quests** category under Options → Controls → Key Binds. In FTB Quests 2001.4.22 it has **no default key** — the `KEY_QUESTS` mapping is registered with keycode `-1` (unbound) — so you have to bind one yourself.
3. **A Quest Book.** The **Quest Book** item (`ftbquests:book`) opens the quest window on right-click (`Right-click to open quest window`). Its recipe is shapeless **Book + `#forge:stone`** (FTB Quests' own `data/ftbquests/recipes/book.json`); nothing in the pack removes that recipe or hides the book in JEI, and `drop_book_on_death` is off, so it does not drop when you die.

Opening the quest screen does **not** pause a single-player game (`pause_game: false`). The screen is titled **Project Infinity 0.1** and its window icon is the **Infinity Catalyst** (`avaritia:infinity_catalyst`).

> [!info] Sourced — opening the quest screen
> `assets/ftbquests/sidebar_buttons.json` (`quests`: group `ftblibrary:info`, icon `ftbquests:item/book`, click `ftbquests:open_gui`); `assets/ftbquests/lang/en_us.json` (`sidebar_button.ftbquests.quests` = `Quests`, `key.ftbquests.quests` = `Open Quests`, `key.categories.ftbquests` = `FTB Quests`, `item.ftbquests.book` = `Quest Book`, `item.ftbquests.book.tooltip` = `Right-click to open quest window`); `dev/ftb/mods/ftbquests/client/FTBQuestsClient.class` (`KEY_QUESTS` built with keycode `-1`); `data/ftbquests/recipes/book.json` (`minecraft:book` + tag `forge:stone`); FTB Library `FTBLibraryClient.areButtonsVisible` (sidebar buttons on `AbstractContainerScreen`). Pack: `config/sidebar_buttons.json`; `config/ftbquests/quests/data.snbt` (`pause_game: false`, `drop_book_on_death: false`, `title`, `icon`); `config/jei/blacklist.json` (no `ftbquests:book` entry); `kubejs/server_scripts/recipe_change/remove_recipes.js` (only `ftbquests:loot_crate` removed).

## What is in the quest log

The quest screen has a chapter panel. Chapters are grouped by the five chapter groups, then ungrouped chapters; clicking a chapter opens its map of quest icons joined by dependency lines. Click a quest to open its panel with the description, tasks and rewards. A quest that cannot be started yet carries a padlock (`show_lock_icons: true`), and any quest can be pinned to keep it on screen while you play (`Pin` / `Unpin`; the pinned panel defaults to the right side).

| Group | Chapters | Quests | Chapters in order (quests each) |
|---|---:|---:|---|
| **Storyline** | 5 | 250 | The Beginning (58), Nether (60), End (12), EndGame (69), Avaritia (51) |
| **Resource Generation** | 5 | 535 | Kill, Kill, KILL!!!!!! (32), Mob Grinding Utilities (76), Hostile Neural Networks (156), Mystical Agriculture (204), Woot ?!? (67) |
| **Storage and Power** | 10 | 604 | Applied Energistics 2 (73), AE2 Addons (42), Sophisticated and Dank (104), Flux Networks (11), Mekanism (97), Nuclear Energy (59), Powah (96), Functional storage (26), SolarFlux Reborn (36), Draconic Evolution (60) |
| **Production** | 17 | 1,182 | Masterful Machinery (36), Packaged (35), Botania (80), Botanical Machinery + Extra (74), Blood Magic (61), Crazy AE2 Addon (36), Neo ECO AE Extension (58), ProjectE (23), ProjectE Philo Stone (113), Voidminer (42), AllTheModium (50), Extended Crafting (240), Industrial Foregoing (47), EnderIO (77), PneumaticCraft (30), JustDireThings (139), Smelters (41) |
| **Challenges** | 3 | 127 | Kill Trophies (44), Epic Challenges (41), Legendary Challenges (42) |
| **No group** | 3 | 68 | Welcome ! (3), Shop (29), Useful mods and Items (36) |
| **Total** | **43** | **2,766** | |

The three chapters with no group have `group: ""` in their files and order indexes 0, 1 and 2 (`Welcome !`, `Shop`, `Useful mods and Items`).

> [!info] Sourced — chapter list and counts
> `config/ftbquests/quests/chapter_groups.snbt` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter_groups_*.title`: Storyline, Resource Generation, Storage and Power, Production, Challenges); each file's `group`, `order_index` and title (`ftbquests.chapter.<filename>.title`) in `config/ftbquests/quests/chapters/*.snbt` (43 files). Per-chapter and per-group quest counts are **My inference** — a count of the quest entries in each chapter file's `quests:` list. Titles are shown without the `&` colour codes from the localizer.

## How a quest completes

- **Dependencies and locks.** Dependency lines on the map show which quest unlocks which. A quest whose dependencies are not finished shows a padlock icon and reads `Locked: uncompleted dependencies` if you open it. The pack keeps **Show Icon for Locked Quests** on (`show_lock_icons: true`).
- **Progression mode.** `data.snbt` sets the default to **`flexible`**: *"tasks in dependant quests can be progressed at any time, but dependant quests can't be completed until dependency is completed"*. **The Beginning** (`welcome.snbt`) overrides it to **`linear`**: *"quest must be complete before dependant quests are started"*. Every other chapter is effectively flexible — five set it explicitly (Kill, Kill, KILL!!!!!!; Hostile Neural Networks; Mekanism; AllTheModium; Useful mods and Items) and the rest inherit the default.
- **Tasks.** A quest is completed by finishing its tasks. Across the 43 chapter files there are **3,458 tasks** (count is **My inference**): 3,152 item, 128 checkmark, 90 kill, 56 stat, 13 structure, 6 dimension, 4 fluid, 3 advancement, 2 `questsadditions:time`, 2 forge energy, 1 `questsadditions:killnbt` and 1 xp. The `questsadditions-1.4.7.jar` installed in the instance supplies the time and killnbt task types.
- **Item tasks read your inventory.** The task panel says `Items will be auto-detected`, and the pack's detection interval is **20 ticks** (`detection_delay: 20`; the game checks a player's inventory at most once a second when it changes). **Items are not taken by default**: `default_consume_items: false`, and an item task shows `Doesn't consume item`. Only the **45 tasks** that set `consume_items: true` take the items (29 in the Shop chapter, 16 in Legendary Challenges) — those show `Consumes item`. The 45 is **My count**.
- **Collecting rewards.** When the required tasks are done the quest completes (`Quest completed!`). **Auto-claim is disabled** (`default_autoclaim_rewards: "disabled"`), so rewards wait for you: open the quest and click a reward to claim it, or use the quest screen's collect-rewards button (tooltip `Click to collect all rewards!`). Rewards are not team-wide by default (`default_reward_team: false`).
- **What rewards are.** Across the chapter files there are **2,982 rewards** (count is **My inference**): 2,420 item rewards, 430 xp, 74 xp levels, 49 random rewards, 6 command rewards and 3 loot rewards.

> [!info] Sourced — quest mechanics
> `config/ftbquests/quests/data.snbt` (`progression_mode: "flexible"`, `detection_delay: 20`, `default_consume_items: false`, `default_autoclaim_rewards: "disabled"`, `default_reward_team: false`, `pause_game: false`, `show_lock_icons: true`); `config/ftbquests/quests/chapters/welcome.snbt` (`progression_mode: "linear"`); `assets/ftbquests/lang/en_us.json` in FTB Quests 2001.4.22 (`ftbquests.file.progression_mode.tooltip`, `ftbquests.quest.locked`, `ftbquests.ui.show_lock_icon.tooltip`, `ftbquests.file.detection_delay.tooltip`, `ftbquests.task.auto_detected`, `ftbquests.task.ftbquests.item.consume_false` / `consume_true`, `ftbquests.gui.collect_rewards`, `ftbquests.quest.completed`, `ftbquests.gui.pin` / `unpin`); `client/gui/quests/OtherButtonsPanelTop.class` (collect-rewards button); `mods/questsadditions-1.4.7.jar`; task and reward type counts are **My inference** from the `type:` entries in the 43 chapter files' `tasks` and `rewards` blocks. `local/ftbquests/client-config.snbt` (`pinned_quests_pos: "right"`).

## Rewards, coins and the Shop

**Apotheotic Coins** are the pack's quest currency. The first quest of **The Beginning** tells you: *"Throughout this Pack you will earn a resource called Apotheotic Coins. You can spend them in the shop quest chapter. Click on the big coin icon to the top left of this or navigate to the shop quest chapter manually to see all offers."* That coin image sits at the top left of the chapter and is clickable — its click target (`#6BD02BDE3155F746`) is the **Shop** chapter's id.

The **Shop** chapter (`shop.snbt`, no group, order index 1) has **29 quests** and its icon is `kubejs:ascended_coin`. **28 of its quests** are marked both optional and repeatable (`optional: true`, `can_repeat: true`), so they can be completed again for more rewards. Unlike ordinary quests, the Shop's price tasks **do** consume their items (`consume_items: true`) — the coin ids in its tasks are `kubejs:apotheotic_coin`, `kubejs:ascended_coin` and `kubejs:infused_coin`. It also holds a few special entries, such as coins or a Task Screen input for capacitors and energy, a 250-Wither kill, and Inscriber Presses (its text notes that trade uses a server, otherwise look for meteors in the Hunting Dimension or Lost Cities).

The **Welcome !** chapter's **Customization** quest adds a pack-wide note: much of the pack is customised, and many items are hidden from JEI for visibility (you would have 500 pages otherwise) but are still craftable.

> [!info] Sourced — coins and the Shop
> `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.welcome.quest1.description2`, `ftbquests.chapter.welcome_2.quest3.description1`–`description2`); `config/ftbquests/quests/chapters/welcome.snbt` (image `kubejs:item/apotheotic_coin`, `hovertext1` = `Shop`, `click: "#6BD02BDE3155F746"`); `config/ftbquests/quests/chapters/shop.snbt` (`id: "6BD02BDE3155F746"`, `icon: "kubejs:ascended_coin"`, 29 quests, 28 with `optional: true` and `can_repeat: true`, `consume_items: true` on the price tasks); `welcome_2.snbt`. Counts are **My inference** from those files.

## Where to start

1. **Welcome !** (`welcome_2.snbt`, no group, order index 0) — three checkmark information quests: **Welcome to Project Infinity 0.1 !** (the goal: all 12 custom Infinity Ingots), **Credits**, and **Customization** (the JEI note above). There is nothing to craft; click each checkmark to read and complete it.
2. **The Beginning** (`welcome.snbt`, **Storyline**, order index 0, 58 quests, **linear**) — the step-by-step start of the pack. It opens with **Welcome** (a checkmark quest rewarding 2 Oak Saplings and 48 Bread), then **Where it all began** (8 Oak Logs), **The Crook**, **Hammers**, **String** and so on through Ex Deorum, the crucible, portals and dimensions. Because the chapter is linear, each quest opens the next only after it is complete.
3. **Useful mods and Items** (`tips_and_tricks.snbt`, no group, order index 2, 36 quests) — short pointers to convenience mods (Building Gadgets, Construction Wand, FTB Ultimine, Torchmaster, Compactor and more) that are not on a progression chain.

After that, pick the chapter group you need: **Storyline** for the pack's progression, **Resource Generation** for mob and crop farms, **Storage and Power** for tech and energy, **Production** for the big crafting lines, and **Challenges** for optional kill trophies and bonus goals.

> [!info] Sourced — the starting chapters
> `config/ftbquests/quests/chapters/{welcome_2,welcome,shop,tips_and_tricks}.snbt` (`group`, `order_index`, `progression_mode`, quest entries); `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.welcome.quest1.*`–`quest3.*`, `ftbquests.chapter.welcome_2.*`, `ftbquests.chapter.tips_and_tricks.*`); `welcome.snbt` quest 1 rewards (`minecraft:oak_sapling` ×2, `minecraft:bread` ×48), quest 2 task (`minecraft:oak_log` ×8, title `Where it all began`). The quest counts in parentheses are **My inference** from the files.

## Sources

> [!info] Sourced — note-level
> Everything on this page comes from the local 0.0.53.3 Prism instance (`Project Infinity 0.1-0.0.52.1`; `instance.cfg`: `ManagedPackName=Project Infinity 0.1-0.0.53.3`) read 24 Dec 2026: the pack's `config/ftbquests/quests/` files, its `kubejs/` files and its `mods/` jars. Nothing was opened or completed in a running game, so no quest, reward or keybind was tested in play. All counts and the 1-second detection interval are **My inference** from those files.

| Source | Supports |
|---|---|
| `config/ftbquests/quests/data.snbt`; `chapter_groups.snbt`; `chapters/*.snbt` (43 files) | Quest system title and icon, all chapter groups, titles, order indexes, progression modes, preferences, tasks, rewards and quest counts |
| `kubejs/assets/ftbquestlocalizer/lang/en_us.json` | Chapter titles, the Welcome!, The Beginning, Shop and Useful mods and Items quest text, and the coin and Infinity Ingot goals |
| `mods/ftb-quests-forge-2001.4.22.jar` (`META-INF/mods.toml`; `assets/ftbquests/lang/en_us.json`; `assets/ftbquests/sidebar_buttons.json`; `data/ftbquests/recipes/book.json`; `FTBQuestsClient.class`; quest-screen classes) | FTB Quests version; key name and no default key; sidebar Quests button; Quest Book tooltip and recipe; lock icon, progression, auto-claim, consume and detection strings; collect-rewards button |
| `mods/ftb-library-forge-2001.2.13.jar` (`FTBLibraryClient`) | Sidebar buttons are drawn on container screens when the player is in a world |
| `mods/questsadditions-1.4.7.jar` | The time and killnbt task types counted in the quest files |
| `config/sidebar_buttons.json`; `local/ftbquests/client-config.snbt`; `config/jei/blacklist.json`; `kubejs/server_scripts/recipe_change/remove_recipes.js` | Quests sidebar button enabled; pinned-quests position and lock icon; Quest Book not hidden in JEI; Quest Book recipe not removed |

Full source notes: [[Sources#Start Here — the quest log]].

## Related

- [[Home]] — the compendium hub
- [[Tips]] — short practical answers across mods
- [[Index for agents]] · [[Vault map]]
- [[Editing rules]]

Back to [[Home]].
