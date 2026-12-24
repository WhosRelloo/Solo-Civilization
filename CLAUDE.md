## Solo Civilization — project rules

Read these before any work. Follow `docs/Roadmap.md`; do not build past the active stage.

### Stage gates
- **Stage 0 (reconnaissance) is approved.** Research lives in `Solo-Civilization-Vault/`.
- **Stage 1 (identity + design gate) is active.** The design gate is `docs/Design-Gate.md`. System specs come next, then the development phases.
- A phase is done only when its exit test in `docs/Roadmap.md` has evidence in `docs/Implementation-Status.md`.

### Non-negotiables
- Civilization gameplay is the foundation. Solo Leveling is the identity, theme, and inspiration.
- No paid combat power, paid rank, or paid birth lottery. Cosmetics and convenience only.
- The world is real: buildings, gates, walls, and shadows exist in the world and persist.
- Server-authoritative validation for combat, inventory, gathering, construction, trading, ownership, permissions, territory, rewards, progression.
- Use ProfileStore/ProfileService-style saving with session locking. Never raw `SetAsync`. Account for disconnects, server shutdown, and failed saves.
- Mobile-first UI. Test touch controls and mid-range phone performance (30 FPS floor).
- Do not claim something works until it was tested in Studio. Paste the test evidence into `docs/Implementation-Status.md` and the vault.
- Inspect the existing Studio place before changes. Preserve working systems and naming. Explain major architecture decisions.
- Do not silently replace existing functionality.

### Where things live
| What | Where |
|---|---|
| Research, comparable games, design principles, lore codex | `Solo-Civilization-Vault/` (Obsidian) |
| Design gate, game overview, roadmap, status | `docs/` |
| Per-feature Studio mirrors + checks | `tools/<feature>/` with `live/`, `pre/`, `checks/`, `REPORT.md` |
| Discord posts (under 2000 characters) | `updates/discord/announcements/` and `updates/discord/game-updates/` |
| Original art and branding | `art/` |
| Version history | `CHANGELOG.md` (newest first) |

### Vault upkeep
- After a research session: add a Research Log entry, update Open Questions, add a Changelog line.
- After a design decision: add a Decision Record and update the Design Gate / Dashboard.
- Renamed vault notes: fix every wikilink and the `00 Command Center/Research Map.canvas`.
- Keep frontmatter `updated:` current.

### Roblox Studio workflow
- Use the Roblox Studio tools to inspect the open **Solo Civilization** place before editing.
- Check the Studio state (`list_roblox_studios`) first; confirm the target instance.
- Build the core verb first in a grey box, test feel, then add the session loop and meta progression.
- Keep tunables in config tables, not scattered constants.
- Report what was checked, what failed, and what could not be checked.
