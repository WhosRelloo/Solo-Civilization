---
type: spec
system: World and Survival
stage: 1
phase: 1
status: spec-ready
pillar: The world is real
updated: 2026-12-24
tags: [spec, phase-1]
---

# 🛠 PHASE 1 SPEC — WORLD AND SURVIVAL

> [!info] Canonical spec (build source)
> The full spec lives in the repo: `docs/World-and-Survival.md` (v0.1.0). This note is the vault summary for review and quick reference.

> [!success] Status: SPEC READY (2026-12-24) — for owner review and Studio build. No Studio changes yet.

## 1. Scope
Phase 1 builds the ground floor: spawn, map regions, survival stats, year clock, weather, campfires, death and respawn, the first-minute onboarding chain, and the tests that prove them. No combat, inventory, settlements, or monsters yet.

## 2. Key numbers

| Topic | Value |
|---|---|
| Spawn | Camp Hollow, 5 pads on a radius-18 ring around the Founder's Beacon. Phase 1 = Founder path only |
| Start kit | 1 Campfire Kit; Wood 0; Health 100, Hunger 80, Thirst 80 |
| Map | 1,600 × 1,600 stud grey box; 6 regions: Havenfall (safe hub), Greenreach, Mosswood, Sundered District, Crystal Fen, Ash Ridge |
| Hunger | 80 → 0 in 24 min; 1 pt / 18 s; ×1.5 sprint, ×1.2 Winter, ×1.1 night, ×0.75 near lit campfire |
| Thirst | 80 → 0 in 18 min 40 s; 1 pt / 14 s; ×1.5 sprint, ×1.2 Summer, ×0.9 Winter, ×1.05 night, ×0.8 near lit campfire |
| Warnings | ≤ 30 (bar pulse + one toast per 60 s) |
| At 0 | After 5 s: hunger −1 HP / 2 s; thirst −1 HP / 1.5 s |
| Health regen | After 6 s: +1 HP/s if Hunger and Thirst > 40; +1.5 HP/s near lit campfire |
| Fall damage | Safe ≤ 22 studs; above: floor((h − 22) × 0.4), cap 90 |
| Food / water | Berry +12 (3 per bush, 120 s), Apple +18 (3 per tree, 180 s), Drink +30 (1.5 s hold) |
| Clock | 1 game hour = 40 s; day 05:30–20:30 = 10 min; night 20:30–05:30 = 6 min; season = 2 days; year = 8 days = 128 min |
| Weather | Clear / Overcast / Rain / Storm / Fog / Snow; roll at 00:00, 06:00, 12:00, 18:00; rain/snow doubles campfire burn |
| Campfire | 480 s fuel, +90 s per Wood (cap 720 s), max 2 per player, 12-stud warmth radius, respawn anchor |
| Death / respawn | 5 s countdown (early respawn after 2 s); respawn at latest surviving campfire, else Camp Hollow; stats 100 / 60 / 60; no item or title loss |
| Onboarding | Gather 3 Wood → "Awakened" title → Place campfire → Eat / Drink / Open map → Survive first night → "First Night" title |
| First-minute target | First reward ≤ 30 s median, ≤ 45 s every tester; campfire placed ≤ 90 s |

## 3. Declared deviations from Design Gate v1.0
- Founder only in Phase 1 (Settler in Phase 3, Independent Hunter in Phase 5).
- Onboarding ends at "Survive your first night"; gate steps 4–5 (Hunter outpost / join settlement; first fight) move to Phases 3 and 5.
- "Place your Camp" becomes "Place your campfire" until the claim marker and storage exist (Phase 2–3).
- Wood counter (0–10) and direct eat/drink stand in for inventory until Phase 2 migrates them.

## 4. Owner review checklist (defaults active for the build)
- [ ] Respawn penalty 60 / 60 instead of 80 / 80.
- [ ] No offline drain; world clock stops when no server runs.
- [ ] Max 2 persistent campfires per player.
- [ ] Deep water pushes back; no drowning in Phase 1.
- [ ] Fall damage capped at 90.
- [ ] Map 1,600 × 1,600 for Phase 1; final size after the speed test.

## 5. Test plan (short)
16 tests, T01–T16, in `docs/World-and-Survival.md` §14: first-minute funnel, spawn, drain accuracy, starvation/dehydration, food/water, campfire, year clock, weather/lighting, regions/map, death/respawn, save/rejoin, shutdown/crash, exploits, mobile, load, edge cases. Evidence goes to `tools/world-foundation/checks/` and `REPORT.md`.

## 6. Links
- Design Gate: [[05 Design/Design Gate]]
- Roadmap: [[05 Design/Roadmap]]
- Dashboard: [[00 Command Center/Dashboard]]
- Open questions: [[00 Command Center/Open Questions]]
