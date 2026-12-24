# Phase 1 System Spec — World and Survival

**Version:** 0.1.0 · **Date:** 2026-12-24 · **Phase:** 1 (World Foundation and Survival)
**Status:** SPEC READY — for owner review and Studio build. No Studio code exists yet.
**Built from:** `docs/Design-Gate.md` v1.0 · `docs/Game-Design.md` · `docs/Roadmap.md`
**Vault summary:** `Solo-Civilization-Vault/05 Design/Phase 1 - World and Survival.md`

---

## 1. Purpose

**Fantasy it serves:** you wake in a gate-torn world at a small frontier camp. The System gives you one clear task. You learn to work, eat, drink, build a fire, and survive the night. This is the ground floor of the whole game: every later system (hunters, gates, guilds, wars) depends on a world that is readable, fair, and alive.

**Pillars and tests it must pass:**
- **Civilization first** — every Phase 1 element points to a place (Camp Hollow, regions, campfires, the first camp).
- **The world is real** — regions, trees, water, weather, and campfires exist in the world and save.
- **Readable action** — one clear goal on screen, readable bars, 30+ FPS on a mid-range phone.
- **Stories worth retelling** — the first night, the first fire, the first region beyond the ridge. No pay-to-win.

**Loops this phase creates:**
- **Moment (seconds):** `see one quest → walk to node → hold [E] → get wood/berry/water → bar moves → feedback`.
- **Session (10–25 min):** `complete onboarding → explore a region → eat/drink → keep a campfire burning → survive the night → log off with progress saved`.
- **Meta:** later phases add settlement, hunter, and guild goals. Phase 1 ends with the title **"First Night"** and a world that is ready for them.

## 2. Phase 1 scope and boundaries

| Area | Built in Phase 1 | Deferred hook |
|---|---|---|
| Map | 1,600 × 1,600 stud grey-box block, 6 regions, 5 landmarks, river, region discovery, map UI | Final art pass; larger map if perf allows (Phase 3+) |
| Spawn | Camp Hollow, 5 pads, Founder default, Starter Camp Kit (campfire only) | Settler path (Phase 3), Independent Hunter path (Phase 5) |
| Survival | Health, hunger, thirst, fall damage, direct eat/drink, warnings, death, respawn | Full inventory and eating from bag (Phase 2) |
| Campfire | Place, fuel, refuel, warmth, light, respawn anchor, persistence (max 2) | Cooking and shelter (Phase 2+); storage and claim marker (Phase 2–3) |
| The System | One quest card, two onboarding quests, 3 survival goals, titles "Awakened" and "First Night" | Full status, stats, XP, skills, job change (Phase 5) |
| Clock | Year, season, day, 16-min day (10 day + 6 night), weather, lighting, persistence | Crop growth seasons, night monsters (Phase 2/6) |
| Combat | None | Phase 5 |
| Mobile / PC | Touch controls, Interact / Sprint / Map buttons, prompts for both | Combat controls (Phase 5) |

**Phase 1 hand-off rules**
- **Wood counter:** Phase 1 carries one resource number, `Wood (0–10)`, for the onboarding quest and campfire fuel. Phase 2 moves it into the real inventory (migration keeps the value).
- **Direct eating and drinking:** Phase 1 uses `[E] Eat berries` on a bush and `[E] Drink` at fresh water. Phase 2 replaces this with harvest → inventory → eat/drink; the Phase 1 API names stay (`"eat"`, `"drink"`) so the interaction layer does not change.
- **No The System level, XP, or stats** in Phase 1 except the quest card and titles. Titles are a saved list of strings.
- **Campfires** remain the respawn anchor and survival rest point in later phases.

## 3. Player experience

### First contact
1. Player joins. No logo, no cutscene. A 0.4 s fade from dark navy into the world at a Camp Hollow pad, facing the **Founder's Beacon** (a 60-stud tall, blue-lit landmark tower).
2. HUD fades in: clock pill (top center), System quest card (top right), three survival bars (bottom left), hotbar slot 1 (bottom center), interact prompt area (center-bottom, hidden until in range).
3. The System card states one quest: **"Gather 3 Wood (0/3)"** with one hint line: *"Hold [E] on the marked tree."* The nearest onboarding tree has a soft electric-blue outline.
4. Controls work immediately. No tutorial modal, no dialogue box, no menu.

### Controls

| Action | PC | Mobile |
|---|---|---|
| Move / look | WASD + mouse | Left thumbstick + drag anywhere |
| Jump | Space | Jump button |
| Sprint | Hold Shift (24 studs/s) | Sprint toggle button (56 px), same speed |
| Interact | Hold `E` on a prompt (or click `E` prompt) | Large Interact button (72 px) appears bottom-right with the prompt |
| Use hotbar slot 1 | `1` | Tap Campfire Kit button |
| Map | `M` (close with `M`, `Esc`, or `X`) | Map button (48 px, top-left under clock) |
| Respawn early | Enter on the death screen (after 2 s) | "Respawn now" button (after 2 s) |

Base movement: walk 16 studs/s, sprint 24 studs/s (no sprint while a hold-interaction is active), jump power 50 (jump height ≈ 7 studs), third-person camera, FOV 70, camera collision on. Sprint does not drain stamina in Phase 1; stamina is a Phase 5 combat value.

### Feedback rules (all under 100 ms on the acting client, server confirms)
- **Harvest:** 3 quick axe-less hand strikes (0.8 s each), wood chip particles, thud sound, `+1 Wood` floating label, counter updates on server confirm.
- **Eat / drink:** bar fills with a soft pulse, gulp/crunch sound, floating `+12 Hunger` / `+30 Thirst`.
- **Campfire placed:** whoosh, warm light ramps up over 0.6 s, crackle loop, `Campfire lit` toast.
- **Warnings (≤ 30):** bar pulses, one-line System toast (*"You are thirsty. Drink at the river."*), stomach/thirst audio cue; no screen-blocking popup.
- **Low health:** subtle red vignette at ≤ 30 HP and heartbeat loop.
- **Quest complete:** blue System chime, card flips to the next goal, small title banner.
- **Region border:** thin banner *"Entering Greenreach"* and a soft map ping.

### Failure and recovery
- Failure is cheap in Phase 1: a fall from full health cannot kill (cap 90 damage); starvation and dehydration take minutes, not seconds.
- The first hint is always on the quest card; after 30 s with no action, the card adds one extra hint line. After 60 s, the next target pulses gently. No modal windows.
- A player who dies loses no items, titles, or quest progress. They respawn in 5 s with a mild stat reset (see §9).

## 4. World map and regions

### Map basis
- **Size:** 1,600 × 1,600 studs, playable square from (−800, −800) to (800, 800), origin (0, 0) at the Founder's Beacon in Camp Hollow. X is east, Z is south.
- **Why this size:** compact enough to test onboarding and 80-player density in a grey box; center to far corner is ≈ 1,131 studs, about 47 s sprinting. Final art may expand to 2,400 × 2,400 after the Phase 1 performance test.
- **Build type:** grey-box terrain with final palette (dark navy night, grass, stone, water), one biome mesh/material set per region, placeholder-free blockout landmarks built from Roblox parts. No monsters in Phase 1.
- **Boundary:** invisible wall at ±830 studs with a visible ridge/river/cliff cue before it. Soft push-back message: *"The wilds beyond are not mapped yet."*
- **Streaming:** `StreamingEnabled = true`; target streaming radius 512–768 studs; landmarks always in the persistent radius where possible.

### Regions

| Region | Bounds | Theme and landmarks | Traversal and hazard | Resources in Phase 1 | Later monster tier |
|---|---|---|---|---|---|
| **Havenfall** (starter hub) | Center square: −220 ≤ x ≤ 220 and −220 ≤ z ≤ 220 (safe circle r = 200) | Founder's Beacon (0, 0); Camp Hollow spawn ring (radius 18); East Bridge at (110, 0); Ruined Row (4 open house shells, −90..−30); Wild Orchard (−70, −90) | Flat; stone paths; stream along east side with bridge. **Safe zone circle r = 200:** no PvP or hostile spawns, ever | 12 trees, 6 berry bushes, 3 apple trees; river bank (fresh water) | 0 (safe) |
| **Greenreach** | z < −220 | Rolling grassland and light forest; **Windbent Hill** (0, −520); **Old Signal Tower** ruin (−420, −640) | Open sightlines; weather exposed; gentle slopes | 36 trees, 16 berry bushes, 6 apple trees, 10 stone outcrops (decor) | 1 |
| **Mosswood** | x < −220 and z > −220 | Dense dark forest; **Great Hollow Tree** (−520, 120), 72 studs tall; **Moss Shrine Arch** (−360, 520) | Low canopy light (darker at night); roots and uneven ground; trails between trunks | 48 trees, 10 berry bushes, 12 mushroom clusters (decor) | 2 |
| **Sundered District** | x > 220 and −220 ≤ z ≤ 220 | Overgrown ruined town; **Broken Overpass** (520, −60), 90-stud span; **Collapsed Tower** (640, 120) | Fall risk from overpass and broken floors; dark alleys at night | 8 trees, 6 berry bushes, 10 scrap piles (decor) | 3 |
| **Crystal Fen** | −220 ≤ x ≤ 220 and z > 220 | Wetland around **Mirror Lake** (0, 620, radius 120) and **Crystal Spire** (140, 480) | Shallow marsh; lake deep water pushes the player back; morning fog | 6 trees, 8 berry bushes, 6 crystal spires (decor) | 2 |
| **Ash Ridge** | x > 220 and z > 220 | Rocky highlands; **Ridge Relay Mast** (640, 640); **Cinder Quarry** (420, 520) | Steep slopes, long falls possible, snow in Winter | 4 trees, 4 berry bushes, 12 rock outcrops (decor) | 4 |

**Counts are totals per region at world start.** Phase 1 total: about 114 trees, 50 berry bushes, 9 apple trees, plus decor nodes (stone, scrap, mushrooms, crystals). All node state is held by one server `NodeService`, not one Script per node.

### River and water
- One fresh-water river runs from Mirror Lake (Crystal Fen) north along x ≈ +110, passes under the East Bridge in Havenfall, and leaves the map at the north edge (120, −800). Width 10–14 studs; depth 1–2 studs (walkable).
- **Drink:** on either bank within 6 studs of water, prompt `[E] Drink` (hold 1.5 s) → +30 Thirst.
- **Deep water (Mirror Lake):** when water depth at the player's position is more than 3 studs, a current pushes them back toward the nearest bank at 12 studs/s. No drowning in Phase 1; no swimming system.
- **Havenfall stream** is part of the same river; the East Bridge is the main crossing. Shallow water slows walk speed to 11 studs/s (sprint 16).

### Region discovery and navigation
- Player starts with **Havenfall discovered**. Entering a new region's bounds marks it discovered (saved) and shows the border banner.
- `M` opens the map: 1,600 × 1,600 top-down view with region outlines, the river, landmarks, discovered region names, unknown regions as **"?"** with their outline, player arrow, owned campfire icons, spawn pads, and safe-zone circle. Map closes with `M`, `Esc`, or the X button. The player arrow updates at 5 Hz.
- A thin compass strip is always visible at the top center under the clock pill (N/E/S/W with bearing ticks). It helps navigation without a second map.

### Spawn area rules (Camp Hollow)
- 5 spawn pads on a radius-18 ring around the Beacon, facing (0, 0). Pad i at angle −90° + i × 72°.
- Spawn selection: the pad with the fewest players within 10 studs; tie-break: least recently used by this server; tie-break: lowest pad index.
- No campfire may be placed within 30 studs of the Beacon or any spawn pad (keeps the pads clear).
- **Spawn protection:** a 10 s flag after every spawn (cleared early if the player starts a hostile action). Phase 1 has no PvP; the flag is implemented now for later phases.

## 5. Spawn, start paths, and first join

| Item | Phase 1 value |
|---|---|
| Default start path | **Founder** (the only active path in Phase 1) |
| Settler path | Disabled until Phase 3 (settlements exist) |
| Independent Hunter path | Disabled until Phase 5 (licenses and combat exist) |
| Start screen | None in Phase 1: join → spawn. Start-path choice UI arrives with the second path in Phase 3 |
| Spawn location | Camp Hollow pad (above), facing Founder's Beacon |
| Character | Roblox R15, default starter avatar for Phase 1; hunter outfit and customization arrive in Phase 5 |
| Starting stats | Health 100, Hunger 80, Thirst 80 |
| Starter Camp Kit (Phase 1) | 1 × Campfire Kit (hotbar slot 1). Small storage arrives in Phase 2; claim marker in Phase 3 |
| Starting resources | Wood 0; no items |
| Starting titles | None. "Awakened" is granted when quest 1 completes |
| Starting quest step | `questStep = 0` (Gather 3 Wood) |
| First join | Server creates the profile (schema v1), assigns a spawn pad, sets the beacon as respawn anchor |
| Rejoin | Server restores saved stats, wood, titles, quest step, discovered regions, campfires, and respawn anchor. **The player spawns at their respawn anchor** (most recent surviving campfire, else Camp Hollow), never at a raw last position |

**Profiles and paths are configured, not hard-coded:** `Config.StartPaths` holds `Founder = enabled`, `Settler = false`, `IndependentHunter = false`. Enabling a path later only needs its system to exist.

## 6. Survival stats

### Stat table

| Stat | Range | Start | What it does | Fail state |
|---|---|---|---|---|
| **Health** | 0–100 | 100 | Your life. At 0 you die. | Death and respawn (see §9) |
| **Hunger** | 0–100 | 80 | Food energy. Low values stop health regen; 0 drains health. | At 0: after 5 s grace, −1 HP per 2 s |
| **Thirst** | 0–100 | 80 | Hydration. Low values stop health regen; 0 drains health faster. | At 0: after 5 s grace, −1 HP per 1.5 s |
| **Wood** | 0–10 (counter) | 0 | Onboarding quest and campfire fuel | Blocked at 10 with hint "Wood pouch full (10/10)" |

### Drain rates (server tick: once per real second; values in `Config.Survival`)

| Modifier | Hunger | Thirst | When |
|---|---|---|---|
| Base drain | 1 point per 18 s (0.0556/s) | 1 point per 14 s (0.0714/s) | Always |
| Sprinting | × 1.5 | × 1.5 | While sprinting |
| Summer | × 1.0 | × 1.2 | Season = Summer |
| Winter | × 1.2 | × 0.9 | Season = Winter |
| Night | × 1.1 | × 1.05 | 20:30–05:30 game time |
| Near lit campfire (within 12 studs) | × 0.75 | × 0.8 | Warms and rests the player |

**Combining:** all active modifiers multiply. Example: sprinting in Winter at night = 1.5 × 1.2 × 1.1 = 1.98 × hunger drain.
**Base time from full 80 to 0:** hunger 24 min 0 s; thirst 18 min 40 s. A 25-minute session needs about 1–2 meals and 2–3 drinks.
**Warnings:** at ≤ 30, the bar pulses and a single System toast fires once per stat per 60 s.

### Health regeneration and damage

| Rule | Value |
|---|---|
| Health regen | After 6 s without taking damage: +1 HP/s while Hunger > 40 and Thirst > 40. Near a lit campfire: +1.5 HP/s instead. Cap 100. |
| Starvation damage | At Hunger 0 (after 5 s grace): −0.5 HP/s (1 per 2 s) |
| Dehydration damage | At Thirst 0 (after 5 s grace): −0.667 HP/s (2 per 3 s) |
| Fall damage | Safe up to 22 studs. Above: `floor((fallHeight − 22) × 0.4)`, capped at 90. Example: 32 → 4, 60 → 15, 100 → 31, 200 → 71. Computed from the highest point since leaving the ground; cleared on a grounded landing or a ladder/truss grab. |
| No other damage sources | Phase 1 has no monsters, PvP, drowning, weather damage, or fire damage |

Fall damage alone cannot kill a player at full health (cap 90). It can kill a player who is already hurt by starvation or dehydration.

### Food and water (Phase 1 direct interactions)

| Source | Where | Interaction | Effect | Uses | Regrow |
|---|---|---|---|---|---|
| **Berry bush** | Havenfall, Greenreach, Mosswood, Sundered District, Crystal Fen, Ash Ridge | `[E] Eat berries` (instant, 0.6 s cooldown) | +12 Hunger | 3 per bush | 120 s after depleted |
| **Apple tree** | Havenfall Wild Orchard, Greenreach | `[E] Eat apple` (instant, 0.6 s cooldown) | +18 Hunger | 3 per tree | 180 s after depleted |
| **River / lake bank** | Within 6 studs of fresh water | `[E] Drink` (hold 1.5 s) | +30 Thirst | Unlimited | — |
| **Campfire** | Near an owned or any lit campfire | `[E] Refuel (+1 Wood)` (hold 0.8 s) | +90 s fuel (max 720 s) | Uses 1 Wood | — |

**No-waste rule:** if Hunger = 100, the eat prompt is disabled with "Not hungry." and no bush charge is used. If Thirst = 100, the drink prompt is disabled with "Not thirsty." Values clamp at 100; server ignores requests at full stat (no charge consumed).

### Trees and the wood counter (Phase 1 slice of gathering)

| Rule | Value |
|---|---|
| Tree interaction | Onboarding tree and standard trees: `[E] Harvest` (hold 2.5 s) → +1 Wood |
| Tree charges | 3 per tree; after 3, the tree falls (simple tween) and regrows in 180 s |
| Onboarding tree | The tree at pad ring + 8 studs north has a permanent highlight until quest 1 is complete; 3 charges |
| Wood cap | 10. At cap: "Wood pouch full (10/10)" and no hold starts |
| Phase 2 change | Harvest gets tools, nodes move to the full inventory, and the wood counter migrates into the inventory |

## 7. Year clock, seasons, weather, and light

### Clock basis (from Design Gate v1.0)

| Unit | Real time at TimeScale 1 | Notes |
|---|---|---|
| 1 game hour | **40 s** | 24 game hours = 16 min |
| 1 game day | **16 min** | Day 05:30–20:30 = 15 h = **10 min**; night 20:30–05:30 = 9 h = **6 min** |
| 1 season | **2 game days** | Spring, Summer, Autumn, Winter |
| 1 game year | **8 game days = 128 min** (2 h 8 min) | Year wraps from Winter Day 8 to Year +1, Spring Day 1 |
| Clock display | `Y1 · Spring · Day 1 · 08:12` + sun/moon icon | Top-center pill; always visible; server time every 10 s, client interpolates smoothly |
| New world start | **Year 1, Spring, Day 1, 08:00** | Created when the world record does not exist |

### Season rules

| Season | Game days | Drain modifiers | Weather weights |
|---|---|---|---|
| **Spring** | Days 1–2 | Base | Clear 55% · Overcast 20% · Rain 20% · Fog 5% |
| **Summer** | Days 3–4 | Thirst × 1.2 | Clear 70% · Overcast 10% · Rain 15% · Storm 5% |
| **Autumn** | Days 5–6 | Base | Clear 45% · Overcast 25% · Rain 20% · Fog 10% |
| **Winter** | Days 7–8 | Hunger × 1.2, Thirst × 0.9, campfire fuel burn × 1.25 | Snow 50% · Overcast 30% · Clear 20% |

### Weather rules

| Kind | What the player sees and hears | Gameplay effect in Phase 1 |
|---|---|---|
| Clear | Full light, light wind | None |
| Overcast | Flat grey-blue light, muted shadows | None |
| Rain | Rain streak particles, wet sound bed, puddle ripples | Campfire fuel burns **× 2**; in Winter rain becomes Snow |
| Storm | Rain plus distant lightning flashes and low thunder rumble (no damage) | Same as Rain |
| Fog | Near fog and lowered visibility; Dawn fog in Crystal Fen 06:00–09:00 | None |
| Snow | Snow particles, white ground blend in Ash Ridge, soft wind | Campfire fuel burns **× 2**; in Ash Ridge, any Rain or Storm rolls Snow |

- **When weather changes:** roll at the 4 daily checkpoints (00:00, 06:00, 12:00, 18:00 game time) using the season weights. Blend over 30 s.
- **Region overlay:** in Winter, precipitation in Ash Ridge is Snow; Crystal Fen gets morning Fog at 06:00–09:00; all other regions use the world weather.
- **Determinism for tests:** `Config.Clock.WeatherSeed`; test harness can force a weather kind with a test-only command.
- **Rain and campfires:** an outdoor campfire burns at × 2 while Rain, Storm, or Snow is active in its region (campfires have no roof until Phase 2+).

### Light and presentation

| Phase | Game time | Lighting |
|---|---|---|
| Dawn | 05:30–07:00 | Blue-to-warm ramp; sky brightens |
| Day | 07:00–18:30 | Clear daylight; full fog distance (800 studs) |
| Dusk | 18:30–20:30 | Warm-to-violet ramp; lights and blue accents become visible |
| Night | 20:30–05:30 | Deep navy night; fog distance 250 studs; moonlight fill so the world stays readable; the player's System band gives a 3-stud soft blue glow; campfires give 25-stud warm light |

- **Set the clock on the server** from a server-time anchor (not by accumulating tick steps, which drift). `TimeScale` is a config value: `1` for live play; `4`, `8`, and `60` are allowed only in Studio test harnesses.
- **Persistence:** the world record stores year, day, time-of-day seconds, and weather. The clock does **not** advance while no server runs. On a new server start, the clock resumes from the saved value.

## 8. Campfire

| Rule | Value |
|---|---|
| Source | Starter Camp Kit: 1 Campfire Kit |
| Placement | Press `1` (or tap the Campfire button) → ghost preview follows the ground under the aim point; green = valid, red = invalid. Confirm with `[E]` / tap "Place"; cancel with right-click / "Cancel" |
| Placement checks (server) | Ground raycast hits walkable terrain within 12 studs of the player; slope ≤ 25°; not in water; ≥ 8 studs from any other campfire; ≥ 30 studs from the Beacon and spawn pads; player owns fewer than 2 campfires |
| Cap | Max **2** owned campfires. Placing a third shows "This replaces your oldest campfire." and removes the oldest on confirm |
| Initial fuel | 480 s (8 real min). Burns only while the server runs |
| Refuel | `[E] Refuel` near any lit or cold campfire, hold 0.8 s, costs 1 Wood, adds 90 s; cap 720 s |
| Burn modifiers | Rain / Storm / Snow × 2; Winter × 1.25; combined cap × 2.5 |
| Warmth radius | 12 studs: Hunger × 0.75, Thirst × 0.8, health regen +1.5 HP/s (while lit) |
| Light | 25-stud warm light while lit; embers and smoke at 0 fuel; cold campfire keeps its model and respawn role |
| Respawn role | The most recently placed owned campfire that still exists is the player's respawn anchor; otherwise Camp Hollow |
| Persistence | Campfires save in the player profile (position, yaw, fuel, placed time) and rebuild when the server starts; max 2 per player |

## 9. Death and respawn

### Causes in Phase 1
Dehydration, starvation, or fall damage bringing Health to 0. (Later phases add combat, monsters, and events.)

### Death sequence
1. Server sets `dead = true`, stops survival drain, locks movement and interactions, records the cause.
2. Client gets a deep navy overlay with a thin blue rule: **"SYSTEM"** / **"You have died."** / cause line (*Dehydration*, *Starvation*, *Fall*) / 5-second countdown.
3. After 2 s, a **"Respawn now"** button (Enter on PC) becomes active.
4. At 5 s (or on early press), respawn runs.

### Respawn point order
1. The player's most recent owned campfire that still exists on walkable ground (cold or lit).
2. The best Camp Hollow pad by the spawn rule (fewest players within 10 studs, then least recently used).
3. Pad 1 fallback.

The respawn position is offset 4 studs toward open ground from the campfire so the player never spawns inside it.

### Respawn state

| Value | On respawn |
|---|---|
| Health | 100 |
| Hunger | **60** (penalty from 80) |
| Thirst | **60** (penalty from 80) |
| Wood | Kept |
| Titles, quest step, discovered regions | Kept |
| Campfires | Unchanged (fuel continues) |
| Inventory / items | None in Phase 1; Phase 2 defines drop rules |
| Spawn protection | 10 s flag (for later PvP) |
| Camera / input | Reset to third person behind the character; HUD fades in 0.3 s |

### Rules and edge cases
- **No permanent loss** in Phase 1. Death costs about 5 s plus the 60/60 reset, which nudges the player back to food and water.
- **Repeat deaths:** 3 deaths within 5 minutes from the same cause trigger one System hint line for that cause (e.g., *"Drink at the river to restore thirst."*).
- **Disconnect while dead:** the profile is saved as alive with the respawn stats (Health 100, Hunger 60, Thirst 60); on rejoin the player spawns at their respawn anchor.
- **No campfire, no problem:** Camp Hollow pads are always valid.
- **Not in Phase 1:** generational aging, old-age death, rebirth as a new character, item loss on death. These are not in Design Gate v1.0; if wanted, they need a decision record first.

## 10. Server authority, remotes, and data

### Authority rules
- The server owns the clock, weather, all three survival stats, wood, node charges, campfire fuel, titles, quest step, discovery, death, and respawn.
- The client only sends **intent** (interact, place campfire, respawn) and predicts feedback; it never sends stat values, node ids it did not receive from the server, or rewards.
- Every request is rate-limited per player and validated for type, range, ownership, and cooldown on the server. Invalid requests are dropped and counted; repeated abuse logs a warning.

### Remotes

| Remote | Direction | Payload | Server checks |
|---|---|---|---|
| `World.Interact` | Client → Server | `{nodeId: string, action: "harvest" \| "eat" \| "drink" \| "refuel"}` | Player alive; known node or water-bank zone within 8 studs of the character root; action allowed for that target; node has charges; hold duration enforced with a server-side start/complete timestamp (harvest 2.5 s, drink 1.5 s, refuel 0.8 s, eat 0.6 s cooldown); wood cap 10; stat < 100 for eat/drink; per-player rate limit 1 action per 0.8 s, burst 3 |
| `World.PlaceCampfire` | Client → Server | `{position: Vector3, yaw: number}` | Player alive; owns a Campfire Kit; position finite and within 12 studs of the character root; 2.5 s placement channel; raycast ground within 2 studs below; slope ≤ 25°; not water; ≥ 8 studs from other campfires; ≥ 30 studs from Beacon and spawn pads; cap 2 with oldest-replacement rule; spawns the campfire on the server only |
| `World.RequestRespawn` | Client → Server | `{}` | Player is dead; at least 2 s since death; only once per death |
| `World.ClockSync` | Server → Client | `{year, dayIndex, season, clockSeconds, weather, biomeOverlay}` | Sent on join, every 10 s, and on weather/season change |
| `World.StatsSync` | Server → Client | `{health, hunger, thirst, wood, dead, cause, titles, questStep}` | Sent on join, on change, and as a 2 s heartbeat |
| `World.RegionSync` | Server → Client | `{regionId, discovered, campfireIds}` | Sent on join, region border crossing, campfire change |

### Saved data (ProfileStore-style, session-locked)

**Player profile — schema v1**
```
schemaVersion = 1
stats = { health = 100, hunger = 80, thirst = 80 }
wood = 0
titles = {}
questStep = 0                    -- 0..5 (see §11)
discoveredRegions = { "Havenfall" }
campfires = { { id, x, y, z, yaw, fuelSeconds, placedOrder } }   -- max 2
respawnAnchor = "camp_hollow" | "campfire:<id>"
updatedAt = <server unix time>
```

**World record — schema v1 (key `world/{worldId}`, one active server)**
```
schemaVersion = 1
year = 1
dayIndex = 1                     -- 1..8; season = floor((dayIndex-1)/2) + 1
clockSeconds = 28800             -- seconds into the game day (08:00)
weather = "Clear"
weatherRollDay = 1
weatherRollSlot = 0
createdAt, updatedAt
```

**Save rules**
- Player profile saves on: leave, death/respawn, campfire place/remove, quest step change, title change, every 120 s, and on server shutdown.
- World record saves every 60 s and on server shutdown. World lock lease = 90 s; a new server waits for the lease or takes over after 90 s and resumes from the last save (at most 60 s of clock loss).
- Server shutdown uses `BindToClose` to flush all profiles and the world record, with a 25 s budget.
- Failed save: retry 3 times (0.5 s, 1 s, 2 s), then log and keep the profile in memory; block that player's campfire placement until a save succeeds (no transfers or purchases in Phase 1).
- **Offline rule:** hunger, thirst, and fuel do not drain while the player is offline, and the world clock does not advance while no server runs. The player resumes from the saved values.
- **Schema migration:** unknown or lower `schemaVersion` → fill missing fields with defaults, log the migration, save under the current version. Corrupt record → fresh defaults + log, never a crash loop.

### Disconnects and failures
- Disconnect during a hold interaction: the interaction is cancelled, no charge is lost, and the partial hold does not complete.
- Server crash: node charges, weather, and world clock resume from the last world save; player stats and campfires resume from the last profile save; quest and title changes are saved immediately so they cannot duplicate or vanish.
- Duplicate completion: quest step, titles, and "First Night" are **idempotent** by `questStep` and a `granted` set; a repeated request cannot grant twice.

### Exploit cases to test
Fake or out-of-range node ids; action mismatch (harvest on a bush, drink on a tree); spamming interact; hold-interaction timing skipped by a modified client; wood above 10; NaN or huge campfire positions; campfires in water, on steep slopes, inside other campfires, or in the Beacon zone; placing a third campfire without confirmation; acting while dead; reading or writing stats from the client; duplicate title or quest rewards; clock or weather sent from the client; respawn spam.

## 11. First-minute flow and onboarding quest chain

### Quest chain (Phase 1)

| Step | ID | Goal | Completion | Reward | Next hint |
|---|---|---|---|---|---|
| 0 | `gather_wood` | Gather 3 Wood (0/3) | 3 successful tree harvests | Chime + title **"Awakened"**; quest advances | *"Press [1] to place your campfire."* |
| 1 | `place_campfire` | Place your campfire | Valid campfire placed | Campfire lights; quest advances | *"Eat berries (look north). Drink at the river (east)."* |
| 2 | `eat_food` | Eat something (0/1) | One berry or apple eaten | Checkmark + toast | — |
| 3 | `drink_water` | Drink fresh water (0/1) | One drink completed | Checkmark + toast | — |
| 4 | `open_map` | Open the map (0/1) | Map opened once | Checkmark + toast | — |
| 5 | `first_night` | Survive your first night | Be alive at 05:30 after at least one full night (from joining at night: dawn after 05:30) | Title **"First Night"**; onboarding complete; card shows *"You are ready. Explore."* | — |

Steps 2–4 may be completed in any order after step 1. Step 5 is tracked from the first night start after step 1. `questStep` climbs by completed count; completion is idempotent. Titles: "Awakened" and "First Night" are stored in `titles` and shown on the character nameplate above the username (one active title: latest earned).

### Timeline target (first-time player, median)

| Time | What happens | Design target |
|---|---|---|
| 0 s | Spawn at pad, fade in, HUD + quest card visible, onboarding tree outlined 8 studs away | First input possible within 1 s of spawn |
| 0–10 s | Player walks to the tree and starts holding `E` | Quest understood without help |
| 10–30 s | 3 harvests (2.5 s hold each, three strikes per hold) → 3 Wood → **first reward**: chime, **"Awakened"** title, next quest | **First reward ≤ 30 s median, ≤ 45 s for every tester** |
| 30–60 s | Press `1`, ghost preview, place campfire (2.5 s channel) → fire lights | Campfire placed ≤ 90 s for every tester |
| 60–180 s | Quest card lists Eat / Drink / Map; berry bush 25 studs north, river bank 45 studs east, map opens with `M` | 2 of 3 goals done by 3 min without help |
| Until 20:30 | Free exploration of Havenfall (wood for refuel, refuel prompt appears when fuel < 120 s) | Player knows how to refuel |
| 20:30–05:30 | Night: toast *"Night has fallen. Stay near your campfire."*; warm light; darker world | Stays alive; "First Night" title at 05:30 |
| After | Onboarding complete: *"You are ready. Explore."* | Can explain the loop back to a tester |

### Rules for the flow
- No modal dialogs, no cutscenes, no text walls. Every hint is one line on the quest card or one toast.
- The onboarding tree, berry bush, and river are static world objects inside Havenfall; the tree is always pad-north-8-studs, and the first bush and bank are marked in code from the spawn pad so the route is deterministic.
- If the player skips a step and wanders, the card keeps the current step and adds one hint after 30 s; nothing blocks exploration.
- **Phase 1 deviation from Design Gate §5:** steps 4–5 of the gate ("Get evaluated at the Hunter outpost / Join a settlement", "one small fight or scout event by 3 min") need settlement, Association, and combat systems that arrive in Phases 3 and 5. In Phase 1 the chain ends with **"Survive your first night."** The gate flow resumes in Phase 3/5; then the last onboarding goal changes from "First Night" to the Hunter outpost quest.

## 12. UI and HUD

| Element | Location | Content | Rules |
|---|---|---|---|
| **Clock pill** | Top center | `Y1 · Spring · Day 1 · 08:12` + weather icon | Always visible; compact; monospace numbers |
| **Compass strip** | Top center, under clock | N/E/S/W ticks | Always visible; 220 px wide (PC), 160 px (mobile) |
| **Quest card** | Top right | Title, one objective line with count, optional one-line hint | Max 3 lines; blue System border; collapses to one line when onboarding is done |
| **Survival bars** | Bottom left | Health, Hunger, Thirst | 180 px wide; icons; bar pulses at ≤ 30; numeric values show for 5 s after change and when ≤ 30; color: Health soft red, Hunger amber, Thirst cyan-blue |
| **Wood counter** | Under quest card (and small chip near bars) | `Wood 3/10` | Only while > 0 or quest 0 active |
| **Hotbar** | Bottom center | Slot `1`: Campfire Kit | One slot in Phase 1; Phase 2 expands to the full hotbar |
| **Interact prompt** | Center-bottom, above hotbar | `[E] Harvest Tree`, `[E] Eat Berries`, `[E] Drink`, `[E] Refuel (+1 Wood)`, with a hold ring when hold is needed | Hidden when nothing is in range; disabled states show the reason ("Not hungry.") |
| **Toasts** | Top center, under compass | One line, 2.5 s: quest, title, warnings, region border | One at a time; queue max 3 |
| **Map** | Full screen on `M` / map button | Region outlines, river, landmarks, discovery, player arrow, campfires, pads, safe circle | Closes with `M`, `Esc`, `X`; pauses no stats (world continues) |
| **Death overlay** | Full screen | SYSTEM / "You have died." / cause / 5 s countdown / Respawn now after 2 s | Deep navy, blue rule, no red flash spam |
| **Title banner** | Center-top for 2.5 s | `Title unlocked — Awakened` / `First Night` | Small, holographic |

**Mobile layout rules**
- Respect safe areas (notch, home bar). Left thumb: joystick. Right thumb: Jump, Sprint toggle, Interact (appears contextually), Campfire button, Map button.
- Interact and Campfire buttons ≥ 64 px with 12 px gaps; do not overlap Roblox system buttons (top-left). Test on a 6.1-inch phone and a small 5.5-inch phone.
- Prompts and quest text scale with `TextScaled` clamped 14–22 px; min body text 16 px on 1080p.
- One UI system on PC and mobile (same ScreenGui with `UIScale` and input mode switch). No separate mobile-only flow.

**Empty / error states**
- Not in range: prompt hidden. Disabled action: prompt visible in muted silver with the reason line. Map unknown region: outline + "?". No campfire while dead: hidden. Lost server sync: show "Reconnecting…" toast if no `StatsSync` for 10 s.

## 13. Performance budget and architecture notes

| Budget | Target |
|---|---|
| Players | 80 in the final game; Phase 1 load test uses 20 bots + 3 real clients |
| Client FPS | ≥ 30 on a mid-range phone (test device class) in the hub with 20 players; ≥ 60 on the test PC |
| Server frame time | < 8 ms in Phase 1 hub test; survival loop at 1 Hz; region lookup at 4 Hz per moving player |
| Nodes | One `NodeService` (single Script/Module) owns 200–400 nodes as anchored models with attributes; no per-node loops or scripts |
| Replication | Anchored world; `StreamingEnabled`; `ClockSync` 10 s; `StatsSync` 2 s heartbeat + changes; no per-frame remotes |
| Network | Target < 50 KB/s per client in the hub (measure with Studio Network stats) |
| Memory | Client under 1.2 GB on the mid phone in the Phase 1 test (measure with task stats) |
| Lighting | One `Atmosphere`, one soft `Bloom`, no heavy post-processing; fixtures are lights near campfires and the Beacon only |
| Server modules | `WorldService` (clock/weather/regions), `SurvivalService` (stats/damage/death), `NodeService` (nodes/harvest), `CampfireService` (place/fuel/refuel), `QuestService` (onboarding chain/titles), `ProfileService` wrapper + `WorldStore` |

**Why these choices**
- A single server `WorldService` clock prevents drift and makes weather/seasons deterministic for tests.
- One `NodeService` keeps hundreds of nodes cheap and gives one place for exploit checks.
- A data-only `Wood` counter in Phase 1 keeps onboarding playable before Phase 2 without faking an inventory; the schema already names the field so Phase 2 migrates it cleanly.
- Campfires are part of the player profile, so they survive server restarts without a separate building table (Phase 3 adds the real building store).

## 14. Test plan — playable-state audit

**Environment:** Roblox Studio local server with 3 clients for logic tests; then 3 real testers (1 PC + 2 mid-range phones) on the dev place. Use `Config.Clock.TimeScale` (`4`, `8`, or `60`) only in the Studio test harness for drain, campfire, and clock/weather tests. Evidence goes in `tools/world-foundation/checks/` with screenshots/logs, and results are indexed in `docs/Implementation-Status.md`.

| ID | Test | How | Pass condition |
|---|---|---|---|
| **T01** | First-minute funnel | 3 first-time testers; log timestamps: spawn, input, first harvest, 3 Wood, title, campfire, eat, drink, map | First reward median ≤ 30 s and max ≤ 45 s; campfire placed ≤ 90 s for all; 2 of 3 goals within 3 min; each tester can say the next goal without help |
| **T02** | Spawn correctness | 5 joins + 5 rejoins on the dev server | Pads spread and facing Beacon; stats 100/80/80; kit in slot 1; quest step 0; spawn protection 10 s; rejoin at respawn anchor |
| **T03** | Drain and modifier accuracy | Measure 5 min at 8× in Spring day (base), then sprint, night, Winter, near campfire, Summer | Measured drains within ± 3% of the §6 formula; combos multiply; warnings at ≤ 30 with pulse + toast once per 60 s |
| **T04** | Starvation and dehydration | Let each hit 0 and time health loss; let both hit 0 | Health falls at 0.5/s and 0.667/s after 5 s grace; death at 0; no early damage; death cause correct |
| **T05** | Food and water interactions | Eat berry/apple, drink at bank, repeat at full stat, deplete bushes, wait for regrow, spam eat | +12 / +18 / +30 applied; charges 3; regrow 120/180 s; no charge at full stat; "Not hungry/Not thirsty"; rate limit works |
| **T06** | Campfire | Valid place, 6 invalid cases (water, slope > 25°, too far, too close to another, Beacon zone, third campfire), refuel, cap 720 s, burn through at 8×, rain × 2, Winter × 1.25 | Only valid placements succeed; wrong cases rejected with a clear prompt; fuel math matches ± 2 s; warmth and light radii work; oldest-replacement warning appears before the third placement |
| **T07** | Year clock | At 60× run 1 full year; at 1× check 16-min day once | 1 day = 16:00 ± 4 s (10:00 ± 3 s light, 6:00 ± 3 s dark); season every 2 days; year 128 min ± 20 s; Y1 Winter D8 → Y2 Spring D1; clock pill matches server; no drift over 30 min at 1× |
| **T08** | Weather and lighting | Force each weather + season combo; 200 rolls per season at test harness; watch dawn/day/dusk/night | Weights within ± 7% of §7; 30 s blend; rain/snow double campfire burn; Ash Ridge Winter snow; Crystal Fen morning fog; night stays readable (screenshot check) |
| **T09** | Map and regions | Walk across every border; check map before/after discovery; drink along the river; walk into Mirror Lake; push at ± 830 | Banner + discovery saved; unknown = "?"; compass correct; bank drinking works; lake current pushes back; bounds block with message; water slows speed |
| **T10** | Death and respawn | Kill by fall (after damage), starvation, dehydration; test campfire anchor, removed campfire, pads, 3 deaths in 5 min, disconnect while dead, respawn spam | Correct cause and countdown; respawn order follows §9; stats 100/60/60; wood/titles/quest kept; early respawn only after 2 s and once per death; hint after 3 same-cause deaths in 5 min; rejoin alive at anchor |
| **T11** | Save and rejoin | Change every saved field, leave, rejoin; also rejoin after a Studio stop/start | All fields match; campfires rebuilt with fuel; discovered regions and titles kept; no duplicated reward |
| **T12** | Shutdown and crash recovery | Stop the server normally (BindToClose) and simulate a crash (kill the server process); restart within 60 s | Normal stop loses nothing; crash loses ≤ 60 s of clock/weather only; profiles, quest, titles, campfires intact; no double campfires or lost titles |
| **T13** | Exploit attempts | Remote fuzzer: 100 interact requests/s, fake node ids, action mismatch, distance > 8, skipped holds, wood > 10, NaN / ± 1e6 campfire positions, water/steep/third-campfire bypass, dead actions, fake client stat writes | All rejected server-side; stats and world unchanged; no errors in output; abuser logged |
| **T14** | Mobile controls and readability | 2 phones (mid-range Android, iPhone): complete the full onboarding with thumbs only; test small phone | All flows work; buttons ≥ 64 px, no overlap with Roblox buttons; text readable; FPS ≥ 30 in hub with 20 players |
| **T15** | Load and performance | 20 test bots + 3 real clients in Havenfall for 10 min; record server frame time, client FPS, network, memory | Server frame time < 8 ms; mid phone ≥ 30 FPS; PC ≥ 60 FPS; network < 50 KB/s; memory under budget; 400 nodes idle cost near zero |
| **T16** | Edge cases | Year rollover during death screen; season change at 20:30; campfire on region border; eat/drink at 100; harvest at wood 10; two players on the same bush at once; two campfires placed at the same spot in one frame | No stuck state; clamping and prompts correct; one node charge per valid harvest; one campfire wins the race; the other gets an error prompt |

### Playable-state audit checklist
- [ ] **Solo normal flow:** full onboarding in one sitting, first night survived, title earned.
- [ ] **Multiplayer flow:** 3 clients in one server; same bush/tree contested correctly; each player's stats, campfires, and respawn are separate.
- [ ] **Edge cases:** T16 list passed.
- [ ] **Mobile controls:** T14 passed on 2 real phones.
- [ ] **Save → rejoin:** T11 passed.
- [ ] **Permissions / ownership:** campfires can only be respawn anchors for their owner; others may refuel but cannot remove; prompts respect ownership.
- [ ] **Exploit attempts:** T13 passed.
- [ ] **Performance measurement:** T15 passed with recorded numbers.

### Evidence and exit criteria
- **Files:** `tools/world-foundation/REPORT.md`, `tools/world-foundation/checks/T01..T16.md`, screenshots in `tools/world-foundation/checks/img/`, `live/` mirror of the installed scripts.
- **Phase 1 is complete when:** T01–T16 pass (or a documented, owner-accepted exception), 3 testers survive 10 minutes unaided, the mid phone holds 30+ FPS in the hub, and `docs/Implementation-Status.md` records the build.
- **Then:** Phase 2 spec (`docs/Gathering-and-Inventory.md`) is next; no Phase 2 code before it exists.

## 15. Definition of done, deviations, and open items

### Deviations from Design Gate v1.0 (declared, not silent)
1. **Start paths:** only Founder is active in Phase 1. Settler needs settlements (Phase 3); Independent Hunter needs licenses and combat (Phase 5). There is no start-choice screen yet.
2. **Onboarding end:** the gate's steps 4–5 (Hunter outpost / join settlement; first combat taste by 3 min) move to Phases 3 and 5. Phase 1 ends onboarding at **"Survive your first night."**
3. **Campfire vs Camp:** the gate says "Place your Camp" after 3 wood. Phase 1 places a **campfire** as the first camp piece; the claim marker and storage arrive in Phase 2–3.
4. **Phase 1 resource holder:** one `Wood (0–10)` counter and direct eat/drink interactions stand in for the Phase 2 inventory. The schema and action names are chosen so Phase 2 migrates cleanly.
5. **Map size:** 1,600 × 1,600 studs is the Phase 1 grey-box block; the final size is a Phase 3 decision after performance tests.
6. **Full 80-player test:** Phase 1 tests 20 bots + 3 real clients; the 80-player stress test belongs to Phase 3–4 when more players and buildings exist.

### Open items (defaults active for the build; owner can change)
- [ ] Respawn penalty 60 / 60 instead of 80 / 80.
- [ ] No offline drain and no clock advance while the server is off.
- [ ] Max 2 persistent campfires per player; fuel burns only while the server runs.
- [ ] Deep water pushes back; no drowning in Phase 1.
- [ ] Fall damage capped at 90 (a fall cannot kill from full health).
- [ ] Onboarding titles: "Awakened" and "First Night".
- [ ] Studio place inspection: the open "Solo Civilization" Studio window has not been inspected yet. Phase 1 build starts with an audit of that place before any script is installed.
