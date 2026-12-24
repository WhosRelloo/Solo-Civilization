# Design Gate — Solo Civilization

**Version:** 1.0 · **Date:** 2026-12-24 · **Stage:** 1 (Identity + Design Gate)
**Status:** ACTIVE — owner approved Stage 0 on 2026-12-24 and opened Stage 1 with this design gate.
**Signature line:** "Then I approve Stage 0 and want to start Stage 1 with the design gate and the Nightmare Highschool-style repo structure."
**Research base:** `Solo-Civilization-Vault/01 Stage 0 Recon/Reconnaissance Report.md`

---

## 1. Fantasy

> **You are a newly awakened hunter in a gate-torn world. You grow strong, gather people, raise a settlement, command shadows, and decide what kind of power rules your region.**

You can be an independent hunter, a settler, a founder, a guild officer, a commander, a merchant, or a Shadow Monarch. The world supports personal growth **and** collective civilization growth.

## 2. Target feelings (MDA)

| Feeling | Where it comes from |
|---|---|
| **Fantasy** | Awakening, The System, hunter ranks, gates, shadow soldiers, rising from nobody to a power. |
| **Fellowship** | A settlement where every job matters; guilds with real roles and shared ownership. |
| **Challenge** | Gate breaks, bosses, sieges, and wars where preparation and skill beat raw numbers. |

Not the target: pure submission grind, pay-to-win power, or a dungeon simulator with no civilization.

## 3. Pillars (each can reject a feature)

| # | Pillar | Test question |
|---|---|---|
| 1 | **Civilization first** | Does this Solo Leveling feature give players a reason to work, trade, build, defend, or fight over a place? If not, cut or delay it. |
| 2 | **Power is earned** | Can a player get this with money instead of play? If yes, reject it. |
| 3 | **The world is real** | Does it physically exist in the world and persist after leaving? If it is only a menu number, redesign it. |
| 4 | **Readable action** | Is the fight clear on a phone screen during a 30-player battle at 30+ FPS? If not, simplify it. |
| 5 | **Stories worth retelling** | Does it create a moment a player would tell a friend about? If not, why is it in the game? |

## 4. Core loops

- **Moment-to-moment (seconds):** `read quest or threat → act (harvest / strike / dodge / place) → feedback (sound, number, VFX) → loot or XP → next step`.
- **Session (10–25 min):** `gather or hunt → craft or donate → place or upgrade a building → job task → gate or defense event → deposit → visible growth saved`.
- **Meta (days):** `guild grows → claim gate territory → build army and shadow formations → war or world event → rank up → unlock research → server legend recorded`.

## 5. First 60 seconds (design target)

1. Spawn in the world. No logo, no cutscene. The System gives one quest: **"Gather 3 Wood."**
2. A tree and a workbench are in sight. Interact once to harvest with a short readable animation.
3. At 3 wood: reward, title **"Awakened"**, next quest: **"Place your Camp."** A ghost preview shows where it fits.
4. After placing the camp, the next goal: **"Get evaluated at the Hunter outpost"** or **"Join a settlement."**
5. Inside the first 3 minutes: one small fight or low-stakes scout event gives a taste of the action combat.

**Success test:** a first-time player reaches the first reward in under 30 seconds and can say what to do next, without reading a tutorial wall.

## 6. Start paths

| Path | Spawn | First goal | Risk / reward |
|---|---|---|---|
| **Founder** | Adult with a Starter Camp Kit (campfire, small storage, claim marker) | Place and name the Commission Hall | High agency, needs recruits, exposed early |
| **Settler** | Young member of an existing settlement | Pick a job at the Job Board; grow up with a mentor bonus | Safe growth, depends on the settlement |
| **Independent Hunter** | Adult with a starter weapon and an E-rank Association license | Take contracts from the Association board | Free, solo-friendly, owns no land, sells to settlements |

Nomads who leave a settlement keep their skills and can join another settlement or work as an Independent Hunter.

## 7. Locked decisions (v1.0)

| Decision | Value | Why | Revisit when |
|---|---|---|---|
| Working title | **Solo Civilization** | Repo name; clear identity | Before Roblox page goes live |
| Rating target | **80 players per server** (stress-test at 100) | Keeps 30 FPS + shadows affordable; close to Ninja/Jujutsu (80) | After Phase 1 performance test |
| World persistence | **Persistent worlds, no scheduled wipes in v1** | Buildings and guilds must matter; CSG's key strength | If economy or new-player on-ramp needs seasonal resets |
| Year clock | **1 year = 8 game days; 1 day = 16 min real (10 min day / 6 min night) → ~2.1 h per year; 2 days per season** | A session feels like part of a year, not a century. Avoids CSG's 1 min = 1 year panic. | After Phase 1 playtest |
| Awakening and rank | **Earned through The System, evaluation and deeds; no paid rolls or skips** | Trust; the Solo Leveling fantasy is growth, not a lottery | Never for paid power |
| Hunter ranks | **E, D, C, B, A, S + National Level as an earned status; rank rises via evaluation and deeds** | Canon-inspired but playable; rank has social weight | Phase 5 spec |
| Shadow army | **Command layer (guard, patrol, haul, escort, formation), not pets** | Our signature difference; ties power to civilization | Phase 11 spec |
| Start paths | **Founder / Settler / Independent Hunter** | One path each for agency, growth, and solo play | After first playtest |
| Monetization | **Cosmetics and convenience only; no combat power, no rank, no birth lottery** | Genre's biggest trust problem | Never |
| Lore | **Original world and characters inspired by Solo Leveling; no licensed names or art** | Legal safety + room to build our own legends | Always |
| Server authority | **Server owns combat, items, resources, ownership, permissions, territory, rewards** | Exploit resistance and fair multiplayer | Always |
| Engine workflow | **Roblox Studio via MCP tools; repo holds docs, tools mirrors, art sources** | Matches how Roblox work is built and tested | If team grows |

## 8. Scope

### In scope for the game
World foundation and survival; gathering and crafting; persistent physical settlements; jobs and permissions; hunter awakening, evaluation, ranks and licenses; The System; gates E–S, red gates, double dungeons, dungeon breaks; monster ecosystem; guilds and organizations; NPC guards/workers; economy, contracts, trade, professions; territory, war goals and sieges; shadow army; Monarch/Ruler endgame; world events; PC + mobile.

### Out of scope (v1)
- Paid power, paid rank, paid birth lotteries.
- Menu-only civilization (no world objects).
- A twelve-boss raid tier at launch.
- Auto-battler wars with no player control.
- Licensed Solo Leveling characters, names, or art.
- Forced cooperation with strangers in the solo floor.
- Deep voice moderation, real-money trading, cross-server play.

## 9. System map (Stage 1 overview)

| System | Core promise | First spec phase |
|---|---|---|
| World + survival | A readable world where a new player survives and sees a goal | Phase 1 |
| Gathering + inventory + crafting | Short, satisfying work with real tools | Phase 2 |
| Settlement + buildings | Player-built, physical, persistent places | Phase 3–4 |
| Hunter + The System + combat | Modern action combat and earned progression | Phase 5 |
| Gates + monsters | Dungeons that feed and threaten the world | Phase 6 |
| Guilds | Player institutions with roles, treasury and history | Phase 7 |
| NPC forces + defense | Workers, guards, raids that feel alive | Phase 8 |
| Economy + professions | Every role has a buyer and a purpose | Phase 9 |
| Territory + warfare | Wars with goals, supply, sieges and treaties | Phase 10 |
| Shadow army | Extraction, grades, named shadows, command doctrine | Phase 11 |
| Monarchs + Rulers | Late-game world conflict and relics | Phase 12 |
| World events | Server-wide moments that change the map | Phase 13 |
| Polish + launch | 30 FPS floor, mobile UI, save stress tests | Phase 14 |

## 10. What "done" means for Stage 1

- [x] Stage 0 report approved by owner (2026-12-24)
- [x] Design Gate v1.0 written (`docs/Design-Gate.md`)
- [x] Game overview and system map (`docs/Game-Design.md`)
- [x] Roadmap and stage tracker (`docs/Roadmap.md`)
- [x] Nightmare Highschool-style repo structure (`README.md`, `CHANGELOG.md`, `CLAUDE.md`, `docs/`, `tools/`, `art/`, `updates/discord/`)
- [x] Vault updated to Stage 1 with the approved design gate
- [x] Phase 1 system spec (`docs/World-and-Survival.md`) — 2026-12-24
- [x] Phase 2 system spec (`docs/Gathering-and-Inventory.md`) — 2026-12-24
- [x] Studio place audited before the first build (`tools/world-foundation/STUDIO-AUDIT.md`) — 2026-12-24

## 11. Open questions for later specs

These do not block Stage 1. They are owned by their phases and live in `Solo-Civilization-Vault/00 Command Center/Open Questions.md`:
- Exact stat effects, skill list and XP curve (Phase 5).
- Building list and costs (Phase 3–4).
- Gate rank timers and break cadence (Phase 6).
- Shadow caps and AI budget numbers (Phase 11).
- Guild hierarchy defaults and tax model (Phase 7).
- War windows, capture times and peace rules (Phase 10).
- Event schedule and Monarch unlock thresholds (Phase 12–13).
