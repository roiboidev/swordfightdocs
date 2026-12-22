# Conceptual Overview

Swordfight!! is made with the Unity Engine because of its ability to export to and support many platforms. The browser version is built using WebGL.

This document is intended for those who are familiar with the game but new to the working in this environment. By the end of reading this you should have a high-level overview for your specific task.
# Topics

- [What Goes Into a New level](#what-goes-into-a-new-level)
- [Design Philosophy](#design-philosophy)
- [Organization](#organization)
- [Codebase](#codebase)
# What Goes Into a New level
Every level of Swordfight!! has the following:
- An enemy with unique abilities and behavior
- A map and environment fitting the character theme
- Custom music for the encounter
- Pixel art sprites for the enemy, healthbar, and environment
- Higher resolution character art for the level select screen
---
# Design Philosophy
If you have any interest of suggesting or implementing some design change to the game, this is worth reading.

By far the strongest aspect of Swordfight!! is that anyone can pick up the game and immediately get into it. When designing new features for the game, we want to make sure this goal does not get obstructed.
### Tenets
For the game as it is currently made, these are the core design tenets:
1. **Swordfight!! is quick to start playing.**\
	Being a browser game makes Swordfight!! really easy to start playing, without requiring a download to get into. The basic controls are simple and intuitive, and long tutorials are not strictly necessary to understand how to play (everyone skips the tutorial button anyway).
2. **Swordfight!! is easy to understand but hard to master.**\
	An extension of being quick to play, but requiring a little more depth created by the apparently simple mechanics. For example, moving on a 2D space may be simple, but the task of managing distance with an opponent requires a bit more active thought.
3. **Swordfight!! is designed to support multiple input methods.**\
	Unlike many games, it was made from the beginning to support both keyboard and mouse and touch controls. Many people who play our game are people looking for a mobile game on itch, and we should not neglect that demographic.
4. **Enemies are on a** (somewhat) **level playing field with players.**\
	Swordfight!! is meant to feel more like a a series of duels with competent rivals than a stand against some grandiose threat like most "boss battle" games. This rule has been broken before, but in general this means fighting against humanoid opponents is preferred to a giant monster.

### Limitations
These tenets evidently paid off in ensuring accessibility to a wide audience, but it comes with a unique set of design constraints. These include:
- **We cannot have any major form of progression requiring saved game data.**\
	Unfortunately, storing save data on browsers is too inconsistent. Data gets cleared every time the game updates or browser data is cleared. On mobile in particular, this data gets removed seemingly by random.
- **We cannot add many new buttons**.\
	This is due to our multiple input methods. One new button on keyboard is not too bad, but on mobile this stacks up quickly.
- **Difficulty must account for other devices**.\
	Swordfight!! is a lot harder on mobile than it is on PC. It's okay if a level is hard, but when making a new level you should be able to beat it on any platform.
- **We should not have extensive story or cutscenes.**\
	This gets in the way of people actually playing the game, and combined with the lack of save data we do not have a reliable way to track story progress. In addition, many of our players (and developers!) do not speak English so this keeps the game more accessible.

Many of these design constraints can be revisited in a more complete version of the game, such as for an App Store or Steam release, but at the moment this is not the main focus of development.

---
# Organization
This section goes over how things are organized in engine.
## Assets
Assets are organized into specific folders. For the most part, new files are added to the following folders:
- Audio
- Sprites (art assets)
- Scripts
- Scenes
See the references for more details on importing new assets into these folders.
## Scenes
- The **Start Screen** scene initializes player settings, weapon selection, and leaderboards. The level select on this scene leads to every level in the game, and every level leads back to this screen.
- Each **Level** is its own individual scene, containing copies of the player and the stage where the opponent(s) is on. It also has management scripts.
- **DontDestroyOnLoad** is a special type of scene that stays loaded the entire time the game is active, even when switching scenes. This is where many of the game's managers are kept during runtime, including scene change scripts, scripts that remember the player's keybinds, and the leaderboard scripts.

---
# Codebase
This section is intended for anyone directly interfacing with or modifying our scripts.

Swordfight!! is designed with the intention that both the player and enemies are on a level playing-field. In practice, enemies require a mechanical advantage to account for the player's skill and intelligence (and make for a better fight), but the code treats players and enemies as the same. Both are "Character" objects capable of using "Weapon" objects to attack.

There are a few main systems that are important to understand for familiarity with the codebase.
## Character
Character.cs is the most important class in Swordfight!!'s code. The base class handles a few primary functions:
- Health points and damage
- Movement and knockback
- Using weapons
- Counting toward overall team total

This class does not have any real behavior of its own. It is instead the base class for player and enemy scripts which pilot it around. Since both count as a *type of* Character, it allows for reusing certain elements.

For example, typically the player character is the only character on "Blue team" while all enemies are on "Red team," and the game ends when there is one team remaining. But this system *also* allows for having an NPC on the player's side (like Chess level), having a 3-way battle (like Dark Knight level), or having a free for all between NPCs (like the old title screen).
## Weapons
The weapon class is much like the character class in that it does not do much on its own but is extended by scripts that do.
Weapons as currently implemented receive two inputs.
- Directional input, either through the mouse position or joystick
- **Start/End use calls, which represent the start and end of a click or joystick hold**\
	This is important to know as this affects how attack patterns are executed. In general, an attack pattern starts with a click beginning and ends with a click ending for a designated weapon.
	
	Bows start charging at the start of a click and fire at the end of a click. \
	Swords only swing at the end of a click.

## Attack Pattern Cycle
EnemyTest.cs has the following loop for selecting and executing attacks.
1. Choose a random attack.
2. For that attack, get the corresponding weapon's Use Distance to know how far from the Target to be.
3. Walk to achieve the right Use Distance from Target (within Distance Margin error). If this takes too long, start over.
4. Start a "click" on the weapon.
5. Hold that click for the specified duration, while moving in the specified Relative Movement Direction.
6. Let go when duration hits 0.
7. Stand still for the specified recovery time.
8. Repeat the loop.
## Leaderboard
The leaderboard is an **external service** from danqzq, requiring an internet connection to work properly. Each level has its own unique leaderboard with its own id. Leaderboard entries are uniquely identified with the device they come from, but this identification chain breaks when the game updates. After this, if a player wants to submit a new time with the same name, they must ask us directly to remove their previous entry.

The service has been deprecated for most users, but Swordfight!! should still have support until 2028.