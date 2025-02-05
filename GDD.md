# Game Design Document 
## The Hound of Ulster
### v0.1


## Overview
It’s common to include the GVD, to give the reader a basic overview of the game: genre, target platform, target audience…etc


## 3Cs
### Camera 
#### Characteristics

The game features a third-person, top down camera with an orthographic projection. 
To give the artists more options in their design by showing tiles from two sides, a panning angle of 45 degrees is used.
The tilting angle is set to be 45° to ensure a good compromise between a good perception of the space around the player while not losing the top down characteristic.
The tilting angle is subject to change and might be refined after playtesting. Everything is developed in a way to support future changes of this angle.
The projection width is 20 meters.
For in game cutscenes and depending on different parts of the level, the projection width can change dynamically.

Characteristics overview: 
- Third person
- Top down
- Parallel projection
- Panning angle: 45°
- Tilting angle: 45°
- Projection width: 20 meters

#### Movement style
By default the camera follows player by showing him in the middle of the screen. 
To enhance how the game feels the following adjustments to this behaviour are made during play: 
- If the player moves in a certain direction, the camera moves ahead of the player by a certain amount to show more of the path ahead
- If the player moves to a confined space the projection width decreases to show more detail, in the same the projection width increases in large open spaces and during boss battles
- When the player solves puzzles, the camera is fixed to the puzzle space and does not move with the player. This effect ends either when the puzzle is solved or the player goes to the 
edge of the screen. Then the camera pans back to focus the player. 
- All adjustments are applied with smoothing to avoid instant changes in camera movement. 

#### Additional effects
When certain attacks hit the ground the camera vibrates. <span style="color:red">**(TODO Specify which attacks can cause that)**</span>.

### Controls 
List of controls for the main character.

|                                       | PC                                                                       | Controller (PS5)                                                | Controller (Xbox)                                               |
| ------------------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------- | --------------------------------------------------------------- |
| Player movement                       | W (up)<br>A  (left)<br>S   (down)<br>D  (right)                          | Right stick                                                     | Right stick                                                     |
| Melee attack (** Gáe Bolg - Basic**)  | Left mouse click                                                         | Square button                                                   | Cross button                                                    |
| Range Attack (** Gáe Bolg - Ranged**) | Hold left mouse click + Choose direction with mouse + Release left click | Hold square + Choose direction with left stick + Release square | Hold cross  + Choose direction with right stick + Release cross |
| Finisher (**Gáe Bolg - Ultimate** )   | F key                                                                    | R2 trigger                                                      | RT trigger                                                      |
| Dash                                  | Space key                                                                | Cross button                                                    | A button                                                        |
| Pickup items / Puzzle                 | E key                                                                    | Circle button                                                   | B button                                                        |
| Rage (Ríastrad transformation)        | Q key                                                                    | Triangle button                                                 | Y button                                                        |
			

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
The menu will be made in a consistant style across all screens. 
A final style is not yet decided, the style that is implemented can be found [here](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764614921103632&cot=14).
The corners of every button is styled like described [here](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615099589015&cot=14) and [here](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615096938561&cot=14).
#### Flow chart
The flow chart describing all the connections between the different screen can be found [here](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615286229831&cot=14).
#### Buttons
All Buttons mentioned on the wireframes have the same implementation. A down and up graphic is required, the click is performed after the click is released from the button.
#### Wireframes
- [Main menu](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615934004937&cot=14)
- [Save menu](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615935151098&cot=14)\
The game saves section can be scrolled through. If an element is selected, the Load and Delete buttons are activated. If nothing is selected they are greyed out.
- [Death menu](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615939530231&cot=14)
- [Credits menu](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615936117873&cot=14)\
The repository, licences and upc buttons are links to the following destinations:
	- **Repository:** Link to our GitHub repository 
	- **Licences:** Link to the licence folder inside our repository
	- **UPC:** Link to our hosted website
- [Help menu](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615937361801&cot=14)\
The controls section can be scrolled through.\
The story document button links to a document inside our repository which contains the whole story (Optional, may not be implemented)
- [Victory menu](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615940769128&cot=14)
- [Pause menu](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615936634226&cot=14)
- [Loading menu](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615937759771&cot=14)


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