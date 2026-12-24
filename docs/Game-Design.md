# Solo Civilization — Game Design Overview

**Stage 1 (Identity + Design Gate) · v0.1.0 · 2026-12-24**
The canonical identity is `docs/Design-Gate.md`. System specs are written per phase and listed in `docs/Implementation-Status.md`.

## The game in one paragraph

Solo Civilization is a 80-player persistent Roblox survival civilization game in a modern world torn open by gates. Players awaken as hunters, grow in rank, take contracts, clear gates, gather materials, found or join settlements, build physical and persistent buildings, work jobs, form guilds, trade, wage wars with clear goals, and — if they follow the Shadow path — raise and command an army of shadows. Gates that are ignored break and send monsters toward settlements. The world remembers who built, defended, betrayed, and ruled.

## Design slogan

> **Civilization gameplay is the foundation. Solo Leveling is the identity, theme, and gameplay inspiration.**

## Three loops

| Loop | Time | Player verbs | Reward |
|---|---|---|---|
| **Hunter** | seconds–minutes | move, strike, dodge, parry, use skills, loot, accept contracts | XP, rank progress, materials, gear |
| **Settlement** | 10–25 minute sessions | gather, carry, craft, deposit, place, upgrade, assign jobs, defend | buildings, production, population, safety |
| **Organization & world** | days | recruit, charter guilds, claim territory, set war goals, deploy shadows, join world events | influence, territory, relics, titles, server legends |

## System map and short promise

| System | What the player gets | Where the depth comes from | Phase |
|---|---|---|---|
| **World & survival** | Health, hunger, thirst, weather, day/night, seasons, death and respawn | Calm days make dangerous nights and winters meaningful; food and shelter matter | 1 |
| **Gathering & crafting** | Tools, nodes, recipes, stations, inventory | Tool tiers open new nodes; crafted goods feed hunters and builders | 2 |
| **Settlements** | Claim, Commission Hall, physical buildings, upgrades | Placement matters; buildings can be attacked and must be repaired | 3–4 |
| **Jobs & professions** | Harvester, Engineer, Smith, Alchemist, Medic, Scholar, Quartermaster, Hunter, Commander... | Permissions by job; job headcounts give leaders a labor dashboard | 4, 9 |
| **The System** | Status, level, stats (STR/AGI/VIT/INT/PER), skills, quests, titles | Daily, hidden, and emergency quests connect hunter growth to settlement needs | 5 |
| **Hunter system** | Awakening trial, evaluation, E–S ranks, license, reawakening | Rank opens gates and contracts, not just damage numbers | 5 |
| **Combat** | M1 combos, heavy, dodge, block, parry, guard break, skills, weapons (dagger, sword, spear, bow, gauntlets, scythe...) | Readable tells; PvP and boss mechanics; mobile assist | 5 |
| **Gates & dungeons** | E–S gates in the world, red gates, double dungeons, bosses, dungeon breaks | A gate has a timer; a break sends monsters to the nearest settlement | 6 |
| **Monsters** | Species with habitats, packs, territories, elites, world bosses | Ecosystem pressures settlements and supplies monster materials | 6 |
| **Guilds** | Charters, Guild Hall, ranks, permissions, treasury, logs, alliances, wars | Institutions survive leader logout; every coin is logged | 7 |
| **NPC forces & defense** | Workers, guards, patrols, alarms, raid events | Simple, readable AI with a strict performance budget | 8 |
| **Economy** | Coins, contracts, player shops, caravans, market, taxes, professions | Hunter materials ↔ crafted gear ↔ settlement supplies | 9 |
| **Territory & war** | Claims, outposts, gate territories, war goals, siege windows, treaties | Objective-based war: capture, hold, cut supply; not a damage race | 10 |
| **Shadow army** | Extract, store, grade, name, command shadows | Guard, patrol, haul, escort, raid formations; named commanders | 11 |
| **Monarchs & Rulers** | Relics, pacts, blessings, Monarch raids | Late-game only; changes how guilds lead and shape the map | 12 |
| **World events** | Gate surges, dungeon breaks, world bosses, Monarch omens | Shared server moments with a start, climax, and recovery | 13 |
| **UI & presentation** | Holographic System UI, modern urban + overgrown districts, gates, readable HUD | High contrast, one accent per action, quiet corners when calm | All |

## Identity rules (from the Design Gate)

1. Every feature must give players a reason to work, trade, build, defend, or fight over a place.
2. No paid power. No paid rank. No paid birth lottery.
3. Buildings, walls, gates, and shadows exist in the world and persist.
4. Combat is clear on a phone at 30+ FPS.
5. Systems must produce stories worth retelling.

## Start paths

- **Founder** — spawns as an adult with a Starter Camp Kit. Places and names the Commission Hall. High agency, high risk.
- **Settler** — spawns as a young member of a settlement. Picks a job, grows with a mentor bonus. Safe growth, real belonging.
- **Independent Hunter** — adult with a starter weapon and E-rank license. Works Association contracts, sells materials, owes no land. Solo-friendly.

## Presentation direction

- **Palette:** dark navy `#060B18`, near black `#0B1220`, silver `#C9D4EA`, electric blue `#3B82F6` / `#38BDF8`, shadow purple `#8B5CF6` / `#A855F7`.
- **World:** modern urban districts and abandoned zones outside; gates as tall glowing portals; modern camp → concrete/steel defenses → mana-tech fortresses.
- **UI:** thin blue rules, corner brackets, monospace numbers, one clean quest card, readable prompts. Quiet when calm; stronger in combat and events.
- **Feel:** hit-stop on heavy hits, parry flash, directional dodge, camera kick on boss phases; layered sound with a short silence after a parry.

## What comes next

1. Owner review of the Phase 1 and Phase 2 spec defaults, then the owner go-ahead to build.
2. Build the first playable grey-box from `docs/World-and-Survival.md` and record tests T01–T16 in `docs/Implementation-Status.md`.
3. Build Phase 2 from `docs/Gathering-and-Inventory.md` and record tests G01–G18.
4. Write the Phase 3 spec (settlement claims and construction) after the Phase 1–2 build is proven.

Specs written: `docs/World-and-Survival.md` (Phase 1) and `docs/Gathering-and-Inventory.md` (Phase 2). Studio audit: `tools/world-foundation/STUDIO-AUDIT.md` (place `123540052565365`, empty baseplate, 0 scripts).
