---
type: reference
title: Tianshu Pattern Router
summary: "Tianshu is AE All Pattern's Tianshu Pattern Router: a block on the ME network that chooses between competing patterns for the same item and owns the network's Tianshu route preferences (feasibility, path length, stock, batch output, speed, waiting, byproducts and cycles). It is not a crafting CPU, pattern provider or machine."
keywords:
  - tianshu
  - tianshu pattern router
  - tianshu route preferences
  - ae all pattern
  - aeallpattern
  - route preferences
  - pattern routing
  - aggregate pattern
  - crafting confirmation
  - ae2 crafting
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - mod/aeallpattern
  - ae2
  - guide
  - autocrafting
---

# Tianshu Pattern Router

> [!abstract] In one line
> **Tianshu** is the **Tianshu Pattern Router** (`aeallpattern:tianshu_pattern_selector`) from **AE All Pattern** (`aeallpattern` 0.2.8-beta.1): a block on the ME network that picks which recipe route to use when several patterns produce the same item, and it supplies the **Tianshu route preferences** shown in the crafting confirmation screen.

It is **not** a crafting CPU, a Pattern Provider or a machine. You keep your ordinary AE2 crafting CPU and production machines; the Router only decides route/preference choices for orders on the network it is online on.

## At a glance

| Question | Short answer |
|---|---|
| What is Tianshu? | **Tianshu Pattern Router**, block `aeallpattern:tianshu_pattern_selector`, from the **AE All Pattern** mod. |
| What does it do? | Chooses a recipe route when several patterns produce the same item; dynamically plans the best pattern route for each order. |
| How does it relate to "Tianshu route preferences"? | The Router's right-click GUI edits the **network's default routing preferences**; the crafting confirmation screen offers **temporary preferences for that order** (controls only appear while an online Tianshu Pattern Router is on the network). |
| Does it make recipes or run crafts? | No. The guide: it is not a crafting CPU, pattern provider or machine; it does not itself expose machine recipes — use physical patterns or a supported Linker binding. |
| Recipe in Project Infinity | Shaped: `AEA / CPC / F F` where A = `ae2:advanced_card`, E = `ae2:engineering_processor`, C = `ae2:calculation_processor`, P = `ae2:pattern_provider`, F = `ae2:fluix_crystal` → 1× `aeallpattern:tianshu_pattern_selector`. The pack keeps the recipe (no removal in `remove_recipes.js`). |

> [!info] Sourced
> `aeallpattern-1.20.1-forge-0.2.8-beta.1.jar` → `assets/aeallpattern/guides/aeallpattern/guide/tianshu_router.md`; `assets/aeallpattern/lang/en_us.json` (`block.aeallpattern.tianshu_pattern_selector` = "Tianshu Pattern Router"; `tooltip.aeallpattern.tianshu_pattern_selector.*`; `gui.aeallpattern.routing.*`); `data/aeallpattern/recipes/tianshu_pattern_selector.json`; `META-INF/mods.toml` (mod id `aeallpattern`, version `0.2.8-beta.1`, display "AE All Pattern"). Pack: `kubejs/server_scripts/recipe_change/remove_recipes.js` (no `aeallpattern`/`tianshu` entry).

## Using it

1. Connect the Router to the **same ME network** as your crafting CPU/pattern providers and make sure it is online.
2. Right-click the Router to edit the network's default routing preferences.
3. Request an item in a crafting terminal. The **crafting confirmation screen** offers temporary route preferences for that particular order.
4. If routing controls are missing, check that the Router is online in the same network.

## The Tianshu route preferences

The preference list has a fixed first rule and a reorderable decision order: **rows higher in the list decide first; later rows only break ties**. Click to expand; changes recalculate materials immediately. The GUI text gives these options:

| Preference | What it does |
|---|---|
| **Feasibility** | **Always on, locked first:** only submit routes with no missing ingredients; when several recipes exist, prefer one with enough materials that can complete now. |
| **Aggregate pattern priority** | Default **-1** for aggregate patterns; normal manually encoded patterns use priority **0**, so the default always prefers a feasible normal pattern. Left-click +1, right-click -1. |
| **Allow independent byproduct orders** | Off by default: when disabled, byproducts are only reused inside the same order or returned alongside the primary output; enabling permits a non-primary pattern output to be ordered directly, which can start an expensive recipe just for a small byproduct. |
| **Allow amplifying cycles** | Enabled by default: recognizes recipes that consume an item and produce a larger amount of the same item, reserves a startup seed and repeats the recipe until enough is available (the Router cannot create the initial material from nothing). |
| **Path preference** | Cycles **Balanced / Long / Short**: short prefers fewer steps and a shorter dependency chain; long prefers more steps and the most elaborate chain; balanced sits between. |
| **Full-chain stock** | Cycles **More / Less / Off**: recursively includes intermediate steps and prefers the full route current stock can sustain more (or fewer) times. |
| **Batch output** | Cycles **More / Less / Off**: prefers the pattern with the largest (or smallest) target output per execution. |
| **Fast** | Prefers routes with shorter processing time. |
| **Less waiting** | Prefers a recipe with an idle provider that can start now; ties use idle capacity and known processing time. |

The tooltip describes the block as "Fast order calculation · low-latency replanning" and "Dynamically plans the best pattern route for every order".

> [!info] Sourced — preferences
> `assets/aeallpattern/lang/en_us.json` `gui.aeallpattern.routing.*` (`feasible_locked`, `aggregate_priority`, `byproduct_orders*`, `amplifying_cycles*`, `path*`, `surplus*`, `yield*`, `fast*`, `waiting*`, `order_rule`, `order_settings`, `order_settings_unavailable`); `assets/aeallpattern/guides/aeallpattern/guide/tianshu_router.md` ("Feasibility always comes first", aggregate priority -1, byproduct and cycle notes).

## Relationship to AE All Pattern's other tools

- **All Pattern Generator / Aggregate Pattern** — captures a machine's recipe catalog into a physical Aggregate Pattern inserted into a Pattern Provider; the Router's default aggregate priority of -1 keeps manually encoded patterns preferred unless you raise it.
- **All Pattern Linker / Binder** — publishes live virtual processing patterns from supported machine adapters (uses 1 channel and 2 AE/t); Router is optional for both workflows, not required to use them.
- **Router** — only selects between competing routes/patterns for the order; it does not replace the crafting CPU or machine.

> [!info] Sourced — context
> `assets/aeallpattern/guides/aeallpattern/guide/{index,aggregate_patterns,pattern_linker}.md`; `assets/aeallpattern/lang/en_us.json` (`jei.aeallpattern.pattern_linker.info`: Linker consumes one AE2 channel and 2 AE/t).

## Sources

| Source | Supports |
|---|---|
| `aeallpattern-1.20.1-forge-0.2.8-beta.1.jar` (local instance) | `assets/aeallpattern/guides/aeallpattern/guide/tianshu_router.md`, `index.md`, `aggregate_patterns.md`, `pattern_linker.md`; `assets/aeallpattern/lang/en_us.json`; `data/aeallpattern/recipes/tianshu_pattern_selector.json`; `META-INF/mods.toml` (AE All Pattern 0.2.8-beta.1) |
| Pack kubejs (local instance) | `kubejs/server_scripts/recipe_change/remove_recipes.js` (no `aeallpattern`/`tianshu` removal); `config/aeallpattern-common.toml` (Pattern Linker binding distance/cross-dimension, pattern selection display limit, aggregate pattern limits) |

## Related

- [[Applied Energistics]] — AE2 hub
- [[Channels and large networks]] — AE2 network/channel background
- [[Extended Pattern Provider]] — another AE2 pattern-provider guide
- [[Index for agents]] — where answers live in the vault
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
