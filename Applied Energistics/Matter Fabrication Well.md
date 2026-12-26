---
type: reference
title: Matter Fabrication Well
summary: "Matter Fabrication Well crafting queue: a Pattern Assembly shows only the count of queued batches plus its aggregate input and output caches — there is no per-batch queue list, command or tooltip."
keywords:
  - matter fabrication well
  - fabrication pattern assembly
  - crafting queue
  - queued batches
  - matter fabrication queue
  - omnisequence
  - omnisequence transfinite
  - molecularmanipulator
  - matter_fabrication_controller
  - matter_fabrication_pattern_assembly
  - input cache
  - output cache
  - queued patterns
  - ae2 autocrafting
mod: OmniSequence: Transfinite
mod_version: 2.1.2-forge
mod_id: molecularmanipulator
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - mod/molecularmanipulator
  - ae2
  - automation
  - guide
---

# Matter Fabrication Well

> [!abstract] In one line
> Matter Fabrication Well crafting queue: a Pattern Assembly shows only the count of queued batches plus its aggregate input and output caches — there is no per-batch queue list, command or tooltip.

The **Matter Fabrication Well** is the multiblock from **OmniSequence: Transfinite** (`molecularmanipulator` 2.1.2-forge). ME autocrafting runs through its **Fabrication Pattern Assembly** (`molecularmanipulator:matter_fabrication_pattern_assembly`), which accepts batches into a per-assembly **input cache**/queue. The game shows how many batches are queued and which materials are buffered, but it does **not** show the queue as an itemised list.

## On this page

- [[#At a glance]]
- [[#Seeing the crafting queue]]
- [[#What the queue holds]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Question | Answer |
|---|---|
| Is there a per-batch queue window? | **No.** No screen, command or tooltip lists the queued batches one by one |
| What can I see? | Each **Fabrication Pattern Assembly** shows **Queued batches: N** on its **Patterns** page, and its **Inputs** / **Outputs** pages list the aggregate buffered materials |
| Does the controller show a queue? | **No.** The controller screen shows status, AE/t, progress and structure state only |
| Can I see which recipe or how many crafts are queued? | Not itemised. The queued entries store pattern, recipe, inputs, crafting ID and craft count, but none of those fields is sent to the client |
| How do I clear queued work? | **Return queued inputs** on the assembly refunds only batches that have **not started**; active work keeps its materials |

> [!info] Sourced
> `omnisequence-transfinite-2.1.2-forge.jar` → `assets/molecularmanipulator/lang/en_us.json`: `gui.molecularmanipulator.fabrication.buffer.queued` = "Queued batches: %s"; `gui.molecularmanipulator.fabrication.buffer.input` / `output` / `refund` ("Return queued inputs") and `refund_hint` ("Return unprocessed inputs to AE. Full or offline networks leave them safely buffered. Active work keeps its materials."); `gui.molecularmanipulator.fabrication.telemetry` / `progress` / `service_ports` / `management` are the controller screen's only telemetry strings. `com/atir/molecularmanipulator/client/MatterFabricationScreen.class` draws no queue text; `MatterFabricationMenu` fields are status, power, progress and structure/operation counters.

## Seeing the crafting queue

Open a **Fabrication Pattern Assembly** (right-click it; manage several by name through a Pattern Access Terminal). Its four tabs show:

| Tab | What it shows | Queue detail |
|---|---|---|
| **Patterns** | The 36 pattern slots, patterns used `x / 36`, network state and the status line | **Queued batches: N** — a count only (`MatterPatternBuffer.queuedPatterns()` returns `queued.size()`) |
| **Inputs** | The **Input cache**: every buffered input key with its total amount (stored inputs, pending refunds and the active batch's inputs merged together) | Aggregate materials only, not per batch |
| **Outputs** | The **Output cache**: products waiting to enter the ME network, merged with the active batch's stored outputs | Aggregate materials only |
| **Catalysts** | Shared catalyst types for the well | Not queue data |

Because the **Inputs** tab merges identical keys, it tells you *how much of each ingredient is waiting*, not which recipe or batch it belongs to. Likewise, **Queued batches: N** counts queue entries, not crafts: the buffer merges two incoming batches into one entry when they have the same pattern item, the same matched recipe and the same crafting ID, and the merged craft total still fits the recipe's input capacity.

> [!info] Sourced
> `omnisequence-transfinite-2.1.2-forge.jar` → `com/atir/molecularmanipulator/client/MatterFabricationPatternAssemblyScreen.class` (`drawFG`: when `view == 0` draws `text("queued", bufferState.queuedPatterns())`; `view == 1`/`2` iterate the synced `contents()` list, `view == 3` draws catalyst labels). `com/atir/molecularmanipulator/menu/MatterFabricationPatternAssemblyMenu.class` (`broadcastChanges`: sends `new MatterPatternBufferMenuState(page, pages, itemTypes, fluidTypes, buffer.queuedPatterns(), buffer.isProcessing(), buffer.isUnavailable(), contents.subList(...))`; `contents(false)` for the Inputs view, `contents(true)` for Outputs). `com/atir/molecularmanipulator/menu/MatterPatternBufferMenuState.class` — fields: `page`, `pages`, `itemTypes`, `fluidTypes`, `queuedPatterns`, `processing`, `unavailable`, `contents`. `com/atir/molecularmanipulator/blockentity/MatterPatternBuffer.class` (`queuedPatterns()` = `queued.size()`; `contents(boolean)` merges `outputs` + `stagedOutputs` + `active.storedOutputs()` or `inputs` + `refunds` + `active.storedInputs()`; `enqueue` merges into an existing `QueuedWork` via `canMerge(pattern, recipe, craftingId, crafts)`). `MatterPatternBuffer$QueuedWork` fields: `pattern`, `recipe`, `inputs`, `craftingId`, `crafts` — none is serialised into the menu state.

> [!note] My inference
> Because the only queue data synced to the client is the `queuedPatterns` integer and the merged `contents` list, a client mod or a second player cannot reconstruct the batch order or per-batch recipes from the GUI. `MatterResearchCommands` registers only research commands (unlock/set/count), and the jar contains no Jade/WTHIT/TOP provider and no queue command; the queue list is server-side NBT inside the assembly's `MatterPatternBuffer`.

## What the queue holds

The Pattern Assembly is a pattern provider with a custom buffer. When an AE2 request or batch dispatch is accepted, the batch is appended to the buffer's `queued` list as a `QueuedWork` record **before** materials move into the cache; `process()` then promotes queued entries into the active batch and the inputs cache. If the ME network is offline, the structure is incomplete or the required catalysts are missing, accepted work stays in the buffer and the Patterns tab reads **Waiting** rather than **Unlimited types**.

> [!info] Sourced
> `omnisequence-transfinite-2.1.2-forge.jar` → `assets/molecularmanipulator/ae2guide/items-blocks-machines/matter_fabrication_pattern_assembly.md` (the Caches and tasks table: Patterns, Input cache = accepted materials awaiting processing, Output cache = products waiting for ME capacity, Catalysts; "Return Unstarted Ingredients refunds only batches that have not started. Active work is retained."; Transfinite Compute Nexus batch delivery). `com/atir/molecularmanipulator/blockentity/MatterFabricationPatternLogic.class` (`pushPattern` → `pushPatternForJob` → `acceptSmartPattern`), `com/atir/molecularmanipulator/blockentity/MatterPatternBuffer.class` (`enqueue` adds to `queued`; `process(MatterFabricationBlockEntity)` promotes work; `waitingForCatalyst`), `com/atir/molecularmanipulator/blockentity/MatterFabricationBlockEntity.class` (`getProcessingState`, `getProgress`, `getCurrentProcessingTime`, `getCurrentAePerTick` are the status fields the controller syncs).

## Sources

| Source | Supports |
|---|---|
| `omnisequence-transfinite-2.1.2-forge.jar` (local 0.0.53.3 Prism instance) | `META-INF/mods.toml` (mod id `molecularmanipulator`, version `2.1.2-forge`, display name "OmniSequence: Transfinite"); gui lang strings for queued batches and buffer tabs; `assets/molecularmanipulator/ae2guide/items-blocks-machines/matter_fabrication_pattern_assembly.md`; screens `MatterFabricationPatternAssemblyScreen`, `MatterFabricationScreen`; menus `MatterFabricationPatternAssemblyMenu`, `MatterPatternBufferMenuState`, `MatterFabricationMenu`; block entities `MatterPatternBuffer`, `MatterPatternBuffer$QueuedWork`, `MatterFabricationPatternLogic`, `MatterFabricationBlockEntity`; `MatterResearchCommands` |
| Pack 0.0.53.3 config (local instance) | `config/omnisequence-transfinite-server.toml` (batch dispatch and singular collection settings; no queue-display option) |

## Related

- [[Applied Energistics]] — the AE2 hub note for this pack
- [[Extended Pattern Provider]] — AE2 pattern providers, the mechanism Pattern Assemblies extend
- [[Soul Laser Base]] — where the Warden Souls required by the pack's Infinity Cell and Singularity matter fabrication recipes come from, and how to get them into AE2
- [[Index for agents]] — where answers live in the vault
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
