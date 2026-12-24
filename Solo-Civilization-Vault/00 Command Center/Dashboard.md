---
type: dashboard
stage: 1
status: active
updated: 2026-12-24
tags: [dashboard]
---

# 🛰 DASHBOARD
> [!success] Current mission — Stage 1: Identity + Design Gate
> Stage 0 is **APPROVED** (2026-12-24). The Design Gate v1.0 and the **Phase 1 system spec** are written. Next: owner review of the Phase 1 defaults, the Phase 2 spec, and the first grey-box build.

## Stage gates

| Gate | Status | Proof |
|---|---|---|
| 0.1 Inspect the open Roblox game | ✅ Done | [[01 Stage 0 Recon/Open Game - Generic Mythology Civilization Game]] |
| 0.2 Research comparable games | ✅ Done | [[02 Comparable Games/Comparison Matrix]] |
| 0.3 Comparative analysis | ✅ Done | Matrix + each game note |
| 0.4 Extract design principles | ✅ Done | [[03 Design Principles/What Makes Civilization Games Work]] |
| 0.5 Reconnaissance report | ✅ Delivered | [[01 Stage 0 Recon/Reconnaissance Report]] |
| 0.6 Owner approval | ✅ **APPROVED 2026-12-24** | Owner message |
| 1. Design gate v1.0 | ✅ Active | [[05 Design/Design Gate]] |
| 1. Repo structure (Nightmare Highschool style) | ✅ Done | Root README, CHANGELOG, CLAUDE, docs/, tools/, art/, updates/discord/ |
| 1. Vault check in Obsidian (theme, callouts, canvas, templates, banner) | ✅ Done | Obsidian 1.15.1 session 2026-12-24 |
| 1. Phase 1 spec — World and Survival | ✅ Done 2026-12-24 | [[05 Design/Phase 1 - World and Survival]] · docs/World-and-Survival.md |
| 1. Phase 2 spec — Gathering and Inventory | ⏳ Next | docs/Gathering-and-Inventory.md |
| 2–9. Build phases | 🔒 Locked until their specs exist | [[05 Design/Roadmap]] |

## Evidence scoreboard

```text
First-hand live game observation ............ 1 game  (Generic Mythology, partial session)
Comparable games researched ................ 10 games
Deep studies (full notes) .................. 9
Design principles extracted ................ 14
Original systems proposed .................. 12
Design decisions drafted in Design Gate v1.0  12  (ready for owner review)
System specs written ....................... 1  (Phase 1: World and Survival)
Phase 1 tests passed ....................... 0  (not built yet)
Game code written .......................... 0  (no Studio changes yet)
```

## Locked decisions at a glance
See [[05 Design/Design Gate]] §7 for the full table.

- **Title:** Solo Civilization · **Server:** 80 players target (stress test at 100)
- **World:** persistent, no scheduled wipes in v1
- **Clock:** 1 year = 8 days × 16 min ≈ 2.1 h; 2 days per season
- **Ranks:** earned (E–S + National Level status), no paid rolls or skips
- **Start paths:** Founder / Settler / Independent Hunter
- **Shadows:** command layer — guard, patrol, haul, escort, formation
- **Money:** cosmetics and convenience only; no combat power

## Fast links

- 🟢 **Design Gate v1.0:** [[05 Design/Design Gate]]
- 🧱 **Phase 1 spec summary:** [[05 Design/Phase 1 - World and Survival]]
- 🟡 **Roadmap + phase exit tests:** [[05 Design/Roadmap]]
- 🔵 **Approved Stage 0 report:** [[01 Stage 0 Recon/Reconnaissance Report]]
- 🗺 **Canvas map:** [[00 Command Center/Research Map.canvas|Research Map]]
- ❓ **Unknowns:** [[00 Command Center/Open Questions]]

## Next actions
1. Owner review of the Phase 1 defaults (see [[05 Design/Phase 1 - World and Survival]] §4).
2. Write the Phase 2 system spec (gathering, inventory, tools, crafting stations).
3. Inspect the open **Solo Civilization** Roblox Studio place before any build.
4. Grey-box the first minute from the Phase 1 spec and record evidence in `tools/world-foundation/REPORT.md`.
