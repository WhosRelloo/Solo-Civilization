# Implementation Status

Version-by-version index of what exists, what was tested, and what is open.
The game itself is built in Roblox Studio in the **Solo Civilization** place. **No Studio changes have been made yet.**

| Version | Date | What | Docs | Tested |
|---|---|---|---|---|
| **0.2.0** | 2026-12-24 | Phase 1 system spec written: spawn, map regions, survival stats, year clock/weather, campfire, death/respawn, first-minute flow, server authority/data, tests T01–T16. Vault summary and trackers updated. | `docs/World-and-Survival.md`, vault `05 Design/Phase 1 - World and Survival.md` | Docs only. Spec numbers cross-checked against Design Gate v1.0 (year clock, day/night, pillars); not built or playtested yet. |
| **0.1.0** | 2026-12-24 | Stage 0 reconnaissance approved. Stage 1 started: Design Gate v1.0, game overview, roadmap, repo structure matching Nightmare Highschool, Obsidian vault updated (cover banner, cleaned canvas map). | `docs/Design-Gate.md`, `docs/Game-Design.md`, `docs/Roadmap.md`, `Solo-Civilization-Vault/` | Not a game build. Vault checked in Obsidian 1.15.1: theme, callouts, templates, canvas map, cover banner. Repo links checked. |

## Stage 0 — Reconnaissance (approved 2026-12-24)

- Open game analyzed live: **Generic Mythology Civilization Game** by RipaccOf (place `112705528754377`).
- 10 comparable games researched; comparison matrix and 9 study notes in the vault.
- 14 design principles; 12 original system proposals; recommended foundation.
- Honest limits: partial live session only; no full build chain, fight, death, or god encounter tested. Open items in the vault Open Questions note.

## Stage 1 — Design Gate (active)

**Done**
- [x] Design Gate v1.0 (`docs/Design-Gate.md`): fantasy, target feelings, 5 pillars, 3 loops, first-60-seconds target, 3 start paths, 12 locked decisions, scope in/out, system map.
- [x] Game Design overview (`docs/Game-Design.md`).
- [x] Roadmap (`docs/Roadmap.md`).
- [x] Repo structure: `README.md`, `CHANGELOG.md`, `CLAUDE.md`, `.gitignore`, `docs/`, `tools/`, `art/`, `updates/discord/`, `Solo-Civilization-Vault/`.
- [x] Vault approved and updated to Stage 1.
- [x] Phase 1 system spec written (`docs/World-and-Survival.md`, v0.1.0) and vault summary added (`05 Design/Phase 1 - World and Survival.md`).

**Next**
- [ ] Owner review of Phase 1 spec defaults (respawn penalty, offline drain, campfire cap, map size).
- [ ] `docs/Gathering-and-Inventory.md` — Phase 2 system spec.
- [ ] Audit the open Solo Civilization Studio place; record its state here.
- [ ] First grey-box prototype from the Phase 1 spec; run tests T01–T16 and record evidence here.

**Open / not verified**
- Roblox Studio place contents not inspected yet (only a Studio window titled "Solo Civilization" was seen open on the desktop).
- Performance target (80 players + shadows at 30 FPS) is a design target, not measured.
- Phase 1 numbers (drain rates, respawn penalty, 1,600 × 1,600 map) are spec defaults for owner review and Phase 1 playtest; no Phase 1 test has run yet.
