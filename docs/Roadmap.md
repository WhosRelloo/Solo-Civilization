# Solo Civilization — Roadmap

**Active stage:** Stage 1 — Identity + Design Gate · **Updated:** 2026-12-24

## Stage 1 — Identity and Design Gate (ACTIVE)

| Task | Status | Output |
|---|---|---|
| Stage 0 reconnaissance approved | ✅ 2026-12-24 | `Solo-Civilization-Vault/01 Stage 0 Recon/Reconnaissance Report.md` |
| Design Gate v1.0 (fantasy, feelings, pillars, loops, scope, decisions) | ✅ | `docs/Design-Gate.md` |
| Game overview and system map | ✅ | `docs/Game-Design.md` |
| Nightmare Highschool-style repo structure | ✅ | `README.md`, `CHANGELOG.md`, `CLAUDE.md`, `docs/`, `tools/`, `art/`, `updates/discord/` |
| Vault updated to Stage 1 + cover banner + canvas cleaned | ✅ | `Solo-Civilization-Vault/` |
| Phase 1 system spec — World and Survival | ✅ 2026-12-24 | `docs/World-and-Survival.md` |
| Phase 2 system spec — Gathering and Inventory | ✅ 2026-12-24 | `docs/Gathering-and-Inventory.md` |
| Studio place audit (read-only) | ✅ 2026-12-24 | `tools/world-foundation/STUDIO-AUDIT.md` |
| **Next:** first grey-box build (Phase 1) + test note | ⏳ | `tools/world-foundation/REPORT.md`, `docs/Implementation-Status.md` |

**Stage 1 exit:** Design Gate approved + Phase 1–2 specs written + Studio place audited. All are done. Next: owner review, then the Phase 1 build against tests T01–T16.

## Development phases (from the master prompt)

Each phase has defined objectives, required systems, dependencies, implementation tasks, and a test exit. A phase is not done because UI exists. Evidence goes in `docs/Implementation-Status.md`. Full table lives in `Solo-Civilization-Vault/05 Design/Roadmap.md`.

| # | Phase | Objective | Exit test (short) |
|---|---|---|---|
| 1 | World foundation & survival | Spawn, survive, see the first goal in under 60 s | 3 testers survive 10 min; 30 FPS mid phone |
| 2 | Gathering, crafting, inventory | Satisfying, persistent resource loop | Gather → store → craft → rejoin matches ledger |
| 3 | Settlement claims & construction | Real, persistent player buildings | Founder places 5 buildings, rejoins, all exist |
| 4 | Storage, production, upkeep | A settlement that produces and needs care | Production and upkeep logs correct |
| 5 | Hunter creation, awakening, combat | Modern action combat + earned rank | 2 clients fight; server-validated; mobile works |
| 6 | Gates, monsters, dungeon progression | Dungeons that feed and threaten the world | E/D gate cleared; an ignored gate breaks |
| 7 | Guilds & organizations | Player-run institutions | Ranks, treasury, buildings survive rejoin |
| 8 | NPC forces & settlement defense | Guards, workers, raids | Defend a raid; restart recovery works |
| 9 | Economy, crafting & professions | Every role has a buyer | Trade and contract escrow correct |
| 10 | Territory control & warfare | Wars with goals and consequences | War → objective → capture → treaty |
| 11 | Shadow army systems | Extraction, storage, grades, commands | Shadows guard a raid and haul; budget kept |
| 12 | Advanced awakenings & endgame | Reawakening, relics, Monarch/Ruler opening | Event unlocks with saved progression |
| 13 | World events & large encounters | Server-wide moments | 30+ players join; rewards once; crash-safe |
| 14 | Optimization, UI polish, launch prep | Shippable game | 100-player + 30-shadow stress test passes |

## Rules
- Do not skip phases.
- Do not build a phase before its spec exists.
- Fix the cause of any failed check. Do not hide errors.
- Record every decision in the vault (`Decision Record`) and this repo (`CHANGELOG.md`).
