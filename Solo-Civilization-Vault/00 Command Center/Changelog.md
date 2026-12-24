---
type: changelog
updated: 2026-12-24
tags: [changelog]
---

# 🗂 CHANGELOG (vault)
Newest first. This tracks the **vault**, not the game. Game changes live in the repo `CHANGELOG.md`.

## 2026-12-24 — v0.4.0 — Phase 2 spec + Studio place audit

- 📜 Wrote the Phase 2 system spec: `docs/Gathering-and-Inventory.md` v0.1.0 (259 nodes, hand + 4 tools, 24-slot bag + 6-slot hotbar, Camp Chest, Workbench, Furnace, Campfire cooking, ledger, v1→v2 migration, tests G01–G18).
- 🧰 Added vault summary [[05 Design/Phase 2 - Gathering and Inventory]].
- 🔍 Audited the open **Solo Civilization** Studio place read-only (`tools/world-foundation/STUDIO-AUDIT.md`): place 123540052565365, cloud-saved version 3, empty 2048 × 2048 baseplate, one SpawnLocation, empty Terrain, 0 scripts, StreamingEnabled on.
- 📊 Updated Dashboard, Progress Tracker, Open Questions, Research Log, START HERE, Design Gate, Roadmap, and the Research Map canvas.

## 2026-12-24 — v0.3.0 — Phase 1 system spec

- 📜 Wrote the Phase 1 system spec: `docs/World-and-Survival.md` v0.1.0 (spawn, 6 map regions, survival stats, year clock/weather, campfire, death and respawn, first-minute chain, server authority/data, UI, performance budget, tests T01–T16).
- 🧱 Added vault summary [[05 Design/Phase 1 - World and Survival]] with key numbers, declared deviations from the Design Gate, and the owner review checklist.
- 📊 Updated [[00 Command Center/Dashboard|Dashboard]], [[00 Command Center/Progress Tracker|Progress Tracker]], [[00 Command Center/Open Questions|Open Questions]], [[00 Command Center/Research Log|Research Log]], [[START HERE]], and the Research Map canvas.

## 2026-12-24 — v0.2.1 — Render fixes

- Hid inline properties in documents (`app.json`) so the cover banner, title and callouts sit at the top. Properties stay in the data and sidebar.
- Quoted `{{date}}` / `{{title}}` placeholders in all 5 templates so Obsidian shows them as text, not a broken date property.
- Verified in Obsidian 1.16.2: cover banner, quote/success callouts, tables, template cards, and the rebuilt canvas render correctly.

## 2026-12-24 — v0.2.0 — Stage 1 opened

- ✅ **Stage 0 approved by owner.** Report status set to approved.
- 🔓 Renamed `05 Design Locked` → `05 Design`; replaced the drafts with [[05 Design/Design Gate|Design Gate v1.0]] and [[05 Design/Roadmap|Roadmap]]. All wikilinks and the canvas updated.
- 🖼 Added `Assets/cover-banner.jpg` (new cover art: hunter, settlement, gate, shadow soldiers) and embedded it on [[START HERE]].
- 🗺 Rebuilt [[00 Command Center/Research Map.canvas|Research Map]] with clean text cards and non-overlapping labels; approval gate now shows **APPROVED → Stage 1**.
- 🖥 Opened the vault in Obsidian 1.15.1 and checked the theme, callouts, properties, canvas, and templates. No rendering faults found after the canvas rebuild.
- 📊 Updated [[00 Command Center/Dashboard|Dashboard]], [[00 Command Center/Progress Tracker|Progress Tracker]], [[00 Command Center/Research Log|Research Log]], and [[00 Command Center/Open Questions|Open Questions]] for Stage 1.
- ➕ Added Stage 1 entry to the research log.

## 2026-12-24 — v0.1.0 — Vault created

**New vault:** `Solo-Civilization-Vault` with the "Monarch's Archive" theme.

- Obsidian config: dark theme, accent `#3b82f6`, CSS snippet `solo-civilization.css` (navy/black/silver/electric blue/shadow purple), graph color groups, templates enabled.
- Command Center: START HERE hub, Dashboard, Research Log, Progress Tracker, Open Questions, Glossary, this Changelog, canvas map.
- Stage 0: Overview, live field notes for Generic Mythology Civilization Game, full Reconnaissance Report.
- Comparable games: Comparison Matrix + 9 study notes (CSG, SuperNations, Ninja Civilization, Jujutsu Civilization, Villagism, Smth Civilization, Space Civilization Game, World of Nations, Humanlife 3 & Risk Universalis).
- Design principles: What Makes Civilization Games Work, Genre Weaknesses and Opportunities, Recommended Gameplay Foundation, Original Systems for Solo Civilization.
- Solo Leveling Codex: 8 reference notes.
- Locked design drafts: Design Gate, Roadmap.
- Sources: Source Library.
- Templates: Game Study, System Spec, Research Entry, Decision Record, Source.

**Fact corrections made during writing:**
- "Space Civilization Game" is by Wobble's Studios, not RipaccOf.
- Villagism is a separate game from Civilization Survival Game.
- Hunter rank "National Level" is an informal status, not an official seventh letter grade.
