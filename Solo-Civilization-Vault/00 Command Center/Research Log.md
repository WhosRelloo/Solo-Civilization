---
type: log
updated: 2026-12-24
tags: [log, research]
---

# 🧾 RESEARCH LOG
Newest first. One entry per research session. Template: [[99 Templates/Research Entry Template]].

---

## 2026-12-24 — Phase 2 system spec + Solo Civilization Studio audit

**Goal:** Write the Phase 2 spec (gathering, inventory, tools, crafting) and record the real state of the Studio place before any build.

### What we did
- Wrote `docs/Gathering-and-Inventory.md` v0.1.0: 259 nodes, hand + Crude/Iron tools and Sickle, 24-slot bag + 6-slot hotbar, Camp Chest, Workbench, Furnace, Campfire cooking, drops, server ledger, schema v2 with v1 migration, UI, performance budget, and tests G01–G18.
- Added vault summary: [[05 Design/Phase 2 - Gathering and Inventory]].
- Audited the open Studio place read-only with the Roblox Studio MCP; full report in `tools/world-foundation/STUDIO-AUDIT.md`.

### Studio audit results (short)
- **Solo Civilization**, place `123540052565365`, universe `10794119545`, group creator `62192175`, PlaceVersion 3, cloud saved, Edit mode.
- Workspace: 2048 × 16 × 2048 Baseplate (top at y = 0), one default SpawnLocation at the origin, empty Terrain (0 non-air voxels), editor Camera. `StreamingEnabled = true`, gravity 196.2. No models, folders, regions, landmarks, or attributes.
- Services: ServerScriptService, ReplicatedStorage, ReplicatedFirst, StarterGui, StarterPack, Teams empty; StarterPlayer has no scripts (WalkSpeed 16, JumpPower 50); ServerStorage holds only the `Eclipse Animator Saves` folder from the Eclipse Animator plugin; Lighting has Sky, SunRays, Atmosphere, Bloom, DepthOfField with ClockTime 14.5, brightness 3.
- **0 scripts, 0 remotes, 0 game tools/GUIs, 0 saved data.** No naming conflicts; nothing to clean up before the Phase 1 build.
- Not checked: production server size (Studio shows default 60), game page settings, DataStore API access, plugin list, playtest performance.

### Next
- Owner review of the Phase 1 and Phase 2 defaults, then the Phase 1 grey-box build.

---

## 2026-12-24 — Phase 1 system spec written

**Goal:** Turn the Design Gate into a buildable spec for Phase 1 (world and survival).

### What we did
- Wrote `docs/World-and-Survival.md` v0.1.0: spawn, 6 map regions on a 1,600 × 1,600 stud grey box, survival stats and drain rates, 16-min day / 128-min year clock, seasons and weather, campfire, death and respawn, first-minute flow, server authority and data schemas, UI, performance budget, and test plan T01–T16.
- Added vault summary: [[05 Design/Phase 1 - World and Survival]].

### Key choices (defaults, owner can change)
- Founder only in Phase 1; Settler arrives in Phase 3; Independent Hunter in Phase 5.
- Onboarding ends at "Survive your first night" in Phase 1. The Design Gate's Hunter outpost / first fight steps resume in Phases 3 and 5.
- Hunger 80 → 0 in 24 min at base; thirst 80 → 0 in 18 min 40 s; warnings at ≤ 30; at 0 health drains after 5 s grace.
- Respawn: 5 s, at latest surviving campfire or Camp Hollow pad; stats 100 / 60 / 60; nothing lost.
- No offline drain; the world clock stops when no server runs; max 2 persistent campfires per player.
- Map size 1,600 × 1,600 studs for Phase 1; final size decided after the speed test.

### Next
- Owner review of the Phase 1 defaults.
- Phase 2 system spec: `docs/Gathering-and-Inventory.md`.
- Audit the Solo Civilization Studio place, then build the first grey-box.

---

## 2026-12-24 — Stage 1 begins: Design Gate, vault QA, repo structure

**Goal:** Check the vault in Obsidian, fix visual issues, add cover art, and start Stage 1 after Stage 0 approval.

### What we did
- Opened `Solo-Civilization-Vault` in Obsidian 1.15.1. Checked the sidebar, properties, headings, and callouts on [[START HERE]].
- Rebuilt [[00 Command Center/Research Map.canvas|Research Map]]: the first version used file cards that showed only frontmatter and had overlapping edge labels. The new map uses readable text cards, clear spacing, and a "Stage 1 ACTIVE" path.
- Generated and embedded the cover banner (`Assets/cover-banner.jpg`): lone hunter with a blue blade, walled settlement, glowing gate, purple shadow soldiers.
- Wrote [[05 Design/Design Gate|Design Gate v1.0]] and approved [[05 Design/Roadmap|Roadmap]]. Locked 12 decisions (80-player target, persistent worlds, slower year clock, earned ranks, three start paths, shadows as command layer, no paid power, etc.).
- Structured the repo like Nightmare Highschool: `README.md`, `CHANGELOG.md`, `CLAUDE.md`, `.gitignore`, `docs/`, `tools/`, `art/`, `updates/discord/`. Added `docs/Design-Gate.md`, `Game-Design.md`, `Roadmap.md`, `Implementation-Status.md`.

### What we learned
- The vault theme and callouts render correctly in Obsidian.
- The canvas needs a bigger canvas area than the default window to see all cards; scrolling/zoom works, cards are legible.
- Templates are plain Markdown with placeholders and render normally.
- A Roblox Studio window titled "Solo Civilization" is open on the desktop. It has not been inspected or changed yet — that is the first task of Phase 1.

### Next
- Phase 1 system spec: `docs/World-and-Survival.md`.
- Inspect the Solo Civilization Studio place and record its state.

---

## 2026-12-24 — Stage 0: Reconnaissance day

**Goal:** Identify and analyze the Roblox game open on the owner's PC, research the strongest comparable civilization games, extract design principles, deliver the Stage 0 report, and create this vault.

### What we did
- Identified the open game from the live Roblox Player window and its log: **Generic Mythology Civilization Game** by RipaccOf (place `112705528754377`, universe `10613557664`).
- Captured the live screen over several minutes: main HUD, survival bars, teams + ancestry panel, nameplates, deposit prompts, build area, store, time/season/year counter, weather, and chat.
- Did **not** run a full play session: no full settlement build, no boss/god encounter, no organized war. Those stay open questions.
- Ran four parallel web research tasks: (1) Civilization Survival Game + Villagism, (2) Ninja Civilization, Jujutsu Civilization, Generic Mythology, (3) SuperNations + other nation/society games, (4) Solo Leveling canon check. One canon agent failed; canon was confirmed with a targeted web search.

### What we learned (short form)
- The whole genre shares one DNA: **found a settlement → gather wood/stone → tools → walls → jobs → hunger → family/genes → your village survives your death**. See [[03 Design Principles/What Makes Civilization Games Work]].
- The leaders added different "identity layers": mythology/gods (Mythology), ninja clans/jutsu (Ninja), cursed techniques (Jujutsu), superpowers (SuperNations), politics (World of Nations).
- None of them combine a **modern action-combat power fantasy** with **deep, persistent, player-run civilization systems**. That is our opening.
- The genre's shared weak points: slow/empty starts, grind, unclear goals, paid birth lotteries and power passes, griefing, bugs/data loss, weak trading, thin endgame.
- Solo Leveling gives us: Hunters/guilds, The System, Gates and dungeon breaks, Shadows as a *commandable* force, Monarchs/Rulers as long-term world conflict.

### Files created
See [[00 Command Center/Changelog]].

### Next questions
See [[00 Command Center/Open Questions]].
