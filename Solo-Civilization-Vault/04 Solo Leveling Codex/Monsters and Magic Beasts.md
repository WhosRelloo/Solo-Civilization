---
type: codex
updated: 2026-12-24
tags: [codex, solo-leveling, monsters]
---

# 🐺 MONSTERS AND MAGIC BEASTS

> [!info] Canon reference + our ecosystem plan
> Canon gives us types and behavior flavor. The full spawn, territory, and drop table is ours to design and test.

## Canon flavors
- **Magic beasts** are the monsters born in gates/dungeons. They come in species, ranks, and intelligence levels.
- Common archetypes seen in the story:
  - **Goblins / orcs / ogres** — tribal, pack hunters with shamans and chiefs.
  - **Wolves / hounds / bears** — fast or tanky beasts; alpha packs.
  - **Spiders / insects / ants** — swarms, acid, burrowing; the ant colony is a nightmarish hive with a king.
  - **Slimes / plants** — hazards and crowd control.
  - **Skeletons / undead / cursed knights** — dungeons and ruins.
  - **Demons / hellhounds / demon nobles** — high-rank dungeon elites with intelligence and speech.
  - **Ice / frost creatures** — habitat hazards.
  - **Dragons / wyverns** — bosses, mounts, or Monarch servants at high ranks.
- **Bosses** are named, larger, and mechanically distinct. Some can speak and think.
- Some beasts are intelligent enough to organize, which is why dungeon breaks are so dangerous.

## Our monster ecosystem (draft)
### 1. Overworld monsters (the world is dangerous outside gates)
| Habitat | Monsters | Threat | Role in civilization |
|---|---|---|---|
| Greenfields / roads | Small beasts, goblin scouts, stray hounds | Low | Early XP; threat to lone gatherers |
| Forest / hills | Wolf packs, stone golems, wild boars | Medium | Drops hide, wood, ore materials |
| Ruined districts | Cursed knights, wraiths, swarm beasts | Medium–High | Rare salvage, contracts |
| Swamp / coast | Slimes, tide beasts, naga | Medium–High | Alchemy/fishing materials |
| Mountains / snow | Ice bears, frost beasts, wyverns | High | Rare crystals |
| Gate zones | Exclusively gate-spawned elites and bosses | High | Gate-specific materials |

### 2. Behavior rules (avoid dumb NPCs)
- **Territories:** each species has a home region and a leash. They hunt, return, and defend nests.
- **Pack behavior:** alpha + followers; calling for help; flanking.
- **Threat tiers:** passive → skittish → aggressive → elite → boss.
- **Night / season shifts:** some beasts hunt at night; winter pushes predators toward settlements (living world pressure).
- **Bodies:** monsters are built as simple rigs with 3–4 readable attacks; no giant physics models in mass battles.

### 3. Bosses and elites
- Boss = 1 signature mechanic + 1 punish window + 1 phase change.
- World bosses = server-wide, timed, contested; drop materials for guild research and top gear.
- Named elites = recallable mini-bosses with fixed spawn areas; killing one gives a title/contract reward.

### 4. Drops (feed the civilization economy)
- **Cores / essence stones** → enchanting, gear, gate research.
- **Mana crystals** → magic buildings, potions, wards.
- **Monster materials** (hide, bones, fangs, ore glands) → crafting, alchemy, settlement research.
- **Trophy / proof** → contract turn-in at the Hunter Association board.

### 5. Design rules
- No invisible stat sticks: every enemy family has a clear silhouette and a counter-verb (dodge, block, parry, range).
- Never let random wilderness mobs one-shot new players in the first zone.
- Monster AI runs on a budget: activation radius, update ticks, and pooling. Big battles use server-side simplified agents.
