# Solo Civilization

**A Roblox civilization survival game set in a Solo Leveling-inspired world.**

Hunters awaken. Gates tear open. Monsters spill into the world. Players gather, build settlements, form guilds, earn hunter ranks, command shadows, and fight for territory and survival.

- **Civilization gameplay is the foundation.**
- **Solo Leveling is the identity, theme, and gameplay inspiration.**
- **Nothing is sold that gives combat power.**

![Solo Civilization cover](docs/img/cover-banner.jpg)

**Current stage:** Stage 1 — Identity + Design Gate (deliverables complete). Design Gate v1.0, the Phase 1 and Phase 2 specs, and the Studio audit are done. The game has not been built in Roblox Studio yet.

## Repository map

| Path | What |
|---|---|
| [`CHANGELOG.md`](CHANGELOG.md) | Full changelog, newest first |
| [`docs/Design-Gate.md`](docs/Design-Gate.md) | **Stage 1 deliverable:** fantasy, pillars with test questions, core loops, scope in/out, locked decisions |
| [`docs/World-and-Survival.md`](docs/World-and-Survival.md) | **Phase 1 system spec:** spawn, map regions, survival stats, year clock, death and respawn, first-minute flow, test plan T01–T16 |
| [`docs/Gathering-and-Inventory.md`](docs/Gathering-and-Inventory.md) | **Phase 2 system spec:** nodes, tools, inventory, crafting, stations, migration, test plan G01–G18 |
| [`docs/Game-Design.md`](docs/Game-Design.md) | Game overview and system map (what we build and why) |
| [`docs/Roadmap.md`](docs/Roadmap.md) | Stage 1 plan + the 14 development phases and their exit tests |
| [`docs/Implementation-Status.md`](docs/Implementation-Status.md) | Version-by-version index of what exists, what was tested, what is open |
| [`Solo-Civilization-Vault/`](Solo-Civilization-Vault/) | **The Monarch's Archive:** Obsidian vault with Stage 0 research, comparable game studies, Solo Leveling codex, design principles, templates, canvas map |
| [`updates/discord/`](updates/discord/) | Ready-to-paste Discord posts (each under 2000 characters) |
| [`tools/`](tools/) | Per-feature Roblox Studio mirrors and checks: `live/`, `pre/`, `checks/`, `REPORT.md` |
| [`art/`](art/) | Original art: branding, UI kit, characters, VFX sources |

## How the project works

1. **Research first.** Every big claim lives in the vault and has a source or a test note.
2. **Stage gates.** Stage 0 (reconnaissance) is approved. Stage 1 (identity + design gate) is active. Each development phase has an exit test in [`docs/Roadmap.md`](docs/Roadmap.md).
3. **Playable over paper.** A feature is done only when it was tested in Roblox Studio: solo, multiplayer, mobile controls, save/reload, permissions, exploit cases, performance.
4. **Server owns state.** Combat, inventory, resources, construction, trading, ownership, permissions, territory, rewards, and progression are validated on the server.
5. **One source of truth per thing.** Research and decisions: the vault. Specs and status: `docs/`. Posts: `updates/discord/`.

## Latest update

**Phase 2 spec + Studio audit (2026-12-24):** [`docs/Gathering-and-Inventory.md`](docs/Gathering-and-Inventory.md) covers 259 nodes with hand and tool gathering, a 24-slot bag + 6-slot hotbar, Camp Chest, Workbench, Furnace, Campfire cooking, a server item ledger, v1→v2 migration, and tests G01–G18. The open **Solo Civilization** Studio place (place `123540052565365`, version 3) was audited read-only: empty 2048 × 2048 baseplate, one SpawnLocation, empty Terrain, 0 scripts, streaming on. State: [`tools/world-foundation/STUDIO-AUDIT.md`](tools/world-foundation/STUDIO-AUDIT.md).

**Phase 1 system spec written (2026-12-24):** [`docs/World-and-Survival.md`](docs/World-and-Survival.md) defines spawn at Camp Hollow, six map regions on a 1,600 × 1,600 stud block, health/hunger/thirst numbers, the 16-minute day and 128-minute year clock, weather, campfires, death and respawn, the first-minute quest chain, server authority and data, and tests T01–T16. No Studio changes yet.

**Stage 0 approved; Stage 1 begins (2026-12-24):** recon report accepted. Design Gate v1.0 written: three start paths (Founder, Settler, Independent Hunter), five pillars, three loops, scope in/out, and the core decisions (80-player target, slower year clock, earned ranks, no paid power, shadows as a command layer). Repo restructured to match Nightmare Highschool. The Obsidian vault opened and checked in Obsidian 1.15.1 with its cover banner.

See [the announcement](updates/discord/announcements/2026-12-24-stage-0-approved.md), [`docs/Implementation-Status.md`](docs/Implementation-Status.md) and [`CHANGELOG.md`](CHANGELOG.md).
