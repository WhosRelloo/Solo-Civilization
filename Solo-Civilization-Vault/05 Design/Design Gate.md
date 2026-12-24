---
type: design-gate
stage: 1
status: approved-v1
version: 1.0
approved: 2026-12-24
updated: 2026-12-24
tags: [design-gate, stage1]
---

# 🟢 DESIGN GATE — v1.0 (ACTIVE)
> [!success] Approved Stage 1 deliverable
> Stage 0 was approved by the owner on 2026-12-24. This is the identity and design gate for the game. Repo copy: `docs/Design-Gate.md`.

## 1. Fantasy
> **You are a newly awakened hunter in a gate-torn world. You grow strong, gather people, raise a settlement, command shadows, and decide what kind of power rules your region.**

You can be an independent hunter, a settler, a founder, a guild officer, a commander, a merchant, or a Shadow Monarch. The world supports personal growth **and** collective civilization growth.

## 2. Target feelings
- **Fantasy** — awakening, The System, hunter ranks, gates, shadows, rising from nobody to a power.
- **Fellowship** — a settlement where every job matters; guilds with roles and shared ownership.
- **Challenge** — gate breaks, bosses, sieges and wars where preparation and skill beat raw numbers.

## 3. Pillars (each can reject a feature)
| # | Pillar | Test question |
|---|---|---|
| 1 | **Civilization first** | Does this Solo Leveling feature give players a reason to work, trade, build, defend, or fight over a place? If not, cut or delay it. |
| 2 | **Power is earned** | Can a player get this with money instead of play? If yes, reject it. |
| 3 | **The world is real** | Does it physically exist in the world and persist after leaving? If it is only a menu number, redesign it. |
| 4 | **Readable action** | Is the fight clear on a phone screen during a 30-player battle at 30+ FPS? If not, simplify it. |
| 5 | **Stories worth retelling** | Does it create a moment a player would tell a friend about? If not, why is it in the game? |

## 4. Core loops
- **Moment (seconds):** `read quest or threat → act → feedback → loot or XP → next step`.
- **Session (10–25 min):** `gather or hunt → craft or donate → place or upgrade → job task → gate or defense event → deposit → visible growth saved`.
- **Meta (days):** `guild grows → claim gate territory → build army and shadows → war or world event → rank up → unlock research → legend recorded`.

## 5. First 60 seconds (design target)
1. Spawn in the world. No logo, no cutscene. The System gives one quest: **"Gather 3 Wood."**
2. A tree and a workbench are in sight. Interact once to harvest with a short readable animation.
3. At 3 wood: reward, title **"Awakened"**, next quest **"Place your Camp."** Ghost preview shows where it fits.
4. After the camp: **"Get evaluated at the Hunter outpost"** or **"Join a settlement."**
5. Inside 3 minutes: one small fight or low-stakes scout event gives a taste of action combat.

**Test:** a first-time player reaches the first reward in under 30 seconds and can say what to do next with no tutorial wall.

## 6. Start paths
| Path | Spawn | First goal | Risk / reward |
|---|---|---|---|
| **Founder** | Adult with Starter Camp Kit (campfire, small storage, claim marker) | Place and name the Commission Hall | High agency, needs recruits, exposed early |
| **Settler** | Young member of an existing settlement | Pick a job at the Job Board; grow with a mentor bonus | Safe growth, depends on the settlement |
| **Independent Hunter** | Adult with starter weapon and E-rank Association license | Take contracts from the Association board | Free, solo-friendly, owns no land |

Nomads who leave keep their skills and can join another settlement or work as an Independent Hunter.

## 7. Locked decisions (v1.0)
| Decision | Value | Why | Revisit |
|---|---|---|---|
| Working title | **Solo Civilization** | Repo name; clear identity | Before page launch |
| Server size | **80 players target** (stress test 100) | 30 FPS + affordable shadows; peers run 80 | After Phase 1 perf test |
| World persistence | **Persistent worlds, no scheduled wipes in v1** | Buildings and guilds must matter | If economy/on-ramp needs resets |
| Year clock | **1 year = 8 days × 16 min ≈ 2.1 h**; 2 days per season; 10 min day / 6 min night | Session feels like part of a year, not a century | Phase 1 playtest |
| Awakening & rank | **Earned via The System, evaluation and deeds; no paid rolls or skips** | Trust; growth fantasy | Never for paid power |
| Hunter ranks | **E, D, C, B, A, S + National Level status; rises via evaluation and deeds** | Canon-inspired and playable | Phase 5 spec |
| Shadow army | **Command layer: guard, patrol, haul, escort, formation — not pets** | Signature difference; ties power to civilization | Phase 11 spec |
| Start paths | **Founder / Settler / Independent Hunter** | Agency, growth, solo floor | First playtest |
| Monetization | **Cosmetics + convenience only** | Genre's biggest trust problem | Never |
| Lore | **Original world and characters inspired by Solo Leveling** | Legal safety + own legends | Always |
| Server authority | **Server owns combat, items, resources, ownership, permissions, territory, rewards** | Fair multiplayer | Always |
| Workflow | **Roblox Studio via MCP; repo holds docs, tools mirrors, art sources** | Matches how Roblox work is built | If team grows |

## 8. Scope
**In:** survival, gathering, crafting, persistent settlements, jobs, hunter awakening/evaluation/ranks/licenses, The System, gates E–S (red gates, double dungeons, breaks), monsters, guilds, NPC guards/workers, economy/contracts/trade/professions, territory and wars with goals, shadow army, Monarch/Ruler endgame, world events, PC + mobile.

**Out (v1):** paid power/rank/birth lotteries; menu-only civilization; 12-boss raid tier at launch; auto-battler wars; licensed Solo Leveling names or art; forced cooperation in the solo floor; real-money trading; cross-server play.

## 9. System map
| System | Core promise | Phase |
|---|---|---|
| World + survival | New player survives and sees a goal | 1 |
| Gathering + inventory + crafting | Short satisfying work with real tools | 2 |
| Settlements + buildings | Physical, persistent places | 3–4 |
| Jobs + professions | Permissions create interdependence | 4, 9 |
| Hunter + The System + combat | Modern action and earned progression | 5 |
| Gates + monsters | Dungeons feed and threaten the world | 6 |
| Guilds | Roles, treasury, logs and history | 7 |
| NPC forces + defense | Workers, guards, raids | 8 |
| Economy | Every role has a buyer | 9 |
| Territory + warfare | Goals, supply, sieges, treaties | 10 |
| Shadow army | Extraction, grades, commands | 11 |
| Monarchs + Rulers | Late-game world conflict | 12 |
| World events | Server-wide moments | 13 |
| Polish + launch | 30 FPS floor, mobile, stress tests | 14 |

## 10. Stage 1 checklist
- [x] Stage 0 approved (2026-12-24)
- [x] Design Gate v1.0
- [x] Game overview (`docs/Game-Design.md`)
- [x] Roadmap (`docs/Roadmap.md`) and [[05 Design/Roadmap]]
- [x] Repo structure like Nightmare Highschool
- [x] Vault checked in Obsidian, banner, canvas rebuilt
- [x] Phase 1 system spec (`docs/World-and-Survival.md`) — [[05 Design/Phase 1 - World and Survival|vault summary]]
- [x] Phase 2 system spec (`docs/Gathering-and-Inventory.md`) — [[05 Design/Phase 2 - Gathering and Inventory|vault summary]]
- [x] Studio place audited before the first build (`tools/world-foundation/STUDIO-AUDIT.md`)

## 11. Open questions for later specs
Exact stats and XP curve (Phase 5); building list and costs (3–4); gate timers and break cadence (6); shadow caps (11); guild hierarchy and tax model (7); war windows and peace rules (10); event schedule and Monarch thresholds (12–13). Tracked in [[00 Command Center/Open Questions]].
