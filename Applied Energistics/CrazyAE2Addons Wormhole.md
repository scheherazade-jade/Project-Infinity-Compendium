---
type: reference
title: CrazyAE2Addons Wormhole
summary: "Crazy AE2 Addons' Wormhole is a universal P2P tunnel: it proxies the block in front of it (items, fluids, FE, EU and other capabilities) to its paired sides, merges multiple outputs, opens remote GUIs, teleports players with an Ender Pearl, and has the same 32-channel outer / 1-channel main channel layout as an ME P2P tunnel."
keywords:
  - wormhole
  - crazyae2addons
  - crazy ae2 addons
  - universal p2p tunnel
  - capability proxy
  - p2p tunnel
  - memory card
  - controller face
  - channels
  - merged inventory
  - remote interaction
  - teleportation
  - recipe fabricator
  - ae2
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - mod/crazyae2addons
  - ae2
  - guide
  - p2p
  - automation
---

# CrazyAE2Addons Wormhole

> [!abstract] In one line
> Crazy AE2 Addons' **Wormhole** (`crazyae2addons:wormhole`) is a universal P2P tunnel: instead of carrying one resource type, it hands the block in front of one side over to the other side with every capability it has — items, fluids, FE, EU and other Forge capabilities — and it also works as a 32-channel channel link like an ME P2P tunnel.

This note covers what the Wormhole does in Project Infinity 0.1, how to pair it, how it behaves with channels, and whether it helps with very large machine counts without the usual P2P bookkeeping.

## On this page

- [[#At a glance]]
- [[#What the Wormhole does]]
- [[#Pairing the Wormhole]]
- [[#Channels and controller faces]]
- [[#Remote interactions and teleportation]]
- [[#Recipe and config in Project Infinity]]
- [[#Does it help with high machine counts?]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Question | Short answer |
|---|---|
| What is it? | `crazyae2addons:wormhole` from **Crazy AE2 Addons 3.2.5** — a **universal P2P tunnel** part. It proxies the block in front of one side to the other side across the link. |
| What does it proxy? | Items, fluids, FE, GregTech EU and other Forge capabilities (for example Mekanism heat) — all enabled in the pack's config. Multiple outputs can be **merged** into one view (inventories as one inventory, tanks as one tank, energy buffers as one buffer). |
| How do you pair it? | **Memory Card**, like AE2 P2P: **right-click the input** Wormhole with a Memory Card, then **right-click every output** with the same card. A card holding normal P2P settings is refused. |
| Does it remove P2P pairing tedium? | **Not the pairing itself.** It is still one Memory Card click per output Wormhole and has no label/GUI frequency registry. It reduces the number of tunnels because one Wormhole replaces separate item + fluid + FE/EU P2P tunnels and can merge many outputs. |
| Channels | Same node layout as **ME P2P**: outer node `DENSE_CAPACITY` + `CANNOT_CARRY_COMPRESSED` (**32 channels** in default mode), main node `REQUIRE_CHANNEL` + `COMPRESSED_CHANNEL` (**1 channel** on its cable). The connection manager creates a grid connection between input/output external nodes, exactly like `MEP2PTunnelPart`. |
| Nested P2P | **Off by default** (`nestedP2psEnabled = false`): a Wormhole refuses to carry another P2P tunnel's channels, like a vanilla ME P2P tunnel. Enabling it in config lifts that restriction. |
| Extra features | **Remote interaction** (right-clicking a Wormhole runs the click on the far block — opens GUIs, flips levers), and **teleportation** (right-click with an Ender Pearl). Both need the far side in a loaded, ticking chunk. |
| How to get one | Recipe Fabricator (`crazyae2addons:fabrication`): 1 each of AE2's ME/item/fluid/FE P2P tunnel + 1 Nether Star + 4 diamonds → 1 Wormhole. The pack does not remove or replace this recipe. |

> [!info] Sourced
> `crazyae2addons-3.2.5-all.jar` (mod id `crazyae2addons`, display name "Crazy AE2 Addons"); guide `assets/crazyae2addons/ae2guide/crazyguide/wormhole.md` (universal proxy, pairing, multiple outputs, remote interactions, teleportation, nested P2P); `net/oktawia/crazyae2addons/parts/p2p/WormholeP2PTunnelPart.class` (outer node `DENSE_CAPACITY` + `CANNOT_CARRY_COMPRESSED`; main node `REQUIRE_CHANNEL` + `COMPRESSED_CHANNEL`; `getExternalFacingNode` returns the outer node; `getExternalCableConnectionType` = `DENSE_SMART`; `getPowerDrainPerTick` = 2.0); `logic/wormhole/WormholeP2PConnectionManager.class` (`GridHelper.createConnection` between the input and output external-facing nodes; requires the output's main grid to equal the input's main grid); `logic/wormhole/WormholeP2PCapabilityProxy.class` (item/fluid/energy/other capability proxying; merged handlers when `mergedCapabilityProxyEnabled`); `logic/wormhole/WormholeP2PInteractionLogic.class` (Memory Card handling, remote click, Ender Pearl teleport); recipe `data/crazyae2addons/recipes/fabrication/wormhole.json`; `assets/crazyae2addons/ae2guide/crazyguide/recipe_fabricator.md`. Pack: `config/crazyae2addons-common.toml` `[features.wormhole]` and `kubejs/server_scripts/mods_recipes/crazyae2addons/add_fabrication.js` (only an `infinity_9` recipe is added; Wormhole recipe remains).

## What the Wormhole does

- **Universal capability proxy.** The guide says: *"Whatever block sits in front of one Wormhole becomes visible through the tunnel on the other end. Pipes, cables, and machines connected to the near side talk to the far block as if it were standing right there."* It works **both ways**: the input side serves what the outputs face, and each output serves what the input faces.
- **Supported capability groups (pack config):** item handlers, fluid handlers, FE, GregTech EU and other Forge capabilities (the config names Mekanism heat pipes as an example). The pack has `itemProxyEnabled`, `fluidProxyEnabled`, `feProxyEnabled`, `euProxyEnabled`, `otherCapabilityProxyEnabled` all **true**.
- **Merging several outputs.** With `mergedCapabilityProxyEnabled = true` (the pack default), multiple outputs' handlers of the same type are merged for the input side: several inventories look like one inventory, several tanks like one tank, several energy buffers like one buffer.
- **No splitting on insert.** The tunnel forwards from the input to the **closest/first reachable output** and never splits one insertion between outputs. It can merge freely in the other direction, from many outputs back into the input.
- **Power:** `WormholeP2PTunnelPart.getPowerDrainPerTick()` returns **2.0**; it also needs its **1 channel** (below). It is a cable part (`AECableType.DENSE_SMART` on its external face).

> [!info] Sourced — capability proxy
> `assets/crazyae2addons/ae2guide/crazyguide/wormhole.md` ("hands the block on one side over to the other side whole"; "Pipes, cables, and machines connected to the near side talk to the far block as if it were standing right there"; multiple outputs merge; remote interactions; teleportation); `logic/wormhole/WormholeP2PCapabilityProxy.class` (`isCapabilityAllowed`, merged `ITEM_HANDLER` and `FLUID_HANDLER` lists, `getInputTarget`/`getOutputTarget`); `config/crazyae2addons-common.toml` (`[features.wormhole]` flags; header comments "never splits resources between multiple outputs. But can merge from many outputs to the same input").

## Pairing the Wormhole

- **Memory Card, same family as P2P.** The guide: *"Right-click the input with a Memory Card, then right-click every output with the same card. Both sides need to be on the same network."* Unlike vanilla AE2 P2P's shift-right-click input, the Wormhole guide does not ask for Shift on the input. One input can have **several outputs**.
- **Card compatibility:** the Memory Card only accepts Wormhole settings while interacting with a Wormhole. A card holding a normal P2P configuration is refused (`INVALID_MACHINE`), and a Wormhole card does nothing on a normal P2P tunnel. The card NBT written by `exportSettings` carries `myType` (the part id), `wormhole = true`, `myFreq` and the colour code.
- **Same-network requirement:** the guide says both sides must be on the same network; `WormholeP2PConnectionManager.updateConnections` keeps a link only while the output's main-node grid equals the input's main-node grid and the output is online.
- **Input vs output:** the part whose settings you export onto a blank Memory Card is the input; importing that card to other Wormholes marks them as outputs (`setOutput(true)` in `importSettings`) and assigns the same frequency.
- **Still one click per output Wormhole.** There is no label registry or GUI frequency list on the Wormhole itself; the setting lives on the Memory Card. This is the main thing it does **not** simplify compared with AE2 P2P.

> [!info] Sourced — pairing
> `assets/crazyae2addons/ae2guide/crazyguide/wormhole.md` ("Pairing" section); `logic/wormhole/WormholeP2PInteractionLogic.class` (`handleMemoryCard`, `exportSettings` writing `myType`/`wormhole`/`myFreq`/`colorCode`, `importSettings` reading `myFreq` and calling `setOutput(true)` + `P2PService.updateFreq`); `logic/wormhole/WormholeP2PConnectionManager.class` (`updateConnections` grid equality check); `mixins/accessors/P2PTunnelPartAccessor.class` (`setOutput`).

## Channels and controller faces

Channel-wise the Wormhole has the **same two-node structure as an ME P2P tunnel** (`WormholeP2PTunnelPart`):

- Its **outer node** (exposed on the part's front side, facing the block in front) has `GridFlags.DENSE_CAPACITY` + `CANNOT_CARRY_COMPRESSED` → **32 channels** in the pack's default channel mode. `getExternalFacingNode()` returns it, and `getExternalCableConnectionType()` returns `DENSE_SMART`.
- Its **main node** (the part on the cable network) has `REQUIRE_CHANNEL` + `COMPRESSED_CHANNEL` → **1 channel** on its cable (default `nestedP2psEnabled = false`; when nested P2P is enabled the main node's flag changes to `DENSE_CAPACITY`).
- `WormholeP2PConnectionManager.updateConnections` calls `GridHelper.createConnection(input.getExternalFacingNode(), output.getExternalFacingNode())` for each output — the same grid-connection call `MEP2PTunnelPart` uses to move channels between the outer nodes.

So the Wormhole can do the same controller-face job as an ME P2P tunnel: an input placed directly against a controller face presents a 32-channel dense outer node while costing only 1 channel on the cable behind it; **8 Wormholes on a normal cable** (8 channels) can harvest **8 controller faces × 32 = 256 channels** (**My inference** on the arithmetic; node flags and guide numbers are sourced). See [[Channels and large networks#Controller faces and P2P]] for the full face-utilisation picture. Each Wormhole still consumes 1 channel and 2.0 power per tick, and multiple outputs share the single input's 32-channel outer capacity.

> [!info] Sourced — channels
> `net/oktawia/crazyae2addons/parts/p2p/WormholeP2PTunnelPart.class` (constructor flag setup; `getExternalFacingNode`; `getExternalCableConnectionType`); `logic/wormhole/WormholeP2PConnectionManager.class` (`GridHelper.createConnection` between external-facing nodes); `assets/crazyae2addons/ae2guide/crazyguide/wormhole.md` ("The Wormhole needs one channel either way"; nested P2P section); `config/crazyae2addons-common.toml` (`nestedP2psEnabled = false`); `appliedenergistics2-forge-15.4.12.jar` `appeng/parts/p2p/MEP2PTunnelPart.class` (same outer/main flags and connection pattern), `appeng/me/GridNode.class` (`getMaxChannels`).

## Remote interactions and teleportation

- **Remote interaction:** right-clicking a paired Wormhole runs that click on the block the far side faces, with whatever you are holding — opens remote GUIs, flips levers/buttons, and interacts with machines. A Memory Card and an Ender Pearl are the two exceptions (they do their own thing on a Wormhole). While a remote GUI is open the distance check follows the far block, so the screen stays open if you walk away or change dimension. The far side must be in a loaded, ticking chunk. Config: `remoteInteractionsEnabled = true`.
- **Teleportation:** right-clicking a paired Wormhole while holding an Ender Pearl puts you at the block the other side faces, looking away from it. The pearl is consumed unless you are in Creative; other dimensions are fine while the target chunk is loaded and ticking. Config: `teleportationEnabled = true`.
- **Nested tunnels:** `nestedP2psEnabled = false` by default; while off, the Wormhole refuses to carry another P2P tunnel's channels the same way a vanilla ME P2P tunnel does. Turning it on lets P2P tunnels run through the Wormhole; the Wormhole still needs one channel either way. Config: `enabled = true`.

> [!info] Sourced — remote and teleport
> `assets/crazyae2addons/ae2guide/crazyguide/wormhole.md` ("Remote interactions", "Teleportation", "Nested tunnels"); `logic/wormhole/WormholeP2PInteractionLogic.class` (`onPartActivate`: Memory Card handling, Ender Pearl check `Items.ENDER_PEARL`, `WormholeAnchor` for remote GUI, block state `use` on far block); `config/crazyae2addons-common.toml` `[features.wormhole]`.

## Recipe and config in Project Infinity

- **Recipe:** `data/crazyae2addons/recipes/fabrication/wormhole.json` is a `crazyae2addons:fabrication` recipe made in the **Recipe Fabricator** (`crazyae2addons:recipe_fabricator`):
  - 1× `ae2:me_p2p_tunnel`
  - 1× `ae2:item_p2p_tunnel`
  - 1× `ae2:fluid_p2p_tunnel`
  - 1× `ae2:fe_p2p_tunnel`
  - 1× `minecraft:nether_star`
  - 4× `minecraft:diamond`
  - → 1× `crazyae2addons:wormhole`
- **Pack config:** `config/crazyae2addons-common.toml` has `[features.wormhole]` **enabled** with teleportation, all capability proxies, merged proxying and remote interactions **true**, and `nestedP2psEnabled = false`.
- **Not removed by the pack:** searching `kubejs/` finds no removal or replacement of the Wormhole recipe; `kubejs/server_scripts/mods_recipes/crazyae2addons/add_fabrication.js` only adds an `infinity_9_block → infinity_9` fabrication recipe. (Read 25 Dec 2026 against pack 0.0.53.3.)

> [!info] Sourced — recipe and config
> `crazyae2addons-3.2.5-all.jar` `data/crazyae2addons/recipes/fabrication/wormhole.json`, `assets/crazyae2addons/ae2guide/crazyguide/recipe_fabricator.md`; `config/crazyae2addons-common.toml` lines under `[features.wormhole]`; `kubejs/server_scripts/mods_recipes/crazyae2addons/add_fabrication.js`; `kubejs/server_scripts/recipe_change/` (no Wormhole removal).

## Does it help with high machine counts?

**Yes for tunnel count and machine visibility; no for Memory Card pairing itself.**

What it genuinely improves:

- **One tunnel for every capability of a machine.** Instead of an item P2P tunnel + a fluid P2P tunnel + an FE/EU P2P tunnel per machine (each needing its own card setup), one Wormhole part covers all of a machine's capabilities at once.
- **Many machines as one merged handler.** Put an input Wormhole where your logistics/AE2 side needs it and put output Wormholes on the machines (one frequency group, one card): the input sees the output-side inventories merged into one inventory, tanks into one tank, energy buffers into one buffer (pack default `mergedCapabilityProxyEnabled = true`). A single item/fluid-aware block or bus arrangement on the input side can then treat the whole bank as one storage.
- **Remote access for free.** Right-clicking a Wormhole opens the far machine's GUI; an Ender Pearl teleports you there. Handy for large, remote or cross-dimensional machine rooms.
- **Same channel trick as ME P2P.** 32-channel outer node against a controller face, 1-channel main node on its cable; 8 Wormholes on a normal cable → 256 channels from 8 faces. So it can be your P2P channel carrier *and* a capability proxy at the same time.

What it does **not** solve:

- **Pairing is still per-output Memory Card work.** There is no label, GUI channel picker or auto-pairing. You right-click the input with a card, then right-click every output Wormhole with the same card. It removes the Shift step on the input compared to vanilla P2P, not the click per output.
- **Every output Wormhole is a 1-channel device on its network** (and draws 2.0/t), and its main node must be on the same ME network as the input; the 32 channels on an input are shared by all its outputs.
- **No load balancing for items/fluids.** Insertion goes to the first reachable output in order and never splits between outputs. If you need even distribution across a machine bank, the same mod has **Round Robin Item/Fluid P2P Tunnels** (separate `[features.roundRobinP2p]` config, enabled) instead of a Wormhole.
- **Nested P2P is off by default**, so a Wormhole cannot carry another P2P tunnel's channels in this pack unless you change `nestedP2psEnabled`; it does not collapse a whole existing P2P tree into one wormhole.
- **It still has the P2P topology.** It is a P2P tunnel, not a channel-free or bus-free solution; its advantage is one part and one frequency group covering every capability of the block in front.

> [!info] Sourced — assessment
> The mechanic claims come from the guide and classes cited above (`wormhole.md`, `WormholeP2PTunnelPart`, `WormholeP2PConnectionManager`, `WormholeP2PCapabilityProxy`); the comparison to item/fluid/FE P2P tunnels uses AE2's `p2p_tunnels.md` (separate tunnel types for each resource) and `config/crazyae2addons-common.toml` (`[features.roundRobinP2p]` `itemEnabled = true`, `fluidEnabled = true`). "8 Wormholes on a normal cable = 256 channels" and "one Wormhole replaces item/fluid/FE P2P tunnels" are **My inference**.

## Sources

| Source | Supports |
|---|---|
| `crazyae2addons-3.2.5-all.jar` (local instance) | `assets/crazyae2addons/ae2guide/crazyguide/wormhole.md`; `recipe_fabricator.md`; `data/crazyae2addons/recipes/fabrication/wormhole.json`; `parts/p2p/WormholeP2PTunnelPart.class`; `logic/wormhole/{WormholeP2PConnectionManager,WormholeP2PCapabilityProxy,WormholeP2PInteractionLogic}.class`; `mixins/accessors/P2PTunnelPartAccessor.class`; `META-INF/mods.toml` (`crazyae2addons` 3.2.5) |
| `config/crazyae2addons-common.toml` (local instance) | `[features.wormhole]` (`enabled = true`, `teleportationEnabled = true`, `nestedP2psEnabled = false`, item/fluid/FE/EU/other/merged proxy flags, `remoteInteractionsEnabled = true`); `[features.roundRobinP2p]` |
| Pack kubejs (local instance) | `kubejs/server_scripts/mods_recipes/crazyae2addons/add_fabrication.js` (only an `infinity_9` fabrication recipe); no Wormhole recipe removal in `kubejs/server_scripts/recipe_change/` |
| `appliedenergistics2-forge-15.4.12.jar` (local instance) | `assets/ae2/ae2guide/items-blocks-machines/p2p_tunnels.md` (ME P2P channel splitting and linking); `appeng/parts/p2p/MEP2PTunnelPart.class` (same outer/main node flags and `GridHelper.createConnection` pattern); `appeng/me/GridNode.class` (`getMaxChannels`) |

## Related

- [[Channels and large networks]] — channel arithmetic, controller-face utilisation and the P2P split-node explanation
- [[Applied Energistics]] — AE2 hub
- [[Subnets]] — subnet guide (where P2P tunnels and quartz fiber fit)
- [[ME Drives and bulk storage]] — the 4,752-drive storage plan
- [[Index for agents]] — where answers live in the vault
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
