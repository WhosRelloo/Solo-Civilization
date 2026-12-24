# tools/

Per-feature Roblox Studio mirrors and checks. Same layout as Nightmare Highschool.

Each feature gets its own folder, named in kebab-case after the feature (for example `world-foundation/`, `gathering/`, `settlement-claims/`):

| Folder / file | What it holds |
|---|---|
| `live/` | The scripts and modules exactly as installed in Roblox Studio |
| `pre/` | The scripts before the change (for rollback and diff) |
| `checks/` | Edit-mode and Play-mode checks, test notes, logs |
| `REPORT.md` | What changed, how to install it, what was tested, what is still open |

## Rules
- One feature per folder. Do not mix unrelated systems.
- `live/` must match what is in Studio. If Studio changes, update `live/` in the same day.
- Every `REPORT.md` ends with a **Playable-state audit**: solo, multiplayer, edge cases, mobile, save/reload, permissions, exploit cases, performance.
- No secrets or API keys in this folder.
- `tools/world-foundation/STUDIO-AUDIT.md` records the pre-build state of the open **Solo Civilization** Studio place (read-only audit, 2026-12-24). The build folders (`live/`, `pre/`, `checks/`, `REPORT.md`) are created when the Phase 1 build starts.
