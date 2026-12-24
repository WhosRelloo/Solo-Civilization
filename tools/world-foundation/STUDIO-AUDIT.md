# Studio Audit — Solo Civilization Place

**Date:** 2026-12-24 · **Mode:** read-only · **Tool:** Roblox Studio MCP (`list_roblox_studios`, `execute_luau` in Edit mode)
**Status:** Audit complete. No changes were made to the place. No playtest was started.

## 1. Place identity

| Field | Value |
|---|---|
| Studio name | **Solo Civilization** |
| Place ID | `123540052565365` |
| Universe ID | `10794119545` |
| Creator | Group `62192175` (CreatorType Group) |
| Place version | 3 |
| Cloud save | Yes (`persistedToCloud: true`) |
| Studio mode at audit | Edit (no playtest running) |
| Editor idle memory (Studio-reported) | 429 MB |
| Game code in place | **0 Script, 0 LocalScript, 0 ModuleScript, 0 RemoteEvent, 0 RemoteFunction, 0 Tool, 0 BindableEvent/Function, 0 game ScreenGui** |

## 2. What is in the place

### Workspace

| Object | Class | Details |
|---|---|---|
| Baseplate | Part | 2048 × 16 × 2048 studs at (0, −8, 0); top at y = 0; anchored, plastic, gray; Texture `rbxassetid://6372755229` at 8 studs per tile |
| SpawnLocation | SpawnLocation | 12 × 1 × 12 at (0, 0.5, 0); anchored; Neutral = true, Enabled = true, Duration = 0, AllowTeamChangeOnTouch = false; default decal (`rbxasset://textures/SpawnLocation.png`) |
| Terrain | Terrain | Present, **empty** (0 non-air voxels in probes at origin and at ±500 north/south/east/west); extents 2044 × 252 × 2044; default water settings |
| Camera | Camera | Editor camera, FOV 70, CameraType Fixed |

- `Workspace.StreamingEnabled = true` (matches the Phase 1 spec).
- `Workspace.Gravity = 196.2` (Roblox default).
- No models, folders, attributes, tags, landmarks, river, nodes, regions, or placed objects in Workspace.

### Services

| Service | State |
|---|---|
| ServerScriptService | Empty |
| ServerStorage | One folder `Eclipse Animator Saves` → `EclipseRecovery` → `LegacySettings`, `RecoveryRuntime` (all empty). Left by the Eclipse Animator editor plugin; not game code |
| ReplicatedStorage / ReplicatedFirst | Empty |
| StarterGui / StarterPack | Empty |
| StarterPlayer | `CharacterWalkSpeed = 16`, `CharacterJumpPower = 50`, `CharacterUseJumpPower = false`, `CharacterJumpHeight = 7.2`; StarterPlayerScripts and StarterCharacterScripts empty |
| Teams | Empty |
| Lighting | ClockTime 14.5, Brightness 3, GlobalShadows true, Ambient ≈ 0.27 gray, FogEnd 100000, GeographicLatitude 0; children: Sky, SunRaysEffect, Atmosphere, BloomEffect, DepthOfFieldEffect |
| Players | CharacterAutoLoads true; MaxPlayers 60 (Studio default; the production server size is set in the Creator Dashboard and was **not** checked) |

### Editor-plugin artifacts (not part of the game)
- Plugin previews live under CoreGui and PluginGuiService (ToolGripEditor, RoMixamo preview rigs, Eclipse Animator). They are editor-only and add no game scripts or objects.
- 43 ScreenGui instances exist, all in CoreGui / PluginGuiService (plugin and core UI), none in StarterGui or the game.

## 3. Comparison with the Phase 1 build baseline

| Build need (Phase 1 spec) | Current place | Action for the build |
|---|---|---|
| 1,600 × 1,600 grey-box map, 6 regions, river, 5 landmarks | Empty 2,048 × 2,048 baseplate (top y = 0); empty Terrain | Build the blockout with anchored parts / terrain; keep StreamingEnabled; add boundary cues at ±800 |
| Camp Hollow: 5 spawn pads around the Founder's Beacon | One default SpawnLocation at the origin | Add the Beacon and 5 pads; keep the default SpawnLocation until the pads work, then remove or repurpose it |
| Player movement: walk 16, sprint 24, jump ≈ 7 studs | WalkSpeed 16, JumpPower 50, JumpHeight 7.2, UseJumpPower false | Walk matches; confirm jump property and sprint implementation with Roblox best practices during the build |
| Lighting: day/night phases, weather fog, night readability | Sky, SunRaysEffect, Atmosphere, BloomEffect, DepthOfFieldEffect; ClockTime 14.5, Brightness 3 | `WorldService` will drive ClockTime, ambient and fog; keep or tune the existing effect stack; test night visibility and mobile cost (Depth of Field / Bloom can cost FPS) |
| Streaming for 80 players | StreamingEnabled true | Keep on; set streaming radii in the build |
| Server modules (WorldService, SurvivalService, NodeService, CampfireService, QuestService, profile/world data) | None | Build from scratch in Phase 1 |
| Client HUD, camera, controls (PC + mobile) | StarterPlayer scripts empty, StarterGui empty | Build from scratch in Phase 1 |
| Saved data (ProfileStore-style + world record) | No scripts, no saved data | Add in Phase 1; confirm DataStore API access before save tests |
| Phase 2 baseline (nodes, inventory, stations) | None | Starts after the Phase 1 build |
| Editing conflicts | No game scripts, no naming conflicts, no attributes or tags | Greenfield. Safe to install the Phase 1 build. Do not touch plugin artifacts |

## 4. Risks and notes
- The place is cloud-saved at version 3. **Do not publish changes without owner approval.** Keep rollback copies in `tools/world-foundation/pre/` and a `live/` mirror of installed scripts.
- The baseplate is a 2048 × 2048 plane. The Phase 1 spec playable bounds are 1,600 × 1,600 (±800); keep a ground plane under the full map and add a clear boundary cue.
- The existing Lighting stack includes DepthOfFieldEffect and BloomEffect. Review their mobile cost in the Phase 1 performance test (T14/T15) and disable them if they hurt the 30 FPS floor.
- Studio shows `MaxPlayers 60`. This is the Studio default, not the production server size. The 80-player target from the Design Gate must be set in the game settings before the production stress test; it is not verified here.
- `Eclipse Animator Saves` in ServerStorage is a plugin artifact. Leave it untouched unless the owner asks to remove it.
- DataStore API access was not tested. Confirm it before the Phase 1 save tests.

## 5. Not checked
- Published game page, access settings, and production server size (Creator Dashboard / Open Cloud not queried).
- Plugin list and versions beyond the preview objects visible in Studio.
- Performance (FPS, memory, network) under playtest — no playtest was started.
- DataStore API access and Studio API access settings.
- Whether the universe has other places.

## 6. Result
The place is a clean, empty baseplate with cloud save and streaming enabled. There is no existing game code to preserve and nothing to clean up before the first build. The Phase 1 build can start from this place using the table in §3. Next steps: (1) owner review of the Phase 1 and Phase 2 spec defaults; (2) create `tools/world-foundation/{live,pre,checks,REPORT.md}`; (3) build the grey-box map, spawn, and survival loop; (4) run tests T01–T16 and record evidence in `docs/Implementation-Status.md`.
