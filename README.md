# Bastard Sword of the Stars

Current version: 5.0

- [Bastard Sword of the Stars](#bastard-sword-of-the-stars)
  - [Credits](#credits)
  - [Recent Fixes](#recent-fixes)
    - [5.0](#50)
    - [4.0.6](#406)
    - [4.0.5](#405)
  - [Major Rules Changes](#major-rules-changes)
    - [The technology tree](#the-technology-tree)
    - [Weapon changes](#weapon-changes)
    - [CnC](#cnc)
    - [Ships](#ships)
    - [Armor](#armor)
    - [Shields](#shields)
    - [Cloaking](#cloaking)
    - [General](#general)
    - [Orbital bombardment](#orbital-bombardment)
    - [Planetary Invasion](#planetary-invasion)
    - [Orbital Stations](#orbital-stations)
    - [World Growth \& Colonization](#world-growth--colonization)
    - [Artificial Intelligence](#artificial-intelligence)
    - [Drones](#drones)
    - [Flag Ships](#flag-ships)
    - [Trade](#trade)
    - [Racial Affinity](#racial-affinity)
  - [Configuration Options](#configuration-options)
  - [External Links](#external-links)

## Credits

Much appreciation to all of the authors of various mods, contributors to BSOTS, of every variety along the way!

| Author         | Contributions                                                                                                       |
| -------------- | ------------------------------------------------------------------------------------------------------------------- |
| Mordachai      | The core design, coordination, and bulk of data file changes (aka Alpha Centauri).                                  |
| Warcat         | 3D modelling of tech tree, ship sections, and some turrets; plus ideas and help & feedback throughout this process! |
| Foraven (Rayp) | FRB Mod - Inspiration, balance, ideas, and AI generated ship-names.                                                 |
| R2dical        | Hi-res Planets, Skybox, and Nebula effects; plus his AI thread in forums on AI modding.                             |
| BlueInstinct   | Combined Mod - GUI face lift ideas & art (might integrate more later!)                                              |
| Okim           | ACM Mod - Some 3D turret models, artwork, and general ideas & proof of concept.                                     |
| Eleahen        | Custom maps I love to play on!                                                                                      |
| pRev           | Ultimate Starnames collection.                                                                                      |
| Valerian       | Non-flashing note indicators.                                                                                       |
| Drages         | Icon art & ideas.                                                                                                   |
| Zern           | Bug fixes and assistance with long-term maintenance.                                                                |

## Recent Fixes

### 5.0
Start a new game for this version. The tech tree has changed, so older saves may not work properly.

**Trade and freighters**
- Trade is back for Humans, Hivers, Liir and Tarkas as well as the Morrigi. FTL Economics unlocks freighters, trade routes and trade stations. The Zuul still cannot trade.
- Each trade route takes up to 5 freighters (was 1), and income is paid per freighter: 5,000 for a small freighter (was 10,000) and 15,000 for a Mega (was 10,000).
- Only the Morrigi can build the big freighters, Mega and Q-Mega (formerly Q-Ship).
- New ship: the Q-Small, a small freighter with four more light turrets and one more medium gun. It is unlocked by its own new tech, Q-Small Construction.
- Known issue: the Q-Mega is set to earn 15,000, but it is classed as a destroyer, so it probably earns 5,000.

**Colonization**
- The Colonizer section now costs 900 maintenance (was 300). The Zuul still pay 300.
- New ship section: "Colonizer, Suspended Animation", for every race except the Zuul. It needs the Suspended Animation tech, carries five times the colonists, costs 300 maintenance, and its build price is 40% higher. It replaces the Suspended Animation option on the normal Colonizer.

**Maintenance and ship costs**
- Section descriptions now show their maintenance cost.
- All stations cost 5,000 maintenance. Most were 10,000, and a few ranged from 0 to 100,000.
- Small freighters and Local Patrol ships cost 200 (was 300), and the Mega freighter costs 2,000 (was 3,000).
- Bridge maintenance now depends on the type of bridge instead of being the same for all. AI, standard and Battle bridges are cheaper on destroyers and cruisers; Strafe, Deep Scan, Barrage, Assault, Deflector, Reflector, Energy Absorber and Cloaking bridges cost more.
- AI bridges cost 2.5 times the standard bridge to build. That is much cheaper than before on destroyers and cruisers, and more expensive on dreadnoughts for most races.
- Fixed the maintenance of the Hiver Constructor II (now 2,500) and the Human "Battle, War" cruiser section (now 3,000).

**Weapons**
- Point Defense Phaser: range 1,000 (was 575) and 25% more damage.
- Point Defense Pulsed Phaser: range 1,200 (was 1,000) and 15% more damage.
- Triple Plasma, Fusion and Antimatter Cannons, including the polarized versions, do 20% more damage to ships.
- Huge Stormers and Huge AP Stormers cost 10,000 (was 5,000).
- Corrected prices: Dual Fast Multi-Warhead Missile 24,000 (was 8,000), Spinal Heavy Antimatter Cannon 25,000 (was 7,000), and Dual Heavy Phasers and Dual Heavy Pulsed Phasers 15,000 (was 45,000).
- Corrected prices: polarized dual and triple cannons and the Triple Plasma Cannon cost a third of what they did.
- Fixed the Dual Medium Autocannon, whose ship and planet ranges were swapped.

**System Killer**
- Appears from turn 200 (was 150), only on maps with at least 100 systems (was 50), and has 100,000 health (was 140,000).

**Computer players**
- Corrected the damage estimates the AI uses to choose weapons, so it should make better choices.
- The AI can now research the Advanced Emitter and more of the dual beam weapons.
- Morrigi bio-war ships are on the AI list for attacking planets.

**Other fixes**
- Morrigi heavy and bomber drones, and the minelayer drones of every race, now use weapon positions that exist on their models.
- Fixed the turning limits of four guns each on the Morrigi Escort and Electronic Warfare cruisers.
- The Implosion Mine, Corrosive Missile and small missile techs now point to the right entries.
- Fixed the hit effect of the Point Defense X-Ray Beamer and the engine sound of the System Killer.
- Fixed the odd size of the atmosphere texture for ideal Hiver planets.
- Fixed a missing quote in the Fast Missiles description that could hide the text after it.

### 4.0.6
- Improved icons for Photonic Torps I, II and III
- Changed all DN sections except "Dominator" to use Standard Large mounts instead of Projectors due to bug where other "huge" class weapons were not available
- Fixed planet range of bal_auto_heavy weapons

### 4.0.5
- Fixed Hiver Triple Barrel Huge Turret model (H/T @Zern)
- Dumbfire rockets and stormers should be able to fire normally again (H/T @Zern)
- Nerfed range, accuracy and damage of autocanons (H/T @Zern)
- Normalized police ships speed to 120 (H/T @Zern)

## Major Rules Changes

### The technology tree
- Is substantially reorganized to make it more interesting and add new technologies and options to the game.
- Pace of technology acquisition in the middle and late game is slowed compared to vanilla.
- Racial technologies are always researchable by that race (e.g. Tarkas always have access to Living Steel.)
- Fusion, and even more so Antimatter ages, are much more expensive tiers, forcing players and AIs to explore more options in the current age rather than trying to "rush antimatter."
- There are many finishing touches added to the tech tree to make it more self-explanatory and easy to learn.
- There is a full tech-tree map included with this mod in the root folder so you can see what techs are where, and what prerequisites they each require, and which techs are core, and which are random.

### Weapon changes
- There are a wider variety of weapons: Missiles, lasers, phasers, energy cannons, disruptor bolts, emitters, etc.
- Weapons generally have longer ranges than in vanilla SOTS.  So battles begin further out and can take on a more epic feeling to them (hundreds of missiles swarming accross the empty expanse towards your fleet even before you've noticed your opponents ships).
- Most weapons have comparable firepower to vanilla.  However, there are exceptions.
- Most weapons technologies are NO LONGER core.  They're random.  Each race is guaranteed to get at least one major weapons technology line.  Everything else is random, or salvageable.
- Using smaller weapons in larger mounts offers NO additional barrels.
  - e.g. a pulsed laser cannon in a medium mount supplies exactly one small pulsed laser cannon.
- There are explicit techs to unlock turrets with multiple barrels for various weapons systems.
- This effectively DOUBLES the firepower of a given mount (you must redesign your ship to take advantage of this technology).

### CnC
- Is completely revamped.
- Each CnC tier is available for any sized ship.
- So you can control the same number of ships with basic CnC destroyer as basic CnC cruiser.

### Ships
- Are tougher.
- It takes longer to build them, and will tie up your worlds with construction duties longer.
- This will reduce your income, as well as force you to have to build up your fleets proactively, instead of reactively.
- With intelligent management and judicious use of retreat, you should be able to keep your ships alive much longer.
- Repair is available in fission age, and there is a destroyer version of the repair ship.
- Ship Yards (formerly Repair Stations) offer a +25% ship construction rate bonus.

### Armor
- Two levels of deflectives
  - Good against ballistics
- Two levels of reflectives
  - Good against pulsed lasers and beamers
- Fusion age opens up two levels of hull reinforcements
  - Makes your hulls stronger
  - Does not offer any special defenses against lasers or ballistics
  - Can be combined with armor

### Shields
- There are two lines of shields plus the hemispherical shields:
  - Two levels of "quick-recharging" shields, which offer fast shield cycles but a quarter of the protection of heavy shields.
  - Two levels of "heavy" shields, which offer slow regeneration cycles but four times the stopping power of the lighter version of shields.

### Cloaking
- Is available relatively early.  You have been warned!

### General
- You start with standard civilian / support ship construction, and can add "Combat Construction" and "Large Construction" and "Huge Construction".
- You don't have to get large or huge construction for improved or advanced CnC (due to new CnC rules).
- Huge construction require fusion technology to unlock, but does not require "Combat Construction" nor "Large Construction."
- Many of the specialized sections for standard, large, and huge combat ships are technologies that must be researched before they can be used.

### Orbital bombardment
Is majorly nerfed.
- You can still do it, but it's pretty ineffectual in the early game.
- Towards Antimatter it's more effective, but you'll risk destroying the worlds in the process.

### Planetary Invasion
- Plays a more core role in conquest due to the nerfed bombardment, essentially, invasion is more efficient in many cases.

### Orbital Stations
- Are somewhat cheaper, require less maintenance, and are available earlier in the game.
- Depending on the conditions of the games you set up, you should be able to build up your core worlds more extensively into fast-ship production centers or trade hubs.
- Each station requires 750 million Imperial plus 1k civilian population.
- You are still limited to 4 stations per world, maximum, subject to total population at each world.
- Deep-space constructors appear early in the industrial tree.
- There are destroyer construction ships you can design and build which are slower at building compared to their larger cruiser sized cousins, but are available much earlier in the game.

###  World Growth & Colonization
- Homeworlds are no longer unique - they just start at a full 200 infrastructure.
- All worlds can grow to 200 infrastructure if they are unmolested long enough.
- However, it takes 1 year (game turn) per point beyond 100.  So after an additional 100 years, any given world can grow to become a "Trantor" or "Earth".
- Zuul do not get this feature - they must expand rapidly or they will be dealing with enemies who are extremely well established (although conquering such worlds will aid them as any other).
- Population growth factors are slower than in vanilla.  This will also slow world-growth, and give a longer period of time in which they are vulnerable for most races (Zuul, and to a lesser extent, Hiver, will see little change due their natural high reproduction rates).
- DE colonizers are slightly better than in vanilla in order to reduce micro-management a bit.
- Suspended Animation unlocks a separate colonizer section that carries five times the colonists for a third of the maintenance.

### Artificial Intelligence
- Is wickedly more expensive.
- This increases the time you will be forced to spend researching it, and thus increases significantly your risks of getting an AI rebellion.
- They are organized in such a way that you can research whichever one becomes available to you directly, without having to be forced to always start with AI Research (which vanilla refers to as "AI") - hence if you unlock AI Fire Control first, then you can start there.
- There is no guarantee of any particular AI techs opening up.  All are random, but there are multiple avenues to each one.

### Drones
There are two additional types of drones:
- Torpedo Drones
- Mine Layer Drones

### Flag Ships
- You can build multiple flag ships once you've research Flag Command.
- They are horribly expensive, however, so you're not guaranteed to be able to afford even one.

### Trade
- Freighters, trade routes and trade stations are available to every race except the Zuul, who have no trade ships.
- Only the Morrigi can build the big freighters (Mega and Q-Mega).
- The Q-Small is a small freighter with four more light turrets and one more medium gun, for every race that has freighters. It has its own tech, Q-Small Construction.
- Each trade route takes up to 5 freighters, and each freighter earns its own income.
- Commerce raiding is still disabled.

### Racial Affinity
- Hiver: mines, drones, COL, missiles (esp. standard and small), ballistics (esp. bursters), armor, stealth, plasma torpedoes
- Humans: lasers, missiles, emitters, drones, photon torpedoes, heavy beams
- Liir: lasers, plasma cannons, emitters, quick shields, energy torpedoes
- Morrigi: drones, COL, beamers, heavy beams, plasma cannons, disruptor torpedoes, disruptor & deflector shields, cloaking
- Tarkas: ballistics, missiles (esp. corrosive & nanite), armor, heavy shields, gluonic torpedoes
- Zuul: beamers, combat beams, missiles (esp. corrosive & nanite), disruptor torpedoes, disruptor & deflector shields

## Configuration Options
I have included a couple of alternate game options (these are under TechTree folder):
1. MasterTechList.tech (also in MasterMasterTechList.tech)
  - This is the standard tech tree starting in the fission age.
2. MasterTechList (100% Chances).tech
  - This is the same tech tree, but every race can research all possible technologies (as if you rolled every possible tech you could).
  - Cost is normal, so you still start in the fission age as normal.
3. MasterTechList (All Tech).tech
  - This is really for debugging purposes: you start with every tech already researched.
4. MasterTechList (End Game).tech
  - Similar to all tech - it's as if you researched all tech available to you (but normal chances for any given tech).
5. MasterTechList (Fusion Age).tech
  - This gets you started as if you'd just researched Fusion power.
  - You start with any fission age technology that you rolled (normal chances).
  - This is a great "get the game rolling faster" option if you give everyone say 5 worlds to start with and maybe 2-5m cash.
6. In order to use an alternate tech file - you just need to backup your current one, and then copy the contents of the one you want into MasterTechList.tech
7. To restore to the standard BSOTS tech tree, either use your backup, or copy the contents of "MasterMasterTechList.tech" to "MasterTechList.tech"

> Warn: Do not change your tech file during a game!

Make sure you stick with the same one for the duration of a game.
If you really want to switch around, make sure you have the correct file installed as "MasterTechList.tech" when you load and play any specific game (same one you used to create the game with).
If you switch them up, your game will become very odd, and you may crash the game.

## External Links
You can still mod the special effects using Kerberos' Apollo editor:
[Apollo Fx Editor](url=https://www.mediafire.com/file/uotqxbabczk5dpz/Apollo.7z/file)

And you can still use the Mod Manager (place it in same folder with the game binary, and then execute it instead of the normal game launch):
[Mod Manager](url=https://www.mediafire.com/file/dl5vjexx29z3dmd/modmanager.zip/file)