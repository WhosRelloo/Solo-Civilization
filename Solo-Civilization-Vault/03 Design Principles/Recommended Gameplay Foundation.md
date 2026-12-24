---
type: proposal
status: adopted-in-design-gate-v1
updated: 2026-12-24
tags: [proposal, foundation]
---

# 🏗 RECOMMENDED GAMEPLAY FOUNDATION
> [!success] Adopted into [[05 Design/Design Gate|Design Gate v1.0]] on 2026-12-24. Stage 1 system specs and the roadmap turn it into buildable work.

## The fantasy
**You are a newly awakened hunter in a world where gates are tearing open.** You can stay independent, join a guild, found a settlement, or become the one who commands an army of shadows. Your strength has to mean something for the place you call home.

## The two-level promise
> **Civilization gameplay is the foundation. Solo Leveling is the identity, theme, and gameplay inspiration.**

| Layer | What the player does | Time scale | Reward |
|---|---|---|---|
| **Hunter** | Awaken → test → license → take Association contract / guild job → clear gates, hunt beasts, gather rare materials → train skills → raise rank | Minutes to hours | XP, rank, gear, titles, skills, shadow materials |
| **Settlement** | Camp → claim → build → assign jobs → produce → survive gate breaks and raids → expand territory | Sessions to days | Buildings, population, production, defense, territory |
| **Organization** | Guild charter → headquarters → roles → treasury → diplomacy/wars → research → control gate territories | Days to weeks | Power, influence, history, world events |
| **World** | Gate breaks, high-rank gates, double/red dungeons, Monarch/Ruler threats, season events | Server-wide | Legends, rare progression, unique unlocks |

## Start paths (three on-ramps)
- **Founder:** spawn as an adult with a starter Camp Kit (small storage + campfire + claim marker). Choose a spot, name the settlement, place the **Commission Hall** (first building). High agency; must recruit.
- **Settler (born-in):** join an existing settlement; pick a job; inherit a small ancestry perk; grow up faster with a mentor bonus from working near job stations.
- **Independent Hunter:** no settlement; get an E-rank license from the Association; take contracts (gather a material, clear a low gate as support, escort). Sells goods to settlements. Full solo loop, and guilds can hire them.

## Core loops (draft)
- **Minute loop:** see quest → travel to node/gate → fight or gather with a short, responsive verb → feedback + loot → The System updates quest/XP.
- **Session loop:** gather/craft → place/upgrade a building → assign a job → defend or clear a gate → deposit materials → unlock a new system → log off with progress saved.
- **Meta loop:** guild grows → claims a gate territory → builds army + shadow formations → wins a war or server event → unlocks higher buildings/ranks → faces high-rank gates and Monarch content.

## First 60 seconds (target design)
1. Spawn in the world (no logo, no cutscene). The System window opens once with one quest: *"Gather 3 Wood."*
2. One workbench + one tree within sight. `E` harvests with a readable animation.
3. At 3 wood, a reward + next quest: *"Place your Camp."* A ghost preview shows where it fits.
4. At camp placement: title unlock ("Awakened"), next goal: *"Get evaluated at the Hunter outpost"* (or *"Join a settlement"*).
5. Within the first 3 minutes: a small fight or a low-stakes gate/scout event gives a taste of power.

## Proposed pillars (testable)
1. **Civilization first** — every Solo Leveling system must give players a reason to build, trade, defend, or fight over a place. *(Reject: isolated dungeon-select menu.)*
2. **Power is earned** — no paid combat power, no paid rank, no paid birth lottery. *(Reject: 5× demigod chance.)*
3. **The world is real** — buildings, gates, walls, and shadows physically exist and persist. *(Reject: menu-only settlement.)*
4. **Readable action** — responsive on PC and phone, clear tells, no clutter. *(Reject: effects that hide the enemy's attack.)*
5. **Stories worth retelling** — systems produce betrayals, last stands, and legends. *(Reject: static, consequence-free systems.)*

## Open design choices (decide in Stage 1)
- Server size: 60 vs 100 (test mobile + battle load first).
- World persistence: permanent worlds vs seasonal worlds with legacy transfer (like Smth's skill persistence).
- Year clock: 10–15 min per year (slower than CSG's 1 min).
- Whether settlements are player-founded only, or one NPC starter town per server is an anchor.
- How fast a solo hunter can build a camp (goal: 10–15 min for first storage + campfire).
- Shadow army cap and AI budget (server performance is the limit).
- Monetization: cosmetics, cosmetics+, convenience only. No combat stats.
