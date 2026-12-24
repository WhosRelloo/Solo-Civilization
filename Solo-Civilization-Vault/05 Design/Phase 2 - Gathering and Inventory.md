---
type: spec
system: Gathering and Inventory
stage: 1
phase: 2
status: spec-ready
pillar: The world is real
updated: 2026-12-24
tags: [spec, phase-2]
---

# 🛠 PHASE 2 SPEC — GATHERING AND INVENTORY

> [!info] Canonical spec (build source)
> The full spec lives in the repo: `docs/Gathering-and-Inventory.md` (v0.1.0). This note is the vault summary for review and quick reference.

> [!success] Status: SPEC READY (2026-12-24) — for owner review and Studio build after Phase 1. No Studio changes yet.

## 1. Scope
Phase 2 makes the world work: full node table with hand and tool gathering, a 24-slot bag + 6-slot hotbar, five gathering tools with durability, crafting at hand / Workbench / Furnace / Campfire, a private Camp Chest, dropped items, and the first item ledger. It also migrates the Phase 1 Wood counter into the bag.

## 2. Key numbers

| Topic | Value |
|---|---|
| Inventory | Bag 24 slots, hotbar 6 slots, Camp Chest 12 slots (private, starter kit) |
| Stack limits | Wood / Stone / Fiber / Scrap 50; Flint / Iron Ore 30; Iron Bar 20; foods 20; Mana Crystal 10; tools and kits 1 |
| Nodes | 259 total: 114 trees, 50 berry bushes, 9 apple trees, 24 reed, 10 stone, 12 flint, 12 iron veins, 6 crystal spires, 10 scrap, 12 mushrooms |
| Tools | Crude Axe / Crude Pickaxe 150 durability; Sickle 200; Iron Axe / Iron Pickaxe 400. 1 durability per completed charge; break at 0; no repair |
| Hand gathering | Trees 2.5 s, Stone Outcrops 3.2 s, Reed 1.0 s (1 Fiber), plus berries, apples, mushrooms, scrap |
| Tool speeds | Crude Axe 1.4 s; Crude Pickaxe 1.8 s (stone/flint), 2.4 s (iron); Iron Axe 0.9 s; Iron Pickaxe 1.1 s (stone/flint), 1.5 s (iron), 2.0 s (crystal); Sickle 0.6 s (2 Fiber) |
| Hand recipes | Crude Axe (2 Wood + 2 Fiber + 1 Stone); Crude Pickaxe (2 Wood + 2 Fiber + 2 Stone) — 1.5 s |
| Workbench recipes | Workbench Kit (6 Wood + 4 Stone + 2 Fiber); Stone Furnace Kit (10 Stone + 4 Wood + 2 Flint); Sickle (2 Wood + 2 Fiber + 2 Scrap); Iron Axe / Iron Pickaxe (2 Wood + 2 Iron Bar + 1 Scrap) — 2.0 s |
| Furnace | 1 Iron Ore + 1 Wood → 1 Iron Bar, 6 s per bar; queue max 5; output buffer max 10 |
| Campfire cooking | Roasted Mushroom: 1 Mushroom → +22 Hunger; Toasted Apple: 1 Apple → +28 Hunger (4 s, needs lit fire) |
| Stations | Public Camp Workbench 14 studs east of the Beacon; per player: 1 chest, 1 workbench, 1 furnace, 2 campfires; ≥ 8 studs apart; ≥ 30 studs from Beacon/pads |
| Food | Berry +12, Apple +18, Mushroom +8 raw, Roasted Mushroom +22, Toasted Apple +28; drink still direct +30 |
| Drops | Owner priority 10 s; pickup radius 6 studs; despawn 120 s; max 50; not saved |
| Death | Keeps all items and tools; same respawn rules as Phase 1 |
| Migration | v1 → v2: Wood counter becomes a Wood stack in the bag; +1 Camp Chest Kit in hotbar slot 2 once; campfires, stats, titles, quest step, discovery kept |
| Tests | G01–G18 in `docs/Gathering-and-Inventory.md` §11 |

## 3. Declared deviations and clarifications
- Starter kit gains the **Camp Chest** (small storage). The claim marker still waits for Phase 3.
- Shared settlement storage stays in Phase 4; the Phase 2 chest is personal.
- A Stone Furnace and Iron Bars are added so tool tiers have a real chain (ore → bar → tool); Crystal Spire needs an Iron Pickaxe.
- Mana Crystal has no Phase 2 recipe. It is stored as the first Phase 5+ material.
- Eating moves from direct `[E] Eat` on a bush to pick → bag/hotbar → use (`F` / Use button). Drinking stays direct.
- Tools are gathering tools only; no combat use and no repair in Phase 2.
- Dropped items vanish on server stop; crashed saves can lose at most 10 s of inventory moves (never duplicate).

## 4. Owner review checklist (defaults active for the build)
- [ ] Death keeps the whole inventory.
- [ ] Bag 24 + hotbar 6, stack limits as listed, no weight.
- [ ] Crude and Iron tool tiers; tools break at 0; no repair.
- [ ] Starter kit = Campfire Kit + Camp Chest Kit (no starter tool).
- [ ] Public Camp Workbench at Camp Hollow; station caps 1 / 1 / 1 / 2.
- [ ] Furnace numbers: 1 Ore + 1 Wood → 1 Bar, 6 s, queue 5, buffer 10.
- [ ] Recipe costs are first-pass balance for the Phase 2 playtest.

## 5. Links
- Phase 1 spec: [[05 Design/Phase 1 - World and Survival]]
- Design Gate: [[05 Design/Design Gate]]
- Roadmap: [[05 Design/Roadmap]]
- Studio audit: `tools/world-foundation/STUDIO-AUDIT.md`
- Dashboard: [[00 Command Center/Dashboard]]
