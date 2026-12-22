# Creating a New Level
This should walk you through the process of creating a new level in the editor. It contains the following subtasks:

- [Create a New Scene](#create-a-new-scene)
- [Create a New Weapon](#create-a-new-weapon)
- [Create New Attack Patterns](#create-new-attack-patterns)
- [Additional Tasks](#additional-tasks)

**Prerequisites**: 
You must already have the project open in Unity. Check the [Quick Start Guide](Developer%20Docs/Quick%20Start%20Guide.md) if not. \
This guide assumes some familiarity with Unity.
## Create a New Scene

1. Navigate to the "Scenes" folder and duplicate an existing level with ctrl+D or copy and paste. "Dummy" and "Roy" are generally good options due to not having additional gimmicks to remove.\
	![Duplicate Scene](Images/Duplicate%20Scene.png)

2. Rename your new scene to an appropriate name and double click it to open it.

3. Locate the enemy of the stage in the hierarchy. This object usually has the same name as the name of the stage itself.

4. Right click and "Rename" to the antagonist of this new level.

---
## Create a New Weapon

1. Navigate to the Prefabs -> Weapons folder. This contains some base weapon types that you can choose from. Select one and drag it from the folder to the Hierarchy, onto the character you want to apply it to.
	As an example, we will use the Broadsword.\
	![Add Broadsword](Images/Add%20Broadsword.png)

2. Modify the stats and appearance of the weapon as you see fit. This somewhat depends on what weapon you chose to modify, but you might want to change values for attack damage, knockback, and speed. Notice that changed values have a blue bar beside them.\
	The **Target Distance** stat influences the approximate distance from their target enemies will try to use this weapon at. Modify this as needed.\
	![Heavy Sword Modifiers](Images/Heavy%20Sword%20Modifiers.png)

Note: You can also put the weapon onto the player, and in the Inspector, change the "Primary Weapon" or "Secondary Weapon" to the weapon you added. This can help for testing out new weapons before giving them to enemies, as they become controlled by your mouse clicks. Just remember to put it back on the enemy before continuing.

---
## Create New Attack Patterns

1. Access the enemy's Enemy Test Script in the Inspector. The bottom of this field will have a collapsible "Attack Patterns" field. Click to open it.

2. Click the minus icon until the list is empty.\
	![571](Images/Minus%20Icon.png)

3. Click the plus icon to add a new Attack Pattern. Drag in the weapon you just made into the "Weapon" field.

4. Modify other fields as needed. Reference the [Attack Patterns Reference](Developer%20Docs/Attack%20Patterns%20Reference.md) page for help filling this out.

5. Click the play button and see how the enemy uses your new attack!

Congratulations! You just made a Weapon and Attack Pattern. Add more to create a unique enemy and new level.

---
## Additional Tasks
These do not need to be done right away, but will need to be completed before the level is published.

- You will eventually need to change the "LevelInfo" object to have the new level's ID and leaderboard key. Otherwise beating this level will count for the old level's leaderboard.\
	![LevelInfo](Images/LevelInfo.png)

- If the level ever has a state where you can defeat all opposing characters but the level **should not end yet**, you can add a "Team Number Override" to the Battle Manager script in **EffectsController** (may be named GameController instead).
	
	Overrides have the following format:
	- The team affected, specified by color name (see [Character Stats Reference](Developer%20Docs/Character%20Stats%20Reference.md) for team names)
	- The number of effective members that team has
	
	For example, in the Hero's Party level, you first (spoilers) defeat all 4 members before the leader comes back for phase two. The total number of enemies you must defeat is **5**, which belong to team **Red**.\
	![BattleManager](Images/BattleManager.png)
