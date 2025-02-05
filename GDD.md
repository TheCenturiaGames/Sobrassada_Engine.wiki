# Game Design Document 
## The Hound of Ulster
### v0.1


## Overview
It’s common to include the GVD, to give the reader a basic overview of the game: genre, target platform, target audience…etc


## 3Cs
### Camera 
How the camera behaves (e.g., third-person, first-person, isometric) and movement style (e.g., smooth tracking, fixed). Details on camera controls, zoom, dynamic adjustments (e.g., repositioning during combat), etc... 

### Controls 
List of controls
|Action	| XBOX |	PS	| PC | 	…
| --- |
|Attack	| X	Square	Mouse Left	…
|Jump	| A	X	Space	
|Movement | 	Left Stick	Left Stick	WASD	
|…				

### Player Character 
A brief description/introduction of the player character(s): how the character should feel to the player while moving (e.g., grounded like Joel, heavy like Kratos, lightweight like Spider-Man). It also includes the expected player experience based on the movement and attack mechanics.

#### Playable characters
List of skins or other playable characters focusing on the following:
- **Introduction** Explain 
	- Brief introduction and how they fit into the game's narrative.
	- When is the character 1st introduced in the game (eg. specific levels, story moments…)
- **Character role** (What is their purpose or unique abilities within the game mechanics?)

#### Player actions == abilities
List and describe all of the mechanic featured in the game, including camera (only if necessary), scoring, goals, win / loss conditions etc.
- Walk, Run
- Behaviour
- List of Animations
- Sound
- Particles
- Jump
- Slide
- Collect
- Talk
- Crouch?
- Shoot
- Death
- …
#### Player stats
List and describe all of the player related stats e.g. health, ammunition, lives etc. How do these stats function in the game?


## Gameplay 
### Game modes 
Detail all of the different game modes, including its requirements. 
- Combat
	- Description – how works this game mode.
	- Win/Fail condition.
	- List required HUD elements 
	- …
- Drive
- Exploration
- Stealth
- ….

### Progression & flow 
Describe how the player progresses through the game and what the requirements are.
E.g. Progressing is structured in a linear fashion. Each level can award a maximum of 3 stars. The player achieves a star by collecting it in the level. To unlock the next level, the player needs to collect at least 1 out of a possible 3 stars.


## AI or Non-Player Characters (NPCs)
Describe all of the non-player characters in the game, including their appearances, their purpose in the game etc. For each group, define how they interact with the player and world (different states they can enter: wander, follow, patrol, etc…).
### General
AI states that can be perform by any NPC
- Stance
	- Behaviour
	- Animations
	- Sound
	- Particles
- Wander
### Crew 
Neutral towards the player.
- Flee
### Allies 
Follow or help the player in some way. 
- Follow 
- Range
### Enemies 
Regular enemies: list of enemies and their behave description
- Attack the player on sight.
- Patrol
- Melee 
- Range
### Bosses
- List of Bosses – perform specific behavior or movement  


## Game Story
### Briefing
### Script /Gamificated script
### Dialogues
### Barks
### …


## Level Design
### Metrics
Define the size for every element in game (doors, covers, space for combats…).
### Nomenclature
Define the name for the levels and for every element in the scene.
### Game World
Details on how the game is structured, and how the world is. It can be visually explained with diagrams or flow charts.
### First-Time User Experience (FTUE)
Tutorial – how the game introduces each gameplay or feature to the player
### Levels (LDD)
Breakdown description of each level, including what enemies, pickups, and other items are present. Details on the levels purpose in terms of progression and story. Give an estimated play duration, the time of day, music etc...


## Economy and Loot
There are 3 main systems in this game that use different types of economy:

### Health 
**Description:** Health is represented in integers. Maximum health is 5. Receiving damage from any source results in -1 health, and after being hit the player has 1 second of invulnerability.
Eating a mushroom restores 1 health. Using the Riastrad transformation completely heals up. The miniboss drops one heart, which doubles player's max health on pickup.

**Representation:** Stylized pips surround the riastrad meter. Getting hit drops one pip, healing up restores one pip. There are 5 pips above the meter. When picking up the miniboss' heart, 5 additional pips appear below the meter.

### Riastrad Charge 
**Description:** Riastrad ranges from 0 to 100, 0 being empty and 100 full charge. Any **basic attack** that connects will charge the riastrad meter by 5 (with enemies, destructible props, etc.).
Receiving damage from **enemies** will charge Riastrad by 10. 

**Representation:** A stylized gauge progressively fills with liquid whn gaining gauge. At full charge an angry face appears.
When triggering the transformation, a Black aura surrouds the meter. Then the liquid starts lowering during 5 seconds ultil it empties out and the transformation ends.

### Ultimate attack
**Description:** The ultimate attack meter ranges from 0 to 5, 0 being empty and 5 full charge. Killing enemies and destroying objects will give 1 charge of the attack.
When triggering the ultimate attack, the player will deal damage in a big AOE (area of effect) and the charge will deplete.

**Representation:** When killing enemies and destroying objects wisp particles will flow towards the weapon. When fully charged the weapon will glow, and leave a trail behind when the player moves around.


## Items

###Equippable (non-cosmetic)
**Main Weapon:** Found in the first level, the main weapon is automatically equiped on pick-up. It has the appearance of a lance made out of fish bones.

###Consumables
**Mushrooms:** Instantly heal the player character by 1 health when picked up. They glow.
**Miniboss heart:** A heart dropped by the miniboss in level 2-1. Doubles player maximum health from 5 to 10 on pickup.



## UI
### Menu
What you see on the screen while no-playing (pause, game over,…)
- Screen Flow– a flow chart showing how the player flows through each screen, and how each screen is linked together.
- Buttons – how they work and their different states.
- Wireframes (main menu, game over, credits etc.).
### HUD (Head’s Up Display)
What you see on the screen while playing
- Player stats
- Dynamic – enemy HP, damage…
- Mini-Map
- Mission indicators /notifications
- …
### UI for the Tutorial
What you see on the screen while playing the tutorial
- Pop-ups
- Notifications 
- Screens
- Etc,



## Sound
List all of the sounds and music in the game:
### Music 
The style, beat, rhythm, and tone of music played in all areas of the game.
### SFX 
UI related sounds for buttons and events, character related sounds such as the noise he/she makes when jumping over obstacles etc.