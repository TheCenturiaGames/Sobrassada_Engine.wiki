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
| Melee attack (**Gáe Bolg - Basic**)  | Left mouse click                                                         | Square button                                                   | Cross button                                                    |
| Range Attack (**Gáe Bolg - Ranged**) | Hold left mouse click + Choose direction with mouse + Release left click | Hold square + Choose direction with left stick + Release square | Hold cross  + Choose direction with right stick + Release cross |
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
What you see on the screen while no-playing (pause, game over,…)
- Screen Flow– a flow chart showing how the player flows through each screen, and how each screen is linked together.
- Buttons – how they work and their different states.
- Wireframes (main menu, game over, credits etc.).
### HUD (Head’s Up Display)
The game's HUD is minimalistic and located in the bottom left corner of the screen. It includes three elements: the health bar, the rage meter, and the ultimate attack cooldown indicator.
[Example 1](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615097554345&cot=14)

The health bar is shown as a broken chain over a wooden background, consisting of 5 links. Each time you take damage, one link is removed. However, defeating the miniboss restores the chain by adding 5 links back, making it whole again.
[Health Bar Example 1](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615097207027&cot=14), [Health bar Example 2](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615097952528&cot=14)

The rage meter appears as a liquid gauge that slowly fills with each attack on an enemy or object. Once it is completely filled, the meter glows and burns, indicating that the rage ability is ready to use. After activating it, the meter resets to empty.

The ultimate attack is indicated by a cooldown UI element. When enough time has passed, this element glows, signaling that the ultimate attack is ready to be used again.
[Rage Meter Example](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615097554345&cot=14)

The final boss features a two-stage health bar. Initially, the bar displays the boss's armor with a rock-like texture. Once the armor is completely depleted, the display immediately switches to show the boss's actual health. This bar is positioned at the top center of the screen.
[Boss Health Bar Example](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615099077563&cot=14)

### UI for the Tutorial
The tutorial UI is currently in a state where the player receives information about the mechanics through notifications. These show brief messages related to the action that needs to be performed, along with the icon of the key to press. Also, at the beginning of the level, the title appears as if it were Dark Souls in the middle of the screen. The health bar is still in process, but there is already an idea that could be implemented.

#### Design of the UI
The UI design must be related to the game; therefore, we have chosen characteristic elements of the Celtic style, such as borders (Cenefas in spanish), symbols, runes, typography, and colors that correspond to the types of materials and things commonly used in that era, such as wood (brown), stone (grey), nature (green), etc.
[Celtic Frameset Example 1](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615096938167&cot=14), [Celtic Frameset Example 2](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615096938561&cot=14)

##### **Title level** 
The design includes a large title for the level, followed by a design of Celtic runes and a related Celtic symbol underneath. In the tutorial level called “Lost Bull”, the setting is in mystical ruins where the nature’s bull was found. The chosen symbol is one associated with magic interconnected with eternity, the mystical and beyond. The typography should be Celtic too. The title appears in the middle of the screen and then disappears. The design is simple because so much detail is not needed to present the level. [Title Level Example](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615966203577&cot=14)

##### **Notifications of the mechanics** 
In the design of the mechanics notifications, they are presented on a diamond-shaped base, and in the top and bottom corners, we have added brown Celtic borders to represent wood. The background of the diamond is green because this color is widely used for decoration and also relates to nature. Inside the diamond, there is a message that displays the action the player needs to take, and below it, there is an icon representing the key that needs to be pressed
Also, inside the diamond, there is the symbol representing the tutorial, which is the triskel, using brown tones to contrast with the green of the diamond.

[Example Notifications 1](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615688088932&cot=14)
	


## Sound
List all of the sounds and music in the game:
### Music 
The style, beat, rhythm, and tone of music played in all areas of the game.
### SFX 
UI related sounds for buttons and events, character related sounds such as the noise he/she makes when jumping over obstacles etc.