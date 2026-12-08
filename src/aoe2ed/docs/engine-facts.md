# Engine facts (verified in game)

Behaviour of AoE2 DE that blocks and skills rely on. Each entry says how it was verified.
Add to this file whenever a playtest teaches something; never record guesses here.

## Files and loading
- Return of Rome scenarios are the same 1.59 format with header variant 2 (AoE2 is 1); RoR keeps user
  files under `<profile>/modes/Pompeii/resources/_common/`. RoR has its own data file: ids differ
  (74 = Short Swordsman, 4 = Bowman, 93 = Hoplite) but terrains and gaia objects (trees, gold, stone,
  berries, Town Center 109, villager 83) match AoE2. *Editor-saved RoR scenarios + both data files read
  with genieutils-py, 2026-10-31.*
- Generated RoR scenarios and campaigns (variant 2, installed under `modes/Pompeii`) show up in RoR's own
  lists and play like the AoE2 builds: embedded XS runs, waves, timer, decision popup, victory, the hub/run
  loop and the campaign bank (`crucible_ror`: `meta_points` and a bought perk persisted). RoR writes `.xsdat`
  telemetry to the **shared** `<profile>/profile/` folder, named after the campaign like AoE2.
  *RoR smoke + crucible_ror playtest, 2026-10-31.*
- Scenarios written by AoE2ScenarioParser 0.9.8 at version 1.59 load and run in the current
  game (build 101.103.54800, Oct 2026). *Smoke test, 2026-10-30.*
- A scenario can be **rewritten while the game runs**: overwrite the same file in the profile's scenario folder and
  the next Skirmish > Scenario start plays the new map, no restart. The skirmish lobby remembers the picked scenario
  and data mod, so a fresh generated map is about three clicks away. *Random-map loop (generate, play, win,
  regenerate, play again), AoE2, 2026-12-08.*
- AoE2 can't open a scenario that is a **file symlink** ("There seems to be a problem with scenario"); the same
  file as a plain copy, or a plain file inside a junctioned scenario folder, opens. *2026-11-30.*
- `.aoe2campaign` layout is documented in `src/aoe2ed/campaign.py`; the writer reproduces all 47
  campaigns on the dev machine byte for byte, and generated campaigns load. *Round-trip + earlier tests.*

## Campaign screens
- A campaign's screen (background map, one flag/icon button per mission, title) comes from
  `<name>_layout.json`, its intro slideshows from `<name>.json`, next to `<name>.aoe2campaign`.
- The game reads them **only from a mod** (`<profile>/mods/local/<Mod>/modes/Pompeii/resources/_common/campaign/`
  for RoR); beside a campaign in the profile's own campaign folder they are ignored.
- The campaign's **internal name must equal the file name** (`<name>`), as in the official files
  (`acam1.aoe2campaign` holds "acam1"); with any other internal name the layout isn't found.
- Literal text works in the layout's title; the game's own materials (RoR: CampaignBackgroundAscent,
  CampaignIconVillagerHunter, ...) work from a mod's layout. Without a layout, the default book shows
  at most 9 mission flags. Intro slide images load from the mod's `modes/Pompeii/widgetui/` (not the mod's
  root `widgetui/`) via "SlideImageSequence": "textures/campaign/<name>/<n>/intro/%d.png", with %d counting
  from 1. *RoR layout tests (Ascent of Egypt layout on a generated 12-mission campaign), 2026-11-01.*
- An intro's (or outro's) "Sound" plays the game's own Wwise events (RoR's campaigns: `PLAY_AOECAM1_01_INTRO`)
  or a mod's own `.wem` by file name without the extension, from `resources/_common/drs/sounds` (`modes/Pompeii`
  for RoR). MP3, WAV and OGG there are ignored, but plain 16-bit PCM in a RIFF/WAVE container named `.wem`
  plays, both Wwise's PCM layout (format 0xFFFE) and an ordinary WAV renamed (`aoe2ed.audio.pcm_wem`).
  *RoR campaign intro test, 2026-11-07: both played, mono 48 kHz, files in both sounds folders; which folder
  RoR reads isn't pinned down yet.*
- **A scenario's instructions don't show before a campaign mission.** Text set only in the instructions showed
  nothing before the map started. The pregame screen is the campaign's intro slideshow (`<name>.json`). A slide's
  "String" can be literal text instead of a string id. *Crucible playtest, 2026-11-26.*
- **The mod has to be enabled.** A campaign's `<name>.json` in a data mod's folder didn't play: a data mod stays
  disabled in Mods > Installed Mods (`mod-status.json` "Enabled": false), being picked on the campaign screen
  instead. Ship the campaign and its screens as an ordinary mod, the `.aoe2campaign` in the same campaign folder,
  as the workshop campaign mods do. *Crucible playtest, 2026-11-26.*
- A slide's text fades in over "TextFadeDuration" seconds, a little at a time (set to nearly the slide's
  duration, it took 20 s to show). "TextRect" is in 3840 x 2160 units, scaled to the screen.
  *Crucible playtest, 2026-11-26.*

## Data mods
- Campaigns can use a data mod: the campaign screen (Return of Rome too) has a **Data Mod** dropdown next to AI
  Difficulty. Its tooltip: "Scenario Default will load the Data Mod with which it was created, if available." So a
  scenario records the data mod it was made with, and a campaign can depend on one. *User's screenshot of the RoR
  campaign screen, 2026-11-09.*
- **A local data mod isn't recorded in the scenario.** Two blank RoR scenarios saved from the editor, one made with
  a local data mod picked and one without, differ only in the file name, save time and editor camera (every section
  compared, 2026-11-17). **Nor is a published one**: made with the subscribed copy (mod id 593722), the scenario held
  neither the id (as text or int32) nor the mod's name anywhere in its decompressed bytes. So in Return of Rome a
  scenario doesn't name its data mod and "Scenario Default" can't pick one: the player picks it on the campaign
  screen. Once picked, it stays loaded from one mission to the next.
- Picking a data mod other than the scenario's own in that dropdown shows a warning first.
- **Restart the game after reinstalling a data mod.** Replacing a local data mod's files while the game runs gave
  "Error: problem loading data mod" when it was picked; after a restart the same files loaded. *crucible_run,
  2026-11-17.* A scenario tested from the editor runs without the data mod: its techs don't exist there
  (`xsGetTechState` gives -2).
- **Restart and Next level drop the data mod.** Restarting a campaign mission, or going on with Next level after a
  win, starts the map without the data mod picked on the campaign screen. Each mission has to be launched from the
  campaign screen with the data mod chosen. *Crucible playtest, 2026-11-26: its data mod check defeated the player
  at once.*
- **A chosen data mod applies in a campaign:** RoR's data file edited with genieutils-py (Hoplites 999 HP,
  Axemen 400 HP, the Greek bonuses removed) took effect in both missions. Mods > Installed Mods marks data mods
  with a gear icon. *Crucible data mod test, 2026-11-09.*
- A drop site needs two changes: `dropsites.json` makes the building accept the resource (the drop-off cursor
  shows), but each villager job unit (lumberjack 123/218, miners, hunters...) also lists the buildings it drops
  at (`bird.drop_sites` in the data file). With only the JSON, villagers went idle at the House. *Same test;
  the fix (House added to the lumberjacks' lists) is unverified in game.*
- A mod that only holds `modes/Pompeii/resources/_common/dat/dropsites.json` is listed in the dropdown as a data mod
  of its own, so only one can be active: drop sites and data changes have to ship together in one data mod.
  *Crucible data mod test, 2026-11-09.*

## Resources (Return of Rome)
*Crucible resource test scenario, 2026-11-09, logged by XS every 10 s.*
- Work rate 0 (Modify Attribute 13) on the stone miner units: villagers gather nothing and the mine isn't touched.
- The gather multipliers (Stone Bonus 79, Gold Bonus 47, Wood Bonus 189, Food Bonus 190, Fishing Productivity 219)
  are "resources last longer": Stone Bonus 10 gave about 10 stone per unit the mine lost. A value of 0 is
  ignored (it plays like the default).
- Food/Wood Generation (230/231) are **per minute**: 60 gave +1 food a second.
- No effect in RoR: Military Food Trickle (287) with soldiers, and Chopping Gold Productivity (266).
- What a gather task takes is decided by the target, not the task's `resource_in`: fishing boats edited to take wood
  still took fish and paid food.
- `xsGetUnitProperty(id, cUnitAttributeHeld)` reads a resource pile's remaining amount (a stone mine: 350).
- Setting a gaia pile's amount from XS at the start (`xsSetUnitProperty(id, cUnitAttributeHeld, ...)` on every
  `xsGetPlayerUnitIds(0, type, -1)`) didn't show in two crucible runs (2026-11-23): resources were unchanged. RoR's own
  "Resources last +15%" bonuses instead multiply the player's gather bonuses (type 6 on 47, 79, 189, 190, 219), as
  crucible now does from XS (`xsSetPlayerAttribute`).
- XS can set a tech's price: `xsEffectAmount(cModifyTech, tech, cAttrSetFoodCost, amount, p)`, and
  cAttrSetWoodCost, cAttrSetStoneCost, cAttrSetGoldCost (also Add/Mul forms and cAttrMulAllCosts); names from
  xs-check's table, compile-checked, in game unverified.
- Changing what a pile holds (Type First Storage, 168) takes effect, per object and per type (a type-wide Modify
  Attribute reaches objects already on the map), but **doesn't change what gatherers receive**: lumberjacks on "gold"
  trees got wood, foragers on "stone" bushes got food, a boat on a "gold" fish got food. The gatherer's task decides
  the payout. *Resource test round 2, 2026-11-09.*
- XS can convert resources at any ratio: reading wood gathered (167) each second and paying 10% as gold
  (`xsSetPlayerAttribute`) gave exactly 21 gold for 212 wood. *Same test.*

- **A negative attack or armour change is the whole value negated:** -(class * 256 + amount). AoE2's own Masonry
  adds -1025 (class 4, -1) and -2819 (class 11, -3) to armour. *Read from AoE2 DE's data file, 2026-11-25; Crucible
  undoes the towers' Alchemy attack on its siege towers this way, not yet seen in game.*
- **Combat abilities (type 50 `break_off_combat`) are bit flags:** Return of Rome's Stone Thrower line and AoE2's
  Mangonel line have 26, Ballistas and towers 2. Copying 26 onto a tower is meant to give it the catapults'
  friendly-fire avoidance (which bit does that is unconfirmed). *Data file, 2026-11-25.*

## Attack classes
- **Correction (2026-11-09): a trigger can add an attack class** via Modify Object Attribute *Add Attack Type* (161):
  set 161 to the class first, then set Attack for that class. An Axeman given 161 = 11 (buildings) then +50 vs
  buildings razed a House in ~15 s; setting +50 vs buildings alone (class missing) took ~80 s.
- **Triggers can't give a unit an attack class it doesn't have.** Towers (pierce attack only) got melee and
  building attacks four ways: Modify Attribute Add and Set for the type, Modify Object Attribute Add, Change
  Object Attack. In every case `xsGetUnitAttribute(tower, 9, class)` read −1 for melee and buildings, and each
  stone did 1 damage. Changing an existing class works (pierce Set 0 read 0). Armour has Add Armor Type (160);
  attacks have no equivalent. *Crucible catapult tower demo, round 2, 2026-11-09.*
- `xsEffectAmount` (Add or Set, value class × 256 + amount) can't add one either; the classes still read −1.
  Setting a tower's existing pierce attack to 50 by trigger works: it read 50, and each stone did 50 damage.
  *Round 3.*
- **A data mod can.** A Guard Tower with melee 50 and buildings 140 added to its attack list (genieutils-py) read
  0/50/140 in game, and its catapult stones hit an elephant for about 46 (its melee armour taken off). *Round 3,
  rerun with the data mod picked.*

## Ruins, the Monument and artifacts (Return of Rome)
*Crucible ruins and artifacts test, 2026-11-09.*
- King of the Hill's monument trickles (221-224, which tech 151 sets to 1) pay the owner of the Monument (826)
  about 0.8 of each resource a second, but nothing for owning Artifact Ruins (52), even though both carry
  resource storage 14.
- Artifacts can't garrison: Relic Carts (159) wouldn't enter a Barracks with garrison type 127 (every category).
  Their unit class (1, artifact) matches no garrison category.
- Units: the AoE1 artifact is 25 "Artifact" (graphic 8369 "Artifact (Idle)"), with no garrison task; 44 is the War
  Chest; 159 is a "Relic Cart" with AoE2's relic look (graphic 647); 944 and 1304 are Relic Carts with the artifact
  look, hidden in the editor.
- A data mod copy of the Monument with the Artifact Ruins' graphic, icon and name earns the monument trickle just
  like the Monument (about 0.8 of each a second), including after it's captured from Gaia: the way to make
  "ruins" that trickle. An XS rule that pays per `xsGetObjectCount(p, 52)` also works, without a data mod.
- Garrison checks the unit's class, not just its task: with the villager's garrison task (action 3, class 3) and
  a Barracks at `building.garrison_type` 127, the artifact (class 1) still won't enter, but copies switched to the
  infantry (6) or priest (18) class garrison. `xsGetGarrisonedUnitIds` then sees them.
  But Gaia copies in those classes join player 1 at the start of the game (map revealed), while the real artifact
  stays Gaia until reached. Owned copies still capture the real artifact on contact.
- The per-unit Capture setting (`capture_flag`: -1 default, 0 never, 1 once, 2 multiple times, 3 never/Gaia
  aggressive; scenario format 1.59+) decides that. With 1 (Once), even the real Gaia artifact joined player 1 at
  the start; with 0, 2 or 3, none of the three did, class copies included. On contact: with 2 (Multiple Times)
  all three were captured, so a garrisonable copy placed with flag 2 acts like a real artifact. With 0 the copies
  stayed Gaia (the real artifact was captured anyway). With 3 the infantry copy turned hostile and attacked, and
  the priest copy, attacked to 0 HP, never died.
- **Verified in play (crucible run, 2026-11-23):** Gaia Artifact Ruins (52) are captured on contact, and an XS rule paying
  per `xsGetObjectCount(p, 52)` each second works. A copy of the walking artifact (944) switched to the priest class
  (18), with each building's garrison type given the priest bit (8) and capacity at least 1, garrisons in buildings
  (placed as Gaia with capture flag 2, it is captured on contact). Garrisoned, it is still listed by
  `xsGetPlayerUnitIds(p, type, arr)`, and `xsGetGarrisonedInUnitId` on it returns a container (>= 0, in a Town Center
  and in a Barracks). But `xsGetUnitType` of that container never mapped to the building's type (109, 12...), so the
  type-keyed boost didn't start. Matching the container's id against `xsGetPlayerUnitIds` of each building type
  works: the boost turned on for a Town Center and a Barracks, and the discount applied to villagers and clubmen.
- A building's work rate (13) speeds up both its training and its research. Set it on every age look of the
  building (`xsEffectAmount(0, id, 13, rate, p)`) and it applies to all of that player's copies: 1.5 and 2.0
  gave 150% and 200% (verified on RoR's Barracks).

## Porting units from AoE2 into Return of Rome
*Crucible port test, 2026-11-09.*
- Chronicles civs and units are in AoE2's main data file (units from 2101), sprites in the shared graphics folder.
  RoR reads sprites from that folder, so a RoR data mod can add AoE2 and Chronicles units without copying art.
- RoR keeps AoE2's unit ids but reuses some slots (38: Knight / Cavalry), and about a third of the graphic ids point
  at other sprites: copy the unit's graphics, sounds and linked units (dead unit, projectiles, the alternate form in
  genieutils' `nothing` field) and renumber those whose RoR entry differs. Ported units then animate, attack, shoot
  and die correctly.
- **A data mod can bring tech icons of its own** (RoR): ship copies of `modes/Pompeii/widgetui/icons.json` (icon
  number -> material, under "Techs") and `morematerials.json` with new entries: a number past RoR's last, a
  "GlobalTextures" TextureDef pointing at a PNG under the mod's `modes/Pompeii/widgetui/textures/`, and a "Texture"
  MaterialDef. The trigger effect **Change Technology Icon** (quantity = the number) shows the picture, and swaps it
  mid-game as often as wanted; the same number set as the tech's `icon_id` in the data showed RoR's default scroll
  instead. A DDS (DXT5 from Pillow) was only tried as a data icon. *Crucible icon probe, 2026-11-20.*
- `icon_id` indexes RoR's own icon set (no fallback to AoE2's icon files): an AoE2 id shows the wrong portrait, a
  Chronicles one (past RoR's set) shows black.
- Mutually exclusive techs: each tech's effect disables every tech in the set (command 102), as Chronicles does. But
  costs are paid at queue time, so a player can queue two and get both.
- A tech cost in a spare resource (e.g. 30, which a civ can start with) is ignored: not shown, not charged, doesn't
  block queueing.
- Chronicles-style exclusivity (red cross on hover, the other blocked while one researches) doesn't happen in RoR,
  whatever the tech type (0, 9 or 33 tried). Disabling the others by script (`xsEffectAmount(cModifyTech, tech,
  cAttributeDisable, 0, p)`) when one is queued didn't block them either. Only the disable on completion works.
- Ported units' alternate forms (Immortal melee/ranged) come across once genieutils' `nothing` field is followed
  (0 means none).

## AoE2 unit tasks and effects in Return of Rome (data mod)
*Crucible mechanics test, 2026-11-09.*
- Work when copied onto RoR units or ported: HP transform (task 158), AoE2's Mule Cart as a movable drop site (task 153,
  plus a dropsites.json entry and the cart listed in every villager job unit's drop sites).
- Tech effects work: spawn unit (7: unit, building, count), enemy attribute multiply (25), team resource (11, the
  player included).
- Tech effects verified in RoR (2026-11-10): food cost (attribute 103, add), population room on a Town Center or tower
  (attribute 21, the first resource storage, which is population on both), armour and attack as class × 256 + amount
  (attributes 8 and 9, also on a whole class), farm food (resource 36, add). RoR's buildings are a new unit each age
  (Market 84, 116, 137): an effect on one building id stops at the next age; follow the upgrade-unit (3) commands.
  Multiplying the research time resource (86, type 6) has no effect; setting it (type 1, e.g. 1/1.3) works.
- A RoR civ's bonuses are only in its tech-tree effect (beside the tech disables that make up its tree) and its
  team-bonus effect; units and starting resources differ only in graphics. Emptying the tech-tree effect and setting
  team_bonus_id to -1 gives a civ no bonuses and every tech (verified 2026-11-10). The architecture style is the civ's
  icon_set (0 Egyptian, 1 Greek, 2 Babylonian, 3 Asian, 4 Roman); Stone Age buildings look alike, temples show it.
- Don't work in RoR at all: aura (155) and loot (154). Not when copied onto RoR units, and not on AoE2's own units ported
  whole (Centurion, Camel Raider, the Chronicles Hoplite's phalanx). Extra spawn (156) works.

## Unit fire modes and economy tricks (Return of Rome)
*Crucible unit test, 2026-11-09; all verified.*
- Multi-shot (Chu Ko Nu): Total Missiles (102) and Max Total Missiles (107) 3, Secondary Projectile (65) an arrow; by trigger.
  Spread (Kipchak): the creatable's projectile spawning area (data only).
- Mangonel-style: Projectile (16) a catapult stone, Blast Width (22) 1, Blast Attack Level (44) 2; by trigger.
- Manual mode switch: unit trait 8 and the alternate unit in genieutils' `nothing`, both ways (data).
- Automatic attack by target: charge type 6 with a charge projectile (125) and charge target (162); settable by trigger
  (copied from AoE2's Fire Archer: max 20, event -4, type 6, target 191).
- A charge-type-6 projectile fires at the unit's current target and obeys its minimum range: it's not a separate
  close-range weapon (tower test, 2026-11-09).
- But a charge projectile's own max range extends what the unit engages: a tower with a boulder normal attack (range 2,
  no minimum) and an always-ready arrow charge projectile (its own range 2-6) throws boulders at close enemies and arrows at
  far ones (verified, three charge settings: event 4/6 target 127, event -4 target 191). Recharge 10 keeps it ready. Trait 8 mode switching does not work on buildings: no switch button.
- Player resource 33 ("Effect Function Number") switches hard-coded civ functions: 50 = Khmer farmers (no drop-off).
- XS `xsGetUnitProperty`/`xsSetUnitProperty(id, cUnitAttributeHeld, ...)` reads and empties what a villager carries.
- A unit can cost a spare resource (AoE2's mercenaries use 214), unlike techs; effect 11 gives it to a whole team.

## Map tricks (Return of Rome)
*Crucible map tricks test, 2026-11-09.*
- Don't block building placement: Flags or other objects with "can be built on" 0 (visible or not), and an overlay
  layer (tile `layer`) of an unbuildable terrain. The layer is visual only.
- **An unbuildable strip that looks like anything**: base terrain Rock 1 (40), Quicksand (46) or Bogland (101) with the
  wanted look as the tile's overlay `layer` (verified 2026-11-09: nothing could be built on it).
- Formations: Task Object with action type 18 (line) or 19 (box), then a Move with `issue_group_command`, marches the
  group in formation (verified).
- A safe zone works by XS: a 1 s rule setting each unit's `cUnitAttackable` from its position (0 inside the square, 1
  outside) kept units inside from being attacked by an army with a Stone Thrower. A looping trigger doing Enable
  Unit Attackable by area then Disable for the zone leaked (units inside took damage). Unattackable doesn't stop
  splash from attack-ground (verified 2026-11-09): pair it with fast regeneration and high armour for units inside.
- A resource pile's amount: XS `xsSetUnitProperty(id, cUnitAttributeHeld, v)` works; Modify Object Attribute 21 on a
  Gaia gold mine didn't.
- Several decision popups at once stack on screen (the first can hide under the menu buttons) and stay open; picking one
  doesn't close the others.
- **Elevation counts from 1 in the editor**: a tile's `elevation` 4 in the file shows as 5 in the editor, 0 as 1
  (seen 2026-11-13).

## Techs at runtime (Return of Rome)
*Crucible shop tests, 2026-11-10.*
- A tech can start on no building (research location -1) and be put on one mid-game by the trigger effect *Change
  Technology Location* (technology, object_list_unit_id_2 = the building, button_location); it appears there and
  researches normally (verified).
- XS `xsSetTechName(tech, player, text)` and `xsSetTechDescription(tech, player, text)` rename a tech's button and tooltip
  live, text built at runtime ("Stable boons (" + n + " left)"); the checker rejects a string in the second argument.
- A starting age above Stone researches some techs for free: an Iron Age start had Nobility (cavalry +15% HP) and Axe.
  Check stats from a Stone Age start.
- A researched tech doesn't come back, even with the data's repeatable flag set; but the trigger effect *Enable/Disable
  Technology* (enabled 1) brings a researched (or disabled) tech back, ready to research again (verified 2026-11-10).
- Giving a building a trainable unit adds a gather-point button at row 3, column 1 of its panel (button 11). A free
  dummy unit still needs population room.
- Two percentage HP effects stack multiplicatively (Nobility x1.15 then a x1.15 boon: 125 -> 144 -> 166).
- **An upgrade (effect command 3) doesn't make new units**: the old ones take the new unit's stats under their old id
  (Clubmen researching Axe stay 281 with the Axeman's stats; a building stays 12 with the Age2 Barracks' look, so units
  still train "at 12"). So an effect aimed at the upgraded unit alone (Axeman 531) misses them: aim at the whole line
  (531 and 281), as RoR's own bonuses do (Macedonians: 93, 358, 359). A villager bonus by class worked, a +HP boon on
  the Axeman alone didn't. *Crucible run, 2026-11-18.*
- **A unit switched off by trigger stays hidden when an upgrade brings it**: with Composite Bowman (492) disabled by
  *Enable/Disable Object* at the start, researching Composite Bow (upgrade 24 -> 492) left no Composite Bowman button
  at the Archery Range. Don't lock units only an upgrade brings (crucible `run_rules.upgraded`; the fix awaits a
  playtest). *Crucible run, 2026-11-24.*
- **Nor does a tech's enable (effect command 2) undo it**: with Catapult Trireme (420) disabled by trigger, researching
  Trireme with Catapult (which enables 420) left no button at the Dock (nor Juggernaught, its upgrade); Improved Bowmen
  went missing the same way. Switch such a unit on by trigger once its tech is researched (crucible
  `run_rules.tech_enabled`; awaits a playtest). *Crucible run, 2026-11-24.*
- **Tech 408 is Spies whatever the data says**: a crucible boon appended at id 408 showed in game with Spies' name and
  help text and a price per enemy villager, not its own. Skip 408 when appending techs (crucible
  `DataMod.RESERVED_TECHS`). *Crucible run, 2026-11-24.*
- RoR's Shallows (4) and Beach (2) are passable to both land units and ships (terrain restrictions 7 and 13); docks
  stand on shallows. Tell land from water by the restrictions, not the terrain's name. *RoR data, 2026-11-24.*
- **A free tech with research time 0 is researched by the game itself** as soon as it's available: that's how RoR's
  hidden enablers work (Chariot at the Stable, Small War Ship at the Dock: all time 0). A crucible hub button at 0
  researched over and over at once (every upgrade past its maximum, and "Begin" won the mission). 1 s is the floor.
  *Crucible hub, 2026-11-18.*
- **A building given to a player (Change Ownership) keeps the age look it had**: the player's age techs don't upgrade
  it (AoE's long-standing rule, the user's observation). Replacing it with the next age's unit (Replace Object) fixes
  the look but **loses its buttons**: RoR's units train at the Age1 building (the Barracks, 12), and the age upgrade
  keeps that link while a replaced Age2 Barracks (498) trains nothing. So crucible replaces only houses; a working
  building is removed and created anew for the player on its tile (unverified that it then ages). A building whose maximum HP was set per unit
  (`cSetUnitAttribute`) also seemed to miss its owner's age upgrade; setting it per type for that player (`cSetAttribute`)
  let it upgrade. *Crucible run, 2026-11-18.*

- **A tech's cost stops at 0**: Add Technology Cost taking it below 0 leaves it at 0 (a -90 on a 60-gold cost read 0).
  Two percentage cuts each added from the base cost (as RoR's own bonuses do) make the tech free once they pass
  100% together. *Crucible boon check, 2026-11-21.*
- XS reads data values live, per player, after a tech: `xsGetObjectAttribute(player, unit, attribute, class)` (armour
  and attack by class; costs per slot with Amount First/Second/Third Cost, 174-176), `xsGetTechAttribute(player, tech,
  cTechCost, resource)` and `xsPlayerAttribute`; all 1,200 values a boon run changed read as expected the tick after
  `xsResearchTechnology`. `xsGetTechAttribute(..., cTechResearchTime, -1)` reads -1: give the research location
  index (0). *Crucible boon check, 2026-11-21.*

## Adding buildings in a data mod
- **A data mod can add a new building** that villagers build: a copy of an existing unit appended to every civ's
  unit list (genieutils-py), with its own id, `enabled` 1 and a train location at the builder (118). A Catapult Tower
  (a Guard Tower copy with the Stone Thrower's attack) built and fired. An upgrade-only building (the Ballista Tower)
  becomes buildable the same way. *Crucible tower build test, 2026-11-09.*
- The build page comes from the building's interface kind (2 economic, 10 military). On the military page, slots 5
  and 10 showed; 14 and 15 didn't (AoE2's highest used slot is 13, the Castle).
- Names: the build button shows the copied unit's text (it read "Guard Tower"). The built tower showed the name of
  string 7079, which RoR uses for "Ballista Tower" even though its tech is called "Catapult Tower". A new unit
  needs strings of its own (unverified how a mod adds them).
- **A data mod's strings work for a new unit's name** (`language_dll_name`, ids from 7,100,000 in
  `key-value-modded-strings-utf8.txt`): the built tower showed it. *Crucible siege towers, 2026-11-25.* **Its build
  button's tooltip is the build text's id + 20000**, as in RoR's own table (306335 "Build Ballista Tower", 326335
  its tooltip with <cost> and stats): with only a new build text (`language_dll_creation`) the button showed no name
  or description at all (playtest 2026-11-26); with the copied unit's build text it showed that unit's tooltip.
  The mod now ships the +20000 string too (unverified in game).
- Villagers don't build RoR's Town Center (109) itself (it has no train location) but RTWC1X (621; 617, 484, 597 by
  age), named "Town Center", on the economic page's slot 11, whose stack unit is 109: it finishes as the Town
  Center. Tech 115 ("shadow gb->tc", needing 33, the Government Center) switches it on. A lockdown that disables
  every trained unit catches it. *Data reading, crucible 2026-11-23.*
- **Population room on buildings already standing** (data reading, 2026-11-23): room is a building's first resource
  storage (type 4, mode 4: given when finished, taken back when it dies), so raising it (attribute 21) only reaches
  buildings finished afterwards: a Town Center room boon did nothing for the starting Town Center. RoR's
  Urbanization does both: +4 on every House's storage, and resource command `(1, 4, -1, 51, 4)`, room + 4 times
  resource 51, which each finished House adds 1 to (its second storage). Crucible gives Town Centers and towers a
  counting storage in spare resources 104 and 105 (unused by any RoR unit or effect) the same way; whether the
  counted command works on them in game is unverified.
- **A building's buttons can fill a second page: buttons 21 to 35.** With techs on buttons 1, 5, 15, 16, 20, 21,
  25, 30, 35, 36 and 40, page 1 showed 1, 5 and 15 plus a "more" arrow in slot 10; clicking it showed 21, 25, 30 and
  35. Buttons 16 to 20 and 36 up never showed. So a paged building gives up slot 10 on page 1 to the arrow (14 there,
  15 on page 2). Unverified: what a tech on button 10 does then, and how page 2 goes back. *Crucible check "pages",
  2026-11-26.*
- **The villager has no such pages.** Test houses on buttons 14, 21, 30 and 35, with interface kind 2 or 10, never
  showed: the build pages looked vanilla. Its two pages are the interface kinds', each holding slots 1 to 13.
  *Same check.*
- The Tool Age's Dock techs, Light Transport (1) and Small War Ship (3), have no research time: they're enablers the
  game researches by itself (they enable units 545 and 539). The Dock's buttons start at the Bronze Age.

## Combat settings (Return of Rome, per unit with Modify Object Attribute)
- Mechanics test (2026-11-09): Regeneration (109, HP per minute) works on units and buildings, in and out of combat.
  Damage reflection (118) reflects melee only, and weakly. Area damage (115) needs a blast width (22) and works on
  ranged and melee attackers. Bonus damage resistance (24) works. Dead unit (57) can leave a live unit (Horse Archer
  -> Bowman worked; Camel Rider -> Broad Swordsman didn't). Charge (59 max, 60 recharge, 61 event 1, 62 type 1)
  gives a charged first hit; type 3 adds its charge but didn't splash.
*Crucible combat test, 2026-11-09; some units strayed out of their lanes.*
- Blast Width (22) 3 on a Stone Thrower: targets 2 tiles from the impact were hit.
- Minimum Range (20) 0 on a Ballista: it hit an adjacent enemy; the unchanged one didn't.
- Projectile Unit (16) swapped on a Catapult: it fires the new projectile (a ballista bolt showed as a bolt) with
  its own damage. A projectile given Movement Speed ×3 and Projectile Arc 0 flew fast and flat, like a cannon shot.
- Maximum Range (12) 3 on a Hoplite (melee, no projectile): it attacked from range.
- Friendly Fire Damage (119) doesn't stop friendly fire, in any form: one unit or the whole type, 0 or 0.01, or on
  the projectile (friendly fire test, 2026-11-09). The attribute reference calls it the "blast damage multiplier to
  non directly targeted units". The documented switch is Blast Attack Level (44): base 0-3 plus flags 4 "damage
  enemy units only", 8 "ignore friendly fire", 64 distance falloff, 128 narrow cone (ugc.aoe2.rocks, attribute 44).
  RoR's data uses 6, 10, 34, 66 and 138.
- **No friendly fire: Blast Attack Level + 4.** Level 6 (2 + "enemy units only") on a Stone Thrower (one unit) and on
  every Catapult (Modify Attribute) left friendly units untouched while splash still hit enemies. Level 10 (+ 8,
  "ignore friendly fire") did nothing in RoR. *Friendly fire test round 2, 2026-11-09.*
- Trade Food/Wood/Stone Percent (251-253) work: at 25 each, a 24-gold trade paid 13 gold and 3 of each (about half
  the setting each). The trade boat's panel still shows only gold.

## Garrisoned arrows
- In RoR, raising a tower's Maximum Total Missiles (107) from 1 to 6 doesn't make garrisoned villagers add arrows,
  and only villagers can garrison in towers. *Crucible data mod test, mission 3, 2026-11-09.*
- What AoE2's data has and RoR's lacks (data files compared, 2026-11-09):
  - towers: Maximum Total Missiles 5 (RoR 1);
  - Secondary Projectile Unit 505 (RoR −1; 505 exists in RoR's data);
  - garrison type 11, villagers, infantry and priests (RoR 1, villagers only).
  - Units: garrison firepower, archers 1 and villagers −2.5 (RoR 0 for every unit).
  All are trigger attributes (107, 65, 30, 130).
- **Garrison arrows work in RoR by trigger:** with a tower's Maximum Total Missiles 6, Secondary Projectile Unit 505
  and villagers' garrison firepower 1, each garrisoned villager added an arrow. *Crucible mission 3, 2026-11-09.*
- RoR's soldiers have no garrison command for buildings: their only garrison task (action 3) aims at transport
  ships (class 20). AoE2's archers and infantry also have one aimed at buildings (class 3). Tasks live in the data
  file, so only a data mod adds them. The crucible test mod copies the villager's task onto foot soldiers
  (unverified in game).

## Triggers: training
- A building can train a unit it normally doesn't with triggers alone: Enable Object for the unit, then Modify
  Attribute on it, Train Location (42) set to the building and Train Button (43) set to a free slot. Scouts trained
  at the Barracks in RoR. *Crucible data mod test, 2026-11-09.*

## AI scripts
- RoR buildings exist once per age look (Academy 103/105/18/19 for Ages 1-4); AIs build the Age1 base, and the
  Town Center by 109 (the engine places its foundation, 621). *Trojan War playtest, 2026-11-03: an AI given 18
  never built an Academy.*
- Scenario-embedded AI scripts (custom AI on a player) load in Return of Rome. A rule with about 40 actions
  fails to load with "AI Script Error ... ERR6002: Rule too long"; the game's own scripts never exceed 16 facts
  or 32 facts and actions in a rule, which the checker enforces. *RoR playtest, Trojan War, 2026-11-03.*

## XS
- `xsEffectAmount(cSetUnitAttribute, unitId, attribute, value, player)` changes one unit (verified with regeneration 109,
  2026-11-09: a per-unit, out-of-combat-only regen). Don't call it on a unit at 0 HP: the game crashed the moment
  such a unit died (it still passes `xsDoesUnitExist`).
- Techs from XS (RoR data mod, 2026-11-10): `xsEffectAmount(cModifyTech, tech, cAttrSetLocation, building, p)` and
  `cAttrSetButton` put a tech with no location onto a building's button, where it researches.
  `xsEffectAmount(cDisableTech, tech, cAttributeDisable, 0, p)` removes the button, but `cAttributeEnable` doesn't
  bring it back, nor does `cModifyTech, cAttrSetState, cTechStateReady`; the trigger Enable/Disable Technology does.
  `cAttrSetLocation -1` doesn't take a placed tech off its building.
- One unit's HP from XS (RoR, crucible_run, 2026-11-17): `xsSetUnitProperty(id, cUnitHitpoints, hp)` sets its current
  HP, and 0 destroys it (a wall fell to rubble, no crash); `xsEffectAmount(cSetUnitAttribute, id, cHitpoints, 1, p)`
  sets its maximum, so a 1/1 HP building can't be repaired up. Both on the first tick of an `active` rule.
- `xsGetUnitProperty(id, cUnitHitpoints)` reads a building's current HP: it counted down to 0 as Clubmen attacked a
  Barracks. *Crucible check, 2026-11-23.*
- Transports by trigger don't land (RoR, crucible check, 2026-11-23): a Light Transport made by Create Object, filled
  by Create Garrisoned Object (transport type in an area, units type 2), then sent by the Unload effect, or by Task
  Object, to a beach tile put nobody ashore; nor did XS `xsTaskUnits` with Unload (9), Ungarrison (13) or Default from
  out at sea (the Legion stand-in had the immobile AI). Loading works both ways: Create Garrisoned Object, and
  XS `xsSetUnitProperty(unit, cUnitGarrisonedInId, transport)` on a unit made on land (it carried 3).
  The xs-check docs list
  `cctionTypeUnload` for the Unload task, but the game has no such constant (XS Error 0172): use 9, the trigger
  ActionType numbering (UNLOAD 9, UNGARRISON 13).
- Transports from XS (RoR, crucible check, 2026-11-23): Light Transports made by `xsCreateUnit` and loaded by XS sail
  where `xsTaskUnits(ids, cActionTypeMove, pos)` sends them, under the immobile AI or none. At the shore none landed:
  task 9 (Unload), 13 (Ungarrison), or setting each passenger's `cUnitGarrisonedInId` to -1, nor the trigger Unload
  effect. What works: fake the landing (RoR-Reimagined Egypt 5): create the party on the beach (a known unit type)
  and remove the passengers (`xsSetUnitProperty(id, cUnitHitpoints, 0)` kills one inside: it shows dying in the water).
- `xsGetUnitType(id)` didn't give the unit's type, twice: a Barracks or Town Center (the type never matched 12 or
  109), and a garrisoned Clubman (`xsCreateUnit` of the result made nothing). Keep types known instead.
- XS embedded in a Script Call effect (the parser's XS trigger) compiles and runs, including
  `rule` blocks. *Smoke test: chat line at t=0.*
- Script Call messages compile in trigger order and XS requires definition before use, so the
  shared XS trigger must be the first trigger (`Ctx.flush_xs` does this).
- Int literals are limited to 9 digits. *xs-check, matches engine.*
- `xsGetRandomNumber*` gives different values on every fresh start, both in campaigns and in standalone
  scenarios. So XS randomness is usable for rolls (unlike the Random civ setting in campaigns).
  *RNG probe, 2 fresh starts each, 2026-10-31.*
- `xsCreateFile` writes `<profile>/profile/<scenario file name>.xsdat` for a standalone scenario, but
  `<campaign name>.xsdat` when the scenario is played inside a campaign, so all missions of a campaign share
  one file. `xsWriteInt` writes raw little-endian int32. *Smoke test + civ probe campaigns, 2026-10-31.*
- **XS file I/O, both ways** (AoE2 skirmish scenario, 2026-12-08, `aoe2-scratch` probe):
  - Writes: `xsWriteInt` (int32, negatives fine), `xsWriteFloat` (float32), `xsWriteVector` (3 float32),
    `xsWriteString` (uint32 byte length, then UTF-8 bytes; an empty string is just the 0 length). 80 KB in one go
    was fine.
  - `xsCreateFile(true)` appends: one block at start, then a sample every 10 s, all in one file.
  - XS runs for **one more tick** as the game ends: a `highFrequency` rule polling `xsGetPlayerInGame` wrote one
    record at the end, never a second. So write everything in that first record.
  - **Who won: `xsGetVictoryPlayer()`** in that end tick. It gave 1 when player 1 won (`i r winner`) and 2 when
    player 1 resigned (1v1 against an AI, 2026-12-08). The other signals fail: `xsGetPlayerInGame` turns false for
    both players in the same tick, winner too; a Player Defeated trigger fired for the player who resigned, but not
    for the AI beaten by `i r winner` (the game had stopped first).
  - `xsGetTime()` counted seconds here (7 and 9 at games ended about that many seconds in), not milliseconds.
  - XS writes non-ASCII as UTF-8: the AI name "Hernan Cortéz" came out with `c3 a9`.
  - Reads: `xsOpenFile("name")` opens `<profile>/profile/name.xsdat` by its **bare name** (no extension). A file
    written outside the game (int32, then uint32 length + UTF-8) read back exactly, "é" included. So an outside app
    can hand a scenario data through a file.
  - Lobby: `xsGetPlayerName` gives the lobby names (the AI's name too), `xsGetDifficulty` (4 on Easiest, as the
    constants say) and `xsGetVictoryType` (0 Standard) the lobby settings. `xsGetPlayerCivilization` gives the civ
    actually played: with Random in the lobby it read 25 and 2, already rolled by the first XS tick. Ids are the
    data's civ numbers: Vietnamese 31, Bohemians 39 picked in the lobby read as 31 and 39.
- XS chat/print output does not appear in `logs/<session>/MainLog.txt`.
- `xsChatData("... %d", value)` substitutes the value. *Smoke test results message.*
- Melee units against walls (RoR, crucible walls check, 2026-11-21): an attack-move never picks a wall, so melee units
  facing a closed wall, or a target walled in all round, stand at it until killed. `xsTaskUnits(ids,
  cActionTypeDefault, position, wallId)` makes them attack a piece, but once it falls they go on to the next piece
  beside the gap rather than walking through. `xsGetUnitMoveTarget` reports no point for a unit on an attack-move.
  An XS wall-breaker was tried and dropped: the fix is maps without closed walls.
- `vector(...)` takes float literals only; build one from variables with `xsVectorSet(x, y, z)`. *xs-check.*
- XS has no unary `!`: write `(x == false)`. *xs-check.*
- `xsGetRandomNumberLH(low, high)` with a `low` above 0 doesn't start at `low` (RoR, crucible_run, 2026-11-21): towers
  set to `xsGetRandomNumberLH(40, 76)` percent of 125 HP came out at 5-43 HP (4-34%), as if it returned 0 to
  `high - low`. Always roll from 0 and add the low end yourself: `low + xsGetRandomNumberLH(0, high - low + 1)` for low
  to high inclusive. `xsGetRandomNumberLH(0, n)` gives 0 to n-1.
- A player left with only walls and towers is defeated ("Allies defeated." in chat), even with conquest victory off.
  Keep such a player in the game with some other building (crucible gives it an unattackable house out of the way).
- With every other player defeated the game ends in victory, whatever the victory settings: in crucible's hub
  (everyone allied, Custom victory) buying every upgrade handed over all of the tier players' buildings and units,
  and the hub was won at once (playtest 2026-11-23). Keep each such player a building that produces (a Barracks):
  houses alone don't keep a player in the game.
- DE's XS has `int xsCreateUnit(objectId, playerId, vector location, bool foundation, bool playCreatedSound, bool
  checkCollision)` and `int xsGetDifficulty()` (`cDifficultyEasiest` 4, `Easy` (the menu's Standard) 3, `Moderate` 2,
  `Hard` 1, `Hardest` 0, `Extreme` -1). Both compile; not yet confirmed in a RoR game. *xs-check's function table.*

## Players and victory
- **Losing a mission on purpose**: there's no "declare defeat" effect, and declaring another player the winner also
  wins it for that player's allies. Killing everything of the player's (Kill Object over the whole map) loses the
  mission. *Crucible campaign without its data mod, RoR, 2026-11-17.*
- A player who owns only Houses is defeated immediately; if that is the only enemy, the other
  side wins at t=0 even with victory condition Custom. Use the `anchor` block. *Smoke test.*
- A computer player with the game's default AI **resigns** once it judges the game lost (frontier
  M3: it resigned after one camp building fell), which ends trigger-driven missions early. The
  compiler now gives players 2+ "None AI" unless the spec sets `players.<n>.ai`. *Frontier playtest, 2026-10-30.*
- **"None AI" still explores**: it's a script with one empty rule, so the default strategic numbers stand and the
  player's idle villagers wander off exploring (RoR campaign, crucible hub, 2026-11-17). The parser's "Immobile AI"
  (`ai: immobile`) sets the explorer, gatherer and attack numbers to 0; crucible uses it (unverified that it stops it).
- **An active player with no units gets a starting town** (a Town Center and villagers, placed by the game) and plays
  it: set `active_players` to the highest player who owns something. *RoR campaign, crucible hub, 2026-11-17.*
- Civilization `RANDOM` (stored as `RANDOM-CIV`, the same value the editor writes and the parser's blank-scenario
  default) is only resolved by the **scenario lobby** (Single Player → Scenario), which rolls a civ at launch;
  Restart keeps it. **Inside a campaign, `RANDOM` and `FULL_RANDOM` always become Britons (civ 1)**, in every
  new campaign too, so random civs aren't available in campaigns. Set every civ explicitly; the compiler warns.
  *Editor-saved scenario compared field by field + civ probe in 3 campaigns (XS read civ id 1), 2026-10-31.*
- `random_faction` works as the replacement: civ name, unique unit in a building, disabled units and bonus
  applied; with `store_key` the pick was saved (bank `faction = 2`) and loaded in mission 2.
  *Factions playtest, 2026-10-31.* To re-roll a saved pick, delete the key: `bank_set(campaign, {}, delete=["faction"])`
  with the game closed.
- Allied shared vision without Writing: the effect Set Player Visibility (41), source and target players, state 0
  (visible), both ways. *crucible_run, RoR, 2026-11-17.*
- `cUnitAttackable` 0 (XS, per unit) stops targeted attacks on buildings but not splash. Splash spares a unit whose
  Blast Defense Level (45) is below the attack's Blast Attack Level (catapults 2; RoR's buildings are 2-3, units 3,
  trees 0): at 0, set on the invulnerable player's types (`xsEffectAmount(cSetAttribute, type, cBlastDefenseLevel, 0,
  p)`), catapult splash spared them (verified 2026-11-17).
- Setting player 1's `REVEAL_MAP` resource (203) to 2 at start reveals the whole map with no fog; 1 = explored.
  *Frontier/probe playtest, 2026-10-31.*

## Triggers
- Timer conditions on triggers enabled at start fire at that game time (waves at 20 s and 50 s
  logged at exactly t=20/t=50). *Smoke telemetry.*
- Display Timer with message `"Survive: %d"` shows the remaining seconds. *Smoke test.*
- Objective text shows a player's attribute as `<Attribute Name, player>`, with the attribute named as the game's lists
  name it: `<Relics Captured, 4>` showed player 4's resource 7 (set by `xsSetPlayerAttribute`); `<Gold Storage, 4>`,
  `<Gold, 4>`, `<Relics, 4>`, `<Relics Collected, 4>` and `<Gold Amount, 4>` stayed as typed. A trigger variable
  can't be shown, so keep a count in a spare player resource. *crucible_run, RoR, 2026-11-17.*
- `create_object` + `attack_move` over the spawn area sends spawned units to the target. *Smoke
  test: all 7 wave units engaged and died.*
- Create Decision shows a two-option popup; Decision Triggered fires for the chosen option. *Smoke test.*
- Modify Attribute quantities are integers unless the attribute is stored as a float (speed, rate
  of fire, work rate...). `MULTIPLY HIT_POINTS by 1.5` became "multiply by 1" — no effect. The
  trigger layer now rejects fractional quantities on integer attributes. *Smoke test.*
- Modify Attribute HIT_POINTS ADD 15 on ARCHER took effect in game. *Smoke replay, user-confirmed.*
- Modify Attribute POPULATION (110) is a whole number in triggers: `SET -0.5` on every villager type (the value
  RoR's Logistics tech uses for infantry) left villagers at 1 population. *RoR-RI playtest, 2026-11-07.*
- A Return of Rome scenario must be saved the way the RoR editor saves it: data set list [11] (FileHeader) and
  the DataHeader's 9 unnamed bytes all zero (the parser's default starts with 1). With that first byte at 1, a
  converted mission ended in victory the moment the last enemy was defeated, whatever its victory settings;
  zeroing it alone stopped it. With AoE2's data sets, saved games from a campaign of such scenarios wouldn't
  load ("Package has no dependencies, can't determine data set"); [11] fixed it. *RoR-RI probes against the
  user's own scenario and Ascent of Egypt 3 saves, verified in game 2026-11-08.*
- `remove_object` by unit type over an area (Gaia forage bushes, object state alive) removed nothing; on
  `selected_object_ids` it works. *RoR-RI playtest, 2026-11-07.*
- `task_object` MOVE with `selected_object_ids` and queued (`queue_action`) waypoints drives player-owned
  carts along a route on their own, but the player can still select and stop them, so the `escort` block
  now disables selection by default. *Frontier playtest.*
- A looping `objects_in_area` + `remove_object` (`max_units_affected: 1`) + `change_variable` counts arrivals
  one by one correctly. *Frontier playtest: the count carried to mission 2 exactly.*
- Create Decision followed by a stored answer carries into the next mission. *Frontier playtest.*
- Several `create_object` effects at the same tile place only **one** unit ("+4 Men-at-Arms" gave 1).
  Give each unit its own tile with the `spawn` helper. *Crucible playtest, 2026-10-30.*
- `create_object` doesn't create a **building** over anything standing on its footprint: a Gaia berry bush under a
  Granary's spot meant no Granary at all. Clear the spot in the map. Removing a building and creating one on the same
  tile works a second later. *Crucible playtest, 2026-11-19.*
- **Change Object Caption** shows its text over a building (by area + unit type, or by object id) and can be changed
  again mid-game. A real line break makes more lines, in a trigger's caption and in one written in the map; a
  written `
` shows as is. Tags like the objective's (`<Relics Captured, 1>`) are **not** filled in, set once or
  set again. Flags (Gaia's or the player's, in the map or by trigger) show no caption. The text is fixed per effect:
  XS has no caption function, so a live count takes one effect per value. *Crucible caption probe, RoR,
  2026-11-19.*
- A looping trigger with the condition **Research Technology** fires every second for as long as the tech stays
  researched: count a purchase once by resetting the tech in the same trigger (Enable/Disable Technology on, then off).
  *Crucible hub, 2026-11-19: levels were counted twice when the reset came a second later.*
- **Enable/Disable Technology (on) skips the tech's prerequisites**: techs disabled at the start and switched back on
  could be researched before their age. Switch one on only once its prerequisites are researched.
  *Crucible run, 2026-11-19.*
- A Create Decision with an empty `message_option2` shows a single button. The popup stays up until it's clicked, so
  "claim victory whenever you like" is one decision asked once. *Crucible playtest, 2026-11-19.*

## Known parser issue (AoE2ScenarioParser 0.9.8)
- Modify (Object) Attribute on Population (110): the parser lists 110 as an integer attribute, so -0.5 is cut to -1 and
  only the integer field is written; aoe-editor's fraction guard refuses it. Forcing -0.5 into the float field doesn't
  help: **the game truncates a trigger's 110 too** (tested 2026-11-09). Half a pop slot works by XS,
  `xsEffectAmount(cSetAttribute, unitId, 110, -0.5, player)`, by RoR's Logistics tech (Government Center), or in a
  data mod (resource storages 4 = -0.5, 11 = 0.5, 19 = 0.5, like AoE2's Karambit). Logistics only affects units made
  after it.
- Modify Object Attribute on Attack (9) or Armour (8) must use `armour_attack_class` and `armour_attack_quantity`. Putting the
  encoded value (class * 256 + amount) in `quantity` saves a file the parser can't read back (seen 2026-11-09).
- Effects on float-valued attributes (Modify Attribute / Modify Object Attribute on work rate, friendly fire, minimum
  range...) store the value in `quantity_float`. **Writing 0 works** (the file holds 0.0), but **reading one back
  returns −1**: the parser's Effect constructor does `quantity = _quantity_float or quantity`, and 0.0 is falsy, so
  it falls back to the integer field, which is −1 for these effects. So opening a scenario and saving it again turns
  such a 0 into −1. Scenarios built in one go are unaffected. *Found 2026-11-09 by reading the raw section values
  of the crucible combat test (quantity_float 0.0, quantity −1). Not yet fixed in aoe2ed or reported upstream.*

## Campaign bank (Store / Load / Delete Key Value)
*Verified with the kv_* test campaigns, 2026-10-19.*
- Values are int64 per campaign, stored in `profile/Player.nfp` as `PKEY:<campaign>:<key>`.
- They persist across game restarts. They are scoped to one campaign, and standalone scenarios get the default.
- The bank is not directional: any mission reads any key. Store overwrites; there is no history.
- Load Key Value returns the effect's quantity when the key is missing.
- Replaying an earlier mission asks "save your choices?"; answering No discards that visit's stores.
- Works in Return of Rome too.
- Full hub/run loop works in a generated campaign: currency earned in a run is stored, loaded as
  Gold in the replayed hub, perks bought there are stored, and the next run applies them (starting
  resources, Town Center HP). Winning and losing a run both end correctly. *Crucible playtest, 2026-10-30.*
- Open: whether stores survive a mission that ends in defeat or is quit mid-way. `run_end`
  always ends in victory to sidestep this.
