# BARROW

### *A Turn-Based Strategy Game in the Spirit of Heroes of Might & Magic*
The game is inspired by Heroes of Might and Magic while borrowing the four-rank skill and character-building language of Might and Magic VII. Its deterministic campaign system carries a hero, army, skills, equipment, choices, relationships, and Chronicle across generated scenarios.

The game is intentionally made to be playable in a browser.

The current focus is a reliable single-player vertical slice. Multiplayer code remains scaffold-only and is not a design target.

Questions and inquiries to be sent to barrow@var.technology
---

## Table of Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Game Modes](#game-modes)
4. [Civilizations](#civilizations)
5. [Campaigns](#campaigns)
6. [The Adventure Map](#the-adventure-map)
7. [Heroes](#heroes)
8. [Hero Classes](#hero-classes)
9. [Skills](#skills)
10. [Spells & Magic](#spells--magic)
11. [Equipment & Items](#equipment--items)
12. [Towns & Buildings](#towns--buildings)
13. [Armies & Units](#armies--units)
14. [Combat](#combat)
15. [Resources & Economy](#resources--economy)
16. [Map Objects](#map-objects)
17. [Fog of War](#fog-of-war)
18. [AI Opponents](#ai-opponents)
19. [Keyboard Shortcuts](#keyboard-shortcuts)
20. [Technical Notes](#technical-notes)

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
pnpm assets:generate
```

This writes PNG files into `packages/client/static/assets/` and validates them
against the formal visual manifest. Use `pnpm assets:validate` when the art does
not need regeneration.

---

## New Game

Configure a custom game with the following options:

| Setting        | Options                               |
|----------------|---------------------------------------|
| Map Size       | Small (36x36), Medium (72x72), Large (108x108), XL (144x144) |
| Players        | 2–4                                   |
| Difficulty     | Easy, Normal, Hard                    |
| Terrain Style  | Temperate, Arid, Frozen, Volcanic     |
| Civilization   | Castle, Tatalia, Deyja                |
| Hero Class     | Two faction-bound classes per civilization |
| Seed           | Random or manual                      |
| Narrative Lab  | Optional validator-gated prose experiment for Story Campaigns |

The title-screen **Options** menu provides a browser-persisted adventure camera zoom from 100–200%, defaulting to 150%. This changes how much of the world is visible without scaling combat or the interface.

The title-screen **Visual QA** lab launches fixed generated worlds spanning all
climates and sizes plus Tatalia and Deyja homeland probes. They provide stable
seeds for screenshots and visual comparison; F5 shows the live production
budget. See [Visual Production Foundation](docs/VISUAL_PRODUCTION.md).

The map is procedurally generated using Perlin noise for terrain, with deterministic seeding for reproducibility. Two bounded connected growth passes bring temperate mountain coverage to roughly 9–11%, preferentially replacing nearby rocky ground and some forest while preserving roads, water, and start/town clear zones; Arid remains lower while Frozen and Volcanic terrain climb substantially higher. Generated mountain cells retain their 32x32 collision grid while connected ranges receive continuous height fields, a clearance-weighted medial ridge spine, subsidiary lobe branches, spine-aligned summits, offset lower shoulders, weathered drainage scars, shared valleys, quantized northwest slope lighting, and overlapping projected relief. Every complete component is projected into one continuous atlas before its final pixels are divided into depth-sorted bands, removing the former reset at each logical row without sacrificing hero occlusion. Tall peaks can reach one and a half rows north, while their visual base borrows the nearest surrounding land texture instead of exposing uniform mountain scree. Exposed southern fronts decay through smoothed, end-tapered talus aprons into restrained contact shadow, and low rounded foothills can overhang a logical side edge by roughly one quarter tile without changing collision. The previous oversized ridge composition remains available through the developer comparison toggle; the staged follow-up plan is documented in [Map Visual Upgrade Roadmap](docs/MAP_VISUAL_ROADMAP.md).

On two-player maps, the seed assigns the human player to any of the four corners and places the opponent in the exact opposite corner. Starting towns are offset toward the map center, keeping the starting geometry symmetric while terrain, roads, and nearby resources remain fully validated. Every player receives a deterministic homeland around that start: Castle grows from neutral Grass, Tatalia from wet Swamp, and Deyja from ashen Deadland. An irregular mountain envelope covers much of its boundary without sealing it; the inter-town road crosses a primary gate while a separate unpaved exit remains walkable. Each town meets that network through a fixed two-cell stem directly south of its gate rather than a separate road ending at the nearby hero start. The selected global terrain style still supplies the world outside these faction regions.

## Civilizations

| Civilization | Identity | Heroes | Faction resource |
|---|---|---|---|
| Castle | Disciplined troops, priests, cavalry, and celestial forces | Roland the Knight; Sorsha the Cleric | Gems |
| Tatalia | Swamp clans, beasts, venom, and resilient monsters | Bron the Beastmaster; Styg the Witch | Sulfur |
| Deyja | Undead hosts, dark scholarship, and battlefield Necromancy | Tamika the Fallen Knight; Sandro the Necromancer | Mercury |

AI civilizations are selected deterministically from the same playable roster unless a setup explicitly fixes them. Each generated opponent also receives a seeded, saved temperament—Conqueror, Steward, Pathfinder, or Marauder—with the first three AI slots kept distinct.

## Campaigns

Campaigns are generated from a seed and saved in the browser. Each scenario receives a validated map, named target town, objective set, dialogue, outcomes, and a durable story packet. The mechanical plan is authoritative; prose realization cannot invent rewards or change objectives.

Campaign and non-story Skirmish games keep independent browser autosaves at stable human-turn checkpoints. The main menu shows both slots when they exist and puts the most recently played first. A Skirmish resume restores its exact generated map, fog, day, heroes, armies, resources, towns, objects, opponents, and AI memory. Reloading `/game` resumes the newest valid slot or returns to the menu; it never falls back to the bundled development map.

The hero carries level, stats, skills, promotion, equipment, backpack, mana, spellbook, and surviving army into the next map. Campaign facts, faction relationships, characters, threats, unresolved threads, decisions, and Chronicle entries persist separately from scenario-local map state. After a bounded act, the player can score the campaign or extend the Chronicle with another deterministic three-chapter arc.

Later chapters begin with progressively developed towns and scale encounters against both chapter pressure and the army carried forward. Completion produces a scored Hall of Fame entry stored locally in the browser.

The optional **Narrative Lab** opens at the start of an enabled campaign and remains available from the quill button or `L`. It can freeze a future three-chapter act from the Chronicle's current bounded state, export a provider-neutral JSON request, import an LLM or local-model response, validate every packet binding and outcome branch, and compare the candidate with Chronicle Weaver before acceptance. Valid prose is saved with the campaign; invalid output never replaces the deterministic fallback. Preparing an act is explicit because it also commits those three future chapters at the moment they are generated.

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
| Swamp       | 1.25 / 1.75  | Normal for Tatalia; hostile to outsiders |
| Deadland    | 1.25 / 1.60  | Normal for Deyja; hostile to outsiders |
| Mountains   | —            | Impassable                      |
| Water       | —            | Impassable; animated tiles      |

**Roads** are automatically generated between towns using A* routing. Every town has a straight two-cell southern gate approach, and the inter-town route joins its outer end rather than creating a dead-end branch at the hero's spawn. Roads pass through each civilization's primary homeland gate and appear as narrow overlays over the nearest local visual substrate rather than a forced Grass strip. Grass, Dirt, Deadland, Swamp, Sand, Snow, and the borrowed floor beneath Forest each supply a subdued shoulder, compact travel surface, wheel-rut, and aggregate palette. Bridges, mountain passes, and lava causeways retain their explicit crossing surfaces.

**Terrain transitions** soften generated-map boundaries among Grass, Dirt, Deadland, Swamp, Sand, and Snow. Generated Dirt must form a four-connected field of at least eight cells with a 2×2 core; smaller flecks and thin strips borrow their strongest neighbouring ordinary land. Castle and Deyja secondary Dirt is selected through a coherent multi-scale field rather than independent tile rolls. At a surviving Dirt boundary, the neighbouring substrate contributes a wider irregular fringe inside the edge Dirt cell, visually rounding and insetting the exposed-soil field while the complete tile remains authoritative Dirt for gameplay. Other ordinary families retain stable single-owner cardinal and diagonal masks, including mixed three-way junctions. Water boundaries use a stronger two-sided treatment: a shallow blue-green shelf and broken foam lie inside Water while a damp bank enters adjacent ordinary land. Lava likewise receives dark cooled crust and glowing fissures paired with a scorched land margin. Roads are explicit holes in these masks, keeping bridge and lava-causeway openings clean; Mountains retain ownership of their projected land face. These overlays never rewrite authoritative terrain, movement cost, fog, saves, AI, or generation seed. `F3` draws each edge and corner in its terrain-family colour.

**Forests** retain their walkable 1.43-cost gameplay cells, but generated maps render them as connected canopy belts rather than repeated tile-sized shrubs. Deterministic 2×2 and 3×3 pine/deciduous groups provide interiors, clearings, edges, and end caps over a visual floor borrowed from the surrounding land. Four native 48×64 three-quarter silhouettes—dark pine, green broadleaf, blue spruce, and amber birch—show trunks, root contact, layered upper planes, darker southern crown mass, and restrained south-east shadows. Broadleaf crowns use large overlapping highlight lobes instead of granular texture, while conifer shelves use a few coherent value planes. Heavy contour is reserved for lower and eastern foliage; lighter upper and western edges let packed trees merge into one canopy. During forest-atlas composition, each foreground crown casts two cool translucent bands onto already-painted rear foliage only, creating overlap depth without marking empty ground or adding per-frame work. The trees stay coherent with each connected grove while varying in scale, mirroring, spacing, and understory density. Smaller trees around the mask inherit the nearest grove family, and sawmill dressing uses the same vocabulary. Each oversized image remains attached to one logical 32×32 cell through its bottom-centre foot anchor; its crown is free to overdraw northern cells. The canopy is depth-sorted and fog-aware: a hero can pass behind its northern mass and emerge in front of its southern edge. This is presentation-only; Forest movement, Exploration, AI, collision, saves, and seeds continue to use the original terrain grid.

**Landmark clearings** keep structures legible inside those belts. A mine retains its two-tile gameplay footprint but reserves a larger presentation area and the route to its linked guard, removing ordinary canopy trees and ground scatter without rewriting Forest terrain. Sawmills then receive a controlled grove behind and beside the building. Ore and unattached special-resource mines use low open workings; eligible Gold and secondary-resource mines may instead become an adit cut into a substantial existing southern mountain face. No isolated mountain is generated merely to decorate a mine. An adit's artwork is centred on its two actual supporting rock cells and inset into their face, independently of its unchanged interaction footprint and world-depth baseline. Its footprint and both supporting rock cells expose one stable mine tooltip. A low timber frame and loaded cart establish the working, while saturated animated Gold glints and washed, fuming Sulfur deposits keep those resources distinct without hover. Linked adit guards remain flush with the portal. Open-working guards render two-thirds of a tile south when that projected row is usable land; beside Water, Lava, Mountains, or the map edge they stay completely on the entrance ledge. Their authoritative entrance cell never changes.

**Town groundings** place every settlement on a compact terrain-aware plateau rather than dropping its facade directly onto a square tile boundary. The softly chamfered hilltop tiles the actual nearby Grass, Dirt, Deadland, Swamp, Sand, or Snow artwork—including the ordinary floor beneath Forest—above a low shaded retaining face, and a short straight gate path meets the fixed southern road stem. Castle-on-Grass is the first versioned reference grammar. Its No Fortifications state is a fenced settlement of half-timbered houses, market awning, and mixed autumn trees; Fort is a compact square keep and palisade; Citadel and Castle grow into broader late-medieval complexes of square crenellated towers, narrow pinnacles, recessed gates, and directional masonry. The four complete 128×96 models are selected directly from the real military building tier rather than scaling one facade or attaching separate side defenses. Every model stays anchored to the unchanged 3×2 interaction footprint. Tatalia uses wet hollows, reeds, and leaves, and Deyja uses cracked ash, textured funerary stones, and dead thorn growth. Every composition reserves nearby canopy and tall-decoration space, follows explored fog and world depth, and never changes terrain, ownership, saves, or movement.

**Ground dressing** uses sparse deterministic accents rather than repeating the same bright flower cluster. Mixed grass contains no purple flecks and uses a quieter meadow palette. Seven separate flower-bed frames provide muted meadow growth, lavender and white-lavender stands, mauve lavender, roses, pale yarrow, and bluebells; individual heads are smaller and more numerous, and fewer open-grass cells receive a complete bed.

Projected mountain relief, forest canopies, transition trees, towns, objects, heroes, and the legacy ridge renderer share a foot-baseline render order. Moving north can place a hero behind a mountain face, canopy, or facade and moving south brings them in front without changing the logical movement grid. New interior mountain formations require at least eight connected cells and one 2×2 core; rejected cells first become walkable rocky Dirt, after which undersized Dirt remnants settle back into their surrounding ordinary land. Surviving mountains are classified as slender ridges, compact clusters, or massifs. Each eligible component receives a deterministic medial primary ridge, while large massifs can grow subsidiary branches from remote lobes; massif summits and their saddles follow that spine rather than independent local noise. Ranges also receive alternating lower shoulders, warped erosion channels, neighbour-aware rounded contours, shallow lateral foothill planes, and northwest-lit side planes. The southern boundary is assembled into coherent smoothed talus runs with tapered ends, bounded height, and translucent contact pixels instead of unrelated column skirts. A component-wide atlas resolves the complete projected surface first, then assigns each visible pixel to one logical baseline band; separated spans are cropped only afterward. Mountain ground pixels deterministically inherit their nearest ordinary land type for presentation, excluding water and roads; the gameplay terrain is never rewritten. The five-by-five visual opening around a mountain pass remains larger than the maximum projection. `F3` toggles a developer visualization of forest group masks, atlas-band bounds, footprints, foot anchors, formation classes, cyan primary spines, violet branches, summit anchors, and exact render depths; `F4` compares the continuous and legacy mountain renderers.

**Movement** uses terrain-weighted pathfinding. Every hero begins with 20 movement points; Exploration adds 2 per rank permanently, while a Stables or Bog Guides visit immediately adds its stronger non-stacking weekly bonus and supplies that larger cap on each remaining day of the calendar week. Human path previews and committed movement use binary-heap A* with a 5000-node search cap. Each AI hero instead builds one bounded weighted shortest-path field and reuses it for every strategic candidate, avoiding a separate search for every chest, mine, guard, town, and hero. Both paths use the same hero-aware movement-cost resolver, including faction affinity and Exploration. Grass and Dirt are neutral to every civilization, preserving Castle's Stables as its distinct movement advantage. Click a tile to move your hero; the path preview shows the route and cost. Movement into hidden fog tiles is blocked.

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

The adventure HUD shows the active hero's remaining movement and Mana as compact bars with exact current and maximum values. Its tooltip explains the movement cap's base, Exploration, and current weekly-town components. Each effective Knowledge point, including equipment, supplies 10 maximum Mana; dawn regenerates 10 rather than refilling the pool. Equipping Knowledge increases capacity without restoring spent Mana, and removing it clamps the current pool to the reduced cap. Attack and Defense equipment changes the army's real combat damage dealt and received, while Spell Power changes spell magnitude.

### Hero Death & Respawn

If a hero's army is destroyed, the hero is removed from the map and respawns at a controlled town after a set number of turns.

---

## Hero Classes

Classes are faction-bound. The setup menu only offers legal pairings.

| Faction | Class | Starting stats (A/D/SP/K) | Starting skills | Promotion |
|---|---|---:|---|---|
| Castle | Knight | 3 / 3 / 0 / 1 | Melee, Armor, Leadership, Water Magic | Champion |
| Castle | Cleric | 1 / 1 / 3 / 3 | Light, Water, Earth Magic | Luminary |
| Tatalia | Beastmaster | 2 / 4 / 0 / 1 | Melee, Armor, Exploration | Wild Warden |
| Tatalia | Witch | 1 / 1 / 2 / 3 | Water Magic, Earth Magic, Alchemy | Hexweaver |
| Deyja | Fallen Knight | 3 / 3 / 0 / 1 | Melee, Armor, Leadership, Necromancy | Apostate Knight |
| Deyja | Necromancer | 1 / 1 / 3 / 3 | Necromancy, Dark Magic, Earth Magic | Lich |

Promotions are earned through campaign objectives rather than selected at setup. They grant permanent stats, skill points, and class-specific cap increases. The Lich currently uses the promotion framework; a bespoke phylactery assembly arc remains planned content.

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
**Light Magic** — Protection, restoration, cleansing, control, and holy destruction of undead.
**Dark Magic** — Curses, anti-life damage, permanent undead restoration, suppression, and life draining.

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
| Expert | Also +1 faction resource/day (Castle Gems, Tatalia Sulfur, Deyja Mercury). |
| Master | Also +250 Gold/day. Building costs -5%. |
| Grandmaster | Gold bonus becomes +500/day. Recruitment costs -10%. |

**Alchemy** — Adventure-map potion use.
| Tier | Effect |
|------|--------|
| Basic | Mana Potion restores 10 Mana; Vitality grants every creature +1 max HP this day. |
| Expert | Restore 15 Mana or grant +2 max HP. |
| Master | Restore 20 Mana or grant +3 max HP. |
| Grandmaster | Restore 30 Mana or grant +4 max HP. |

**Necromancy** — Deyja-only post-battle raising.

| Tier | Defeated enemy creatures raised as Skeletons |
|---|---:|
| Basic | 2.5% |
| Expert | 5% |
| Master | 7.5% |
| Grandmaster | 10% |

Raised Skeletons join an existing Skeleton stack or the first empty army slot and are itemized in the battle report. Necromancy Amplifiers add up to another 5 percentage points kingdom-wide.

---

## Spells & Magic

Spells are unlocked by learning magic skills to the required tier. Mana is determined by Knowledge × 10. A shared mastery curve applies to every school's numerical spell effects: Basic 100%, Expert 115%, Master 130%, and Grandmaster 150%. Grandmaster school mastery also reduces that school's listed base Mana costs by 25% (rounded up), except explicitly fixed-cost magic such as Lloyd's Beacon. Target and duration upgrades are declared on each spell rather than implemented as isolated UI exceptions.

| Spell          | School | Tier Req. | Mana | Target          | Effect                      |
|----------------|--------|:---------:|:----:|-----------------|------------------------------|
| Magic Arrow    | Fire   | Basic     | 5    | Single enemy    | 10 + 5×SP damage             |
| Fireball       | Fire   | Expert    | 15   | All enemies     | 10 + 6×SP damage             |
| Haste          | Air    | Basic     | 6    | Single friendly | +3 speed for 3 rounds        |
| Lightning Bolt | Air    | Expert    | 10   | Single enemy    | 25 + 10×SP damage            |
| Heal           | Water/Light | Basic | 6   | Single friendly | Restores 20 + 5×SP HP        |
| Poison Spray   | Water  | Basic     | 8    | Single enemy    | 8 + 3×SP impact; 4 + 2×SP poison for 3 activations |
| Poison Cloud   | Water  | Expert    | 14   | Any 3×3 area    | Neutral cloud for 3 rounds; 5 + 2×SP poison on occupants, paths, and crossing projectiles |
| Cure           | Water  | Expert    | 10   | Single friendly | Restores 24 + 6×SP HP and removes every adverse spell effect |
| Ice Blast      | Water  | Master    | 14   | Single enemy    | 20 + 8×SP damage and reduced Speed for 2 rounds |
| Awaken         | Water  | Master    | 18   | Adventure hero  | Once/week: restores 50% maximum movement up to the normal cap |
| Lloyd's Beacon | Water  | Grandmaster | 30 | Adventure hero  | Set/replace one scenario-local beacon or recall to it without consuming it |
| Slow           | Earth  | Basic     | 6    | Single enemy    | -3 speed for 3 rounds        |
| Bless          | Earth  | Basic     | 5    | Single friendly | +1 damage per creature for 3 rounds |
| Resurrect      | Earth  | Expert    | 12   | Single friendly | Revives 30 + 10×SP HP; temporary below Grandmaster |
| Protection     | Light  | Basic     | 5    | Single friendly | +2 defense for 3 rounds; reaches all allies at Expert |
| Destroy Undead | Light  | Basic     | 9    | Undead enemy    | 35 + 12×SP damage; cannot target living creatures |
| Day of the Gods | Light | Expert    | 10   | Single friendly | Raises Attack and Defense for 3 rounds |
| Dispel         | Light  | Expert    | 9    | Any stack       | Removes all spell effects; Master+ removes only adverse effects |
| Paralysis      | Light  | Master    | 16   | Single enemy    | Skips 1 activation (2 at GM); damage wakes the target |
| Prayer         | Light  | Master    | 15   | Single friendly | Raises Attack, Defense, and Speed; reaches all allies at GM |
| Divine Intervention | Light | Grandmaster | 30 | All friendlies | Once/week: full heal without resurrection, full Mana, refresh blessings, cleanse adverse effects |
| Curse          | Dark   | Basic     | 5    | Single enemy    | -1 damage for 3 rounds; reaches all enemies at Expert |
| Destroy Life   | Dark   | Basic     | 7    | Living enemy    | 18 + 7×SP damage; cannot target undead |
| Death Wave     | Dark   | Expert    | 14   | All living stacks | 10 + 4×SP damage to friend and foe; undead are immune |
| Reanimate Dead | Dark   | Expert    | 14   | Friendly undead | Permanently restores 30 + 10×SP HP of fallen undead |
| Dark Grasp     | Dark   | Master    | 18   | Single enemy    | One active target: lower Defense/Speed and prevent shooting/active-stack casting |
| Soul Drinker   | Dark   | Grandmaster | 28 | All enemies    | 20 + 8×SP damage each; half actual damage heals wounded allies |

*SP = Hero's Spell Power stat*

Some spells have multiple unlock paths (e.g., Heal can be learned via Water Magic OR Light Magic Basic). The adventure Spellbook provides separate Set/Replace and Recall actions for Lloyd's Beacon; both cost exactly 30 Mana, the marker survives saves within its scenario, and it does not cross campaign maps. Ordinary Resurrection is temporary below Grandmaster Earth Magic; Reanimate Dead is permanently retained after battle. Deyja's seven faction creatures carry an explicit Undead trait used by conditional magic.

---

## Equipment & Items

Heroes have weapon, shield, head, chest, legs, cape, necklace, and two ring slots plus a backpack for unequipped items.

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
| Ancient Crown   | Epic   | Accessory | +3 Knowledge  | Any Magic (Expert)   |

Items are found on the adventure map as pickups or in treasure chests. Some items require a minimum skill rank to equip. The Ancient Crown accepts Expert Fire, Air, Water, Earth, Light, or Dark Magic rather than privileging one school.

---

## Towns & Buildings

Each player starts with one faction town. In a newly generated non-story game, every player-owned starting town begins with a Village Hall and Fort; any neutral settlement remains unfortified. Civic halls and military fortifications are independent upgrade axes: halls govern income and settlement ambience, while fortifications govern whether creatures can grow and how many arrive each week.

### Town Sight Radius

Owned towns reveal a 4-tile radius on the fog of war map permanently.

Buildings are constructed one per turn. Each has resource costs and may require prerequisite buildings.

The wide town screen renders these prerequisites as a connected building plan: economy and utility structures occupy the left branch, creature dwellings the right, and green connections identify requirements already satisfied. Linear upgrade families occupy one stable card rather than one card per tier. That card's fixed position is anchored to the foundation building's prerequisites, so constructing or upgrading elsewhere never rearranges the plan. Each branch expands to fit its widest rank before the neighbouring branch is positioned, preventing cards and Build actions from overlapping. A built card shows its current tier and an **Upgrade** action for the next; selecting that action opens a confirmation with its effect, requirements, and discounted cost. Repeated Fort-to-dwelling lines are hidden for readability, but the requirement remains visible on the dwelling and fully enforced. The layout is generated from faction building data, so future linear dwelling upgrades collapse into the same presentation automatically.

### Civic Halls

Upgrade construction replaces the previous tier while continuing to satisfy its prerequisites. Every civilization uses this civic chain.

| Building | Cost | Requires | Effect |
|---|---:|---|---|
| Village Hall | Starting building | — | +500 Gold/day |
| Town Hall | 2500g | Village Hall | +1000 Gold/day |
| City Hall | 5000g | Town Hall | +2000 Gold/day |
| Capitol | 10000g | City Hall + Castle fortification | +4000 Gold/day; one per kingdom |
| Resource Silo | 5000g | Faction market | Retains +250 Gold and adds faction resources |

Castle and Tatalia Silos produce +1 Wood and +1 Ore per day; Deyja's produces +1 Mercury. If a kingdom captures a second Capitol, its existing Capitol remains and the newly captured one becomes a City Hall.

### Military Fortifications

| Tier | Cost | Effect |
|---|---:|---|
| None | — | No military creature growth; civic and utility buildings still work |
| Fort | 2500g, 5 Wood, 5 Ore | Enables dwellings and Fort-tier growth |
| Citadel | 5000g, 10 Ore | Replaces Fort; increases weekly growth |
| Castle | 10000g, 10 Wood, 10 Ore | Replaces Citadel; maximum weekly growth; required for Capitol |

The adventure-map town silhouette follows this military tier. The current established town sprite is the Citadel; undefended settlements and Forts are smaller, while a Castle adds an outer curtain wall and towers. Deyja mist, Tatalia vines, and Castle civic activity remain driven by the separate hall tier.

Fortifications now also determine an actual siege battlefield. A Fort supplies a one-hit wall and gate; defenders can open that gate from within and flying units cross any intact section. A Citadel's sections take two catapult hits and its fixed emplacement fires once per round for 75 damage—the average output of 30 Crossbowmen. A Castle retains the two-hit wall, adds a full perimeter and three such towers, then places a one-cell faction obstacle outside it: Castle's water halts movement, Tatalia's bog halts and Slows for three rounds, and Deyja's bone field halts and Curses. Every besieger receives one indestructible automatic catapult that fires once at the start of each round, opening the gate first and then the nearest intact wall section. Towers and catapults never scale with either army.

On the adventure map, that military silhouette stands on a deterministic local foundation derived from the surrounding terrain. Its approach and faction dressing are presentation-only and stay independent of both the civic and fortification upgrade axes.

### Faction Plans

| Faction | Dwelling chain (tier 1 → 7) | Special buildings |
|---|---|---|
| Castle | Peasant Hut, Crossbow Tower, Barracks, Griffin Tower, Cathedral, Jousting Field, Portal of Glory | Stables: a visiting hero gains +4 base movement for the current week |
| Tatalia | Gnoll Hut, Lizard Den, Serpent Pit, Basilisk Lair, Troll Bridge, Wyvern Nest, Hydra Pond | Bog Guides: +2 weekly movement on visit; Venom Distillery: visiting Gnoll and Lizardman stacks poison wounded enemies |
| Deyja | Excavation, Graveyard, Haunted Barrow, Mansion, Ossuary Spire, Hall of Darkness, Portal of Perdition | Skeleton Pile: +10 local Skeleton growth; Necromancy Amplifier: +2.5 percentage points kingdom-wide, maximum two |

Stables and Bog Guides do not stack; the stronger active weekly bonus wins. Bog Guides are deliberately smaller than Stables, while all Tatalian heroes naturally cross Swamp at normal cost. Weapon venom deals delayed damage on the target's next activations and works in both interactive and instant combat.

---

## Armies & Units

Heroes lead armies of up to 5 unit stacks (6 with Leadership Basic). Each stack is a group of identical units.

Town recruitment defaults to the maximum currently affordable company but accepts any exact quantity through step, typed-number, or Max controls; the projected total cost is shown before purchase. Recruits always enter the town garrison, and a full garrison cannot consume resources unless it already contains a matching stack. A visiting hero exchanges stacks through the paired army columns. Ordinary clicks move, merge, or swap the whole stack; holding **Shift** while selecting either the source or destination opens an exact split control. Partial transfers require an empty or matching destination and always leave at least one creature in the source stack. This permits splitting the hero's final stack without violating the rule that a hero cannot leave town with no army.

### Unit Rosters and Growth

Growth is shown as Fort / Citadel / Castle. Exact combat stats and recruit costs are available in the in-game Bestiary.

| Faction | Tier | Unit | Trait | Weekly growth |
|---|:---:|---|---|---:|
| Castle | 1 | Peasant | Melee, plentiful | 18 / 27 / 36 |
| Castle | 2 | Crossbowman | Ranged | 8 / 12 / 16 |
| Castle | 3 | Swordsman | Melee | 6 / 8 / 11 |
| Castle | 4 | Griffin | Flying melee | 5 / 7 / 10 |
| Castle | 5 | Priest | Ranged | 3 / 4 / 6 |
| Castle | 6 | Cavalier | Mounted melee | 3 / 4 / 6 |
| Castle | 7 | Angel | Flying melee | 1 / 2 / 3 |
| Tatalia | 1 | Gnoll | Melee; venom-compatible | 13 / 19 / 26 |
| Tatalia | 2 | Lizardman | Ranged; venom-compatible | 8 / 12 / 16 |
| Tatalia | 3 | Serpent Fly | Flying melee | 6 / 8 / 11 |
| Tatalia | 4 | Basilisk | Armored melee | 4 / 6 / 8 |
| Tatalia | 5 | Troll | Melee | 4 / 6 / 8 |
| Tatalia | 6 | Wyvern | Flying melee | 2 / 3 / 4 |
| Tatalia | 7 | Hydra | Melee | 1 / 2 / 3 |
| Deyja | 1 | Skeleton | Undead melee | 11 / 16 / 21 (+10 with Skeleton Pile) |
| Deyja | 2 | Zombie | Undead melee | 8 / 12 / 16 |
| Deyja | 3 | Wraith | Undead flying melee | 6 / 8 / 11 |
| Deyja | 4 | Vampire | Undead flying melee | 4 / 6 / 8 |
| Deyja | 5 | Necromancer | Undead ranged | 3 / 4 / 6 |
| Deyja | 6 | Death Knight | Undead mounted melee | 2 / 3 / 4 |
| Deyja | 7 | Angel of Death | Undead flying melee | 1 / 2 / 3 |

### Neutral Monsters

Roaming and mine-linked guards block strategic locations. Their starting strength scales with difficulty, chapter pressure, distance, and carried campaign power. Every undefeated neutral stack grows by 10% at the start of a new week, with at least one additional creature in each occupied stack. Gold and rare-resource mines use stronger themed multi-stack defenders.

---

## Combat

Combat begins when a hero moves adjacent to a monster guard or enemy hero. The battle takes place on a separate tactical grid.

### Combat Flow

1. **Initiative** — Stacks are ordered by speed (highest first).
2. **Turns** — Each stack gets one action per round: Move, Attack, Shoot (ranged), Defend, Wait, or Cast Spell (hero only).
3. **Damage Formula** — Uses attacker's ATK vs. defender's DEF, modified by hero stats, skill bonuses, and active buffs.
4. **Retaliation** — Melee attacks provoke a single retaliation (once per round, unless doubled by Grandmaster Melee).
5. **Ranged** — Ranged units can shoot if they have shots and no living enemy is adjacent. Their melee damage is one-third of normal unless Grandmaster Ranged removes the penalty.
6. **Spells** — Heroes cast one spell per round from their spellbook, consuming mana.
7. **Sieges** — Fortified-town battles begin each round with one automatic catapult shot and any Citadel or Castle tower fire; walls and faction perimeters use the same movement rules as previews and AI.
8. **Victory** — Combat ends when one side is eliminated. The victor gains experience.

Movement and melee adjacency use all eight neighboring cells. Hover an enemy stack to display its current movement range. When making a melee attack, hover any cardinal or diagonal sector of the target to preview and select a reachable attack direction. Upgraded spell targeting is resolved from the caster's actual skill ranks: Expert Light Protection and Expert Dark Curse become army-wide, Grandmaster Prayer reaches all allies, and Grandmaster Paralysis lasts two activations.

Ranged projectiles and spell effects are animated. Poison Cloud occupies a visible 3×3 area, poisons units traversing it, and can coat projectiles passing through it. Venom Distillery weapons use the same delayed poison system: damage begins when the wounded stack next activates.

### Post-Combat

- **Experience** — Awarded based on defeated army strength. Contributes to hero level-up.
- **Battle Report** — Lists enemy and friendly casualties, tier-weighted power, survivors, XP, any resources transferred by Salvage, and siege breaches, tower damage, and perimeter triggers.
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
- Faction markets produce +250 Gold/day; Castle/Tatalia Silos add +1 Wood and +1 Ore, while Deyja's adds +1 Mercury
- Owned mine production at its displayed integer rate
- Economy skill grants shown as exact additional daily resources

---

## Map Objects

### Resource Mines

Scattered across the map. Walk a hero onto a mine to claim it. Guarded mines link to a creature stack occupying the walkable entrance and cannot be claimed until that specific guard is defeated; only this named guard may intentionally overlap a mine footprint. Each mine produces its resource type every turn; Gold Mines produce 1000 Gold/day. Claimed mines provide fog of war sight (3-tile radius). Hovering, path-previewing, or clicking either logical footprint tile—or any mountain cell visibly carrying an adit—resolves to the same entrance and guard. Generation requires every mine to retain a reachable north, east, or south approach around its blocked western decorative tile; guarded entrances additionally prove that the combat staging cell is reachable without crossing the guard.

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

### Neutral Adventure Sites

Generated maps contain a deliberately sparse set of visitable neutral structures:

| Site | Effect |
|---|---|
| Windmill | Grants 500 Gold once per player each calendar week. |
| Water Mill | Grants 5 of one displayed, deterministic non-Gold resource once per player each week. |
| Seer's Hut | In fog-of-war games, permanently locates enemy towns and the visiting player's quest creatures, items, and NPCs. |
| Well of Renewal | Immediately restores a depleted hero to full Mana, once per hero per day. Heroes ordinarily recover only 10 Mana at dawn. |
| Mercenary Camp | Offers one deterministic weekly company from any playable civilization at its normal recruitment cost. The company size is that creature's minimum Fort growth, from 18 Peasants down to 1 tier-7 creature. Recruits join the visiting hero directly when a compatible or empty army slot exists. |

Hover a site before visiting to inspect the current reward, offer, cost, and availability. Weekly outcomes are derived from the map seed, site, and calendar week and are stored with visit history, so saving and reloading cannot reroll them. Small maps receive four sites (one kind of mill plus one of each other role); larger maps add only a few duplicates.

---

## Fog of War

The map uses a **three-state visibility system**:

| State    | Appearance            | Effect                                |
|----------|-----------------------|---------------------------------------|
| Hidden   | Solid black           | Unexplored. Movement blocked. Objects invisible. |
| Explored | Fully clear           | Previously seen. Terrain and static discoveries remain visible; moving enemy heroes still require current sight. |
| Visible  | Fully clear           | Currently in sight range. All objects visible. |

### Sight Sources

| Source          | Radius |
|-----------------|:------:|
| Hero            | 5 tiles (+ Exploration bonus) |
| Town            | 4 tiles |
| Captured Mine   | 3 tiles |
| Watchtower      | 10 tiles |

Visibility is **recalculated each turn** based on current sight sources. Heroes also progressively reveal shroud as they move along their path. Only never-seen territory is drawn black: explored terrain never receives a returning grey veil, although the separate current-vision state still prevents moving enemy heroes from leaking through fog.

Scenario-critical NPCs, creatures, and quest items have a small marker above them. The marker follows the target's ordinary visibility state and does not reveal anything through fog of war.

---

## AI Opponents

Non-human players are controlled by an AI system that runs automatically during their turns.

### AI Behavior

- **Personalities** — Conquerors muster and invade, Stewards build income and defend larger reserves, Pathfinders value vision and distant frontiers, and Marauders seek exposed heroes and enemy mines. They all use the same deterministic bounded planner with different data-driven priorities, risk margins, memory, persistence, travel tolerance, and town policy; old saves without a temperament retain the balanced Pragmatist policy.
- **Strategic Pressure** — Each opponent derives a 0–100 Low, Rising, High, or Critical pressure level from only what it owns or legitimately knows: deployed military power, remembered towns and armies, currently visible mine control, exposed enemy assets, elapsed weeks, and town-loss emergencies. Pressure raises mustering and offensive urgency and cautiously narrows safety margins, but never permits an ordinary attack the estimator says will lose.
- **Persistent Orders** — Heroes retain an Explore, Claim, Recruit, Defend, Rebuild, Raid, Hunt, Prepare Siege, Recapture, or Invade order across days while progress remains valid. Emergencies can interrupt an ordinary order; completed, invalid, or stalled orders are replaced deterministically.
- **Exploration** — When local opportunities run out, heroes seek reachable cells along the unexplored frontier. Road frontiers receive extra weight, encouraging armies to leave their homeland through generated gates and follow the strategic network outward.
- **Town Management** — Builds and recruits strongest-first according to temperament. Stewards prefer affordable income construction and retain larger defensive reserves; Conquerors and Marauders normally muster before construction. A threatened town recruits remotely before construction, while explicit Rebuild and Prepare Siege orders also give reinforcements priority.
- **Expansion and War** — Neutral mines expand income, enemy mines become raids, exposed weaker heroes can be hunted in real open-world combat, and known settlements are invaded only after a safe combined hero-and-garrison estimate. Waiting recruits can trigger siege preparation first.
- **Threat Response** — Last-seen enemies near an owned town trigger interception when favourable or a fallback and rebuilding order when the AI is outmatched. Losing all towns makes a viable recapture the kingdom's emergency objective.
- **Combat** — AI-versus-AI and AI-versus-neutral battles resolve instantly using the shared headless simulation. When an AI hero attacks the human hero, the ordinary tactical battlefield opens with the human army under player control; the AI turn waits for the result. This also applies inside a human town, where its Fort, Citadel, or Castle remains on the player's side of the battlefield.
- **Fog Awareness** — AI respects its own fog of war. It remembers discovered towns and an enemy hero's last observed position for seven days, but does not track that hero's movement through hidden terrain; revisiting an empty last-seen position clears the report.
- **Bounded Planning** — Each hero performs one deterministic weighted map search, capped at 25,000 expanded cells, then scores all reachable objectives from that shared field. Identical world states produce identical target and route choices.

During AI turns, player input is locked and a compact banner names the acting opponent, civilization, and personality. It reports pressure level and score, the leading pressure cause, current strategic order, target and reason, whether the order is continuing or an emergency, reachable and total candidate counts, expanded map cells, planning time, and whether the route budget was reached. AI heroes are rendered with a player-color tint. When an enemy hero occupies terrain currently visible to the human player, the camera follows that hero's movement; it stops at the last visible position if the hero enters explored or hidden fog. With fog disabled, the complete AI turn is observable. The human player's followed or manually panned camera position is restored when the opponent finishes.

---

## Keyboard Shortcuts

| Key | Action                          |
|-----|---------------------------------|
| W / A / S / D | Pan the adventure-map camera |
| E   | End Turn                        |
| C   | Open/Close Character Skill Screen |
| Shift+S | Open/Close Adventure Spell Book |
| J   | Open/Close Campaign Chronicle   |
| L   | Open/Close Narrative Lab (when enabled) |
| T   | Character Screen (legacy alias) |
| M   | Toggle Sound Effects            |
| N   | Toggle Background Music         |
| F3  | Toggle world-depth, forest-group, landmark-clearance, and homeland diagnostics |
| F4  | Compare continuous/legacy mountains on generated maps |
| F5  | Toggle visual-production metrics and the XL render budget |

WASD detaches the camera from the hero and pans smoothly around the current map; issuing a hero movement order resumes hero-following. Adventure camera zoom can be changed from the title-screen Options menu and persists in the browser. Hover or keyboard-focus the audio controls in the top-right HUD to adjust music and sound-effect volume independently; pointer exit dismisses the mixer even after a slider was focused. The `I`/`II` button cycles between the original procedural score and its softer mellow mix. Sand, Tatalian Swamp, Deyjan Deadland, and combat select their own contextual scores automatically, with nearby terrain preserving biome music across roads; the title screen has a dedicated menu cue. Volume, mute, and regular adventure-track choices persist in the browser. Player-to-AI and AI-to-AI hand-offs no longer interrupt the map with a central card or its former three-second wait. After the final opponent finishes and the calendar advances, dawn pauses on a single day/week summary until **Continue** is pressed.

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
  validate-visual-assets.mjs — Manifest, dimensions, and coverage gate
```

### Architecture Highlights

- **EventBus** — Phaser `EventEmitter` bridges game scenes and Svelte stores.
- **mutableStore** — Custom Svelte store wrapper that always creates new references on update, ensuring reactivity with Svelte 5's equality checks.
- **Procedural Audio** — Sound effects, musical cues, two mixes of a calm looping adventure score, and dedicated menu, desert, Tatalian Swamp, Deyjan Deadland, and combat scores are synthesized through the Web Audio API at runtime. The biome compositions run for roughly one to one-and-a-half minutes before cycling. Contextual tracks switch automatically, while mute, volume, and regular adventure-track choices persist independently; no audio files are downloaded.
- **Procedural Art** — Static sprites are generated via `pngjs`; connected mountain ranges additionally enforce a substantial connected footprint, grow deterministic forest-consuming shoulders, derive a clearance-weighted medial ridge graph, align massif summit and saddle chains to that graph, weather slopes with erosion channels, round exposed neighbour-aware contours, soften the collision silhouette with low foothill overhangs, and generate directional side-plane light, coherent talus aprons, terrain contact fade, and a continuously projected component atlas. Mountain cells borrow their nearest ordinary land texture beneath that relief without modifying gameplay terrain. Final atlas pixels are cropped into baseline-owned cached textures at map load. The previous oversized ridge composition remains as an F4 fallback; no external art assets.
- **Visual Production** — One schema-v2 manifest owns runtime image loading plus every asset's footprint, baseline, occlusion, projection, interaction, biome, variant, value, and budget metadata. A `grounded-oblique` declaration requires oversized world art to keep a bottom physical anchor and an independent logical footprint. Per-member family overrides allow taller authored silhouettes without changing shared gameplay footprints. Deterministic title-screen QA fixtures cover the current climate/size/fog/review-scale matrix; F5 exposes the versioned XL object, texture-memory, and frame-time envelope. Castle-on-Grass is the first versioned faction-and-terrain reference slice.
- **World Depth** — Generated-map ridges, native 48×64 trees, structures, objects, and heroes use one baseline-derived render band; moving actors update their depth from their feet while static forest belts retain row-atlas batching. Flat terrain stays batched and fog/UI occupy explicit higher bands.
- **Map Generation** — Perlin noise terrain, A* road routing, hash-based deterministic placement.
- **Pathfinding** — Human movement uses binary-heap A* with terrain cost weighting, a 5000-node cap, and debounced previews. AI strategic movement uses one indexed Dijkstra field per hero with a 25,000-cell hard cap and deterministic tie-breaking.
- **Long-game reliability** — The live UI and a headless runner share the same daily income, turn rotation, weekly growth, movement reset, and respawn transition. Two-, three-, and four-player worlds are soaked for four weeks with bounded AI planning and scripted construction, recruitment, combat, capture, defeat, and recovery. Durable-state invariants and stable fingerprints compare uninterrupted play with JSON save/reload continuation, while a campaign smoke path crosses into a second generated map and resumes its exact stable checkpoint.

Run the complete asset gate plus shared and client suites with `pnpm test`, or only the endurance contract with `pnpm test:long-game`. Node 22 is the supported validation runtime.

### Game Versioning

The player-facing game version and release history live in `packages/shared/src/constants/releases.ts`. The title screen displays that canonical semantic version and exposes the in-game Release Notes archive. When GitHub releases are introduced, use the matching `vX.Y.Z` tag (for example, `v0.8.0`); internal workspace package versions remain independent.

The `packages/server` Colyseus project is retained as multiplayer scaffolding only. Current gameplay, campaign persistence, balance, and deployment support target the browser-based single-player client.

### Turn System

Time flows in **Days**, grouped into **Weeks** (7 days) and **Months** (4 weeks). Unit recruitment pools refresh weekly. The HUD displays the current day, week, and month.

---

*Barrow is under active development. Features are subject to change.*
