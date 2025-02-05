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
#### Combat
A real-time combat system featuring melee and ranged attacks, special abilities, and a dash mechanic.

Win/Fail Condition: The player wins by defeating all enemies in an encounter or completing specific objectives. Failure occurs if the player's health reaches zero.

Required HUD Elements: Health system for Cú Chulainn, special ability indicator, transformation bar meter, and boss health bar.

#### Exploration
The player navigates environments inspired by Irish mythology, interacting with it, solving puzzles, and uncovering a story.

Objectives: Find lore elements, solve puzzles, find mushrooms, destroyable objects and find the bull.

Required HUD Elements: Minimal HUD, with possible markers for interactable objects or locations.


### Progression & flow 
The game follows a linear structure with interconnected areas. Each section includes combat challenges, exploration, and narrative-driven events.

Progression: Cú Chulainn unlocks new abilities as he progresses, while also encountering increasingly difficult challenges, such as complex puzzles, traps, and stronger enemies.

Narrative: The story is guided by the Morrígan, who narrates key events throughout the journey. She offers insights, warnings, and commentary, shaping the player's experience of the world. Provides a constant presence as she follows Cú Chulainn in the form of a raven. The focus is on Cú Chulainn's predetermined fate as told by the Morrígan.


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
Describe all of the entities the player can interact with, such as powerups, weapons, collectibles... Also detail everything about each entity including its rules, behaviors and stats.
### Items
- Customizable (cosmetic)
- Equippable (non-cosmetic): weaponry
- Consumables
- …
### Currency
Describe what currency can collect the player in game and how can be spend.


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