---
type: spec
system: "{{title}}"
stage: 
status: spec-draft
pillar: 
updated: "{{date}}"
tags: [spec]
---

# 🛠 SYSTEM SPEC — {{title}}

## 1. Purpose
- Fantasy it serves:
- Pillar + test question it must pass:
- Loop: moment / session / meta

## 2. Player experience
- First contact (what the player sees/does):
- Core verbs and controls (PC + mobile):
- Feedback (sound, VFX, camera, UI) within 100 ms:
- Failure and recovery:

## 3. Rules and numbers
| Rule | Value | Why |
|---|---|---|
| | | |

## 4. Authority and data
- Server authority checks (type, range, ownership, cooldown):
- RemoteEvents / functions and validation:
- Saved data + schema version + migration:
- What happens on disconnect, server shutdown, failed save:
- Exploit cases considered:

## 5. UI
- Screens/panels and what is always visible:
- Mobile layout notes:
- Empty/loading/error states:

## 6. Performance budget
- Replicated objects:
- NPC/AI budget:
- Target FPS on mid phone:

## 7. Test plan (playable-state audit)
- [ ] Solo normal flow
- [ ] Multiplayer flow (2+ clients)
- [ ] Edge cases:
- [ ] Mobile controls:
- [ ] Save → rejoin → data matches
- [ ] Permissions / ownership
- [ ] Exploit attempt fails
- [ ] Performance measurement:

## 8. Definition of done
- Evidence (screenshot/log/test note) attached?
- Open issues:
