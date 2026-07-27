# Barrow: Current Mechanics and Campaign Architecture

This is a shareable snapshot of what the game currently does. Barrow combines a deterministic procedural adventure map, turn-based kingdom management, tactical combat, persistent hero progression, and a seeded multi-map campaign with a structured hero history, recurring cast, story threads, Chronicle, and reusable multi-stage quests. The campaign story is assembled from authored scenario templates, seeded narrative parts, and a validated deterministic prose realizer; it is not free-form AI-generated fiction yet.

## One-page mental model

```mermaid
flowchart TD
  START["New Campaign<br/>seed, faction, class, difficulty, map settings"]

  subgraph BUILD["Build a playable scenario"]
    PLAN["Stable campaign plan<br/>chapter templates and narrative identities"]
    MAP["Deterministic map generation<br/>terrain, roads, towns, objects, guards"]
    VALIDATE{"Map valid and fair?"}
    ATTACH["Attach scenario<br/>NPCs, dialogue, objectives, choices, victory rules"]
    SCALE["Campaign encounter budget<br/>chapter + difficulty + carried hero power"]
  end

  subgraph PLAY["Adventure-map loop"]
    EXPLORE["Move and explore<br/>roads, terrain, fog of war"]
    WORLD["Interact<br/>towns, mines, chests, items, NPCs, watchtowers"]
    FIGHT["Tactical combat<br/>guards, enemy heroes, garrisons"]
    MANAGE["Manage hero and kingdom<br/>army, equipment, skills, spells, buildings, recruitment"]
    EVENTS["Scenario events<br/>talked, defeated, captured, collected, claimed"]
  end

  subgraph ADVANCE["Campaign transition"]
    VICTORY["Required objectives complete"]
    REWARD["Apply chapter rewards<br/>promotion, stats, skill points"]
    CARRY["Capture persistent hero<br/>army, level, skills, gear, mana, spells"]
    FACTS["Persist narrative state<br/>background, cast, threads, choices, consequences"]
    NEXT{"More planned chapters?"}
    ENDING{"At a planned ending"}
  end

  START --> PLAN --> MAP --> VALIDATE
  VALIDATE -- "retry with derived seed" --> MAP
  VALIDATE -- "accepted" --> ATTACH --> SCALE --> EXPLORE
  EXPLORE --> WORLD
  WORLD --> FIGHT --> EXPLORE
  WORLD --> MANAGE --> EXPLORE
  WORLD --> EVENTS --> EXPLORE
  EVENTS --> VICTORY --> REWARD --> CARRY --> FACTS --> NEXT
  NEXT -- "yes" --> MAP
  NEXT -- "no" --> ENDING
  ENDING -- "continue Chronicle" --> PACKET["Director v6 continuation catalogue<br/>select + persist a 3-map story packet"] --> REALIZE["Narrative Realizer v1<br/>persist branch-aware text only"] --> MAP
  ENDING -- "conclude" --> COMPLETE["Campaign complete<br/>score + name entry + local Hall of Fame"]
```

The important boundary is between scenario-local state and campaign state:

- A new chapter gets a new map, towns, resources, opponents, fog, turns, and objective progress.
- The hero keeps their class and promotion, stats, level and XP, skills and unspent points, army survivors, equipment, backpack, mana, movement capacity, and spellbook.
- The campaign keeps its stable plan, prior choices, story consequences, chapter summaries, and a tier-weighted battle ledger used by the final score.

## Current campaign shape

The default campaign contains five chapters, and the setup screen also offers six- and eight-chapter opening plans. Narrative Director v4 retains the seeded arc catalogue and per-chapter story-load budget, then maintains separate reactive families for the counterstroke, Cinder Dispatch, and threatened settlement. At any planned ending, Director v6 can select from a continuation catalogue and append a deterministic three-chapter arc from the current facts, open threads, recurring characters, factions, relationships, and world state. Narrative Realizer v1 then freezes a text-only presentation of all three chapters before the next map begins. The player may repeat that bounded extension after each new act or conclude and score the campaign. Every seeded, reactive, continuation, and prose decision is persisted rather than recalculated during play.

```mermaid
flowchart LR
  SEED["Campaign seed + hero class"] --> DIRECTOR["Narrative Director v4<br/>seeded arc catalogue + pacing budget<br/>world-state and relationship follow-up acts"]
  DIRECTOR --> C1

  C1["Chapter 1<br/>The Ashen Sigil<br/>authored opening"]
  C2["Chapter 2<br/>The Sigil War<br/>authored continuation"]
  C3{"Chapter 3<br/>Class promotion trial<br/>class-specific mentor and enemy"}

  CHOICE{"Strategic choice"}
  HUNT["First generated branch<br/>Warlord hunt<br/>defeat marked warband<br/>reward: +1 skill point"]
  SIEGE["First generated branch<br/>Stronghold siege<br/>capture marked town<br/>reward: +1 defense"]
  GENERATED["Eligible generated chapters<br/>seeded hunt/siege fronts"]
  DISPATCH{"Scheduled optional beat<br/>recover Cinder Dispatch<br/>return it to the quest giver"}

  INVESTIGATE["Scheduled optional beat<br/>recover two missing clues<br/>choose an interpretation"]
  CONCLUSION{"Cinder conclusion"}
  MUSTER["Hidden muster<br/>prepare an early strike"]
  TRAITOR["Inside traitor<br/>exploit false orders"]
  LATER["Later generated fronts<br/>seeded hunt/siege templates alternate<br/>region, NPC, enemy, and title are generated"]
  INTEL["Dispatch consequence<br/>changed briefing + Chronicle thread<br/>reward: +1 skill point"]
  SETTLEMENT{"Settlement crisis<br/>seeded persistent name<br/>defend or evacuate"}
  DEFEND["Promise defense<br/>defeat marked raiders<br/>return to report"]
  EVACUATE["Order evacuation<br/>people saved, home lost"]
  UNANSWERED["Fail promise or ignore plea<br/>settlement falls"]
  SETTLEMENTAFTER["Next-map consequence<br/>location + thread + Chronicle<br/>dialogue, pressure, relationship, reward"]
  REACTIVE{"Director v4 answer catalogue"}
  REARGUARD["Wounded rival<br/>break the retreating rearguard"]
  REPRISAL["Seized fortress<br/>break the reclaiming force"]
  CINDERANSWER["Cinder conclusion<br/>break muster vanguard or seize false orders"]
  SETTLEMENTANSWER["Settlement outcome + patron trust<br/>muster militia, clear refugee road,<br/>or face the occupiers"]
  ENDING{"Planned ending"}
  CONCLUDE["Conclude campaign<br/>score + Hall of Fame"]
  PACKET["Director v6 semantic packet<br/>source thread + required cast, faction, and facts<br/>allowed outcomes + tone + fallback text"]
  REALIZATION["Narrative Realizer v1<br/>fingerprinted descriptions + dialogue variants<br/>text has no mechanical authority"]
  TEMPLATE{"State-selected continuation"}
  OATH["Continuation map 1<br/>Wayfarer's Oath<br/>trust or armed watch + protect passage"]
  VERDICT["Continuation map 2<br/>loyal warning or contained betrayal"]
  RECKONING["Continuation map 3<br/>break the Hollow Standard"]
  COUNCIL["Continuation map 1<br/>Council of Banners<br/>recover two seals + choose compact or independence"]
  RESPONSE["Continuation map 2<br/>allied-levy ambush or coercive host"]
  BANNER["Continuation map 3<br/>raise a banner without masters"]

  C1 --> C2 --> C3 --> CHOICE
  CHOICE -- "Hunt their commander" --> HUNT --> GENERATED
  CHOICE -- "Break their fortress" --> SIEGE --> GENERATED
  DIRECTOR -. "selects and assigns recovery,<br/>investigation, and consequence" .-> GENERATED
  GENERATED --> DISPATCH
  DISPATCH -- "skipped" --> LATER
  DISPATCH -- "completed" --> INTEL --> INVESTIGATE
  INVESTIGATE -- "skipped" --> LATER
  INVESTIGATE -- "completed" --> CONCLUSION
  CONCLUSION -- "hidden muster" --> MUSTER --> LATER
  CONCLUSION -- "inside traitor" --> TRAITOR --> LATER
  DIRECTOR -. "selects and paces the two-beat<br/>settlement arc when budget permits" .-> SETTLEMENT
  GENERATED --> SETTLEMENT
  SETTLEMENT -- "defend and finish" --> DEFEND --> SETTLEMENTAFTER
  SETTLEMENT -- "evacuate" --> EVACUATE --> SETTLEMENTAFTER
  SETTLEMENT -- "unfinished or ignored" --> UNANSWERED --> SETTLEMENTAFTER
  FACTS["Durable facts + bounded narrative state"] --> REACTIVE
  REACTIVE --> REARGUARD
  REACTIVE --> REPRISAL
  REACTIVE --> CINDERANSWER
  REACTIVE --> SETTLEMENTANSWER
  REARGUARD --> LATER
  REPRISAL --> LATER
  CINDERANSWER --> LATER
  SETTLEMENTANSWER --> LATER
  LATER --> ENDING
  ENDING -- "conclude" --> CONCLUDE
  ENDING -- "continue +3" --> PACKET --> REALIZATION --> TEMPLATE
  TEMPLATE -- "road mystery or alternating act" --> OATH --> VERDICT --> RECKONING --> ENDING
  TEMPLATE -- "unsettled faction or alternating act" --> COUNCIL --> RESPONSE --> BANNER --> ENDING
```

Chapter 3 depends on the selected base class:

| Base class | Promotion | Permanent promotion reward |
|---|---|---|
| Knight | Champion | Stats, 2 skill points, expanded skill caps |
| Cleric | Luminary | Stats, mana, 2 skill points, expanded skill caps |
| Beastmaster | Wild Warden | Stats, 2 skill points, expanded skill caps |
| Witch | Hexweaver | Stats, mana, 2 skill points, expanded skill caps |

The strategic choice is locked into scenario progress, converted into campaign facts at victory, and used to resolve Chapter 4. Generated chapters can also carry semantic story-beat IDs chosen by the Narrative Director. Scenario objectives, dialogue, rewards, Chronicle entries, and thread transitions consume those IDs rather than checking for particular chapter numbers.

The first directed arc uses the existing quest grammars: recover and return the Cinder Dispatch, investigate two missing clues, then apply the chosen conclusion on a later map. In a five-chapter campaign the two available generated chapters carry recovery and investigation, with the conclusion resolved by the ending. Campaigns of six or more chapters reserve a third consequence beat, while longer plans use the campaign seed to choose a later valid opening without risking an unfinished arc. Skipping an optional prerequisite simply leaves its dependent content inactive.

The second directed arc persists a seeded frontier settlement and schedules a crisis plus a following consequence. After meeting the local commander, the player can promise to defend the settlement and destroy a separately marked raiding host, evacuate its inhabitants and surrender the site, or refuse to intervene. A completed defense secures the settlement; evacuation leaves it empty but saves its people; ending the chapter with an unfinished promise records a failed defense; refusing the plea (or reaching the chapter boundary without a valid decision) records an ignored plea. The following map consumes that exact outcome for dialogue, Chronicle and thread text, settlement status, patron relationship, threat pressure, and reward. Defenders receive +1 Defense, while an evacuation yields +1 Knowledge; failed and ignored outcomes grant no arc reward. On longer plans, the director chooses a valid consecutive slot pair with the least possible overlap with the Cinder arc.

The v2 selection policy treats investigations and major choices as a full chapter's narrative load, while setup and consequence beats are lighter. Five- and six-chapter campaigns select one seeded major arc from the catalogue. Eight-chapter campaigns have five generated chapters and can fit both current arcs without exceeding the load ceiling. `Inspect Seed` shows the chosen arcs, their chapter sequence, tags, rejected candidates, and each generated chapter's used/capacity score. This report is diagnostic; normal campaign play does not reveal the future schedule.

Director v4 expands the first counterstroke follow-up into three independent reactive families. Hunting and wounding the rival can place **The Wounded Wolf**, while seizing the road-fortress can place **The Fortress Reprisal**. A hidden-muster conclusion to the Cinder investigation can place **Embers Before Dawn**; an inside-traitor conclusion can place **The False Standard**. With sufficient patron trust, a defended settlement can send its militia onto an ambushed campaign road and an evacuated settlement can produce a refugee pursuit. Low trust after a failed or ignored settlement can instead return as a debt to its occupiers. Each answer is a required marked battle followed by a report to the chapter NPC, with a durable outcome, Chronicle entry, thread resolution, and skill point.

Selection happens only at a chapter boundary after the completed chapter has updated both the fact ledger and bounded narrative state. It only targets an unplayed chapter with one point of spare story capacity and is then saved permanently. Resolving one family does not discard unresolved candidates from other families. If the relationship requirement fails or no future capacity remains, the director records the family as ineligible or unplaced rather than silently rerolling or overloading a chapter. Director v3 saves retain only their original two counterstroke candidates and never acquire v4 material midway through a run.

Director v6 adds a second boundary at a planned ending. Choosing **Continue the Chronicle** creates exactly three chapters with a seed derived from the original campaign and the continuation number. A validated semantic story packet freezes the template, source thread, recurring and guest characters, faction snapshot, source facts, allowed fact keys and outcomes, required objective families, tone, and authored fallback dialogue before the first new map launches. The catalogue currently contains two mechanically distinct arcs:

- **The Wayfarer's Oath** asks the player to trust a stranger or keep them under guard, clear an ambushed passage, receive a loyal warning or contain a betrayal on the next map, and break the Hollow Standard on the third.
- **The Banner Compact** asks the player to recover two separated council seals and choose a compact or independent command. That decision produces either an allied-levy ambush or a coercive host on the next map, changes the faction's persisted standing and relationship, and culminates in raising a banner without masters.

The first continuation is weighted from world state: unresolved road mysteries favor the Wayfarer, while unsettled locations, faction presence, and patron trust favor the council. Later extensions avoid immediately repeating the previous template. Each packet owns a separate fact namespace, so another three-chapter act can be appended without changing or colliding with earlier history. This is deterministic story generation; a future LLM may replace the deterministic prose provider, but cannot alter mechanics or durable facts.

Narrative Realizer v1 now implements that presentation boundary without an external model. Each validated packet produces a separate persisted realization containing three chapter descriptions, victory messages, and text variants for briefings, decisions, and completions. Variants may require only fact keys and outcomes explicitly owned by the packet; the runtime selects the most specific satisfied branch and always retains a default. A stable fingerprint invalidates prose if its source packet changes, and validation rejects missing chapters, stale fingerprints, unusable text, duplicate variants, or requirements that invent a mechanical outcome. Missing or invalid realizations are rebuilt by the deterministic Chronicle Weaver. This means a later local or hosted language model can replace the prose provider through the same contract while objectives, choices, rewards, facts, and fallback dialogue remain authoritative and playable.

## Kingdom economy and town upgrades

Gold income belongs to towns rather than appearing as one flat kingdom grant. Every new or migrated town has exactly one active hall tier:

| Hall tier | Upgrade cost | Gold per day |
|---|---:|---:|
| Village Hall | Starting tier | 500 |
| Town Hall | 2,500 Gold | 1,000 |
| City Hall | 5,000 Gold | 2,000 |
| Capitol | 10,000 Gold | 4,000 |

An upgrade replaces its predecessor for income and storage, but still satisfies anything that required the earlier building. Only one Capitol may exist per player kingdom. If a captured town contains a Capitol while its new owner already controls one, the existing capital remains and the newly captured building is deterministically downgraded to City Hall.

Castle Marketplaces and Tatalia Swamp Markets still produce 250 Gold per day and can be upgraded for 5,000 Gold into a Resource Silo. The Silo retains that Gold income and adds exactly 1 Wood and 1 Ore per day—the same common-resource effect as Basic Economy. Gold Mines produce 1,000 Gold per day, including mines restored from older map snapshots. The Kingdom Overview calculates the same exact income path used by the turn engine.

The construction UI derives a connected prerequisite graph directly from each faction's building definitions. Economy and utility structures occupy the left branch, creature dwellings the right, and connections visibly change when requirements are met. The same graph can display later branching dwelling and unit-upgrade paths without a faction-specific screen rewrite.

## Hero progression and campaign difficulty

```mermaid
flowchart TD
  COMBAT["Combat victory"] --> XP["Experience"] --> LEVEL["Level up<br/>stat growth + 1 skill point"]
  TRIAL["Promotion trial"] --> PROMOTION["Promotion<br/>permanent stats + 2 skill points<br/>new skill-tier caps"]
  BRANCH["Branch chapter victory"] --> BRANCHREWARD["Branch reward<br/>skill point or permanent defense"]

  LEVEL --> HERO["Persistent hero state"]
  PROMOTION --> HERO
  BRANCHREWARD --> HERO
  CHARACTER["Character screen<br/>HUD button or C key"] --> SKILLS["Spend points in class-limited skill tree"] --> HERO
  HERO --> CHRONICLE["Campaign Chronicle<br/>HUD button or J key"]
  INVENTORY["Inventory and equipment"] --> HERO
  SURVIVORS["Surviving army and remaining mana"] --> HERO

  HERO --> POWER["Estimate carried power<br/>army + stats + trained skill ranks"]
  CHAPTER["Chapter index"] --> BUDGET["Bounded encounter multiplier"]
  DIFFICULTY["Easy / Normal / Hard"] --> BUDGET
  POWER --> BUDGET
  BUDGET --> GUARDS["Roaming guard stack sizes"]
  BUDGET --> TARGET["Marked quest guard<br/>modest extra premium"]
  BUDGET --> ENEMIES["Enemy starting hero armies"]
```

Map generation already applies the selected difficulty to base guard counts. The campaign layer then adds bounded chapter growth and gently adapts to the force actually carried forward. This avoids every new map resetting to Chapter 1 strength while also limiting runaway scaling.

## Scenario runtime and saving

```mermaid
flowchart LR
  subgraph LIVE["Live chapter"]
    GAME["Game state<br/>heroes, armies, towns, resources, map, turn"]
    DEF["Scenario definition<br/>objectives, dialogue, choices, rewards"]
    PROGRESS["Scenario progress<br/>event counts, objective states, locked choices"]
    UI["Svelte UI<br/>quest log, dialogue, victory, Character screen"]
    PHASER["Phaser scenes<br/>adventure map and combat"]
  end

  PHASER -- "world/combat events" --> GAME
  PHASER -- "scenario events" --> PROGRESS
  DEF --> PROGRESS
  PROGRESS --> UI
  GAME --> UI

  subgraph CAMPAIGN["Cross-map state"]
    PLAN["Campaign plan<br/>seeded arcs + resolved reactive acts<br/>validated packets + text realizations"]
    HERO["Persistent hero"]
    FACTS["Narrative state<br/>background, cast, factions, threats, threads, facts"]
    SUMMARIES["Completed chapter summaries"]
    LEDGER["Campaign statistics<br/>wins, casualties, weighted power, salvage"]
  end

  PROGRESS -- "victory, choice, and completed-objective facts" --> FACTS
  GAME -- "capture hero at victory" --> HERO
  DEF -- "completed chapter" --> SUMMARIES
  GAME -- "completed combat report" --> LEDGER
  PLAN --> BUILDER["Next chapter builder"]
  HERO --> BUILDER
  FACTS --> BUILDER
  BUILDER --> DEF
  BUILDER --> GAME

  SNAPSHOT["Save envelope v12<br/>campaign state + directed arc plan + reactive families<br/>story packets + text realizations + narrative memory + current chapter snapshot"]
  PLAN --> SNAPSHOT
  HERO --> SNAPSHOT
  FACTS --> SNAPSHOT
  LEDGER --> SNAPSHOT
  GAME --> SNAPSHOT
  DEF --> SNAPSHOT
  PROGRESS --> SNAPSHOT
  SNAPSHOT -- "localStorage<br/>stable human-turn checkpoints only" --> RESUME["Resume exactly inside current chapter"]
```

Saving is deliberately skipped during combat and asynchronous AI turns. Those are unstable continuation points; the last stable human-turn snapshot remains the resumable checkpoint.

## What “generated story” means today

| Capability | Current state |
|---|---|
| Reproducible campaign outline from a seed | Implemented |
| Authored opening and class-specific promotion trial | Implemented |
| Player choice changes the following chapter | Implemented |
| Persistent facts alter later dialogue | Implemented |
| Seeded regions, NPCs, enemies, titles, hunt quests, and siege quests | Implemented |
| Arbitrarily long finite plan at the planner/API level | Supported through repeatable three-map catalogue acts over generated hunt/siege maps |
| Seeded hero background, patron, rival, threat, and Chronicle | Implemented |
| Generated dialogue outside fixed scenario templates | Implemented for continuation packets through the deterministic Chronicle Weaver |
| Recurring cast and relationship state across maps | Implemented |
| Reusable multi-stage recover-and-return quest | Implemented |
| Reusable multi-clue investigate-and-conclude quest | Implemented |
| Seeded, persisted Narrative Director beat scheduling | Implemented across a selectable arc catalogue |
| Later acts selected from accumulated campaign facts | Implemented for counterstroke, Cinder, and settlement outcomes |
| Relationship-gated later acts | Implemented for threatened-settlement answers |
| Story arcs independent of fixed chapter numbers | Implemented |
| Completed optional objectives affecting a later map | Implemented |
| Defend-or-abandon quest grammar | Implemented |
| Quest grammar for protected passage and betrayal structures | Implemented in the Wayfarer's Oath continuation |
| Quest grammar for council assembly and faction response | Implemented in the Banner Compact continuation |
| Campaign extension after the original plan | Implemented as repeatable deterministic three-chapter acts |
| Validated semantic packet catalogue for generated prose | Implemented for two templates with authored fallback dialogue |
| Persisted, validated, branch-aware prose realization | Implemented with packet fingerprints and deterministic fallback regeneration |
| LLM-backed narrative generation | Not implemented |
| Multiplayer campaign synchronization | Intentionally out of scope |

## Natural extension points

```mermaid
flowchart LR
  CURRENT["Current deterministic campaign core<br/>hero origin, recurring cast, threat, Chronicle"]
  QUESTSV1["Quest grammar v1<br/>optional recover, return, persistent consequence"]
  QUESTSV2["Quest grammar v2<br/>multiple clues, interpretation choice, later consequence"]
  WORLD["World simulation<br/>factions, locations, threats, relationships"]
  QUESTS["Expand quest grammar<br/>escort, defend, betray"]
  STORY["Narrative Director v1<br/>persisted semantic beat schedule"]
  STORYV2["Narrative Director v2<br/>arc catalogue + seeded selection<br/>chapter pacing budget"]
  STORYV3["Narrative Director v3<br/>first fact-driven counterstroke act<br/>persisted boundary selection"]
  STORYV4["Narrative Director v4<br/>counterstroke, Cinder, and settlement families<br/>world-state + relationship selection"]
  STORYV5["Narrative Director v5<br/>bounded continuation packets<br/>protected passage + betrayal"]
  STORYV6["Narrative Director v6<br/>state-selected continuation catalogue<br/>faction response + council quest"]
  STORYV6PLUS["Expand continuation catalogue<br/>more factions + quest families"]
  REALIZER["Narrative Realizer v1<br/>persisted branch-aware prose<br/>packet fingerprint + safe fallback"]
  TEXT["Optional model adapter<br/>replace prose provider only"]

  CURRENT --> QUESTSV1 --> QUESTSV2 --> STORY
  CURRENT --> WORLD
  STORY -.-> QUESTS
  STORY --> STORYV2
  WORLD --> STORYV4
  QUESTS -.-> STORYV4
  STORYV2 --> STORYV3
  STORYV3 --> STORYV4
  STORYV4 --> STORYV5
  STORYV5 --> STORYV6
  STORYV6 -.-> STORYV6PLUS
  STORYV6 --> REALIZER
  REALIZER -.-> TEXT

  classDef future stroke-dasharray: 6 4,fill:#24202d,stroke:#a98cc8,color:#ffffff;
  class QUESTS,STORYV6PLUS,TEXT future;
```

The campaign director remains deterministic and structured, while generated prose is now isolated as a presentation layer over validated facts, objectives, characters, and rewards. The built-in provider is local and deterministic. A future model adapter can submit the same text-only realization contract and fall back safely if its output is missing, stale, or invalid, preserving reproducibility, save compatibility, and mechanical playability.

## Sharing this document

GitHub renders the Mermaid blocks directly in the Markdown file. For a static handout, open the rendered document on GitHub and use the browser's print-to-PDF function. The diagrams remain text in the repository, so they can be updated alongside the mechanics they describe.
