This document is intended for those who are familiar with the game but new to the development team. Welcome! By the end of reading this you should have a high-level overview for your specific task.
# Topics

- [[#Design Philosophy]] (For everyone)
- [[#Codebase]] (For programmers, mostly)
- 

# Components of a level

Every level of Swordfight!! has the following:
- An enemy with unique abilities and behavior
- A map and environment fitting the character theme
- Custom music for the encounter
- Pixel art sprites for the enemy, healthbar, and environment
- Higher resolution character art for the level select screen
If you are on the team you are likely involved in at least one of these steps.
# Design Philosophy
Swordfight!! is a game meant to be easy to learn and difficult to master.

Swordfight!! is designed to be as widely accessible as possible. Unlike many games, it was made from the beginning to support both keyboard and mouse and touch controls. It is also a browser game, making it easy to get into without needing to download anything. Perhaps most importantly, it is simple and easy to understand.

This has evidently paid off in ensuring accessibility to a wide audience, but it comes with a unique set of design constraints. These include:
- **We cannot have any major form of progression** requiring saved game data.
	Unfortunately, storing save data on browsers is too inconsistent. Data gets cleared every time the game updates or browser data is cleared. On mobile in particular, this data gets removed seemingly by random.
- We cannot add (too many) new buttons
	This is due to our multiple input methods. One new button on keyboard is not too bad, but on mobile this stacks up quickly.
- Difficulty must account for other devices
	Swordfight!! is a lot harder on mobile than it is on PC. It's okay if a level is hard, but when making a new level you should be able to beat it on any platform.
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
- Start/End use calls, which represent the start and end of a click or joystick hold



ineedtokeeptypingineedtoikepeytpinginl
