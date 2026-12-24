---
type: roadmap
stage: 1
status: active
updated: 2026-12-24
tags: [roadmap, stage1]
---

# 🟡 ROADMAP — Stage 1 ACTIVE
Repo copy: `docs/Roadmap.md`. Phase test evidence: `docs/Implementation-Status.md`.

## Stage 1 — Identity and Design Gate (ACTIVE)
- [x] Stage 0 approved (2026-12-24)
- [x] [[05 Design/Design Gate|Design Gate v1.0]]
- [x] Game overview and system map (`docs/Game-Design.md`)
- [x] Repo structure like Nightmare Highschool (`README.md`, `CHANGELOG.md`, `CLAUDE.md`, `docs/`, `tools/`, `art/`, `updates/discord/`)
- [x] Vault updated, banner added, canvas cleaned, Obsidian render check
- [x] Phase 1 system spec — `docs/World-and-Survival.md` · [[05 Design/Phase 1 - World and Survival|vault summary]]
- [x] Phase 2 system spec — `docs/Gathering-and-Inventory.md` · [[05 Design/Phase 2 - Gathering and Inventory|vault summary]]
- [x] Studio place audited read-only — `tools/world-foundation/STUDIO-AUDIT.md` (place 123540052565365, empty baseplate, 0 scripts)
- [ ] **Next:** first grey-box build + test note (`tools/world-foundation/REPORT.md`)

**Stage 1 exit:** Design Gate active + Phase 1–2 specs ready to build + Studio place audited. All are done. Next: owner review, then the Phase 1 build.

## Development phases
Every phase needs a spec, implementation, and a **playable-state audit**: solo, multiplayer, edge cases, mobile controls, save/load, permissions, exploit resistance, performance.

| # | Phase | Objective | Required systems | Depends on | Exit test |
|---|---|---|---|---|---|
| 1 | **World foundation & survival** | A living world; new player survives and knows what to do | Map regions, spawn, movement, camera, health/hunger/thirst, food/water, day/night/weather, death/respawn, mobile controls | — | 3 testers survive 10 min and reach first goal unaided; 30 FPS mid phone |
| 2 | **Gathering, crafting, inventory** | Satisfying persistent resource loop | Tools, nodes, gather animations, inventory, hotbar, crafting stations, recipes, item data, save/load | 1 | Gather → carry → store → craft → rejoin matches server ledger |
| 3 | **Settlement claims & construction** | Real persistent places | Claim marker/Commission Hall, placement, costs, permissions, upgrades, persistence | 2 | Founder places 5 buildings and rejoins; intruder cannot build |
| 4 | **Storage, production, upkeep** | Settlement produces and needs management | Shared storage, production buildings, job bonuses, upkeep, settlement levels | 3 | Production/upkeep correct; logs show every deposit/withdraw |
| 5 | **Hunter creation, awakening, combat** | Action combat synced in multiplayer | Awakening trial, evaluation, license/rank, System (status/quests/titles), M1 combo, dodge, block, parry, skills, weapons, hit validation | 1, 2 | 2 clients fight monster + each other; no desync; mobile works |
| 6 | **Gates, monsters, dungeon progression** | Dungeons feed and threaten the world | Gate spawn/rank/timer, instances, bosses, loot, red gates, double dungeons, break event | 5 | E and D gate cleared; ignored gate breaks; restart-safe |
| 7 | **Guilds & organizations** | Player-run institutions | Create guild, charter, ranks/permissions, invites, Guild Hall, treasury, logs, message board, diplomacy records | 3, 4 | Ranks, money, buildings persist after rejoin; exploit test |
| 8 | **NPC forces & settlement defense** | Guards/workers + raids | Worker NPCs, guard posts, patrols, alarms, raid events, wall/gate damage, capture rules | 4, 5, 7 | NPCs guard a raid; attacker has an objective; restart recovery |
| 9 | **Economy, crafting & professions** | Every role matters | Contract board, player shops/trade, currency, taxes, profession mastery, recipes, market UI | 2, 4, 7 | Trade works; contract escrow correct on complete/cancel/abandon |
| 10 | **Territory control & warfare** | Wars with objectives | Territory tiles, outposts, claims, war goals, siege windows, supply, peace terms, bonuses | 8, 9 | War → objective → capture → treaty changes ownership |
| 11 | **Shadow army systems** | Signature Solo Leveling layer | Extraction, storage, grades, named shadows, Shadow Exchange, orders (guard/patrol/haul/escort/formation), buildings, AI budget | 5, 8 | Extract, patrol, haul; shadows defend a raid; FPS budget kept |
| 12 | **Advanced awakenings & endgame** | Long-term chase | Reawakening quest, job changes, advanced skills, relics, Monarch/Ruler research, S-rank trials | 5, 6, 11 | Max-rank hunter + guild unlock an endgame event; saves |
| 13 | **World events & large encounters** | Memorable server moments | Scheduler, omens, Monarch raid, world boss, announcements, rewards, crash recovery | 6, 10, 11, 12 | 30+ players in one event; rewards once; crash-safe |
| 14 | **Optimization, UI polish, launch prep** | Shippable game | Profiling, streaming, NPC budgets, mobile UI, accessibility, tutorials, moderation tools, monetization review, launch checklist | all | 100 players + 30 shadows + 2 raids pass; new player reward < 30 s |

## Rules
- Do not skip phases. Do not build a phase before its spec exists.
- Fix the cause of any failed check; do not hide errors.
- Log every decision in the vault and every change in the repo `CHANGELOG.md`.
