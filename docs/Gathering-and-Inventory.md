# Phase 2 System Spec — Gathering and Inventory

**Version:** 0.1.0 · **Date:** 2026-12-24 · **Phase:** 2 (Resource Gathering, Inventory, Tools, Crafting)
**Status:** SPEC READY — for owner review and Studio build (after Phase 1). No Studio code exists yet.
**Built from:** `docs/Design-Gate.md` v1.0 · `docs/Game-Design.md` · `docs/Roadmap.md` · `docs/World-and-Survival.md` v0.1.0
**Vault summary:** `Solo-Civilization-Vault/05 Design/Phase 2 - Gathering and Inventory.md`

---

## 1. Purpose

**Fantasy it serves:** the world gives back when you work it. You chop, mine, pick, and salvage. You carry real things in a real bag, craft better tools at a bench, melt ore into bars at a furnace, and cook food at your fire. The camp you place in the first minute becomes a working camp that saves and grows.

**Pillars and tests it must pass:**
- **Civilization first** — raw materials feed tools, stations, and (from Phase 3) buildings. Storage and stations are physical objects in the world.
- **The world is real** — nodes deplete and regrow, dropped items exist, placed stations and chest contents persist after rejoin and restart.
- **Readable action** — one prompt, one progress ring, one clear result. Six hotbar slots and a simple tap-to-move bag work on a phone.
- **Stories worth retelling** — the first iron bar, the first tool you crafted, the camp chest full of supplies for a settlement.

**Loops this phase creates:**
- **Moment (seconds):** `spot a node → hold [E] with the right tool → progress ring → item pops into the bag → bar/slot feedback`.
- **Session (10–25 min):** `gather wood, stone, fiber → craft Crude tools → place Workbench and Furnace → smelt Iron Bars → craft Iron tools → store supplies in the Camp Chest`.
- **Meta:** Phase 2 makes the **stockpile** real. Settlements (Phase 3–4) will spend these materials. Hunters (Phase 5) will spend these bars and crystals.

## 2. Phase 2 scope and boundaries

| Area | Built in Phase 2 | Deferred hook |
|---|---|---|
| Inventory | 24-slot bag + 6-slot hotbar, stacks, move/split/drop/pickup, saved every change (debounced) | Trading and shops (Phase 9) |
| Gathering | Full node table: trees, stone, flint, iron, crystal, scrap, reed, berries, apples, mushrooms; hand + 4 tools; deplete and regrow; node state saved | Monster loot (Phase 6); farming (later) |
| Tools | Crude Axe, Crude Pickaxe, Sickle, Iron Axe, Iron Pickaxe; durability; break at 0 | Combat weapons and gear (Phase 5) |
| Crafting | Hand-craft (2 recipes), Workbench (4 recipes), Furnace smelting (1 recipe, queue), Campfire cooking (2 recipes) | Building recipes and settlement stations (Phase 3–4) |
| Storage | Starter **Camp Chest** (12 slots, private, physical, saved) + public **Camp Workbench** at Camp Hollow | Settlement shared storage and storage upgrades (Phase 4) |
| Campfire | Phase 1 rules stay: 2 max, 480 s + 90 s per Wood, refuel from inventory, respawn anchor; adds cooking | Cooking tiers and shelters (later) |
| Phase 1 carry-over | Wood counter migrates into the bag; direct eating becomes pick → bag → hotbar → use; all Phase 1 quests, stats, clock, weather, death rules stay | — |

**Phase 2 hand-off rules**
- **Remove the Wood counter.** The Phase 1 `Wood 0–10` counter and the "Wood pouch full" rule are gone. Wood is a normal item with a stack limit of 50.
- **Drinking stays direct.** `[E] Drink` at fresh water still gives +30 thirst (no bottles in Phase 2). `[E] Refuel` at a campfire now takes 1 Wood from the bag (or hotbar) and works with empty hands.
- **Eating moves to the bag.** `[E] Eat berries` on a bush is replaced by `[E] Pick` (item to bag) and using the food from the hotbar (`F` on PC, Use button on mobile).
- **The shop, trading, and item gifting do not exist in Phase 2.** The Camp Chest is private.
- **Combat, monsters, and PvP do not exist in Phase 2.** Tools do not deal damage yet; swing speed is not combat data.

## 3. Player experience

### First contact after the update
1. A returning Phase 1 player keeps stats, campfires, titles, quest step, and discovered regions. Their saved Wood counter becomes a **Wood** stack in the bag. One **Camp Chest Kit** is added to hotbar slot 2 (once only).
2. A new player joins as in Phase 1: spawn at Camp Hollow, fade in, same quest card. Hotbar slot 1 = Campfire Kit, slot 2 = Camp Chest Kit.
3. The onboarding tree needs no tool (hand harvest 2.5 s, same as Phase 1). The first change the player feels is after 3 Wood: **"Craft a Crude Axe"** is suggested as the next free-play goal after onboarding (not a blocking quest).
4. In Havenfall, a **public Camp Workbench** stands 14 studs east of the Beacon on the stone path, and a **public Campfire** is not provided (players place their own from the Starter Kit).

### Controls

| Action | PC | Mobile |
|---|---|---|
| Move / look / jump / sprint | Same as Phase 1 (Shift sprint) | Same as Phase 1 (Sprint toggle) |
| Interact / harvest / pick / drink / open | Hold or press `E` on the prompt | Contextual Interact button (hold ring shows hold time) |
| Select hotbar slot | `1`–`6` or mouse wheel / click slot | Tap a hotbar slot |
| Use selected hotbar item (eat food) | `F` | "Use" button appears above the hotbar when the selected item is food |
| Open bag | `B` or click the bag icon | Bag button (top-left, under Map) |
| Open map | `M` | Map button |
| Place a kit | Select the kit in the hotbar → ghost preview → `E` / Place; cancel with right-click / Cancel | Select kit → ghost → Place / Cancel |
| Inventory move | Tap item, then tap target slot (drag-and-drop also works) | Tap item, then tap target slot |
| Inventory item menu | Tap item → Move stack / Split half / Drop 1 / Drop stack | Same menu, buttons ≥ 48 px |

### Feedback rules (under 100 ms on the acting client, server confirms)
- **Tool hit:** swing animation, node shake 2°, material particles (wood chips, stone dust, flint spark, iron-orange spark, crystal shimmer, scrap clang), material sound; progress ring around the prompt.
- **Harvest complete:** item icon flies toward the hotbar slot, `+1 Wood` label, stack count bumps, sound per material.
- **Tool break:** snap sound, red-silver toast *"Crude Axe broke."*, slot clears.
- **Pickup:** soft tick; stack merges show the count pulse.
- **Craft complete:** craft sound per station (hand: wrap/knot; workbench: mallet tap; furnace: hiss and metal clink; campfire: sizzle), result icon appears in the bag with a chime.
- **Errors:** prompt in muted silver with the reason: *"Needs a Pickaxe"*, *"Needs an Iron Pickaxe"*, *"Inventory full"*, *"Station limit reached (1)"*, *"Chest is locked"*, *"Empty the chest first"*.
- **Bag/chest move:** light paper/wood slide sound; server confirms then the grid repaints; rejected moves snap back with a soft error tone.

### Failure and recovery
- **Inventory full:** the harvest hold cannot start (prompt: *"Inventory full"*), a craft button is disabled, station pickup is refused, dropped-item pickup is refused. No item is lost.
- **Tool breaks:** the tool is removed with a toast; the player keeps the harvested items. The node stays at its remaining charges.
- **Cancelled hold:** no charge, no durability loss, no item change.
- **Server rejects a move:** the client returns items to their old slots using the last `Inv.Sync` snapshot.
- **Death:** nothing is dropped. Respawn rules are the same as Phase 1 (5 s countdown; Health 100, Hunger 60, Thirst 60; respawn at the latest surviving campfire, else Camp Hollow; all items, tools, chest, and furnace contents are kept).

## 4. Gathering nodes, tools, and timings

### Node table (all Phase 2 nodes)

| Node | Where (count at world start) | Tool required | Hold time by tool / hand | Yield per charge | Charges | Regrow |
|---|---|---|---|---|---|---|
| **Tree** | All regions (114) | Axe speeds it up; hand allowed | Iron Axe 0.9 s · Crude Axe 1.4 s · **hand 2.5 s** | 1 Wood | 3 | 180 s |
| **Stone Outcrop** | Greenreach (10) | Pickaxe speeds it up; hand allowed (slow) | Iron Pickaxe 1.1 s · Crude Pickaxe 1.8 s · **hand 3.2 s** | 1 Stone | 4 | 240 s |
| **Flint Rock** | Ash Ridge (12; Phase 1 "rock outcrops") | **Crude+ Pickaxe** | Iron 1.1 s · Crude 1.8 s | 1 Flint | 3 | 300 s |
| **Iron Vein** | Ash Ridge (6), Sundered District (4), Mosswood (2) — **new** | **Crude+ Pickaxe** | Iron 1.5 s · Crude 2.4 s | 1 Iron Ore | 3 | 300 s |
| **Crystal Spire** | Crystal Fen (6) | **Iron Pickaxe only** | Iron 2.0 s | 1 Mana Crystal | 2 | 360 s |
| **Scrap Pile** | Sundered District (10) | None (hand salvage) | Hand 1.5 s | 1 Scrap | 3 | 240 s |
| **River Reed** | Havenfall (6), Greenreach (8), Mosswood (4), Crystal Fen (6) — **new, along the river bank** | None; Sickle gives +1 and is faster | Sickle 0.6 s (2 Fiber) · hand 1.0 s (1 Fiber) | 1 Fiber (hand) / 2 Fiber (Sickle) | 3 | 150 s |
| **Berry Bush** | Phase 1 regions (50) | None | Pick 0.6 s | 1 Berry | 3 | 120 s |
| **Apple Tree** | Havenfall (3), Greenreach (6) | None | Pick 0.8 s | 1 Apple | 3 | 180 s |
| **Mushroom Cluster** | Mosswood (12) | None | Pick 0.8 s | 1 Mushroom | 2 | 180 s |

**Total nodes: 259** (114 trees, 50 berry bushes, 9 apple trees, 24 reed, 10 stone, 12 flint, 12 iron, 6 crystal, 10 scrap, 12 mushrooms). All nodes stay owned and ticked by one server `NodeService`.

### Gathering rules
- **One hold completes one charge.** Hold the Interact input for the tool's hold time (progress ring shows it). Release early or step more than 2 studs away: the hold cancels with no cost.
- **The right tool must be in the selected hotbar slot.** The server checks the selected slot for a valid tool. Hand-allowed nodes (tree, stone) work with empty hands or any non-matching item.
- **Wrong or missing tool:** the prompt shows the reason (*"Needs a Pickaxe"*, *"Needs an Iron Pickaxe"*) and the hold cannot start.
- **Space check:** the server checks bag room before the hold starts and again at completion. If the bag is full, no charge or durability is spent.
- **Tool durability:** each completed charge costs 1 durability from the tool that was used. A cancelled hold costs 0. Tools at 0 durability break and are removed with a toast.
- **Depleted nodes:** at 0 charges the node shows a depleted look (stump, bare bush, cracked rock, empty scrap) and starts its regrow timer. When the timer ends, charges refill and the full look returns.
- **Concurrency:** two players on one node compete for charges. The server grants each charge once, in arrival order; the second player gets *"Node depleted"* when no charges remain.
- **Node save:** depleted nodes store `{charges, regrowRemaining}` in the world record. Timers continue across server restarts. Ready nodes are not stored.

### Tool table

| Tool | Recipe (station, craft time) | Durability | Works on |
|---|---|---|---|
| **Crude Axe** | 2 Wood + 2 Fiber + 1 Stone (hand, 1.5 s) | 150 | Trees (1.4 s) |
| **Crude Pickaxe** | 2 Wood + 2 Fiber + 2 Stone (hand, 1.5 s) | 150 | Stone Outcrop (1.8 s), Flint Rock (1.8 s), Iron Vein (2.4 s) |
| **Sickle** | 2 Wood + 2 Fiber + 2 Scrap (Workbench, 2.0 s) | 200 | River Reed (0.6 s, 2 Fiber per charge) |
| **Iron Axe** | 2 Wood + 2 Iron Bar + 1 Scrap (Workbench, 2.0 s) | 400 | Trees (0.9 s) |
| **Iron Pickaxe** | 2 Wood + 2 Iron Bar + 1 Scrap (Workbench, 2.0 s) | 400 | Stone Outcrop (1.1 s), Flint Rock (1.1 s), Iron Vein (1.5 s), Crystal Spire (2.0 s) |

**Tool rules**
- Tools do not stack (stack limit 1). Durability is per item, saved, and shown as a thin bar under the slot icon when below 30% and in the item tooltip always.
- No repair in Phase 2: a broken tool is gone; craft a new one.
- The tool must be selected in the hotbar. Tools show a small blue corner mark when their hold speed applies to the node in range.
- **Progression path:** wood + fiber + hand stone → Crude tools → flint → Furnace → Iron Bars → Iron tools → Mana Crystals. Every tier opens a new node or a faster loop.

### Drops and pickup (item entities)
- `Drop 1` / `Drop stack` places a small item marker in front of the player (2 studs) with a floating icon.
- **Owner priority:** only the dropper can pick the item up for the first 10 s. After that, any player can.
- **Pickup:** walk within 6 studs; the item moves to the bag (or hotbar) automatically if there is room, else *"Inventory full"*.
- **Despawn:** dropped items vanish after 120 s. Maximum 50 dropped items per server; the oldest despawns first. Dropped items are **not saved** on shutdown or crash (toast when near: *"Dropped items vanish when the server closes."*).

## 5. Items, inventory, and hotbar

### Item registry

| Item ID | Name | Stack | Source | Use |
|---|---|---|---|---|
| `wood` | Wood | 50 | Trees | Recipes, campfire refuel (+90 s), furnace burn |
| `stone` | Stone | 50 | Stone Outcrops | Crude tools, Workbench Kit, Furnace Kit |
| `fiber` | Fiber | 50 | River Reed | Crude tools, Workbench Kit, Sickle |
| `flint` | Flint | 30 | Flint Rocks | Stone Furnace Kit |
| `scrap` | Scrap | 50 | Scrap Piles | Sickle, Iron tools |
| `iron_ore` | Iron Ore | 30 | Iron Veins | Smelts to Iron Bar |
| `iron_bar` | Iron Bar | 20 | Furnace | Iron tools |
| `mana_crystal` | Mana Crystal | 10 | Crystal Spires (Iron Pickaxe) | Reserved for Phase 5+ (Hunter gear); stored safely, no Phase 2 recipe |
| `berry` | Berry | 20 | Berry Bushes | Eat: +12 Hunger |
| `apple` | Apple | 20 | Apple Trees | Eat: +18 Hunger; cooks to Toasted Apple |
| `mushroom` | Mushroom | 20 | Mushroom Clusters | Eat: +8 Hunger; cooks to Roasted Mushroom |
| `roasted_mushroom` | Roasted Mushroom | 20 | Campfire | Eat: +22 Hunger |
| `toasted_apple` | Toasted Apple | 20 | Campfire | Eat: +28 Hunger |
| `crude_axe`, `crude_pickaxe`, `sickle`, `iron_axe`, `iron_pickaxe` | Tools | 1 | Craft | See tool table; durability carried per item |
| `campfire_kit` | Campfire Kit | 1 | Starter kit | Places a campfire |
| `chest_kit` | Camp Chest Kit | 1 | Starter kit | Places the Camp Chest |
| `workbench_kit` | Workbench Kit | 1 | Workbench | Places a Workbench |
| `furnace_kit` | Stone Furnace Kit | 1 | Workbench | Places a Stone Furnace |

Every item also has a short tooltip line (name, stack, durability if any, one-sentence use). Item IDs are the only values accepted by the server.

### Inventory layout
- **Hotbar: 6 slots** (slot 1 left). Holds tools, food, kits, or any stack. Selected slot is stored on the server (`selectedHotbar`).
- **Bag: 24 slots** (6 × 4 grid). Holds any stack.
- **Camp Chest: 12 slots** (4 × 3 grid). Owner only.
- **Stack merge:** moving a stack onto the same item merges up to the stack limit; any remainder stays in the source slot. Moving onto a different item swaps the two slots.
- **Split half:** takes `ceil(count / 2)` from a stack into an empty slot (tools and count-1 stacks cannot split).
- **Auto-pickup order:** bag first, then hotbar. If both are full, the action is blocked.
- **Starting inventory (new players):** hotbar 1 = Campfire Kit, hotbar 2 = Camp Chest Kit; bag empty; everything else empty.
- **No weight or encumbrance** in Phase 2. Capacity is slots only.
- **Sort:** a bag "Sort" button orders the bag by item category then ID (server-side move, saved).

## 6. Crafting and stations

### Stations

| Station | How you get it | Limit | Interaction | Persistence |
|---|---|---|---|---|
| **Campfire** | Starter kit (Phase 1 rules) | 2 per player | `[E]` opens Cook panel (needs lit fire) and refuels | Player profile; fuel burns while server runs |
| **Camp Workbench (public)** | Exists in Havenfall from world start, 14 studs east of the Beacon | World object | `[E] Use Workbench` | Part of the place |
| **Workbench** | Workbench Kit, placed by player | 1 per player | `[E] Use Workbench` | Player profile; rebuilt on server start |
| **Stone Furnace** | Stone Furnace Kit, placed by player | 1 per player | `[E] Use Furnace` (opens furnace panel with Queue and Collect) | Player profile; queue and output saved; stops while server is off |
| **Camp Chest** | Starter kit, placed by player | 1 per player | `[E] Open Chest` (owner only) | Player profile; items saved |

**Placement rules (all player stations):** select the kit → ghost preview (green/red) → confirm; 2.5 s server placement channel; flat walkable ground within 12 studs of the player; slope ≤ 25°; not in water; ≥ 8 studs from any other campfire or station; ≥ 30 studs from the Beacon and spawn pads. Each kind has its own limit (table above). Placing a station consumes the kit.
**Pickup rules:** the owner can pick up a Workbench, Furnace, or Chest within 10 studs by holding `[E] Pick up` (1.0 s). The object must be empty (Furnace queue and output empty, no active smelt; Chest empty). It returns its kit to the bag (bag room required). Campfires follow Phase 1 rules (no pickup; a third campfire replaces the oldest). Other players cannot pick up or open a chest; they can use your Workbench and Furnace.
**Public Camp Workbench:** cannot be picked up or moved; any player can craft there.

### Recipes

| Recipe | Station | Time | Inputs | Output | Notes |
|---|---|---|---|---|---|
| Crude Axe | Hand | 1.5 s | 2 Wood + 2 Fiber + 1 Stone | 1 Crude Axe | Available anywhere from the bag Craft tab |
| Crude Pickaxe | Hand | 1.5 s | 2 Wood + 2 Fiber + 2 Stone | 1 Crude Pickaxe | Available anywhere from the bag Craft tab |
| Workbench Kit | Workbench | 2.0 s | 6 Wood + 4 Stone + 2 Fiber | 1 Workbench Kit | Disabled if you already own a Workbench or a kit |
| Stone Furnace Kit | Workbench | 2.0 s | 10 Stone + 4 Wood + 2 Flint | 1 Stone Furnace Kit | Disabled if you already own a Furnace or a kit |
| Sickle | Workbench | 2.0 s | 2 Wood + 2 Fiber + 2 Scrap | 1 Sickle | Single tier |
| Iron Axe | Workbench | 2.0 s | 2 Wood + 2 Iron Bar + 1 Scrap | 1 Iron Axe | New tool, full durability 400 |
| Iron Pickaxe | Workbench | 2.0 s | 2 Wood + 2 Iron Bar + 1 Scrap | 1 Iron Pickaxe | Opens Crystal Spire |
| Iron Bar | Furnace | 6.0 s per bar | 1 Iron Ore + 1 Wood | 1 Iron Bar | Queue max 5; output buffer max 10; one item at a time |
| Roasted Mushroom | Campfire (lit) | 4.0 s | 1 Mushroom | 1 Roasted Mushroom | Fire must stay lit for the whole cook |
| Toasted Apple | Campfire (lit) | 4.0 s | 1 Apple | 1 Toasted Apple | Fire must stay lit for the whole cook |

### Crafting rules
- **Atomic:** the server checks station proximity (≤ 10 studs), station validity (public Workbench or an owned Workbench/Furnace; lit campfire for cooking), recipe ID, inputs, and output space **before** consuming anything. Inputs are consumed and the craft is queued in one server call. Nothing is consumed on a rejected craft.
- **Craft count:** `Craft` supports `count` 1–5; inputs scale with count; the craft button is disabled when inputs or space are short.
- **Craft times:** the item appears when its timer completes. Closing the panel does not cancel the craft. Disconnecting after inputs are consumed does not cancel a hand/workbench craft; on rejoin the result is in the bag (saved with the profile). If a station disappears (impossible for owned stations except pickup, blocked when busy), the craft is refunded.
- **Furnace queue:** input items leave the bag when the queue starts. Each bar takes 6 s and burns 1 Wood at start. Finished bars go to the bag if there is room, else to the output buffer (10 max); if both are full, the queue pauses with *"Furnace output full"*. `Collect` moves buffer bars to the bag. Removing the furnace is blocked while the queue, active bar, or buffer is not empty.
- **Campfire cooking:** needs a lit campfire at start and at finish. If the fire goes out during the 4 s cook, the inputs are refunded to the bag (or stay in a "pending refund" if the bag is full, granted on next open).
- **Crafting in the bag:** the Craft tab in the bag shows only hand recipes. Station panels show only their own recipes.

## 7. Changes to the Phase 1 world

| Phase 1 item | Phase 2 change |
|---|---|
| Wood counter 0–10, "pouch full" rule | Removed. Wood is an item (stack 50). Saved counters migrate once. |
| Direct `[E] Eat berries` on a bush | Replaced by `[E] Pick` → Berry in bag. Eat from the hotbar. |
| `[E] Refuel (+1 Wood)` at a campfire | Same effect, but the Wood now comes from the bag/hotbar; blocked when no Wood is carried |
| Decor nodes: stone outcrops (Greenreach 10), rock outcrops (Ash Ridge 12), scrap piles (Sundered District 10), mushroom clusters (Mosswood 12), crystal spires (Crystal Fen 6) | Activated as real nodes: Stone Outcrop, Flint Rock (renamed), Scrap Pile, Mushroom Cluster, Crystal Spire |
| New nodes | River Reed (24 along the river bank) and Iron Vein (12 in Ash Ridge, Sundered District, Mosswood) |
| Public hub at Camp Hollow | Adds the public **Camp Workbench** 14 studs east of the Beacon (kept clear of the 30-stud no-build zone) |
| Onboarding chain | Steps and titles stay the same. Step 2 "Eat something" now needs a picked food item eaten from the hotbar; hint text updated |
| Hotbar (1 slot) | Expands to 6 slots. Existing Campfire Kit stays in slot 1; Camp Chest Kit goes to slot 2 |
| Phase 1 remotes `World.PlaceCampfire` | Replaced by `World.PlaceStation` with `kind: "campfire" \| "chest" \| "workbench" \| "furnace"` (Phase 1 spec §10 remote name retires during the Phase 2 build) |
| Phase 1 direct-eat and drink actions | `drink` and `refuel` stay; `eat` moves to `Inv.Use`; harvest/pick handled by `World.Interact` |

## 8. Server authority, remotes, and data

### Authority rules
- The server owns inventory contents, tool durability, node charges, node regrow timers, station ownership, furnace queues, chest contents, dropped items, and all crafting outcomes.
- The client sends intent only. Every payload is checked for type, range, item ID against the registry, ownership, distance, cooldown, and stack limits.
- **Single item ledger:** every item change goes through `InventoryService.applyDelta(player, itemId, delta, reason, meta)`. No code path adds or removes items another way. A server ledger records session log entries and per-item totals (`gained`, `spent`) used by tests to prove *"rejoin matches server ledger"*.

### Remotes (Phase 2 additions and changes)

| Remote | Direction | Payload | Server checks |
|---|---|---|---|
| `World.Interact` | C → S | `{nodeId, action: "harvest" \| "pick" \| "drink" \| "refuel"}` | As Phase 1, plus: tool in the selected hotbar slot is valid for the node (or hand allowed); bag room before and after the hold; tool durability ≥ 1; hold time comes from the tool/node table, not the client; per-player rate limit 1 action per 0.8 s |
| `Inv.Select` | C → S | `{index: 1..6}` | Integer in range; rate limit 10/s |
| `Inv.Use` | C → S | `{index: 1..6}` | Selected or given hotbar slot holds a food item; 0.6 s cooldown; hunger < 100; consume 1, apply hunger value, ledger entry |
| `Inv.Move` | C → S | `{from: "bag" \| "hotbar" \| "chest", fromIndex, to, toIndex, count}` | Slot range for each container; chest only by its owner within 10 studs; count is an integer 1..source count; stack/swap rules; rate limit 8/s burst 12; one atomic move |
| `Inv.Action` | C → S | `{source, index, action: "split" \| "drop1" \| "dropstack" \| "sort"}` | Same slot checks; split needs an empty target slot; drop limit 50; sort only on the bag |
| `Inv.Pickup` | C → S | `{dropId}` | Drop exists; within 6 studs; owner-priority window respected; bag room |
| `World.PlaceStation` | C → S | `{kind: "campfire" \| "chest" \| "workbench" \| "furnace", position, yaw}` | Player alive; has matching kit; finite position within 12 studs; ground raycast; slope ≤ 25°; not water; ≥ 8 studs from other campfires/stations; ≥ 30 from Beacon/pads; 2.5 s channel; per-kind cap; consumes kit and creates the object |
| `World.PickupStation` | C → S | `{stationId}` | Owner only; within 10 studs; kind is workbench/furnace/chest; object empty; bag room; 1.0 s hold; returns kit and removes the object |
| `Craft.Request` | C → S | `{station: "hand" \| "workbench" \| "furnace" \| "campfire", stationId?, recipeId, count}` | Recipe exists for that station; station in range (≤ 10 studs) and valid (public workbench or owned station; lit campfire for cooking); count 1–5 integer; inputs present under the ledger; output space; furnace queue ≤ 5; station cap rules for kit recipes; rate limit 4/s; consumes inputs atomically |
| `Craft.Collect` | C → S | `{stationId}` | Owner's furnace; within 10 studs; output buffer non-empty; moves up to bag room |
| `Chest.Open` | C → S | `{stationId}` | Owner only; within 10 studs; returns a chest snapshot |
| `Inv.Sync` | S → C | `{bag, hotbar, selected, revision}` | Full snapshot on join and on change, coalesced to ≤ 10 per second per player |
| `Chest.Sync` | S → C | `{slots}` | On open and after each accepted chest move (owner only) |
| `Station.Sync` | S → C | `{stations, furnaces}` | On join and on station/furnace change (owner only for furnace queue) |

### Saved data

**Player profile — schema v2**
```
schemaVersion = 2
starterKitVersion = 2
stats = { health, hunger, thirst }
titles = { ... }
questStep = 0..5
discoveredRegions = { ... }
selectedHotbar = 1
inventory = {
  hotbar = [ 6 slots ],
  bag = [ 24 slots ]
}
campfires = { { id, x, y, z, yaw, fuelSeconds, placedOrder } }   -- max 2 (Phase 1)
stations = {
  chest = { id, x, y, z, yaw, slots = [ 12 slots ] } | nil,
  workbench = { id, x, y, z, yaw } | nil,
  furnace = { id, x, y, z, yaw, queue = [ { recipeId, remainingSeconds } ], active = { recipeId, remainingSeconds } | nil, output = [ slots ] } | nil
}
respawnAnchor = "camp_hollow" | "campfire:<id>"
ledger = { gained = { [itemId] = count }, spent = { [itemId] = count }, revision = n }
updatedAt = <server unix time>
```
Slot format: `{ id = "<itemId>", count = n }` for stackables, `{ id = "<toolId>", count = 1, durability = n }` for tools, `nil` for empty.

**World record — schema v2** (adds to Phase 1 fields)
```
nodes = { [nodeId] = { charges = n, regrowRemaining = seconds } }   -- only non-full nodes stored
```

### Save timing, failure, and migration
- **Player profile saves on:** leave, death/respawn, station place/pickup, craft request and craft completion, chest close, hotbar select change (debounced 3 s), and every 120 s. Bag/hotbar moves are saved at a 10 s debounce; the debounce flushes immediately on leave and shutdown. Tools, items, and chest contents are saved; a crash can lose at most the last 10 s of moves (no duplication: the older save is the only truth).
- **Furnace timers:** `remainingSeconds` is saved when the server saves and when the furnace changes. Smelting does not run while no server is on.
- **Node state:** world record saves every 60 s and on shutdown; depleted nodes continue their timers on restart.
- **Dropped items:** never saved; cleared on shutdown.
- **Failed save:** retry 3 times (0.5 s, 1 s, 2 s), then keep the profile in memory and block station placement/pickup and crafting for that player until a save succeeds (*"Saving… try again"*). Moves and pickups still work in memory.
- **Migration v1 → v2 (one-time, logged):**
  1. `wood` counter moves to the bag as a Wood stack (max 10, so one stack). Delete `wood`.
  2. Add hotbar/bag; keep Campfire Kit in hotbar slot 1; add **Camp Chest Kit** to hotbar slot 2 when `starterKitVersion` is missing or 1; set `starterKitVersion = 2`.
  3. Add `stations` (empty chest/workbench/furnace), `ledger`, `selectedHotbar = 1`. Keep stats, titles, quest step, discovered regions, campfires, respawn anchor.
  4. Refuse to add a second chest kit on later joins (idempotent by `starterKitVersion`).
- **Fresh profile (no save):** schema v2 with the new-player starting inventory above.
- **Duplicate protection:** every grant and consume is a single ledger call; the ledger revision is part of the save; the session lock ensures one server owns the profile. Replaying `Craft.Request`, `Chest.Open`, or a rejoin can never grant twice.

### Exploit cases to test
Fake item IDs; count ≤ 0 or non-integer; count above source stack; slot index out of range; moving items into a chest you do not own or from 50 studs away; chest access after another player places a chest nearby; crafting without a station or 30 studs away; crafting with missing inputs or full output; kit recipe while already owning the station; item duplication through rapid move/swap/drop/pickup; furnace queue edits from the client; tool durability edits; harvesting a node out of range, with the wrong tool, or with skipped hold time; node charge double-grant from two clients; station placement in water, on slopes, in the Beacon zone, inside another station, or above caps; picking up a non-empty chest/furnace; respawn/drop duplication; ledger totals mismatch after every test.

## 9. UI and HUD

| Element | Location | Content | Rules |
|---|---|---|---|
| **Hotbar** | Bottom center | 6 slots: icon, count, durability bar (tools, < 30%) | Selected slot has a blue frame; tap/select; keys 1–6 |
| **Use button** | Above hotbar (mobile only, appears when selected item is food) | "Use" | 56 px; hidden for tools and kits |
| **Bag button** | Top-left under Map button | Bag icon | Opens the bag; key `B` on PC |
| **Bag panel** | Center modal (PC) / bottom sheet (mobile) | Two tabs: **Bag** (24 slots, Sort) and **Craft** (hand recipes) | Drag-and-drop on PC; tap-to-move on both; item menu: Move stack, Split half, Drop 1, Drop stack; close with `B`, `Esc`, or X |
| **Craft rows** | Inside bag Craft tab and station panels | Icon, name, time, have/need counts (red when short), Craft button | Button disabled with reason when short on inputs, space, or station cap |
| **Station panel** | Opens on `[E]` (Workbench, Campfire, Furnace) | Workbench/campfire: recipe list. Furnace: Fuel/queue (≤ 5), active bar timer, output buffer (≤ 10), Collect button | Shows "Owner: <name>" for owned stations; range check closes the panel with a toast if you walk away |
| **Chest panel** | Opens on `[E]` | 12 chest slots + bag + hotbar (tap-to-move between them) | Owner only; locked message for others |
| **Item tooltip** | Tap/hover an item | Name, description, durability (tools), stack limit | Max 3 lines |
| **Prompts** | Center-bottom, above hotbar | `Hold [E] Chop Tree (Crude Axe)`, `Pick Berries`, `Drink`, `Refuel (+1 Wood)`, `Use Workbench`, `Open Chest`, `Pick up`, plus disabled reasons | Same prompt system as Phase 1; hold ring for timed actions |
| **Toasts** | Top center, under compass | Item gained, tool broke, inventory full, station limit, save error | One at a time, 2.5 s, queue max 3 |

**Mobile layout rules**
- Hotbar: 6 slots at 52 px each with 6 px gaps, centered above the safe-area bottom.
- Interact button 72 px; Use button 56 px; panel close button 48 px; menu buttons 48 px min height.
- Panels use at least 88% of screen width and scroll vertically; the bag grid stays 6 columns on landscape and 4 columns on portrait (same 24 slots).
- No drag-only action: every move and craft action works with taps only.
- Touch targets never overlap the Roblox top-left menu or the jump/sprint buttons.

**Empty / error states**
- Empty bag/chest: faint slot grid with one line (*"Empty"*).
- No recipes unlocked in a panel: never happens in Phase 2 (all listed recipes are always available).
- Connection loss: panels keep the last snapshot with a "Reconnecting…" strip; actions are disabled until `Inv.Sync` returns.

## 10. Performance budget and architecture notes

| Budget | Target |
|---|---|
| Nodes | 259 managed by one `NodeService` (one Script/module, event-driven); no per-node scripts or loops. Depleted state via attributes and one model swap/tint |
| Dropped items | ≤ 50 active entities; anchored parts with a BillboardGui; one cleanup loop at 1 Hz |
| Server frame time | < 8 ms with 20 bots + 3 clients (Phase 2 reuses the Phase 1 load test) |
| Client FPS | ≥ 30 on the mid-range phone with the bag/chest/station panel open; ≥ 60 on the PC |
| Network | `Inv.Sync` coalesced to ≤ 10 per second per player; full snapshots are small (≤ 30 slots); chest snapshots only while open; target < 50 KB/s per client |
| UI | Panels build slot frames once and reuse them; no per-frame loops; item icons are images, not 3D previews |
| Memory | Client < 1.2 GB on the mid phone; bag/chest/slot data is plain Lua tables |
| Server modules | `InventoryService` (bag/hotbar/chest + ledger + drops), `NodeService` (nodes, tools, regrow, save), `CraftService` (recipes, queue, timers), `StationService` (placement, pickup, ownership, public workbench), plus Phase 1 modules unchanged |

**Why these choices**
- One `applyDelta` ledger function makes duplication and exploit checks testable and gives the Phase 2 exit test a single source of truth (*"rejoin matches server ledger"*).
- A tap-to-move inventory with a separate drag option works on every phone and keeps one UI code path.
- Two tool tiers (Crude, Iron) plus hand gathering open new nodes without adding a long grind before Phase 3 starts.
- Cooking and a furnace give the campfire and the camp a small production loop before settlements exist.

## 11. Test plan — playable-state audit

**Environment:** Roblox Studio local server with 3 clients for logic tests; then 3 real testers (1 PC + 2 mid-range phones). Use `Config.Clock.TimeScale` (`4`, `8`, `60`) only in the Studio test harness for regrow/cook/smelt and night tests. Evidence goes in `tools/gathering/checks/` with screenshots/logs, and results are indexed in `docs/Implementation-Status.md`.

| ID | Test | How | Pass condition |
|---|---|---|---|
| **G01** | Node harvest accuracy | Harvest every node type with hand, each tool tier, and wrong tool; time holds; count yields, charges, durability loss, regrow (8×) | Every hold, yield, charge count, regrow time, and durability cost matches §4 and §5; cancelled holds cost nothing |
| **G02** | Tool gates | Try Flint Rock/Iron Vein by hand and with Crude Pickaxe; try Crystal Spire with Crude Pickaxe; try tree with no axe | Correct prompts and blocks (*"Needs a Pickaxe"*, *"Needs an Iron Pickaxe"*); Crystal Spire only takes Iron Pickaxe; hand tree works |
| **G03** | Inventory and hotbar | Move, merge to stack limit, swap, split, drop 1, drop stack, sort, select slots 1–6, use food; fill bag to full | Server accepts valid moves only; stack limits hold; full bag blocks harvest/use/pickup with clear messages; no lost or duplicated items |
| **G04** | Tool crafting and durability | Hand-craft Crude Axe and Crude Pickaxe; use a tool until it breaks; craft Sickle at Workbench | Correct inputs consumed, tools in bag, durability falls by 1 per charge, break at 0 removes the tool with toast, recipe disabled when inputs short |
| **G05** | Workbench and furnace | Use public Camp Workbench; place Workbench Kit and Furnace Kit; test all invalid placement cases; queue 5 bars; fill output buffer; Collect; pick up empty vs busy furnace/workbench | Placement rules and caps hold; smelt time 6 s ± 0.2 s; wood burn per bar; buffer and pause rules correct; only owner can pick up and only when empty; kit returned |
| **G06** | Campfire cooking and refuel | Cook both recipes near a lit fire; let a fire burn out mid-cook; refuel from bag with and without Wood | Foods appear with correct hunger values; inputs refunded if fire dies; refuel adds 90 s and uses 1 Wood; blocked with no Wood |
| **G07** | Camp chest | Place chest; store and take items; try opening as another player; fill chest; rejoin; restart server | Owner-only access; 12 slots; contents match after rejoin and restart; cannot pick up non-empty chest; locked message for others |
| **G08** | Migration v1 → v2 | Load a Phase 1 profile with Wood 7, active campfire, title Awakened, questStep 3, discovered regions; rejoin twice | Wood 7 appears in bag; one Camp Chest Kit added in slot 2 only once; no second kit on later joins; campfires, stats, titles, quest step, discovery intact |
| **G09** | Full loop and ledger | New player: hand gather → Crude tools → Workbench → Furnace → Iron tools → store in chest → rejoin; dump the server ledger | Final bag + hotbar + chest exactly equals ledger gained minus spent per item; after rejoin the same balance holds; no item appears or disappears |
| **G10** | Drops and pickup | Drop 1/stack; pickup by dropper and by another player within and after 10 s; let items despawn; drop 51 items | Owner priority 10 s works; pickup radius 6; despawn 120 s ± 1 s; cap 50; items not saved after shutdown |
| **G11** | Save, rejoin, shutdown, crash | Change every saved field (bag, hotbar, tools, chest, furnace queue/output, selected slot, node depletion); stop normally; simulate crash; restart | Normal stop loses nothing; crash loses ≤ 10 s of moves and ≤ 60 s of node timers with no duplicates; furnace resumes remaining seconds; chest/hotbar match |
| **G12** | Exploit attempts | Remote fuzzer: fake IDs, count 0/−1/2.5/999, bad slot indexes, far-away chest moves, crafting without station/inputs/space, kit craft at cap, spam move/craft/use, client durability edits, node double-harvest from 2 clients | All rejected server-side; ledger unchanged on rejects; rates limited; logs show warnings; no errors in output |
| **G13** | Node concurrency and regrow | 2 players harvest the same tree/bush in one frame; 3 clients on one node; deplete and wait; restart during regrow | One charge per valid harvest, no double grant; "Node depleted" for extra requests; regrow timers survive restart |
| **G14** | Onboarding update | 3 first-time testers: new first-minute flow (pick berries, eat from hotbar with `F`, place chest, open Workbench, craft Crude Axe) | First reward ≤ 30 s median, ≤ 45 s max; testers find bag/hotbar/craft without help; every tester can state the next goal |
| **G15** | Mobile controls and readability | 2 phones (mid-range Android, iPhone on 5.5–6.1 in): full loop with thumbs only: gather, craft, chest, eat, station placement, drop/pickup | All flows work with taps only; buttons ≥ 48 px; panels scroll; no overlap with Roblox buttons; text readable; ≥ 30 FPS with panel open |
| **G16** | Load and performance | 20 test bots + 3 clients; 259 nodes; 50 drops; repeated bag/chest moves | Server frame time < 8 ms; mid phone ≥ 30 FPS; PC ≥ 60 FPS; network < 50 KB/s; memory within budget; no per-frame cost growth over 15 min |
| **G17** | UI states and prompts | Check every prompt, disabled reason, tooltip, error toast, empty chest/bag, locked chest, full bag, reconnect strip | All states match §9; no blank panels, no overlapping text, no wrong item names |
| **G18** | Edge cases | Tool breaks on last node charge; bag fills during hold; chest full; split at count 1; stack at limit; rejoin with queued furnace; season/clock change during smelt; disconnect during craft; shutdown mid-smelt | No stuck state, no lost inputs, no dupe; refund/queue rules match §6; messages correct |

### Playable-state audit checklist
- [ ] **Solo normal flow:** new player finishes onboarding and the full gather → craft → smelt → iron tool loop alone.
- [ ] **Multiplayer flow:** 3 clients share nodes, use each other's stations, and are blocked from each other's chests and drops (first 10 s).
- [ ] **Edge cases:** G18 passed.
- [ ] **Mobile controls:** G15 passed on 2 real phones.
- [ ] **Save → rejoin:** G08, G09, G11 passed; ledger balance matches after rejoin.
- [ ] **Permissions / ownership:** chest private; station pickup owner-only; public workbench usable by all; drop priority works.
- [ ] **Exploit attempts:** G12 passed.
- [ ] **Performance measurement:** G16 passed with recorded numbers.

### Evidence and exit criteria
- **Files:** `tools/gathering/REPORT.md`, `tools/gathering/checks/G01..G18.md`, screenshots in `tools/gathering/checks/img/`, `live/` mirror of installed scripts.
- **Phase 2 is complete when:** G01–G18 pass (or a documented, owner-accepted exception), the full loop runs on PC and on a mid-range phone, and the ledger test proves *"Gather → carry → store → craft → rejoin matches server ledger"*. Results are recorded in `docs/Implementation-Status.md`.
- **Then:** Phase 3 spec (settlement claims and construction) is next; no Phase 3 code before it exists.

## 12. Definition of done, deviations, and open items

### Deviations and clarifications vs earlier docs
1. **Founder Starter Camp Kit:** the gate lists campfire + small storage + claim marker. Phase 2 delivers the **small storage** as the private **Camp Chest** (12 slots). The claim marker still waits for Phase 3.
2. **Settlement storage is not in Phase 2.** Shared settlement storage, jobs, and production stay in Phase 4. The Phase 2 chest is personal.
3. **Furnace and bars are a Phase 2 addition** so tool tiers have a real production chain (ore → bar → tool) before settlements exist. The Game Design promise "tool tiers open new nodes" is met by Crude vs Iron Pickaxe (Crystal Spire opens only with Iron).
4. **Mana Crystal has no Phase 2 recipe.** It is collected and stored now as the first material for Phase 5+ (hunter gear). Owner can request a Phase 2 use.
5. **Eating is no longer direct from the bush.** Phase 1 direct eat is replaced by pick → bag/hotbar → use. Drinking stays direct.
6. **The Camp Workbench is public** at Camp Hollow so a new player can craft and see the station loop before placing a camp.
7. **No repair and no combat use for tools** in Phase 2. Tools are gathering tools only; weapons come in Phase 5.
8. **Dropped items are not saved** across server restarts (120 s despawn, cleared on shutdown). A crash can lose at most 10 s of inventory moves by design; the ledger test verifies no duplication.
9. **Onboarding quests keep the Phase 1 chain.** "Craft a Crude Axe" is a suggested free-play goal, not a new mandatory quest step.

### Open items (defaults active for the build; owner can change)
- [ ] Death keeps the whole inventory (no drop on death).
- [ ] Bag 24 slots + hotbar 6 slots; stack limits as in §5; no weight system.
- [ ] Two tool tiers (Crude 150, Iron 400) + Sickle (200); tools break at 0 with no repair.
- [ ] Starter kit = Campfire Kit + Camp Chest Kit (no starter tool).
- [ ] Public Camp Workbench at Camp Hollow; player caps: 1 chest, 1 workbench, 1 furnace, 2 campfires.
- [ ] Furnace: 1 Iron Ore + 1 Wood → 1 Iron Bar, 6 s per bar, queue 5, output buffer 10.
- [ ] Stack limits: Wood/Stone/Fiber/Scrap 50; Flint/Iron Ore 30; Iron Bar 20; foods 20; Mana Crystal 10; kits/tools 1.
- [ ] Recipe inputs (for example, Workbench Kit 6 Wood + 4 Stone + 2 Fiber) are first-pass balance numbers for the Phase 2 playtest.
- [ ] Studio audit result is recorded in `tools/world-foundation/STUDIO-AUDIT.md`; the build starts from that state.
