# BARROW

### *A Turn-Based Strategy Game in the Spirit of Heroes of Might & Magic*
The game is meant to be inspired by both Heroes of Might and Magic, but borrows mechanics from Might and Magic VII. Especially on the RPG and character-building front. The story is supposed to be partially generated for each campaign to add replayability and continuity, with campaigns keeping your garrisson and hero through all the campaign scenarios. Think of it like Heroes of Might and Magic, where you build your character up the way you would build your character in Might and Magic.

The game is intentionally made to be playable in a browser.

Most of the game aspects, mechanics, and graphics have been implemented in the absolute minimal way to allow for the story-building mechanics to be built out and tested. Only after those are validated will the rest of the mechanics be improved upon.

Questions and inquiries to be sent to barrow@var.technology 
---

## Table of Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Game Modes](#game-modes)
4. [The Adventure Map](#the-adventure-map)
5. [Heroes](#heroes)
6. [Hero Classes](#hero-classes)
7. [Skills](#skills)
8. [Spells & Magic](#spells--magic)
9. [Equipment & Items](#equipment--items)
10. [Towns & Buildings](#towns--buildings)
11. [Armies & Units](#armies--units)
12. [Combat](#combat)
13. [Resources & Economy](#resources--economy)
14. [Map Objects](#map-objects)
15. [Fog of War](#fog-of-war)
16. [AI Opponents](#ai-opponents)
17. [Keyboard Shortcuts](#keyboard-shortcuts)
18. [Technical Notes](#technical-notes)

---

## Introduction

Barrow is a browser-based, turn-based strategy game inspired by the Heroes of Might & Magic series (particularly MM6/7/8 for the skill system). You command heroes, raise armies, develop towns, and explore a procedurally generated fantasy world — all rendered in procedurally generated pixel art with procedural audio. No external asset files required.

The game is built with **Phaser 3** (game engine), **SvelteKit 2** (UI framework with Svelte 5 runes), and **TypeScript**, organized as a **pnpm monorepo**.

For a shareable visual overview, see [Current Mechanics and Campaign Architecture](docs/CURRENT_MECHANICS_AND_CAMPAIGN.md).

---

## Getting Started

### Prerequisites

- Node.js 18+
- pnpm

### Installation

```bash
pnpm install
```

### Running the Game

```bash
pnpm --filter client dev
```

Navigate to the URL shown in your terminal (typically `http://localhost:5173`).

### Generating Assets

All pixel art sprites are generated procedurally:

```bash
node scripts/generate-assets.mjs
```

This writes PNG files into `packages/client/static/assets/sprites/`.

---

## Game Modes

### Quick Play

A pre-built static scenario for immediate play. No fog of war, no map generation — jump straight into the action. Uses player IDs `"local"` / `"hero-1"`.

### New Game

Configure a custom game with the following options:

| Setting        | Options                               |
|----------------|---------------------------------------|
| Map Size       | Small (36x36), Medium (72x72), Large (108x108), XL (144x144) |
| Players        | 2–4                                   |
| Difficulty     | Easy, Normal, Hard                    |
| Terrain Style  | Temperate, Arid, Frozen, Volcanic     |
| Hero Class     | Knight, Cleric                        |
| Seed           | Random or manual                      |

The title-screen **Options** menu provides a browser-persisted adventure camera zoom from 100–200%, defaulting to 150%. This changes how much of the world is visible without scaling combat or the interface.

The map is procedurally generated using Perlin noise for terrain, with deterministic seeding for reproducibility.

On two-player maps, the seed assigns the human player to any of the four corners and places the opponent in the exact opposite corner. Starting towns are offset toward the map center, keeping the starting geometry symmetric while terrain, roads, and nearby resources remain fully validated.

---

## The Adventure Map

The world is a tile-based map viewed from above. Terrain types include:

| Terrain     | Movement Cost | Notes                          |
|-------------|:------------:|--------------------------------|
| Grass       | 1.25         | Standard open ground            |
| Road        | 1.0          | Fastest movement; auto-generated between towns |
| Forest      | 1.43         | Slower traversal; reducible via Exploration skill |
| Sand        | 1.25         | Desert terrain                  |
| Dirt        | 1.25         | Barren ground                   |
| Mountains   | —            | Impassable                      |
| Water       | —            | Impassable; animated tiles      |

**Roads** are automatically generated between towns using A* routing. They appear as narrow overlays on grass tiles.

**Movement** uses A* pathfinding with a binary heap priority queue and a 5000-node search cap. Click a tile to move your hero; the path preview shows the route and cost. Movement into hidden fog tiles is blocked.

---

## Heroes

Each player starts with one hero. Heroes are the player's presence on the adventure map — they move, explore, fight, collect items, and claim structures.

### Hero Stats

| Stat        | Effect                                        |
|-------------|-----------------------------------------------|
| Attack      | Increases army damage in combat                |
| Defense     | Reduces damage taken by army in combat         |
| Spell Power | Increases spell effect magnitude               |
| Knowledge   | Determines maximum mana (Knowledge × 10)      |

Heroes gain **experience** from combat victories. Upon leveling up, stats increase and **1 skill point** is awarded. The skill screen opens automatically on level-up.

The adventure HUD shows the active hero's remaining movement and mana as compact bars with exact current and maximum values.

### Hero Death & Respawn

If a hero's army is destroyed, the hero is removed from the map and respawns at a controlled town after a set number of turns.

---

## Hero Classes

### Knight — "Pure Fighter"

A martial hero specializing in direct combat. Starts with Melee, Armor, and Leadership at Basic rank, plus Earth Magic (Basic) for limited spell access.

**Starting Stats:** Attack 3, Defense 3, Spell Power 0, Knowledge 1

**Skill Access:**

| Skill         | Max Tier      |
|---------------|---------------|
| Melee         | Grandmaster   |
| Armor         | Grandmaster   |
| Leadership    | Grandmaster   |
| Exploration   | Master        |
| Salvage       | Master        |
| Ranged        | Expert        |
| Air Magic     | Expert        |
| Earth Magic   | Expert        |
| Economy       | Expert        |
| Fire Magic    | Basic         |
| Water Magic   | Basic         |
| Light Magic   | —             |
| Dark Magic    | —             |
| Alchemy       | —             |

### Cleric — "Holy Caster"

A spellcasting hero with access to the full range of magic schools. Starts with Light, Water, and Earth Magic at Basic rank.

**Starting Stats:** Attack 1, Defense 1, Spell Power 3, Knowledge 3

**Skill Access:**

| Skill         | Max Tier      |
|---------------|---------------|
| Water Magic   | Grandmaster   |
| Light Magic   | Grandmaster   |
| Earth Magic   | Master        |
| Economy       | Master        |
| Alchemy       | Master        |
| Melee         | Expert        |
| Armor         | Expert        |
| Leadership    | Expert        |
| Fire Magic    | Expert        |
| Air Magic     | Expert        |
| Dark Magic    | Expert        |
| Exploration   | Expert        |
| Salvage       | Expert        |
| Ranged        | Basic         |

---

## Skills

Skills use a four-tier proficiency system (inspired by Might & Magic 6/7/8):

| Tier         | Rank | Upgrade Cost |
|:-------------|:----:|:------------:|
| Basic        | 1    | 1 point      |
| Expert       | 2    | 1 point      |
| Master       | 3    | 2 points     |
| Grandmaster  | 4    | 3 points     |

Total cost from nothing to Grandmaster: **7 skill points**.

Each class has a maximum tier cap per skill. Some skills are unavailable entirely to certain classes.

### Combat Skills

**Melee** — Boosts melee unit performance.
| Tier | Effect |
|------|--------|
| Basic | Equip swords. +1 attack to melee units. |
| Expert | +2 attack. Melee units deal +10% damage. |
| Master | +3 attack. +20% damage. |
| Grandmaster | +4 attack. +30% damage. Double retaliation. |

**Ranged** — Boosts ranged unit performance.
| Tier | Effect |
|------|--------|
| Basic | Equip bows. +1 attack to ranged units. |
| Expert | +2 attack. No half-range penalty. |
| Master | +3 attack. +2 bonus shots. |
| Grandmaster | +4 attack. No melee penalty for ranged units. |

**Armor** — Boosts defensive capability.
| Tier | Effect |
|------|--------|
| Basic | Equip shields/helms. +1 defense to all units. |
| Expert | +2 defense. Can equip heavy armor. |
| Master | +3 defense. Units take 10% less damage. |
| Grandmaster | +4 defense. Defend grants +100% defense (instead of +50%). |

**Leadership** — Army-wide buffs.
| Tier | Effect |
|------|--------|
| Basic | +5% unit damage. +1 army slot (6 total). |
| Expert | +10% unit damage. Units gain +5% HP. |
| Master | +15% unit damage. Units gain +1 speed. |
| Grandmaster | +20% unit damage. +2 speed. Army never flees. |

### Magic Skills

Each magic school unlocks specific spells at certain tiers. See [Spells & Magic](#spells--magic).

**Fire Magic** — Offensive destruction.
**Air Magic** — Speed and lightning.
**Water Magic** — Healing, poison, and battlefield control.
**Earth Magic** — Buffs, debuffs, and resurrection.
**Light Magic** — Protection and holy healing.
**Dark Magic** — Curses and draining.

### Utility Skills

**Exploration** — Map traversal and scouting.
| Tier | Effect |
|------|--------|
| Basic | +1 sight radius, +2 movement points/turn. |
| Expert | +2 sight, +4 MPs. See guard army composition. |
| Master | +3 sight, +6 MPs. Forest movement cost -25%. |
| Grandmaster | +4 sight, +8 MPs. All terrain costs -25%. |

**Salvage** — Resource capture and treasure bonuses.
| Tier | Effect |
|------|--------|
| Basic | Take 10% of a defeated enemy hero owner's stockpile. Chests +10% gold. |
| Expert | Take 15% of the enemy stockpile. Chests +15% gold. |
| Master | Take 20% of the enemy stockpile. Chests +20% gold. |
| Grandmaster | Take 25% of the enemy stockpile. Chests +25% gold. |

**Economy** — Exact daily economic bonuses (the internal save-compatible skill ID remains `commerce`).
| Tier | Effect |
|------|--------|
| Basic | +1 Wood and +1 Ore every day. |
| Expert | Also +1 faction resource/day (Castle Gems, Tatalia Sulfur). |
| Master | Also +250 Gold/day. Building costs -5%. |
| Grandmaster | Gold bonus becomes +500/day. Recruitment costs -10%. |

**Alchemy** — Adventure-map potion use.
| Tier | Effect |
|------|--------|
| Basic | Mana Potion restores 10 Mana; Vitality grants every creature +1 max HP this day. |
| Expert | Restore 15 Mana or grant +2 max HP. |
| Master | Restore 20 Mana or grant +3 max HP. |
| Grandmaster | Restore 30 Mana or grant +4 max HP. |

---

## Spells & Magic

Spells are unlocked by learning magic skills to the required tier. Mana is determined by Knowledge × 10.

| Spell          | School | Tier Req. | Mana | Target          | Effect                      |
|----------------|--------|:---------:|:----:|-----------------|------------------------------|
| Magic Arrow    | Fire   | Basic     | 5    | Single enemy    | 10 + 5×SP damage             |
| Fireball       | Fire   | Expert    | 15   | All enemies     | 10 + 6×SP damage             |
| Haste          | Air    | Basic     | 6    | Single friendly | +3 speed for 3 rounds        |
| Lightning Bolt | Air    | Expert    | 10   | Single enemy    | 25 + 10×SP damage            |
| Heal           | Water/Light | Basic | 6   | Single friendly | Restores 20 + 5×SP HP        |
| Poison Spray   | Water  | Expert    | 8    | Single enemy    | 8 + 3×SP impact; 4 + 2×SP poison for 3 activations |
| Poison Cloud   | Water  | Master    | 14   | Any 3×3 area    | Neutral cloud for 3 rounds; 5 + 2×SP poison on occupants, paths, and crossing projectiles |
| Slow           | Earth  | Basic     | 6    | Single enemy    | -3 speed for 3 rounds        |
| Bless          | Earth  | Basic     | 5    | Single friendly | +2 attack for 3 rounds       |
| Resurrect      | Earth  | Expert    | 12   | Single friendly | Revives 30 + 10×SP HP of dead units |
| Protection     | Light  | Basic     | 5    | Single friendly | +2 defense for 3 rounds      |
| Curse          | Dark   | Basic     | 5    | Single enemy    | -2 attack for 3 rounds       |

*SP = Hero's Spell Power stat*

Some spells have multiple unlock paths (e.g., Heal can be learned via Water Magic OR Light Magic Basic).

---

## Equipment & Items

Heroes have three equipment slots and a backpack for unequipped items.

### Equipment Slots

| Slot      | Example Items              |
|-----------|----------------------------|
| Weapon    | Rusty Sword, Hunter's Bow, War Banner |
| Armor     | Wooden Shield, Iron Helm   |
| Accessory | Enchanted Ring, Ancient Crown |

### Item Catalog

| Item            | Rarity | Slot      | Bonuses       | Skill Required       |
|-----------------|--------|-----------|---------------|----------------------|
| Rusty Sword     | Common | Weapon    | +1 Attack     | Melee (Basic)        |
| Wooden Shield   | Common | Armor     | +1 Defense    | Armor (Basic)        |
| Healing Potion  | Common | Consumable| —             | —                    |
| Hunter's Bow    | Common | Weapon    | +1 Attack     | Ranged (Basic)       |
| Enchanted Ring  | Rare   | Accessory | +2 Spell Power| —                    |
| Iron Helm       | Rare   | Armor     | +2 Defense    | Armor (Basic)        |
| War Banner      | Rare   | Weapon    | +2 Attack     | Melee (Expert)       |
| Ancient Crown   | Epic   | Accessory | +3 Knowledge  | Light Magic (Expert) |

Items are found on the adventure map as pickups or in treasure chests. Some items require a minimum skill rank to equip.

---

## Towns & Buildings

Each player starts with one faction town. Towns produce income through their current hall tier, allow unit recruitment, and provide map visibility.

### Town Sight Radius

Owned towns reveal a 4-tile radius on the fog of war map permanently.

Buildings are constructed one per turn. Each has resource costs and may require prerequisite buildings.

The town screen renders these prerequisites as a connected building plan: economy and utility structures occupy the left branch, creature dwellings the right, and green connections identify requirements already satisfied. The layout is generated from faction building data so future branching upgrades appear in the same plan automatically.

### Economy Upgrades

Upgrade construction replaces the previous tier while continuing to satisfy its prerequisites. These upgrades are available to Castle and Tatalia towns.

| Building | Cost | Requires | Effect |
|---|---:|---|---|
| Village Hall | Starting building | — | +500 Gold/day |
| Town Hall | 2500g | Village Hall | +1000 Gold/day |
| City Hall | 5000g | Town Hall | +2000 Gold/day |
| Capitol | 10000g | City Hall | +4000 Gold/day; one per kingdom |
| Resource Silo | 5000g | Marketplace or Swamp Market | +250 Gold, +1 Wood, and +1 Ore/day |

If a kingdom captures a second Capitol, its existing Capitol remains and the newly captured one becomes a City Hall.

### Castle Buildings

| Building        | Cost                         | Requires        | Effect                    |
|-----------------|------------------------------|-----------------|---------------------------|
| Tavern          | 500g, 5 Wood                 | —               | Prerequisite for advanced buildings |
| Marketplace     | 500g, 5 Wood                 | Tavern          | +250 gold/day income      |
| Peasant Hut     | 300g                         | —               | Recruit Peasants          |
| Crossbow Tower  | 1000g, 5 Wood                | Peasant Hut     | Recruit Crossbowmen       |
| Barracks        | 1500g, 5 Ore                 | Peasant Hut     | Recruit Swordsmen         |
| Griffin Tower   | 2000g, 5 Wood, 5 Ore        | Barracks        | Recruit Griffins          |
| Jousting Field  | 2500g, 5 Ore, 5 Wood        | Barracks        | Recruit Cavaliers         |
| Cathedral       | 3000g, 5 Ore, 5 Crystal     | Tavern          | Recruit Priests           |
| Portal of Glory | 10000g, 10 Ore, 10 Gems, 10 Crystal | Cathedral + Jousting Field | Recruit Angels |

---

## Armies & Units

Heroes lead armies of up to 5 unit stacks (6 with Leadership Basic). Each stack is a group of identical units.

### Unit Roster

| Unit       | ATK | DEF | DMG     | HP  | SPD | Shots | Cost       | Weekly Growth |
|------------|:---:|:---:|:-------:|:---:|:---:|:-----:|------------|:-------------:|
| Peasant    | 1   | 1   | 1–1     | 1   | 3   | —     | 10g        | 14            |
| Archer     | 5   | 3   | 2–3     | 10  | 4   | 12    | 150g       | 6             |
| Swordsman  | 7   | 4   | 3–5     | 25  | 5   | —     | 300g       | 4             |
| Cavalry    | 10  | 6   | 5–9     | 40  | 7   | —     | 600g       | 2             |
| Monk       | 12  | 7   | 10–12   | 30  | 5   | 8     | 400g       | 2             |
| Angel      | 20  | 20  | 50–50   | 200 | 12  | —     | 3000g + 1 Gem | 1          |

### Neutral Monsters

Roaming guards block map locations. Difficulty scales with distance from player starts:

| Guard Type       | Unit      | Typical Count |
|------------------|-----------|:-------------:|
| Skeleton Patrol  | Skeleton  | ~10           |
| Troglodyte Den   | Troglodyte| ~8            |
| Zombie Horde     | Zombie    | ~6            |
| Bandit Camp      | Swordsman | ~4            |
| Cavalry Raiders  | Cavalry   | ~3            |
| Dark Monks       | Monk      | ~3            |

Counts are adjusted by difficulty setting (Easy ×0.7, Normal ×1.0, Hard ×1.5).

---

## Combat

Combat begins when a hero moves adjacent to a monster guard or enemy hero. The battle takes place on a separate tactical grid.

### Combat Flow

1. **Initiative** — Stacks are ordered by speed (highest first).
2. **Turns** — Each stack gets one action per round: Move, Attack, Shoot (ranged), Defend, Wait, or Cast Spell (hero only).
3. **Damage Formula** — Uses attacker's ATK vs. defender's DEF, modified by hero stats, skill bonuses, and active buffs.
4. **Retaliation** — Melee attacks provoke a single retaliation (once per round, unless doubled by Grandmaster Melee).
5. **Ranged** — Ranged units can shoot if they have remaining shots. Half damage at long range (negated by Expert Ranged). Melee penalty for ranged units in melee (negated by Grandmaster Ranged).
6. **Spells** — Heroes cast one spell per round from their spellbook, consuming mana.
7. **Victory** — Combat ends when one side is eliminated. The victor gains experience.

Hover an enemy stack to display its current movement range. When making a melee attack, hover the top, bottom, left, or right side of the target to preview and select a reachable attack direction. Upgraded spell targeting is resolved from the caster's actual skill ranks: Expert Light Protection affects all friendlies, Expert Dark Curse affects all enemies, and Master Water Heal also reaches wounded adjacent allies.

### Post-Combat

- **Experience** — Awarded based on defeated army strength. Contributes to hero level-up.
- **Battle Report** — Lists enemy and friendly casualties, tier-weighted power, survivors, XP, and any resources transferred by Salvage.
- **Salvage** — Defeating another player's hero transfers a rank-scaled percentage of their current resource stockpile; no creatures are resurrected.

---

## Resources & Economy

Seven resource types fuel your empire:

| Resource | Starting Amount | Primary Source       |
|----------|:--------------:|----------------------|
| Gold     | 2000           | Town halls, Gold Mines, markets |
| Wood     | 10             | Sawmills             |
| Ore      | 10             | Ore Pits             |
| Gems     | 2              | Gem Ponds            |
| Crystal  | 2              | Crystal Caverns      |
| Sulfur   | 2              | Sulfur Pits          |
| Mercury  | 2              | Mercury Lakes        |

**Income** is earned once per player turn:
- Each owned town's current hall produces 500/1000/2000/4000 Gold
- Marketplace or Swamp Market produces +250 Gold/day; its Resource Silo upgrade also produces +1 Wood and +1 Ore
- Owned mine production at its displayed integer rate
- Economy skill grants shown as exact additional daily resources

---

## Map Objects

### Resource Mines

Scattered across the map. Walk a hero onto a mine to claim it. Each mine produces its resource type every turn; Gold Mines produce 1000 Gold/day. Claimed mines provide fog of war sight (3-tile radius).

Each town is guaranteed a nearby Sawmill and Ore Pit within 5–10 tiles. Additional mines of all types are placed randomly.

**Mine Types:** Gold Mine, Sawmill, Ore Pit, Gem Pond, Crystal Cavern, Sulfur Pit, Mercury Lake

### Treasure Chests

One-time gold pickups. Gold amount boosted by the Salvage skill's chest gold multiplier.

### Item Pickups

Equipment and consumables scattered on the map. Walk over them to add to hero inventory.

### Monster Guards

Neutral army stacks blocking map locations. Must be defeated in combat to pass. Hover over guards to see their army composition and stats.

### Watchtowers

Tall structures found near castles. Claim a watchtower by walking your hero to it, and it will permanently reveal a large area (10-tile radius) on the fog of war — invaluable for early scouting.

---

## Fog of War

The map uses a **three-state visibility system**:

| State    | Appearance            | Effect                                |
|----------|-----------------------|---------------------------------------|
| Hidden   | Solid black           | Unexplored. Movement blocked. Objects invisible. |
| Explored | Semi-transparent      | Previously seen. Terrain visible but objects hidden. Towns remain visible. |
| Visible  | Fully clear           | Currently in sight range. All objects visible. |

### Sight Sources

| Source          | Radius |
|-----------------|:------:|
| Hero            | 5 tiles (+ Exploration bonus) |
| Town            | 4 tiles |
| Captured Mine   | 3 tiles |
| Watchtower      | 10 tiles |

Visibility is **recalculated each turn** based on current sight sources. Heroes also progressively reveal fog as they move along their path.

Scenario-critical NPCs, creatures, and quest items have a small marker above them. The marker follows the target's ordinary visibility state and does not reveal anything through fog of war.

Quick Play mode has fog of war disabled for simplicity.

---

## AI Opponents

Non-human players are controlled by an AI system that runs automatically during their turns.

### AI Behavior

- **Town Management** — Builds structures in priority order, recruits the strongest available units.
- **Hero Movement** — Evaluates targets by score: unclaimed mines (100), treasure chests (60 + gold bonus), items (50), and battles only when its army has a safe estimated advantage. A hero without a town prioritizes viable recaptures and avoids throwing away the kingdom's last chance before its final recovery day.
- **Combat** — Resolved instantly using headless combat simulation with the same AI targeting logic used in player combat.
- **Fog Awareness** — AI respects its own fog of war, only targeting objects it has explored.

During AI turns, player input is locked and an "AI Turn" overlay displays. AI heroes are rendered with a player-color tint.

---

## Keyboard Shortcuts

| Key | Action                          |
|-----|---------------------------------|
| W / A / S / D | Pan the adventure-map camera |
| E   | End Turn                        |
| C   | Open/Close Character Skill Screen |
| Shift+S | Open/Close Adventure Spell Book |
| J   | Open/Close Campaign Chronicle   |
| T   | Character Screen (legacy alias) |
| M   | Toggle Sound Effects            |
| N   | Toggle Background Music         |

WASD detaches the camera from the hero and pans smoothly around the current map; issuing a hero movement order resumes hero-following. Adventure camera zoom can be changed from the title-screen Options menu and persists in the browser. Hover or keyboard-focus the audio controls in the top-right HUD to adjust music and sound-effect volume independently. The `I`/`II` button cycles between the original procedural score and its softer mellow mix. Desert regions and combat select their own contextual scores automatically, while the title screen has a dedicated menu cue; volume, mute, and regular adventure-track choices persist in the browser.

---

## Technical Notes

### Project Structure

```
packages/
  client/     — SvelteKit frontend + Phaser game scenes
  server/     — Colyseus multiplayer server (WIP)
  shared/     — Types, constants, combat logic, map generation
scripts/
  generate-assets.mjs — Procedural pixel art generator
```

### Architecture Highlights

- **EventBus** — Phaser `EventEmitter` bridges game scenes and Svelte stores.
- **mutableStore** — Custom Svelte store wrapper that always creates new references on update, ensuring reactivity with Svelte 5's equality checks.
- **Procedural Audio** — Sound effects, musical cues, two mixes of a calm looping adventure score, and dedicated menu, desert, and combat scores are synthesized through the Web Audio API at runtime. Contextual tracks switch automatically, while mute, volume, and regular adventure-track choices persist independently; no audio files are downloaded.
- **Procedural Art** — All sprites generated via `pngjs` in a Node.js script. No external art assets.
- **Map Generation** — Perlin noise terrain, A* road routing, hash-based deterministic placement.
- **Pathfinding** — Binary heap A* with terrain cost weighting, 5000-node cap, debounced path preview.

### Game Versioning

The player-facing game version and release history live in `packages/shared/src/constants/releases.ts`. The title screen displays that canonical semantic version and exposes the in-game Release Notes archive. When GitHub releases are introduced, use the matching `vX.Y.Z` tag (for example, `v0.8.0`); internal workspace package versions remain independent.

### Turn System

Time flows in **Days**, grouped into **Weeks** (7 days) and **Months** (4 weeks). Unit recruitment pools refresh weekly. The HUD displays the current day, week, and month.

---

*Barrow is under active development. Features are subject to change.*
