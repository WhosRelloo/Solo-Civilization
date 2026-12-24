---
type: tracker
stage: 1
updated: 2026-12-24
tags: [tracker]
---

# ✅ PROGRESS TRACKER

## Stage 0 — Reconnaissance (COMPLETE ✅)

- [x] Confirm which game is open in Roblox Player (place ID from client log)
- [x] Observe core HUD, survival, gathering, carrying, deposit prompts, store
- [x] Capture teams/ancestry panel, nameplates, chat, year/season/time
- [x] Observe a player-built settlement (walls, job board, crafting table, storage)
- [x] Research Civilization Survival Game
- [x] Research Generic Mythology Civilization Game
- [x] Research Ninja Civilization
- [x] Research Jujutsu Civilization
- [x] Research SuperNations
- [x] Research Villagism
- [x] Research Smth Civilization, Space Civilization Game, World of Nations, Humanlife 3, Risk Universalis
- [x] Comparative analysis and design principles
- [x] Write the Stage 0 reconnaissance report
- [x] Create the new Obsidian vault (this archive)
- [x] **Owner approved Stage 0 (2026-12-24)**
- [ ] Optional deep-dive: controlled playtest of the open game (deferred; not required for Stage 1)

## Stage 1 — Identity + Design Gate (ACTIVE 🟢)

- [x] Design Gate v1.0 written: fantasy, target feelings, 5 pillars, 3 loops, first-60-seconds, 3 start paths, 12 locked decisions, scope in/out
- [x] Game Design overview and system map (`docs/Game-Design.md`)
- [x] Roadmap and phase exit tests (`docs/Roadmap.md`, [[05 Design/Roadmap]])
- [x] Repo structured like Nightmare Highschool: `README.md`, `CHANGELOG.md`, `CLAUDE.md`, `.gitignore`, `docs/`, `tools/`, `art/`, `updates/discord/`
- [x] Vault opened in Obsidian 1.15.1 and checked: theme, callouts, canvas, templates
- [x] Cover banner generated and embedded
- [x] Canvas map rebuilt for clean cards and labels
- [x] Vault approved and updated to Stage 1
- [x] Phase 1 system spec: `docs/World-and-Survival.md` — [[05 Design/Phase 1 - World and Survival|vault summary]] (spec ready for owner review)
- [x] Phase 2 system spec: `docs/Gathering-and-Inventory.md` — [[05 Design/Phase 2 - Gathering and Inventory|vault summary]] (spec ready for owner review)
- [x] Solo Civilization Studio place audited read-only: place 123540052565365, empty baseplate, 0 scripts → `tools/world-foundation/STUDIO-AUDIT.md`
- [ ] First grey-box build + playable-state audit in `tools/world-foundation/REPORT.md`

## Development phases — tracker

| # | Phase | Status | Exit condition |
|---|---|---|---|
| 1 | World foundation and survival | 🟡 Spec ready + Studio audited — build next | Player spawns, survives, and finds the first goal in under 60 s |
| 2 | Resource gathering and inventory | 🔒 | Gather → carry → store → craft works and saves |
| 3 | Settlement claims and construction | 🔒 | Founder claims, places buildings, re-joins and finds them saved |
| 4 | Settlement storage, production, upkeep | 🔒 | Resources flow, buildings produce, upkeep drains |
| 5 | Hunter creation, awakening, combat | 🔒 | Evaluation, license, rank, full combat loop tested in multiplayer |
| 6 | Gates, monsters, dungeon progression | 🔒 | Ranked gates, dungeon run, dungeon break event |
| 7 | Guilds, organization management, recruitment | 🔒 | Create guild, ranks/permissions survive rejoin |
| 8 | NPC forces and settlement defense | 🔒 | Guards/workers act; a raid can be defended |
| 9 | Economy, crafting, professions | 🔒 | Player trading and profession roles have real value |
| 10 | Territory control and warfare | 🔒 | Claim, contest, siege, capture, post-war state |
| 11 | Shadow army systems | 🔒 | Extract, store, deploy, command shadows in defense/war |
| 12 | Advanced awakenings and endgame | 🔒 | Monarch/Ruler content gated behind real progression |
| 13 | World events and large-scale encounters | 🔒 | Server-wide event affects settlements and saves correctly |
| 14 | Optimization, UI polish, launch prep | 🔒 | Mobile + PC checks, perf budget, save-stress test pass |

## Completion rule
A phase is ✅ only when its **playable-state audit** passes: normal play, multiplayer, edge cases, mobile controls, saving/loading, permissions, exploit resistance, performance. The test note must exist in the repo `tools/` and be indexed in `docs/Implementation-Status.md`.
