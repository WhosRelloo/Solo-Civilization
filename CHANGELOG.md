# Changelog

Newest first. This file tracks the **project** (docs, repo, and later the game). Vault-only changes are also listed in `Solo-Civilization-Vault/00 Command Center/Changelog.md`.

## 0.2.0 — 2026-12-24 — Phase 1 system spec

### Added
- **`docs/World-and-Survival.md`** — Phase 1 spec: spawn, map regions (6 regions on a 1,600 × 1,600 stud grey box), survival stats and drain rates, year clock/seasons/weather, campfire, death and respawn, first-minute onboarding chain, server authority/remotes/data, UI, performance budget, and test plan T01–T16 with exit criteria.
- Vault summary note `05 Design/Phase 1 - World and Survival.md`; dashboard, tracker, research log, open questions, START HERE and canvas updated.

### Changed
- Roadmap, Design Gate checklist, Game Design "what comes next", README, and Implementation Status now show the Phase 1 spec done. Phase 2 spec is next.
- Declared Phase 1 deviations from the Design Gate: Founder-only path, onboarding ends at "Survive your first night", campfire instead of full Camp, temporary Wood counter before inventory.

### Notes
- No Roblox Studio changes yet. The open "Solo Civilization" Studio place still needs an audit before the first build.
- Spec numbers (drain rates, respawn penalty, map size) are defaults for owner review and Phase 1 playtest.

## 0.1.0 — 2026-12-24 — Stage 0 approved, Stage 1 begins

### Added
- **Stage 0 reconnaissance report approved.** Open game analyzed live: Generic Mythology Civilization Game by RipaccOf (place `112705528754377`). 10 comparable games researched; 14 design principles; 12 original system proposals.
- **Design Gate v1.0** (`docs/Design-Gate.md`): fantasy, target feelings, five pillars with test questions, three loops, first-60-seconds target, three start paths (Founder, Settler, Independent Hunter), 12 locked decisions, scope in/out.
- **Game overview** (`docs/Game-Design.md`) and **Roadmap** (`docs/Roadmap.md`).
- **Repo structure** matching Nightmare Highschool: `README.md`, `CHANGELOG.md`, `CLAUDE.md`, `.gitignore`, `docs/`, `tools/`, `art/`, `updates/discord/`.
- **Obsidian vault** `Solo-Civilization-Vault/` (The Monarch's Archive): 41 notes, 5 templates, canvas map, dark navy/electric-blue theme, cover banner.
- **Cover banner** (`docs/img/cover-banner.jpg`, `art/branding/cover-banner.jpg`, vault `Assets/cover-banner.jpg`).
- **Discord announcement** for Stage 1 (`updates/discord/announcements/2026-12-24-stage-0-approved.md`).

### Changed
- Vault moved from Stage 0 to Stage 1: `05 Design Locked` → `05 Design`; drafts replaced by the active Design Gate and Roadmap; dashboard, tracker, research log, open questions and changelog updated.
- Canvas map rebuilt with readable text cards and clean labels.
- Vault verified in Obsidian 1.15.1: theme, callouts, properties, canvas, templates, banner.

### Fixed
- Broken link in the Comparison Matrix to the open-game note.
- Canvas card sizes/labels and old "LOCKED" references after the Stage 1 rename.
- Template date placeholders rendered as a YAML error; now quoted. Inline properties hidden so the vault cover reads cleanly.

### Notes
- **No Roblox Studio changes have been made yet.** The open "Solo Civilization" Studio place was seen but not inspected.
- Next: Phase 1 system spec (`docs/World-and-Survival.md`), Phase 2 spec, then the first grey-box build.
