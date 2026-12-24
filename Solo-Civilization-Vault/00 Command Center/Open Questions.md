---
type: questions
updated: 2026-12-24
tags: [questions]
---

# ❓ OPEN QUESTIONS
Facts we could not confirm, and decisions for the owner. Add new items as `- [ ]`.

## Decided in Design Gate v1.0 (owner can still change)
- [x] Server size: **80 players target**, stress-test at 100.
- [x] World persistence: **persistent worlds, no scheduled wipes in v1**.
- [x] Year clock: **1 year = 8 days × 16 min ≈ 2.1 h**, 2 days per season.
- [x] Start paths: **Founder / Settler / Independent Hunter**.
- [x] Ranks: **earned** via The System, evaluation and deeds; no paid rolls.
- [x] Shadows: **command layer** (guard, patrol, haul, escort, formation).
- [x] Monetization: **cosmetics + convenience only**.
- [x] Repo layout: mirror Nightmare Highschool + this vault.

## Phase 1 spec defaults — owner review (defaults active for the build)
- [ ] Respawn penalty: Hunger and Thirst 60 on respawn (from 80); nothing lost.
- [ ] No offline drain; world clock stops when no server runs.
- [ ] Max 2 persistent campfires per player; fuel burns only while the server runs.
- [ ] Deep water pushes back; no drowning in Phase 1.
- [ ] Fall damage capped at 90, so a fall cannot kill from full health.
- [ ] Map size: 1,600 × 1,600 studs grey box for Phase 1; final size after the speed test.
- [ ] Onboarding ends at "Survive your first night" in Phase 1 (gate steps 4–5 move to Phases 3 and 5).

## Phase 2 spec defaults — owner review (defaults active for the build)
- [ ] Death keeps the whole inventory (no drop on death).
- [ ] Bag 24 + hotbar 6; stack limits per spec; no weight system.
- [ ] Crude and Iron tool tiers; tools break at 0 with no repair.
- [ ] Starter kit = Campfire Kit + Camp Chest Kit (no starter tool).
- [ ] Public Camp Workbench at Camp Hollow; caps: 1 chest / 1 workbench / 1 furnace / 2 campfires.
- [ ] Furnace: 1 Iron Ore + 1 Wood → 1 Iron Bar, 6 s, queue 5, buffer 10.
- [ ] Recipe costs are first-pass balance for the Phase 2 playtest.
- [ ] Mana Crystal has no Phase 2 recipe (saved for Phase 5+).

## About the game that was open (Generic Mythology) — still unknown
- [ ] How are civilizations/teams ("Alexandria", "6KNIA", "Fallen One", "Drakon", "Pelion", "Jollyland") created, joined, renamed, and led?
- [ ] What exactly does ancestry (Aegean, Levantine, Northern, Nilotic, Anatolian) change?
- [ ] How does devotion work ("Devotee of Hercules / of Ares") and what are the 8 gods' blessings?
- [ ] What is "Soul Points" used for? What is "Demigod Chance"?
- [ ] Full building list, costs, jobs, and age rules.
- [ ] Full combat model: weapon list, parry/feint windows, stamina, kick, throw, stagger, armour.
- [ ] Death and rebirth rules: what drops, what persists, what happens when a leader dies?
- [ ] How is data saved and how long does a server world last?
- [ ] Exact team panel logic (Nomad/Alexandria + colored teams together).

## About the genre
- [ ] Does SuperNations' war declaration change mechanics (loot, damage), or is it only a record?
- [ ] Do any comparable games support real player-to-player trading? (None documented.)
- [ ] What makes players stay past week one? (Weak evidence only: inheritance, weekly events, clan rolls.)

## Stage 1 — to answer in system specs
- [x] Phase 1: survival drain rates, start stats, respawn rules, map size and regions — answered in [[05 Design/Phase 1 - World and Survival]] (defaults await owner review).
- [x] Phase 2: tool tiers, node respawn, first recipes, inventory size, hotbar layout — answered in [[05 Design/Phase 2 - Gathering and Inventory]] (defaults await owner review).
- [ ] Phase 3–4: building list, costs, footprints, upkeep, production rates.
- [ ] Phase 5: stats, skills, XP curve, combat frame data, weapon identities.
- [ ] Phase 6: gate ranks, timers, dungeon length, boss mechanics, break cadence.
- [ ] Phase 7: guild rank permissions, treasury, tax model.
- [ ] Phase 10: war windows, capture times, supply numbers, peace rules.
- [ ] Phase 11: shadow extraction odds, field caps, AI budget, per-grade stats.
- [ ] Phase 12–13: Monarch/Ruler unlock thresholds and event schedule.
- [x] Studio place audit: place 123540052565365 is an empty baseplate with one SpawnLocation and 0 scripts; full state in `tools/world-foundation/STUDIO-AUDIT.md`.
- [ ] Before the first playtest: confirm DataStore API access and set the production server size (target 80; Studio shows default 60).

## Experience questions (answer by playtest)
- [ ] What is the first-minute hook with no NPC tutorial wall?
- [ ] What is the loss condition, and what can never be lost?
- [ ] How do shadows help a settlement *before* a player is strong?
- [ ] How does a settlement protect a low-rank hunter from a high-rank raider (fairness)?
- [ ] What is the single most shareable player story we want?
