---
type: report
stage: 0
status: approved
updated: 2026-12-24
tags: [stage0, report, reconnaissance]
---

# 📜 STAGE 0 RECONNAISSANCE REPORT
**Project:** Solo Leveling × Civilization Survival (Roblox) · **Date:** 2026-12-24 · **Status:** awaiting owner approval
**Rule:** no development begins until this report is approved.

> [!success] APPROVED by the owner on 2026-12-24. Stage 1 is active. The approved identity now lives in [[05 Design/Design Gate]].

---

## 1. The game open in Roblox Player — findings

**Game:** Generic Mythology Civilization Game by RipaccOf (place `112705528754377`, universe `10613557664`).
**How identified:** the live Roblox Player window + its client log. Full field notes: [[01 Stage 0 Recon/Open Game - Generic Mythology Civilization Game]].

**What it is:** a 100-player ancient-Greece survival civilization game, ~80% rating, ~228K visits, ~150–250 players online in Dec 2026 (peak 364 on Dec 15). Its own description says "heavily Inspired by civilization survival game" and then lists only combat controls.

**What we saw live (partial session, server Year 220 → 234):**
- **HUD:** top strip with game version, year, season, time; left rail of four icon buttons (bag = Store via `G`); right "People / Ancestry" panel; bottom-left Health / Hunger / Thirst bars; 4-slot hotbar (Small Rock, Carrots); currency counter.
- **Survival is tight:** hunger and thirst dropped to 16–26 while the player stood in a settlement; year advanced about 1 per minute; rain, night, winter arrived during observation.
- **Gathering is physical:** the player holds one log and donates it at a station: `E Add held material [Log 1/3]` at Medium Storage, `Log 0/2, Rock 0/1` at a Job Board, `Log / Rock` at a Crafting Table. `R Harvest` picks up trees/crops.
- **Settlement:** players were building a stone-and-wood keep with columns, towers, wooden floors, a crafting table, storage, a job board, and a giant white statue. Buildings stayed alive while we watched.
- **Identity is the hook:** nameplates carry a title line, ancestry, role, height, name, number. Seen: **"Devotee of Hercules / Aegean Civilian"**, **"Devotee of Ares / Northern Civilian"**, **"Leader of Bolowinia"**. Panel groups: Nomad, Alexandria, Fallen One, Drakon, 6KNIA, later Pelion and Jollyland; ancestries Aegean, Levantine, Northern, Nilotic, Anatolian. Chat announced team changes ("You are now on the 6KNIA team").
- **Combat is deeper on paper:** M1, feint (LMB+RMB), block (hold RMB), timed parry (RMB), kick (`Q`), throw mode (`T`), crouch (`C`), map (`M`), leader waypoints (`H`); weapon trade-offs.
- **Store:** event summon "Summon Santa" 500 R$ with a countdown, Christmas hat 29 R$, and single-life appearance rerolls for 5 R$ with a watch-ad option. External store data lists "5× Demigod Chance" for R$149 and other stat passes.
- **Gods as server content:** badges for "Encounter A God" (one of 8 gods on the server, 3,002 wins) and "Defeat Zeus" (only 7 wins ever).

**Verdict:** it has a real identity layer (Greek gods, ancestry, devotion, demigods) and the best melee kit in the genre on paper, but weak onboarding, fast starvation, a store-first `G` key, a paid birth lottery, no documentation, and no visible long-term civilization endgame. We did not test full construction, jobs, combat, or god encounters — see [[00 Command Center/Open Questions]].

---

## 2. Every comparable game investigated

Full studies live in [[02 Comparable Games/Comparison Matrix|02 — Comparable Games]].

| Game | What it is | Why it matters | Headline numbers (Dec 2026) |
|---|---|---|---|
| **civilization survival game** (Saurus Era / Lifesaur) | The genre founder: lineage, village → kingdom → empire, persistent buildings, jobs, seasons, boats | The DNA every other game copies | 32M visits, 77% rating, peak 8.3K (Jul 2025), now ~100–300 CCU |
| **SuperNations** (coolest_equestrian) | 50-player civ game with founder/born-in starts, powers, 4 civs/server, force-field walls, leader diplomacy table | Deepest organization and warfare rules in the genre | 7.1M visits, ~75% rating, ~1.8–4.4K CCU, 50-player servers |
| **Generic Mythology Civilization Game** (RipaccOf) | Greek-mythology civ game; gods, demigods, devotion, parry melee | The game open on the owner's screen | ~228K visits, ~80% rating, ~150–250 CCU |
| **Ninja Civilization** (Fresh_Pemmican) | Naruto-style civ game: clans, elements, jutsu, villages, Kage, roaming bosses | Current genre leader by CCU; shows identity layer power | 3.4M visits, 79% rating, ~9.2K CCU, 80-player servers |
| **Jujutsu Civilization** (Boss Studio) | JJK-style civ game: cursed techniques, clans, schools, Domain Expansion events | Highest approval + longest sessions; fastest visit growth | 410K visits in ~11 days, 98% rating, ~1.5K CCU, 28.5 min avg session |
| **Villagism** (SirNoodle3rd) | 40-player medieval town roleplay: King, Knight, Medic, Civilian, Pillager, betray/revolution | Pure player-society roles and betrayal stories | 374K visits, ~65% rating, "fading" CCU |
| **Smth Civilization** (Roblox JD) | Fan-made CSG-style game: claim land, crown leader, vote, goblin camps, weather events | Shows demand for a modernized CSG | 203K visits, 76% rating, 100-player servers |
| **Space Civilization Game** (Wobble's Studios) | 60-player, 4 nations on separate planets, ships, mechs, Bounty Hunter job, one-life rule | Fastest riser; strong tutorial and anti-P2W revive rule | 667K+ visits, 86–88% rating, ~2.3–3K CCU, 20 min sessions |
| **World of Nations** (CasKasl) | 12-player grand-strategy rounds: 200+ nations, focus trees, war goals, peace deals | Proves short, dense political sessions retain players | 2.9–3M visits, 70% rating, ~250–620 CCU, 2.5-hour rounds |
| **Humanlife 3: Civilization**, **Risk Universalis** | 105-player civilization sandbox; 50-player conquest roleplay with staff-run rules | Lessons in governance and cautionary retention | Humanlife: 5.6M visits, CCU down 61% in 91 days · Risk: 129K group members |

---

## 3. Systems and gameplay loops discovered

### The shared genre loop (all settlement games)
`Spawn as child or founder → chop trees / mine rocks → craft basic tools → place/feed Town Hall → donate materials to unlock jobs and buildings → pick a job → build walls, houses, storage, crafting stations → eat/drink to survive → grow old, have a family → raid or defend → die and be reborn into the village you built.`

### System inventory found across the genre
- **Survival:** hunger, thirst, health, (nutrition in CSG); aging ~1 year/min; seasons/weather; death drops; rebirth as a child.
- **Gathering/crafting:** tiered tools; crafting tables tied to Town Hall tier; smelting, cooking, farming, animal breeding, tailoring, alchemy planned.
- **Settlement:** founder places and names a Town Hall; buildings placed in the world from plans; 4 civs per server; donation-based upgrades; buildings persist offline.
- **Jobs/roles:** Harvester, Hunter, Warrior, Engineer, Farmer, Tailor, Scholar, Cook, Blacksmith, Bounty Hunter; switch cost ~5 XP; permissions tied to job.
- **Leadership:** oldest-leader, monarchy with heirs, democracy with timed elections (CSG); founder + heirs + exile vote + announcements + diplomacy table (SuperNations); Kage succession (Ninja); King and betray/revolt (Villagism).
- **Organizations/politics:** mostly Discord-side in CSG; in-game leader diplomacy in SuperNations; war goals in World of Nations; guilds/factions largely missing as an in-game system.
- **Territory/war:** banners (CSG), wall-ring force field with weaker gates and one-piece disable (SuperNations), Town Hall destruction stops at walls (SuperNations), emergent raids in Ninja/Jujutsu; no real siege-point systems.
- **Combat:** CSG simple block/kick/throw; Mythology adds feint/parry/throw; SuperNations adds limb loss, prisons, auto-turrets, auto-friendly-fire toggle; Ninja/Jujutsu add ability kits bought with XP.
- **Economy/trade:** weak across the board. CSG has coins + wandering NPC merchant; SuperNations has Credits from daily streaks + NPC trader, no coin wages; no documented player-to-player trading in any game we studied.
- **Identity rolls:** genes/height, clan/element, cursed technique, powers, ancestry/gods, demigod chance. Often sold as rerolls.
- **Persistence:** CSG keeps buildings per server; SuperNations wipes worlds every 2 weeks; Death/rebirth is the main progression.

---

## 4. Strongest mechanics worth learning from

1. **Two on-ramps: founder vs born-in** (SuperNations). Founder = instant agency; born-in = long investment. Add a third: **independent hunter/nomad** with own progression.
2. **Roles as permissions** (SuperNations). Only Engineer builds walls, only Blacksmith crafts gear. It forces interdependence and kills one-man armies. Show job headcounts to leaders.
3. **Succession and continuity** (SuperNations heirs with visible outlines, auto-handover, Town Hall rebuild). Organizations survive logout.
4. **Diplomacy as a UI** (SuperNations leader table; World of Nations war goals). Alliances, wars, and messages become records, not chat promises.
5. **Rule-based sieges** (SuperNations force field + weaker gates + one broken piece disables the field). Clear objectives, real raid windows.
6. **Recoverable loss** (Town Hall loss destroys interior but walls stand; rebuild blueprint). Harsh but not run-ending.
7. **Generational stakes** (CSG, Ninja, Jujutsu). Family, inherited traits, rebirth into the village you built give meaning beyond one life.
8. **A dangerous, scarce resource that pulls players together** (SuperNations Vibranium meteor, Ninja hourly meteor, CSG ore nodes). Time-boxed world objectives create fights and cooperation.
9. **Skill expression** (Mythology feint/parry/kick/throw; Jujutsu technique kits). Combat should let a skilled low-rank player matter.
10. **Late, near-impossible goals** (Mythology "Defeat Zeus": 7 wins ever). Aspirational content gives the server a legend.
11. **Short-round politics** (World of Nations, 2.5-hour rounds and a map vote). A useful pattern for events, not for our persistent world.
12. **Clean anti-P2W precedent** (Space Civilization: paid revive is void if another player caused the death). Money can never buy combat immunity.

---

## 5. Weaknesses and limitations of the existing genre

1. **Slow, text-heavy starts.** Villagism's own players said onboarding was "a lot of text and walking". CSG starts players as a Harvester child with little to do; Ninja players ask "what is the goal?".
2. **Grind instead of decisions.** Chop → carry one log → deposit → repeat. No automation, logistics, or interesting choices for most of a session.
3. **Same template, different skin.** Ninja and Jujutsu descriptions are near word-for-word copies. Creators reskin CSG and add a birth-roll IP layer.
4. **Paid power at birth.** Demigod chance passes, clan/eye rerolls, one-life powers. This undermines fairness and trust.
5. **No formal economy.** Almost no player-to-player trade, wages, taxes, or markets. Merchants are NPC vending machines.
6. **Thin war systems.** Most "wars" are unscripted raids; no supply, objectives, timers, or consequences beyond killing and breaking walls. Two games added leader diplomacy only in Dec 2026.
7. **Weak endgame.** Once walls are up and the Town Hall is tier 3, there is little to do but raid or reroll a new life. Big server size does not fix this (Humanlife 3 is down 61% in 91 days despite 5.6M visits).
8. **Griefing and random lethality.** New players get killed while defenseless; leaders get assassinated; no fair protection or bounty systems in most games.
9. **Bugs, dupes, lag, data loss.** CSG patch notes are a long war on dupes, memory leaks, stuck children, and voided items. Built areas drop to low FPS (we saw 25 FPS in Mythology).
10. **Opaque UI and undocumented rules.** No official wikis or patch notes; fan wikis have "needs checking" placeholders; tiny text; key bindings that surprise (`G` = store).
11. **Fast clocks, high pressure.** Years pass every minute; hunger/thirst can collapse a new player before they understand the loop.
12. **The "identity layer" is the only real differentiator.** Whoever has the strongest IP + cleanest systems wins.

---

## 6. Opportunities to modernize the genre

1. **Make the first 60 seconds playable, not explainable.** Spawn in the world, one clear verb within 10 s (harvest / strike a gate), a small win within 30 s, a visible next goal.
2. **Turn the System into the civilization UI.** Quests, dailies, titles, job changes, stat points are not a separate menu — they are how a player advances their settlement and themselves.
3. **Turn Gate breaks into living world events.** A gate that is not cleared spawns monsters that march on the nearest settlement. Every player has a reason to care, and every guild has a job.
4. **Make the Shadow army a real command layer**, not pets: assign shadows to guard duty, hauling, patrol routes, dungeon runs, siege formations. This is unique to Solo Leveling and fits civilization gameplay.
5. **Replace birth lotteries with earned awakening/reawakening.** Rank is a public journey, not a purchase.
6. **Give the economy real jobs:** player merchants, contracts, guild treasuries, taxes, supply caravans, repair materials for sieges, dungeon materials only hunters can bring back.
7. **Rule-based warfare with supply:** walls, gates, capture points, watchtowers, supply depots, siege windows, war goals, post-war treaties. Gate control means resource access.
8. **Protect new players and fair fights:** safe starter zones, spawn protection, anti-steamroll costs, bounty system, no paid power.
9. **Solve the grind with logistics and logistics roles:** carts, mules, lifts, roads that actually speed movement, storage networks, shadow haulers, automation unlocked by buildings.
10. **Give the world a memory:** statues of top hunters, guild halls, named dungeons, titles, leaderboards, world-first kills, a Hall of Monarchs.
11. **Mobile-first, readable UI.** Thumb-reach controls, big prompts, clear color coding, 30 FPS floor on mid phones.
12. **Be honest and loud with updates:** public changelog, transparent drop rates, fair monetization (cosmetic + convenience only).

---

## 7. Recommended gameplay foundation (for Stage 1, if approved)

> [!note] This is a recommendation, not built code. Stage 1 turns it into the design gate.

**The one-line fantasy:** *You are a newly awakened hunter in a world where gates are tearing open. Survive, grow strong, gather people, raise a settlement, command shadows, and decide what kind of power rules your region.*

**Three interlocking loops:**
- **Hunter loop (minutes):** train → take a contract/quest → clear a gate or hunt beasts in the world → loot essence stones, mana crystals, materials, XP → awaken skills → raise rank.
- **Settlement loop (sessions):** gather/craft → place buildings and claim land → assign residents to jobs → defend against beasts/raids → expand production → project territory.
- **Power loop (days):** guilds form → claim gate territories → build armies and shadow forces → fight over resources and gates → world events (dungeon breaks, high-rank gates, Monarch threats) → server legends.

**Start options:**
- **Settlement Founder:** place a small camp/outpost with a "Commission Hall", pick a name. High agency, high risk.
- **Born-in / Settler:** join a settlement, pick a job, inherit a small perk. Lower pressure, steady growth.
- **Independent Hunter:** no home settlement; take Hunter Association contracts, get paid in coins/materials, sell to settlements. Gives solo players a real floor and lets factions hire them.

**Proposed pillars (each rejects features):**
1. **Civilization first:** every Solo Leveling system must give players a reason to work, trade, build, defend, or fight over a place. Rejects any isolated "dungeon simulator" feature.
2. **Power must be earned:** skill and time beat money. Rejects any paid combat power.
3. **Every object in the world matters:** buildings are physical, destructible, and save. Rejects menu-only civilization.
4. **Readable, modern action:** responsive PC + mobile combat with clear tells, readable UI, 30+ FPS. Rejects clutter.
5. **Stories worth retelling:** systems that produce betrayals, last stands, shadow armies saving a city, gate breaks. Rejects quiet, static worlds.

**Server shape (proposal):** 100-player world, persistent per-server world (no forced wipes in v1; decide in Stage 1), world years run slower than CSG (e.g., 10–15 min per year) so a session feels like a season, not a century. Jobs/roles + permissions modeled on the best of SuperNations. Ranked Hunter licenses E→S; gates E→S spawn with consequences.

---

## 8. Systems that should be original to our experience

| Original system | What it is | Why it beats the genre | Grader question it solves |
|---|---|---|---|
| **The System as Civilization UI** | Status window, quests, daily missions, titles, job-change, stat points — shared between hunter and settlement | The System *is* the onboarding and the goal list | "What is the goal?" |
| **Gates as living territory** | Gates spawn in the overworld, are ranked E–S, can break and spill monsters toward settlements; guilds can claim and stabilize them | Turns dungeons into political map objects | "Why fight over land?" |
| **Shadow Command Doctrine** | Shadows are graded, stored, assigned to roles (defend, patrol, haul, escort, siege formation) and led by named commanders | Pets do not change civilizations; a shadow army does | "What makes our game different?" |
| **Hunter Association contracts** | A shared contract board: settlements post bounties for materials, clearing gates, escort, defense; hunters earn rank, coin, licenses | Gives solo hunters a purpose and settlements a labor market | "What do I do alone?" |
| **Guild charters & ranks** | Guild Hall as a physical building, ranks/permissions, treasury, taxes, research, bylaws, diplomacy wins/losses logged | Organizations become real institutions, not Discord tags | "Why join a group?" |
| **Awakening, not buying** | Evaluation, license, E–S ranks, rare reawakening, specialization, job change quests | Replaces paid demigod/clan lotteries with earned identity | "Is it fair?" |
| **Monarch & Ruler late game** | Ruler relics, Monarch pacts and world bosses unlock only after real progression; server-wide Monarch raids | Gives a decade-long north star without breaking early balance | "What do I chase long term?" |
| **World memory** | Hall of Monarchs, statues, gate histories, named bosses, world-first records, server legends | Players become part of the world | "What will I tell a friend?" |

---

## Recommendation
**Approve Stage 0** and move to Stage 1 (Identity + Design Gate) using this foundation. If you want more certainty first, the one extra step worth doing is a **controlled 20–30 minute playtest of Generic Mythology Civilization Game** (build a Job Board, craft, fight once, die once, open the map) to close the items in [[00 Command Center/Open Questions]].

**Decision needed from you:** Approve / Approve with changes / Do deeper recon first.
