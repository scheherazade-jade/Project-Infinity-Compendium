---
type: reference
title: Channels and large networks
summary: "How to supply thousands of channels on one AE2 network in Project Infinity: the 4,752-drive arithmetic, controller faces and dense-cable trees, what P2P does and does not solve, the pack's wireless and channel-saving options, channel modes, and when subnets are actually needed."
keywords:
  - channels
  - ae2 channels
  - channel capacity
  - dense cable
  - me controller
  - controller faces
  - p2p
  - me p2p tunnel
  - subnets
  - subnetworks
  - wireless transceiver
  - labeled wireless transceiver
  - channel card
  - me wireless connector
  - me wireless hub
  - quantum network bridge
  - neoecoae
  - eco storage system
  - channel mode
  - 4752 drives
  - ae2
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - mod/ae2
  - mod/neoecoae
  - ae2
  - guide
  - channels
  - networking
---

# Channels and large networks

> [!abstract] In one line
> How to supply thousands of channels on one AE2 network in Project Infinity: the 4,752-drive arithmetic, controller faces and dense-cable trees, what P2P does and does not solve, the pack's wireless and channel-saving options, channel modes, and when subnets are actually needed.

This note answers two questions for a very large single AE2 network in Project Infinity 0.1 — **is P2P the only way** to run thousands of channel-using devices, and **are subnets required** — using the case of **4,752 ME Drives** plus room for machines and autocrafters. Nothing here was measured in a running world; the numbers come from the AE2 guide and the 0.0.53.3 jars/config, and arithmetic is labelled **My inference**.

## On this page

- [[#At a glance]]
- [[#The channel arithmetic for 4,752 drives]]
- [[#Single-network designs without P2P]]
- [[#What P2P does and does not do]]
- [[#Controller faces and P2P]]
- [[#Wireless and channel-saving options in this pack]]
- [[#Are subnets required?]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Question | Short answer |
|---|---|
| Are P2P networks the only option for very high device counts on one AE2 network? | **No.** Channels come from the **ME Controller** (32 per face) and are carried by dense cables (32 each), P2P tunnels (32 each) and wireless dense links (32 each). P2P compresses/relocates channel transport; it does not create channels. A plain controller + dense-cable tree can carry 4,752 drives, and this pack also has wireless dense-cable alternatives and a one-channel storage multiblock. |
| Will I be forced to use subnets? | **No.** A subnet is optional — useful to restrict which devices see which storage or to save channels (for example a pattern provider feeding an interface + storage buses). A single controller-based network can hold the drives, machines and autocrafting CPUs without any subnet. |
| How do I use every controller face without wasting channels? | Give each exposed controller face its own **dense-capacity connection** (dense cable, P2P outer node, wireless transceiver, etc.). A dense-cable node is 32 channels no matter how many controller faces touch it, so two faces sharing one dense cable (or one cable block in a concave corner touching two faces) only yield 32 — the other face is lost. **P2P is the only part that puts a separate 32-channel dense node on each controller face while charging just 1 channel to the cable behind it:** 8 P2P inputs on one normal cable → 8 faces × 32 = **256 channels**. Without P2P, one dense cable branch per face also uses every face, at the cost of one dense cable run per face. |
| How many channels do 4,752 drives use? | **4,752** — each ME Drive sets `GridFlags.REQUIRE_CHANNEL` and takes **1** channel regardless of its 10 or 20 slots. At default channel mode that is **149 × 32-channel links** (149 × 32 = 4,768, 16 spare) (**My inference**). |
| Pack channel mode | **`default`** (`config/ae2/common.json`): normal cable **8**, dense cable **32**, controller **32 per face**, ad-hoc network **8** devices. AE2 also has `x2`, `x3`, `x4` and `infinite` channel modes (config or `/ae2 channelmode`), but the pack ships `default`. |
| Wireless alternative to P2P | **extendedae_plus Wireless Transceiver** and **Labeled Wireless Transceiver**: master/slave wireless dense links (their node has `GridFlags.DENSE_CAPACITY` → **32 channels** at default mode), cross-dimensional in this pack's config, no Memory Card pairing; the Labeled version pairs by a typed **label**. **100 AE/t** idle per transceiver. |
| One-channel storage option | **NeoECOAE ECO Storage System**: a multiblock (controller + `eco_drive`s + interface + cells) whose blocks are `MULTIBLOCK` + `REQUIRE_CHANNEL`; AE2 counts the whole multiblock as **1 channel**, however many ECO drives it holds. It does not use the 4,752 ME Drives. |

> [!info] Sourced
> `appliedenergistics2-forge-15.4.12.jar` → `assets/ae2/ae2guide/ae2-mechanics/{channels,subnetworks}.md`; `assets/ae2/ae2guide/items-blocks-machines/{controller,p2p_tunnels,quantum_bridge}.md`; `appeng/blockentity/storage/DriveBlockEntity.class` (`GridFlags.REQUIRE_CHANNEL`); `appeng/me/GridNode.class` (`getMaxChannels`: 8 or 32 × channel-mode factor); `appeng/api/networking/pathing/ChannelMode.class`; `appeng/server/subcommands/ChannelModeCommand.class`; `appeng/me/pathfinding/PathingCalculation.class` (`multiblocksWithChannel`); `config/ae2/common.json` (`"channels": "default"`). `extendedae_plus-1.6.4.jar` → `assets/extendedae_plus/ae2guide/introduction/devices/{wireless_transceiver,labeled_wireless_transceiver}.md`, `items/channel_card.md`; `com/extendedae_plus/content/wireless/WirelessTransceiverBlockEntity.class` (`GridFlags.DENSE_CAPACITY`); `config/extendedae_plus.yaml` (`wirelessCrossDimEnable`, `wirelessTransceiverIdlePower: 100.0`). `neoecoae-20.5.10.jar` → `assets/neoecoae/ae2guide/neoecoae_intro/storage_system.md`; `cn/dancingsnow/neoecoae/blocks/entity/NEBlockEntity.class` (`MULTIBLOCK` + `REQUIRE_CHANNEL` + `IGridMultiblock`).

## The channel arithmetic for 4,752 drives

- **One channel per drive.** AE2's channel rule is one channel per channel-using device; `DriveBlockEntity`'s node sets `GridFlags.REQUIRE_CHANNEL`. The Extended Drive uses the same `DriveBlockEntity` node, so 4,752 drives need **4,752 channels**.
- **Pack mode is `default`.** `config/ae2/common.json` sets `"channels": "default"`. In default mode normal cables and full-block devices pass **8** channels, dense cables pass **32**, and the controller provides **32 per face**; an ad-hoc network (no controller) supports only **8** channel-using devices.
- **Dense-link count:** `ceil(4,752 ÷ 32) = 149` dense-cable links (148 carry 32, the last carries 16; 149 × 32 = **4,768**, 16 spare). If the drives sit on normal-cable spurs of 8, that is `4,752 ÷ 8 = 594` spurs of 8. (**My inference**.)
- **Faces for other devices:** every interface, import/export bus, storage bus, pattern provider and terminal takes 1 channel; a complete crafting CPU multiblock takes **1** channel (`CraftingBlockEntity` is `MULTIBLOCK` + `REQUIRE_CHANNEL`, counted once by `PathingCalculation`). Add desired spare channels before dividing by 32:

| Channels wanted for other devices | Total channels | Controller faces at 32 each (My inference) |
|---:|---:|---:|
| 0 | 4,752 | **149** (4,768 capacity) |
| 500 | 5,252 | **165** (5,280) |
| 1,000 | 5,752 | **180** (5,760) |
| 1,500 | 6,252 | **196** (6,272) |

- **Do not route channels through drives.** Full-block devices (drives included) pass only **8** channels through themselves. Run a dense cable as the backbone and tap drives off it with normal-cable spurs of at most 8 drives (or tap drives directly off the dense line so no drive is used as a conduit). AE2's channels guide warns to keep networks tree-like and avoid loops/ambiguous shortest paths; **smart dense cables** show usage per cable.

## Single-network designs without P2P

**A large controller + dense cable tree needs no P2P and no subnet.**

- **Controller limits:** one controller multiblock per network; each controller block supplies **32 channels per face**; the multiblock must fit within **7 × 7 × 7** (`ControllerValidator` checks the bounding box) and no controller block may be the middle of a straight line on more than one axis (`hasControllerCross` — no solid 2×2×2 blocks or 2-axis crosses).
- **Worked controller example (My inference):** a 49-block tree inside 7×7×7 — a 7-block spine, four 6-block teeth on one axis at every other spine block, three 6-block teeth on the other axis between them — passes the validator and exposes **198 faces**. At 32 channels per face that is **6,336 channels**: the 4,752 drives plus **1,584 channels** for machines and autocrafters.
- **Wiring:** run a dense cable from each used face; on a flat drive wall a dense cable serves up to 32 drives (1 channel each). 149 of the 198 faces cover the drives, leaving 49 faces (49 × 32 = 1,568 channels) plus the 16 spare on the last drive line. Each controller face must meet a dense-capacity connection (dense cable, P2P tunnel or wireless transceiver node) to use its 32 channels — a normal cable on that face still carries only 8.
- **Room for other devices:** a single network can host the controller, the drive wall and your machines; interfaces, pattern providers, buses and terminals each take 1 channel and a whole crafting CPU multiblock takes 1. Use smart dense cables or the **ME Network Analyzer** to see where channels go.

## What P2P does and does not do

- **Capacity:** an ME P2P tunnel carries **32 channels** per linked pair — AE2's channels guide names dense cable, the ME P2P tunnel and the Quantum Network Bridge as the only things that transmit 32. Its outer node has `GridFlags.DENSE_CAPACITY` + `CANNOT_CARRY_COMPRESSED`; its main node is `REQUIRE_CHANNEL` + `COMPRESSED_CHANNEL`.
- **Cost and limits:** each P2P tunnel input/output takes **1 channel**; multiple outputs split the input's channels (not duplicate them); and ME P2P tunnel channels cannot pass through another ME P2P tunnel, so you cannot nest them to multiply channels.
- **Linking is the Memory Card step:** shift-right-click the input with a Memory Card to generate a new linking frequency, then right-click the output to paste it (shift-right-click can also copy upgrade cards/settings). Multiple outputs can share one input, but the channels split between them.
- **It does not add channels.** P2P is a transport/compression tool: 4,752 channels still have to be supplied by controller faces (149 × 32) and carried by 32-channel links. P2P is useful to squeeze those 32-channel bundles through thin cable or across obstacles.
- **Subnet in the guide's example:** AE2's own compact-channel P2P example puts its P2P tunnels on a dedicated **quartz-fiber-powered subnet**, noting the tunnels' own 1-channel cost then does not use main-network channels. That is a design trick, not a requirement.
- **Tracking tip:** the **ME Network Analyzer** (`ae2netanalyser:network_analyser`, AE2NetworkAnalyzer 1.20-1.0.6) has a **P2P** display mode that shows only ME P2P links, plus node/link channel numbers (hidden in Infinity channel mode).

## Controller faces and P2P

**The controller face rule.** An exposed controller face can connect to one adjacent block or cable. The controller block's node has `CANNOT_CARRY` + `DENSE_CAPACITY`, and AE2's pathing limits channels by the node the channel leaves the controller through: a dense-capacity node (`GridNode.getMaxChannels()` = 32 × channel-mode factor, 32 in the pack's default mode) can carry 32 channels, a normal node 8. So each face wires to one dense-capacity connection — a dense cable, a P2P outer node, a wireless transceiver node, etc. — and gets up to 32 channels in default mode.

- **Where a face is wasted:** when two controller faces feed the **same** 32-channel bottleneck — for example a single dense cable block in a concave corner touching two controller faces, or two dense branches that merge back into one dense cable before reaching devices. Two dense branches that stay separate each carry 32, so two faces give 64 without P2P.
- **Without P2P, full utilisation is a layout choice:** run one dense cable branch from each exposed face (each branch's first dense cable node starts its own 32-channel bottleneck; `GridNode.setControllerRoute` resets `highestSimilarAncestor` at the controller). Do not connect those branches together downstream. The cost is one dense cable run per face — for 4,752 drives and a 198-face controller example that is 149 dense runs, as in [[#Single-network designs without P2P]]. Avoid concave two-face pockets in the controller shape if you do not want to lose a face.
- **What P2P adds — the only part with a split node:** an ME P2P tunnel part has **two** grid nodes (`MEP2PTunnelPart`):
  - the **outer node** (the side facing the block in front of the tunnel, i.e. the controller face when placed directly against the controller) has `GridFlags.DENSE_CAPACITY` + `CANNOT_CARRY_COMPRESSED` → **32 channels** (default mode), exposed only on the host side; `getExternalFacingNode()` returns it;
  - the **main node** (on the cable the tunnel sits on) has `REQUIRE_CHANNEL` + `COMPRESSED_CHANNEL` → it costs **1 channel** on that cable.
  So one P2P tunnel input against a controller face takes **32 channels from the face** while occupying only **1 channel** on the cable behind it. A **normal cable carries 8 channels**, so it can host **8 P2P inputs** → 8 controller faces × 32 = **256 channels** (the AE2 P2P guide's own compact-channel example says 8 ME P2P inputs take 256 channels from the controller, each tunnel input/output takes 1 channel, and the tunnels can sit directly against a controller). (**My inference** for the arithmetic; the node flags and the guide's numbers are sourced.)
- **Concave corner:** a single cable block adjacent to two controller faces can hold only one dense cable node (32 channels) — losing one face's 32. Two P2P tunnel parts can sit on **two sides of that one cable block**, one facing each controller face: each has its own 32-channel outer node, so both faces are used (64 channels through two P2P links) while the shared cable carries only their 2 main-node channels. This is the cleanest case where P2P recovers a face that a plain cable cannot.
- **P2P main-node side is its own network:** the cable holding the P2P main nodes is an ME network segment with 1-channel devices. An ad-hoc (controller-less) network allows 8 channel-using devices; a normal cable carries 8 channels; a dense cable carries 32. So 8 P2P inputs fit a controller-less subnetwork or a normal cable; more than 8 on one shared cable needs a controller on that network or separate cable groups. The guide's compact example powers its 8-tunnel subnet over a quartz fiber so those 8 overhead channels are not charged to the main network (optional).
- **No other block has the split:** dense cable, Quantum Network Bridge, ExtendedAE ME Wireless Connector/Hub and extendedae_plus Wireless Transceiver/Labeled Wireless Transceiver each expose a single `DENSE_CAPACITY` node (32 × mode factor) — one face-sized connection per node, so none of them can harvest several controller faces through one shared 32-channel node. [[CrazyAE2Addons Wormhole|CrazyAE2Addons' Wormhole]] (`crazyae2addons:wormhole`) is the only other item with the same outer `DENSE_CAPACITY` / 1-channel main-node split, and it is itself a **P2P tunnel** (`extends P2PTunnelPart`); it needs 1 channel either way and its `nestedP2psEnabled` is `false` by default, so like the ME P2P tunnel it refuses nested P2P channels. So for maximising controller faces per cable, **P2P tunnels are the only mechanism in the pack**.
- **Pack scan — no hidden addon solution:** a scan of every AE2-adjacent jar in the pack for `DENSE_CAPACITY`, `GridNode`, `ChannelMode` and `getMaxChannels` references found no block or part that feeds several controller faces through one cable node or raises a face's channel supply: the only `DENSE_CAPACITY` users are AE2's dense cable, controller, ME P2P tunnel and Quantum Network Bridge; ExtendedAE's ME Wireless Connector/Hub; extendedae_plus's Wireless and Labeled Wireless Transceivers; and CrazyAE2Addons' Wormhole. NeoECOAE's storage/crafting multiblocks use `MULTIBLOCK` + `REQUIRE_CHANNEL` (one channel per multiblock), not extra controller-face capacity. So for a one-block concave controller corner, P2P (or the Wormhole, which is itself a P2P tunnel) is the only in-pack way to use both faces without changing the controller shape or the channel mode.
- **Channel modes change the numbers:** `GridNode.getMaxChannels()` multiplies the dense/normal node capacity by the channel-mode factor, so in `x2`/`x3`/`x4` a dense-cable face and a P2P outer node carry **64/96/128** channels instead of 32 (My inference; the factor is in `ChannelMode`), while the P2P main node's 1-channel overhead stays cheap. `infinite` removes the limit. The pack ships `default`.

> [!info] Sourced — controller faces and P2P
> `appliedenergistics2-forge-15.4.12.jar` → `appeng/blockentity/networking/ControllerBlockEntity.class` (`CANNOT_CARRY` + `DENSE_CAPACITY`, `DENSE_SMART` connection type); `appeng/me/GridNode.class` (`getMaxChannels`, `setControllerRoute` resetting `highestSimilarAncestor`); `appeng/parts/p2p/MEP2PTunnelPart.class` (outer node `DENSE_CAPACITY` + `CANNOT_CARRY_COMPRESSED`; main node `REQUIRE_CHANNEL` + `COMPRESSED_CHANNEL`; `getExternalFacingNode`); `appeng/parts/p2p/P2PTunnelPart.class` (`main` `REQUIRE_CHANNEL`); `assets/ae2/ae2guide/items-blocks-machines/p2p_tunnels.md` ("8 ME P2P inputs take 256 channels (8*32)", "each P2P tunnel input or output takes 1 channel", "P2P tunnels can be placed directly against a controller", channels split across outputs); `assets/ae2/ae2guide/ae2-mechanics/channels.md` (8/32 capacities, controller 32 per face); `appeng/api/networking/pathing/ChannelMode.class`. `crazyae2addons-3.2.5-all.jar` → `net/oktawia/crazyae2addons/parts/p2p/WormholeP2PTunnelPart.class` (outer `DENSE_CAPACITY` + `CANNOT_CARRY_COMPRESSED`; main `REQUIRE_CHANNEL` + `COMPRESSED_CHANNEL`/`DENSE_CAPACITY`), `config/crazyae2addons-common.toml` `[features.wormhole] nestedP2psEnabled = false`, guide `crazyguide/wormhole.md` ("Wormhole needs one channel either way"; refuses another tunnel's channels while nested P2P is off). Pack-wide class scan: all AE2-adjacent jars in `mods/` (appliedenergistics2, ExtendedAE, extendedae_plus, megacells, mae2, neoecoae, crazyae2addons, insaneae2addons, ae2omnicells, AdvancedAE, exported AE addon set) searched for `DENSE_CAPACITY`/`GridNode`/`ChannelMode`/`getMaxChannels`; only the listed blocks/parts matched.

## Wireless and channel-saving options in this pack

### Wireless Transceiver and Labeled Wireless Transceiver (ExtendedAE Plus)

- `extendedae_plus:wireless_transceiver` is a master/slave wireless channel link: one **master** on the source network, **slaves** where the channels are needed; **one master can serve multiple slaves**; it works cross-dimensionally (both chunks must stay loaded). Right-click empty hand toggles master/slave; shift-right-click / shift-left-click change frequency; wrench right-click locks setting; Quartz Cutter renames it; Jade shows its state.
- Its managed node sets `GridFlags.DENSE_CAPACITY`, so `GridNode.getMaxChannels()` gives it **32 channels** at default mode — it is a **wireless dense cable**, not an unlimited source. The 32 channels are shared across a master's slaves, so 4,752 channels still means **149 × 32-channel links** (149 masters, each with at least one slave) (**My inference**). What it removes is the physical cable and the Memory Card pair-tracking.
- **Labeled Wireless Transceiver** (`extendedae_plus:labeled_wireless_transceiver`) adds a **label network**: type a label in its GUI to register/fetch a unique channel; every device with that label joins the same channel, with placer/FTB-team ownership isolation. This avoids per-pair frequency tuning. Cross-dimensional, same as the plain transceiver.
- **Config:** `config/extendedae_plus.yaml` has `wirelessCrossDimEnable: true`, `wirelessMaxRange: 256.0` and `wirelessTransceiverIdlePower: 100.0`. `WirelessSlaveLink` skips the same-dimension and range checks when cross-dim is enabled, so in this pack the link is limited by loaded chunks rather than range (code read); each transceiver draws **100 AE/t**, so 149 master + 149 slave transceivers would idle at **29,800 AE/t** (**My inference**).
- **Getting one:** `kubejs/server_scripts/recipe_change/remove_recipes.js` line 365 removes the default `extendedae_plus:wireless_transceiver` recipe; the pack adds an **endgame Extended Crafting shaped-table recipe** in `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/wireless_transeiver.js` (recipe id `extendedae_plus:wireless_transceiver4`). The Labeled variant is crafted from **1 Wireless Transceiver + 4 paper + 4 emerald**; the Channel Card from **1 Advanced Card + 1 Wireless Transceiver**.

### Channel Card (ExtendedAE Plus)

- `extendedae_plus:channel_card` is an upgrade card that gives a **compatible device** the slave-end wireless connection to a Wireless Transceiver master on the same frequency and owner — no cable to the device.
- **Supported devices:** ME Interface, Import Bus, Export Bus, Storage Bus and Pattern Provider, plus their ExtendedAE variants (the jar's mixins also patch AdvancedAE pattern providers). It is **not** listed for ME Drives.
- Bind ownership by shift-left-clicking empty air with the card, then right-click to raise its frequency and shift-right-click to lower it. The device still uses its own channel; the card only removes the cable run.

### ME Wireless Connector and ME Wireless Hub (ExtendedAE)

- `expatternprovider:wireless_connect` links two networks **like a Quantum Network Bridge** (range-limited, no cross-dimension); `expatternprovider:wireless_hub` works the same way but connects up to **8** hubs/connectors. Link them by clicking both with the **ME Wireless Setup Kit** (`wireless_tool`; sneak-click clears it); the Advanced Setup Kit can queue links. Colouring works with the Color Applicator; power cost grows with distance (each Energy Card cuts it 10%).
- `TileWirelessConnector` and `TileWirelessHub` set `GridFlags.DENSE_CAPACITY`, so each connector/hub node is a **32-channel** dense-capacity node like a dense cable; a one-to-one connector pair therefore carries up to 32 channels, and the hub's 8 ports share its one 32-channel node (**My inference**). Config `config/expatternprovider-common.toml` sets the connector `range = 1000.0`. The connector/hub recipes are not removed by the pack.
- Use it to join a remote drive hall to the controller without a long dense-cable run; it does not increase channels per link.
- **Server-tick cost (lag):** `TileWirelessConnector` and `TileWirelessHub` both implement `ServerTickingBlockEntity`, so each loaded block entity gets a `serverTick()` call every tick. In steady state the connector's tick is one boolean check (`updateStatus`) and returns; the hub loops over its 8 ports checking the same flag and returns unless a port was dirty. The heavier work runs only when `updateStatus` is set (placement/load, frequency change, main-node state change): `WirelessConnect.updateStatus()` looks up the partner by frequency in AE2's `Locatables` registry (O(1), no world scan), checks distance/active state/same dimension/range, and creates or destroys a single persistent `IGridConnection` held in a `ConnectionWrapper`; the partner position is cached in `CacheHolder`. There is no per-tick block scan, frequency search or connection rebuild, and `markForUpdate()` runs only on those status updates. Each connector also registers a Forge `LevelEvent.Unload` listener for cleanup. **My inference:** the per-tick CPU cost is negligible compared with grid pathing or machine ticking, but not zero — a plain cable has no ticking block entity, no grid connection object and no idle AE draw.
- **AE power cost:** an unconnected connector draws `wireless_connector_power_multiplier` (pack value `1.0`); when connected its idle draw is `max(1, max(d, e) × ln(max(d, e)) × (1 - discount)) × multiplier`, where `d` is distance, `discount` is 0.1 per Energy Card (+0.2 per MEGA Cells Greater Energy Card); the node's idle power is set by `updatePowerUsage()`. Both ends of a link pay their own connector's draw, so short hops are cheap in AE/t but not free. Config: `config/expatternprovider-common.toml` `range = 1000.0` (max link range, 10–10000) and `wireless_connector_power_multiplier = 1.0`. (**My inference** on total cost: calibrate against your network's AE buffer.)
- **Practical advice for a 100-player server:** for short runs plain cable is still strictly lighter and cheaper (no BE tick, no extra grid connection, no idle AE/t), so use cable for routine short links if you are optimising; using ExtendedAE wireless connectors/hubs for the occasional lazy link or long/cross-base connection is fine and will not meaningfully lag the server by itself. Avoid hundreds of idle connectors replacing trivial cable runs, and avoid repeatedly re-tuning/breaking links (each change triggers `updateStatus()`, a block update and grid topology recalculation). The bigger lag levers are the size of the AE grid (path recalculation on changes) and the machines themselves, not this boolean idle tick.

> [!info] Sourced — wireless connector/hub performance
> `ExtendedAE-1.20-1.4.22-forge.jar` → `TileWirelessConnector` / `TileWirelessHub` (`implements ServerTickingBlockEntity`; `serverTick()` checks `updateStatus`; hub loops 8 ports); `WirelessConnect` (`Locatables.CONNECTORS` registry, `ConnectionWrapper`, `updateStatus()`, `isActive`, distance, `onUnload` event-bus registration); `CacheHolder.class`; `TileWirelessConnector.updatePowerUsage()` and `calculateDisc()` (Energy Card / MEGA Greater Energy Card discounts); `EPPConfig.wirelessMaxRange` / `wirelessPowerMultiplier`; `config/expatternprovider-common.toml` (`range = 1000.0`, `wireless_connector_power_multiplier = 1.0`).

### Quantum Network Bridge (AE2 native)

- Carries **32 channels total** regardless of how cables attach to its faces, over infinite distance and across dimensions, like a wireless dense cable. Build one Quantum Link + 8 Quantum Ring on each side; both sides must be chunkloaded, and each Quantum Link chamber holds one **Quantum Entangled Singularity** (guide).

### NeoECOAE ECO Storage System — one channel for the whole multiblock

Full guide: [[NeoECOAE ECO Storage System]].

- The NeoECOAE **ECO Storage System** is an extensible multiblock: a storage controller (`storage_system_l4/l6/l9`), `eco_drive`s in a row, a `storage_interface`, energy cells, heat sinks and casing. The guide lists cells by tier with base capacities **16 MiB** (L4), **64 MiB** (L6) and **256 MiB** (L9) per cell, and cells exist for items plus other key types.
- Every one of those blocks' entities extends `NEBlockEntity`, whose mandatory node flags are **`MULTIBLOCK` + `REQUIRE_CHANNEL`** and which registers an `IGridMultiblock` service. AE2's `PathingCalculation` skips extra channel checks for nodes in `multiblocksWithChannel` once a `MULTIBLOCK` node has been given one channel, so a formed ECO storage system costs **1 channel** however many drives it contains (**My inference** from the code; this is AE2's normal multiblock behaviour).
- This is the big channel-saving lever if you are willing to replace the 4,752 ME Drives with ECO drives/cells: one channel for the whole storage system versus 4,752 for the drives. The L9 tier is the top controller (256 MiB cells, 1,000,000,000 AE energy cells, infinite storage domain); see [[NeoECOAE ECO Storage System]].

### Channel modes (config choice, not an item)

- The pack ships `"channels": "default"`. AE2's `ChannelMode` enum also has **`x2`** (ad-hoc 16, cable factor 2), **`x3`** (24, 3), **`x4`** (32, 4) and **`infinite`** (2,147,483,647 ad-hoc channels; cable capacity not limiting). `GridNode.getMaxChannels()` returns 8 or 32 × the cable factor, or `Integer.MAX_VALUE` in `infinite`. The `/ae2 channelmode` command exists (`ChannelModeCommand`).
- `x4` would make a normal cable 32 and a dense cable 128 (**My inference**); `infinite` removes the channel limit entirely. Changing the mode changes the pack's shipped config; everything else in this note assumes the shipped `default` mode.

## Are subnets required?

**No.** AE2's subnetwork guide defines a subnet as any separate ME network that supports the main one or does a small task; its two main uses are (1) restricting which devices can see which storage and (2) saving channels on the main network (for example one pattern provider on the main network pushing into an interface on a subnet, with storage buses feeding many machines for 1 channel instead of one pattern provider per machine). A **quartz fiber** carries power between networks without joining them, and different cable colours only stop cables connecting — colour is not a subnet by itself.

- **For the 4,752 drives:** they are ordinary storage devices on the main network. One controller and a dense-cable tree (or wireless dense links) serves them; no subnet is involved.
- **Where a subnet helps:** machine arrays that benefit from one interface + many storage buses, a farm output that should not dump into main storage, or a small quartz-fiber-powered network for P2P tunnel overhead (the guide's compact-channel example). Those are optional design choices.
- **Limit to remember:** a network without a controller is ad-hoc and holds only **8** channel-using devices (in default mode); the main network with thousands of devices needs a single controller. Subnets are usually small ad-hoc networks of 8 or fewer devices.

## Sources

| Source | Supports |
|---|---|
| `appliedenergistics2-forge-15.4.12.jar` (local instance) | `channels.md` (8/32, controller, ad-hoc, P2P/Quantum Bridge as 32-channel carriers, routing, tree design), `subnetworks.md` (definition, two main uses, quartz fiber), `controller.md` (32 channels per face, 7×7×7 rules), `p2p_tunnels.md` (input/output 1 channel, outputs split, no nesting, Memory Card linking), `quantum_bridge.md` (32 channels, cross-dimension, chunkloading); `DriveBlockEntity` (`REQUIRE_CHANNEL`), `CraftingBlockEntity` (`MULTIBLOCK` + `REQUIRE_CHANNEL`), `GridNode.getMaxChannels`, `ChannelMode`, `ChannelModeCommand`, `PathingCalculation.multiblocksWithChannel`, `ControllerBlockEntity` (`CANNOT_CARRY` + `DENSE_CAPACITY`, `DENSE_SMART`), `ControllerValidator` (7×7×7, `hasControllerCross`), `MEP2PTunnelPart` (`DENSE_CAPACITY` + `CANNOT_CARRY_COMPRESSED`; main `REQUIRE_CHANNEL` + `COMPRESSED_CHANNEL`), `QuantumBridgeBlockEntity` (`DENSE_CAPACITY`) |
| `config/ae2/common.json` (local instance) | `"channels": "default"` |
| `extendedae_plus-1.6.4.jar` (local instance) | guides `introduction/devices/{wireless_transceiver,labeled_wireless_transceiver}.md`, `introduction/items/channel_card.md`; `WirelessTransceiverBlockEntity` / `LabeledWirelessTransceiverBlockEntity` (`GridFlags.DENSE_CAPACITY`); `WirelessSlaveLink` (slave→master `GridHelper.createConnection`; cross-dim/range logic); `ChannelCardItem`; mixins (`StorageBusPartChannelCardMixin`, `IOBusPartChannelCardMixin`, `InterfaceLogicChannelCardMixin`, `PatternProviderPartChannelCardHostMixin`, AdvancedAE pattern-provider mixins); recipes `channel_card.json`, `labeled_wireless_transceiver.json`, `wireless_transceiver.json` |
| Pack `config/extendedae_plus.yaml` (local instance) | `wirelessMaxRange: 256.0`, `wirelessCrossDimEnable: true`, `wirelessTransceiverIdlePower: 100.0` |
| Pack kubejs (local instance) | `recipe_change/remove_recipes.js` line 365 (`extendedae_plus:wireless_transceiver` output removed); `mods_recipes/extendedcrafting/endgame_items/wireless_transeiver.js` (shaped-table recipe id `extendedae_plus:wireless_transceiver4`) |
| `ExtendedAE-1.20-1.4.22-forge.jar` (local instance) | guides `epp_intro/{wireless_connector,wireless_hub,wireless_advanced_setup}.md`; `TileWirelessConnector`, `TileWirelessHub` (`GridFlags.DENSE_CAPACITY`); recipes `wireless_connector.json`, `wireless_hub.json`, `wireless_tool.json`, `wireless_advanced_tool.json` |
| `config/expatternprovider-common.toml` (local instance) | `range = 1000.0` (max distance between two wireless connectors) |
| `neoecoae-20.5.10.jar` (local instance) | `assets/neoecoae/ae2guide/neoecoae_intro/storage_system.md` (structure, tiers, 16/64/256 MiB base cell capacity, storage interface); `NEBlockEntity` (`MULTIBLOCK` + `REQUIRE_CHANNEL` + `IGridMultiblock`); `ECODriveBlockEntity`, `ECOStorageSystemBlockEntity`, `ECOEnergyCellBlockEntity`, `ECOStorageVentBlockEntity`, `ECOMachineInterfaceBlockEntity`, `ECOMachineCasingBlockEntity` |
| `AE2NetworkAnalyzer-1.20-1.0.6-forge.jar` (local instance) | `assets/ae2netanalyser/ae2guide/ae2_network_analyser.md` (Full/Nodes/Links/No Number/P2P modes; channel numbers hidden in Infinity mode); `assets/ae2netanalyser/lang/en_us.json` |
| `crazyae2addons-3.2.5-all.jar` and `config/crazyae2addons-common.toml` (local instance) | `net/oktawia/crazyae2addons/parts/p2p/WormholeP2PTunnelPart.class` (outer node `DENSE_CAPACITY` + `CANNOT_CARRY_COMPRESSED`; main node `REQUIRE_CHANNEL` + `COMPRESSED_CHANNEL` by default); `assets/crazyae2addons/ae2guide/crazyguide/wormhole.md` (needs 1 channel either way; nested P2P off by default); config `[features.wormhole] nestedP2psEnabled = false` |

## Related

- [[Applied Energistics]] — AE2 hub: channels, power conversion, subnets
- [[Subnets]] — how to build and power a subnet
- [[ME Drives and bulk storage]] — ME Extended Drives, drive slot arithmetic and 4,752-drive totals
- [[Extended Pattern Provider]] — 36-slot pattern providers
- [[CrazyAE2Addons Wormhole]] — universal P2P tunnel: capability proxy, merged outputs, remote interaction, teleport and the same 32/1 channel split
- [[Index for agents]] — where answers live in the vault
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
