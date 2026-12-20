## Executive Summary

**Software Description**
This software is a 2D single-player combat video game for PC and mobile devices. The game's central components are its level select, combat system, and leaderboards. The currently published version of the game can be found on [itch.io](https://studio-19.itch.io/swordfight).

**Documentation Goals**
For end-users, this document set is intended to help fix common issues with installation or running the game on specific hardware. For new developers, this document set is intended to introduce the process of making new levels.

**Scope**
The end-user documentation will include installation and execution instructions for specific platforms, as well as information on specific settings, but **not** how to play the game. The developer documentation will provide task and reference information for interfacing with the existing codebase for the purposes of making new levels, but **will not** explain how all of the code works or how to change the system.
## Audiences
This document set is intended for two audiences.
**End-users** who use this documentation are those who would like technical help regarding the game. While starting up the game is relatively easy, we have observed technical issues on certain platforms, like the inability to go fullscreen mode on iOS devices or having tablets incorrectly identify the current platform as PC. The end-user documentation will simply provide task information on how to deal with these common issues.
**Developers** who use this documentation are likely not systems developers, and instead new developers getting acquainted with the codebase. This audience, while more technically proficient, may not be fully knowledgeable on how to use the game engine or how scripts are structured. These docs should provide enough information for this audience to create a new level that makes use of existing scripts.
## Proposed Documentation Set
**End-User Docs:**
- About Swordfight!! (Conceptual Overview): Gives a brief overview of the intended gameplay loop. Should not take up most of the reader's attention as the game should mostly speak for itself.
- Installation Instructions: Separated into categories based on platform
	- How to play: PC Browser
	- How to install: Windows/Mac./Linux
	- How to play: Phone Browser (plus fullscreen on iOS browsers)
	- How to install: APK (May include info/links to enabling Developer Mode)
- Common Fixes (FAQ):
	- Do I have to buy the game to download it? (no)
	- Joysticks not appearing on tablets -> change input in settings
	- Game is slow -> change graphics settings
**Developer Docs:**
- Conceptual Overview: Describes the systems of the game (eg. Character and Weapon scripts and inheritance) and what exactly goes into every new level (both assets and programming)
Tasks For Developers:
- Quick-Start Guide: How to get the workspace set up as a new user
- Creating a New Level:
	- Creating a new level scene
	- Creating a new weapon
	- Creating a new enemy and modifying attack patterns
Reference Documentation:
- Attack pattern data structure
- Character stats information
- Weapon stats information
- Asset Information (Formatting for art and music/sfx)

This may not be the finalized list.
## Deliverables and Schedule

| Date  | Documents                                      | Dependencies                |
| ----- | ---------------------------------------------- | --------------------------- |
| 12/19 | Draft Conceptual Overviews                     |                             |
| 12/20 | Draft End-User Tasks (Install / FAQ)           |                             |
| 12/20 | Draft Dev Reference Docs                       |                             |
| 12/20 | Draft Developer Tasks (Quick Start Guide Etc.) | reference docs              |
| 12/21 | Finalize Docs                                  | everything above            |
| 12/21 | Full Doc Set Launched                          | github pages/docsify set up |
