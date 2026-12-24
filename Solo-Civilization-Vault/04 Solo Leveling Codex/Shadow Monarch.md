---
type: codex
updated: 2026-12-24
tags: [codex, solo-leveling, shadows]
---

# 🌑 SHADOW MONARCH (canon reference + game hooks)

## Canon
- **Shadow Extraction — "Arise":** after defeating a strong enemy, the Shadow Monarch can pull a shadow out of the corpse. Extraction can fail. Shadows rise as loyal soldiers with the abilities they had in life.
- **Shadow storage:** shadows rest inside the Monarch's shadow when not deployed. Summoning them is free; **healing damaged shadows costs mana**.
- **Grades (lowest → highest):** **Normal → Elite → Knight → Elite Knight → General/Commander → Marshal → Grand Marshal.** Shadows grow through battle; upgrading a grade requires the Monarch's authorization. Strong enemies can rise already at a higher grade.
- **Named shadows** (canon examples): **Igris** (knight commander, swordsman), **Iron** (shield tank), **Tank** (charger), **Tusk** (oracle/mage), **Kaisel** (flying mount/transport), **Beru** (ant king, killer/healer), **Greed** (brawler), **Bellion** (Grand Marshal, unique).
- **Shadow Exchange:** swap places with a shadow anywhere, later a portal-like fast travel that can carry others; no mana cost, limited by cooldown at first.
- **Monarch's Domain:** an area ability that strengthens the shadow army inside it (storm-like, dark-attribute effect). *Verify exact mechanics before coding a spec.*
- **Personality:** high-grade named shadows gain speech, personality, and initiative; low-grade ones are silent foot soldiers.
- **Power source:** the Shadow Monarch is one of the nine Monarchs; the power is tied to the ancient war and originally belongs to the Monarch of Shadows (Ashborn).

## Game adaptation (proposal only) — NOT pets
### 1. Extraction
- Kill a qualifying enemy → its corpse becomes extractable (quality based on enemy rank + a condition, e.g. dealt finishing blow or solo/small party).
- Hold `Arise` at the corpse. **Chance to succeed** based on enemy rank vs hunter rank; failed extraction can "weaken" the corpse. No paid chance boosts.
- Extracted shadows enter the **Shadow Storage**; a cap grows with rank/buildings/research.

### 2. Grades and growth
- Start at Normal; level up shadows through combat, training in a **Shadow Command Post**, and rare evolution materials from gates/research.
- Rename named shadows at Knight+ (or via a name scroll). Named shadows get one special ability.
- One **Grand Marshal** slot (endgame); a few Marshals; more Generals.

### 3. Storage and recovery
- Shadows are stored inside the hunter's shadow; deploy/recall from the shadow panel.
- Fallen shadows retreat to storage and need **mana + time** to reform (not permanently lost, so players do not lose hours of investment to one bad fight).
- A **Shadow Vault** building increases recovery speed and capacity for the settlement.

### 4. Command Doctrine — the civilization bridge
| Order | What the shadow does | Where it shines |
|---|---|---|
| **Guard** | Holds a point/building, attacks intruders | Settlement walls, gate wards, storage |
| **Patrol** | Loops a route, alerts on enemies | Roads, perimeter, resource nodes |
| **Haul** | Carries materials between storage and build site | Cuts the one-log walking grind |
| **Escort** | Follows a player or caravan | Trade runs, gather trips |
| **Formation** | Deploys as a squad with a commander (shield wall, firing line, flank) | Sieges, gate bosses, large wars |
| **Assault** | Attacks a marked target/building | Siege objectives |

### 5. Command UI
- Radial/command wheel: order a formation, mark a target, set stance (defend / aggressive / hold).
- On-screen small squad bar with grades, HP, and current order.
- Mobile: tap-and-drag order markers, large buttons.

### 6. Limits (so it stays fair and performant)
- Field cap scales with hunter rank + gear + Shadow Command Post tier (e.g. 3 at start → 12 mid → 30+ endgame; numbers to be tested).
- Each player's shadows count against a **server AI budget**; big battles use simplified formations beyond a threshold.
- Shadows cannot capture territory alone, cannot trade, and dissolve/sleep when the hunter leaves unsafe areas.
- Costs: mana upkeep if over cap; recovery items from alchemy.

### 7. Why it beats "pets"
- Pets follow and bite. **Shadows hold walls, haul wood, patrol roads, and execute formations.** A Shadow Monarch guild can defend a district with half the population online.
- Named shadow commanders become **guild celebrities**: players recruit a hunter because their Igris-equivalent holds the east wall.
