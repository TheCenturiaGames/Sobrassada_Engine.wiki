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
- Tilting angle: 30°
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
| Range Attack (**Gáe Bolg - Ranged**) | Hold right mouse click + Choose direction with mouse + Release left click | Hold square + Choose direction with left stick + Release square | Hold cross  + Choose direction with right stick + Release cross |
| Finisher (**Gáe Bolg - Ultimate** )   | F key                                                                    | R2 trigger                                                      | RT trigger                                                      |
| Dash                                  | Space key                                                                | Cross button                                                    | A button                                                        |
| Pickup items / Puzzle                 | E key                                                                    | Circle button                                                   | B button                                                        |
| Rage (Ríastrad transformation)        | Q key                                                                    | Triangle button                                                 | Y button                                                        |
			

### Player Character 
**CÚ CHULAINN**

**Introduction:** Cú Chulainn defies expectations. He’s not the hulking, brutish warrior many might picture but instead a wiry, youthful figure brimming with energy and sharp confidence. His lean frame masks a strength born of relentless training and an unshakable will. His design draws inspiration from traditional Celtic attire, infused with vibrant colors and modern stylization.
While his appearance might be unassuming, Cú is every inch the warrior destined for greatness. His fighting style is a testament to his skill. Flair—fluid, audacious, and imbued with a cocky charm, this fighting style reveals his self-assuredness. And yet, beneath the swagger lies a man of unyielding principles. Cú fights following his profound loyalty and unwavering sense of honor. His every action is driven by a fierce determination to uphold the ideals he believes in, even when the cost is high.
**How the character movement should feel:** when playing, Cú Chulainn should feel confident, powerful and agile, showcasing his demigod status, a mythical warrior with supernatural abilities.
**Movement experience:** lightning-fast reflexes and superhuman agility.
**Attack experience:** fluid, intense and immersive, balancing raw power with strategy.


#### Playable characters
**CÚ CHULAINN**
- **Introduction**  
	- Cú Chulainn is the main character, a hero demigod on a quest for honor stained with tragedy. 
	- As the main character, he is the first character introduced in-game, at the beginning of the tutorial.
- **Character role**
	- His objective is to retrieve the mystical brown bull that has been stolen. To achieve this he'll face both mythical and human enemies that get in his way. 
	- His abilities center around his mastery of the Gáe Bolg spear and his Ríastrad mode, a berserk state that enhances his raw power.


#### Player actions

**ANIMATION STATE FLOW**
<figure><img src="https://cdn.discordapp.com/attachments/1318320185714937926/1334910492938080297/image.png?ex=679ee886&is=679d9706&hm=8753f356ef81636d237ef2e44e86aa5d01a0ef022458f8ff89e6bd4b3c39ecb6&"></figure>

Note that in Ríastrad Mode your HP can’t decrease, and thus the “0 hp” condition cannot be met.

**DEFAULT  MODE**

**Movement**
- **Idle**
	- **_Behaviour:_** In Default Mode, Cú Chulainn stands tall with a relaxed but ready posture, his weight slightly shifted onto one leg. His breathing is steady, showcasing his battle-readiness even in stillness.
	- **_List of Animations:_** Idle, animation of the character unmoving in a fixed pose, showing up only his breathing.
	Sound: Minimal and subtle, slight breathing or the slight sound of his feet stirring the ground.
	- **_Particles:_** Very subtle dust-like particles near his feet that occasionally stir with his breathing.

- **Walk, Run**
	- **_Behaviour:_** In Default Mode, his walk is measured and assured, exuding confidence with each step. When running, his agility shines—his movements are swift, efficient, and balanced, as if every motion is an extension of instinctual battle prowess.
	- **_List of Animations:_** Walk, Run.
	- **_Sound:_** Footsteps on different surfaces, the slight rustle of his clothes, and a slight huff while running.
	- **_Particles:_** Small dust clouds that kick from the ground as he moves, particularly on rough or loose terrain like dirt.

- **Dash**
	- **_Behaviour:_** Invulnerable dash with cooldown. While dashing, the character cannot take any damage from enemy sources. [Example](https://media.discordapp.net/attachments/1318320185714937926/1334229250999451749/dash.gif?ex=679f1112&is=679dbf92&hm=defa7ab38fc5420744ba2fdfd837179e63c82c638ac90b8473ea8eeb5229cf9e&=&width=467&height=310).
	- **_List of Animations:_** Dash.
	- **_Sound:_** A sharp “woosh” of cutting air, plus a brief skidding sound upon landing.
	- **_Particles:_** A faint after-image of Cú that showcases his path, plus dust particles depending on the terrain.

**Attack**
- **Basic**
	- **_Behaviour:_** Releases a normal thrusting attack that can easily reach enemies. Consecutively, the character forms a stance and performs a 360 horizontal slash around itself. 
	- **_List of Animations:_** Basic Attack.
	- **_Sound:_** A sharp thrusting sound. If the attack connects, an impact sound occurs.
	- **_Particles:_** A faint white trail follows the path of the spear during the attack, dissipating as the strike finishes.

- **Ranged**
	- **_Behaviour:_** Upon executing the attack, the spear is thrown towards the enemy. On impact, the spear damages the enemy. The spear then returns to the hand instantly.
	- **_List of Animations:_** Spear throwing.
	- **_Sound:_** A sharp “woosh” of cutting air as the spear is thrown. On impact, a thundering impact sound is played. On the return of the spear, another woosh sound is played, but with the attack of the sound first played in reverse to add a supernatural feel.
	- **_Particles:_** A white trail following the spear both on the launch and the return.

- **Ultimate**
	- **_Behaviour:_** When activated, the spear is nailed to the ground, releasing a wave of emerging barbs, sweeping nearby enemies with a torrent of spectral magic dealing damage with knockback effect. The direction of the ability would be 360 degrees from the player. 
	- **_List of Animations:_** Ultimate, emerging barbs.
	- **_Sound:_** Sounds of crashing waves after the attack hits enemies (like how waves crash violently against rocks) and the sound of a raging tsunami after being summoned. Alternatively, a volcano eruption can work. For every barb that emerges, a ground crash sound effect.
	- **_Particles:_** Light ripple particles.

**Other**
- **Receive damage**
	- **_Behaviour:_** When Cú Chulainn receives damage, he loses his stance for X seconds. After that time has passed, he recovers his stance.
	- **_List of Animations:_** Damage.
	- **_Sound:_** Cú Chulainn grunts from the pain.
	- **_Particles:_** Impact frame.

- **Fall**
	- **_Behaviour:_** When Cú Chulainn falls off the level, he maintains equilibrium and prepares for landing. Upon landing back onto the level, Cú Chulainn slightly crouches and immediately returns to his usual stance.
	- **_List of Animations:_** Fall, Land.
	- **_Sound:_** Wind sound effect for falling and a loud stomp upon landing.
	- **_Particles:_** Wind effect for falling. A circle-shaped wave of dust particles and purple magic particles on the landing spot.

- **Death**
	- **_Behaviour:_** When Cú Chulainn loses all his health points, he loses the game and dies.
	- **_List of Animations:_** Death, The Morrigan’s game over woosh.
	- **_Sound:_** A grunt as he falls to the ground, followed by a heavy thud as he hits the ground. The Morrígan’s game over woosh is a crow’s “caw” plus a sharp air-cutting “woosh”.
	- **_Particles:_** Dust particles as he hits the ground.

- **Respawn**
	- **_Behaviour:_** When Cú Chulainn dies, he reappears at the last savepoint with a fade in/fade out effect.
	- **_List of Animations:_** Respawn.
	- **_Sound:_** A crow’s “caw”.
	- **_Particles:_** Purple magic particles emerging from the ground up to his body.


**RÍASTRAD MODE**

- **General**
	- **_Behaviour:_** Temporary berserk state that grants the character greater strength and invulnerability. Cú Chulainn regenerates all his HP and cannot take damage and cannot die. When entering this mode, the character’s texture changes to a dark shadowy variation of his original colors. 
	- **_List of Animations:_** applied to all animations in this mode.
	- **_Sound:_** The player can hear fire ember sounds.
	- **_Particles:_** His body emits a fiery aura with golden orange embers and his eyes generate a trail when moving. 

**Movement**
- **Idle**
	- **_Behaviour:_** When on Ríastrad mode, the idle resembles more like a beast than a human; the breathing is ragged and frenetic, all body tense and ready to attack, a combat pose as a default pose to strike the enemies swiftly and quickly, his back is slightly curved, and his teeth are showing in a permanent snarl. Both legs are spread, his right leg a little flexed. [Example](https://mx.pinterest.com/pin/5066618329794106/).
	- **_List of Animations:_** Idle, animation of the character unmoving in a fixed pose, showing up only his breathing. 
	- **_Sound:_** The sounds Cú emits in this mode are the sounds akin to a wild beast. Growls, snarls, and huffs resembling those of a wolf. 
	- **_Particles:_** Beneath him appears an impact spinning circle with the same color as the embers.

- **Walk, Run**
	- **_Behaviour:_** When on Ríastrad mode, the walk and run circles are still two legged, but with his back curved slightly, he walks aggressively like a caveman (center of gravity a little lower ) and with quick steps. When he is running, his center of gravity gets a little lower and his steps get a wider arch after each one, shortening distances and making him quicker. [Example 1](https://www.youtube.com/watch?v=mP93YcbQfeg) and [Example 2](https://i.pinimg.com/736x/e8/93/45/e893454d013af020b0c79f5b66104b7e.jpg). 
	- **_List of Animations:_** Walk, Run. 
	- **_Sound:_** He just huffs in this state, breathing heavily. 
	- **_Particles:_** Small golden orange "ashes" or dots that generate with each step and then disappear.

- **Dash**
	- **_Behaviour:_** In this mode, Cú uses his legs and arms like a four legged beast to propel himself forward, this movement is snappy and instantaneous. [Example](https://ibb.co/H4B4rqm). Alternatively, he moves in a fast straight line, with the attack stance ready and direct for the kill. 
	- **_List of Animations:_** Dash.
	- **_Sound:_** During the dash, a flamethrower-like effect. After the dash, it plays the sound of a violent stomping on the floor.
	- **_Particles:_** The trail behind that the dash leaves behind to give the illusion of rapid movement. 


**Attack**
- **Basic**
	- **_Behaviour:_** Releases a thrusting attack with more force than in his normal mode, using his two hands to make the strike more powerful that reaches enemies. Consequently, the character forms a stance  with his legs spread wide and performs a 360 horizontal slash around itself using only his two hands on the weapon to put more strength into it.  
	- **_List of Animations:_** Basic Attack.
	- **_Sound:_** Spear thrust and slash sound with breaking bones sound.
	- **_Particles:_** The spear has a golden orange trail around it when it performs the attack and when it finishes it, the trail breaks in various shards around the enemies (like a shattering effect) (the shards are merely visuals, not adding more damage to the attack).

- **Ranged**
	- **_Behaviour:_** Imprints more force into the throwing spear. The spear is replaced with a  solid trail of color to hit the enemy. Since he imprints so much strength he gets a little crouched forward before getting back to his idle pose. 
	- **_List of Animations:_** Ranged Attack.
	- **_Sound:_** A swoosh sound after the spear has been thrown. On impact, a breaking bones sound.
	- **_Particles:_** A golden orange trail that follows the solid trail of color.
  
- **Ultimate**
	- **_Behaviour:_** In this mode, he spins the spear once and drives the weapon on the floor, making it tremble slightly. Afterward, a tidal wave, made of emerging golden-orange light imbued with barbs, forms and progressively grows larger as it moves away from the character.
	- **_List of Animations:_** Ultimate, Emerging barbs.
	- **_Sound:_** When the spear impacts the ground, a breaking bones effect is played.
	Sounds of crashing waves after the attack hits enemies (like how waves crash violently against rocks) and the sound of a raging tsunami after being summoned. Alternatively, a volcano eruption can work. For every barb that emerges, a ground crash sound effect.
	- **_Particles:_** Light ripple particles with a fiery aura.


**Other**
- **Transformation**
	- **_Behaviour:_** A golden orange semi hemisphere surrounds him with some particles, as he begins his Ríastrad idle stance to transform.  The hemisphere then breaks causing an expansive wave that travels til the end of the screen and breaks. When the Ríastrad ends, Cú Chulainn calms down to his usual idle animation and his texture returns back to normal as the particles fade out.
	- **_List of Animations:_** Transform, Transform back.
	- **_Sound:_** A sound of tearing flesh for the transformation. Sound of extinguishing fire for going to default mode. 
	- **_Particles:_** Some golden orange particles around the hemisphere.  

- **Fall**
	- **_Behaviour:_** When Cú Chulainn falls off the level, he maintains equilibrium with a wider more animalistic pose and prepares for landing. Upon landing back onto the level, Cú Chulainn crouches and immediately returns to his Ríastrad stance.
	- **_List of Animations:_** Fall, Land.
	- **_Sound:_** Wind sound effect for falling, a loud stomp upon landing and the sound of the ground cracking.
	- **_Particles:_** Wind effect for falling and a circle-shaped crack on the landing spot with some dust particles.

#### Player stats
**CÚ CHULAINN**
- **Lives:** In each level there are savepoints after every fight and change of locations. If the player character loses all his health, he dies and is respawned in the last savepoint.
- **Health bar:** Cú Chulainn has a health bar that indicates the amount of HP he has left before dying. That bar is full at X HP. The player can partially (X integer) refill this health bar with the mushroom pickup or completely refill it when entering Ríastrad mode. The bar loses HP (X integer), when receiving damage from an enemy, trap or if the character falls off the level.
- **Mana bar:** The bar is divided in X sections and it partially (X integer) fills for every X pickup found. For each full section, the player is able to execute the combo finisher or ultimate attack in battle. After executing one of those attacks the last filled section of the bar is emptied.
- **Fury Bar:** It fills during combat for each successful hit (one hit = X % refill). Once the bar is full, player will be able to trigger Ríastrad for enhanced combat by pressing X. This state lasts X seconds. When finished, the bar is fully emptied.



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


## **AI or Non-Player Characters (NPCs)**

Describe all of the non-player characters in the game, including their appearances, their purpose in the game etc. For each group, define how they interact with the player and world (different states they can enter: wander, follow, patrol, etc…).

### **General**

### **Crew**

Appearance: 

* Men, Adult, Civilian, Cultural clothes of the city  
  * **Behavior:**   
    * **Wounded:** NPC is in pain on the floor.  
        
* Women, Adult, Civilian, Cultural clothes of the city  
  * **Behavior:**   
    * **Death:**  NPC is dead on the floor.  
* Baby, Civilian, with blankets in a basket  
  * **Behavior:**   
    * **Crying:** NPC is crying on the floor.

* Man, Soldier, Medieval Armor  
  * **Behavior:**   
    *  **Death:**  NPC is dead on the floor.  
* Women, Archer, Medieval Armor  
  * **Behavior:**   
    * **Range:**  NPC is shooting enemies. 

### **Allies** 

### **Raven**

Appearance:

* Stylized Average-size raven  
  * **Behavior:**   
    * **Follow:** Follow the player in the game.  
    * **Fate weaving:** As the goddess of prophecy, she can manipulate fate itself allowing her, among many things, to create the paths Cú Chulainn follows in the game. **The challenge** exists as a sub product of this ability: when bored, The Morrígan interferes in the level difficulty. See Morrígan enchant and endless spawning in [traps and puzzles](https://docs.google.com/document/d/139fEOaKzEwZD5YNJqWc29pzse8zFJ5tgclGOpo0-XdI/edit?tab=t.0).  
      

   
Follow or help the player in the game. 

* Follow  
* Range

### **Enemies**

#### **Regular Enemies**

Appearance:

* **Enemy Type 1: Pooka (Changelings)**  
  * **Appearance**: Small, humanoid creature with green skin.  
  * **Behavior:**   
    * **Aggressive**: Attacks the player on sight.  
    * **Attack Type**: Ranged, shots themselves to the player.  
    * **Roam**: Moves along a fixed area, looking for intruders.  
    * **Altered State**: Once alerted by player presence, pursues the player until the threat is neutralized.

* **Enemy Type 2: Banshee**  
  * **Appearance**: Ghost screaming lady.  
  * **Behavior:**   
    * **Aggressive**: Attacks the player from range, screaming upon sight.  
    * **Ranged Attacks**: Screaming causes harm to the player  
    * **Altered State**: Once the player is in line of sight, begins attacking from a distance.  
    * **Retreat**: If the player gets too close, the banshee retreats to a safer distance to continue attacking.  
  * **Environment Behavior:** 

* **Enemy Type 3: Kelpie**  
  * **Appearance**: A horse-like mist creature.  
  * **Behavior**:  
    * **Aggressive**: Approaches the player and attempts to deal damage with water melee attacks.  
    * **Fireball Attack**: Periodically throws water balls that track the player's movements.  
    * **Roam**: Roams in erratic patterns, occasionally pausing to regenerate its energy (periodic periods of inactivity).  
    * **Altered State**: Increases the frequency of water balls attacks when the player is within a certain range.  
  * **Environment Behavior:**  
    * **Environmental Interaction**: Can interact with environmental objects (e.g., healing near bodies of water)

**Special Enemies**

1. **Elite Enemy: Dullahan**  
   * **Appearance**: A towering headless rider, wielding a massive sword,the mount being an amorphous form.  
   * **Behavior**:  
     * **Aggressive**: Will pursue the player and engage in powerful melee attacks.  
     * **Attack Type**: A mix of fast slashes and slow but high-damage overhead attacks.  
     * **Patrol**: Roams larger areas, occasionally stopping to scan the environment for threats.  
     * **Altered State**: Increases aggression when the player enters close range.  
     * **Special Move**: Uses a ground slam attack when the player is too far away, creating shockwaves that deal damage in a wide radius.  
       

   **2\. 	Mini-Boss: Ellen Trechend**  
   * **Appearance**: A multi-headed bird, each head having its own personality and attack style.  
   * **Behavior**:  
     * **Aggressive**: Attacks the player on sight using multiple heads to strike at different angles.  
     * **Attack Type**: Multi-headed bite and poisonous spit.  
     * **Idle**: Does not patrol, but rather waits for the player to enter its lair.  
     * **Altered State**: If  damaged or the player gets too close, all heads become enraged, increasing attack speed and damage.  
     * **Special Move**: When one head is severed, it temporarily weakens the others.

	

			  
			  
	  
				  
				**—  Human Enemies   —**

**Enemy Type 1: Human Soldier**

* **Appearance: Soldier armed with a sword and shield.**  
* **Behavior:**  
  * **Aggressive:** Attacks the player on sight.  
  * **Attack Type:** Melee slashes with sword**.** Might pause the attack to use the shield.  
  * **Patrol:** Moves along a fixed path, looking for intruders.  
  * **Altered State:** Once alerted by player presence, pursues the player until the threat is neutralized.

**Enemy Type 2: Human Archer**

* **Appearance: Soldier with a bow and quiver of arrows.**  
* **Behavior:**  
  * **Aggressive:** Attacks the player from range, shooting arrows upon sight.  
  * Idle: Standing in high points if possible.  
  * Ranged Attacks: Shoots arrows at the player. The range of the attack varies based on the environment (clear areas vs. obstructed ones).  
  * **Altered State:** Once the player is in line of sight, begins shooting from a distance.

**Enemy Type 3: Bandit**

* **Appearance:** A lightly armored human carrying a dagger and a bow.  
* **Behavior:**  
  * **Aggressive:** Attacks from a distance by shooting arrows, closing in to engage in melee combat if the player gets too close.  
  * Idle: Stands watch on high ground, searching for opportunities to strike.  
  * **Hybrid Attacks:** Alternates between ranged and melee attacks, depending on the player's distance.  
  * **Altered State:** Upon entering the player's line of sight, begins attacking aggressively.

**Elite Enemy: Knight**

* **Appearance**: A towering warrior, wielding a massive Hammer.  
  * **Behavior**:  
	* **Aggressive**: Will pursue the player and engage in powerful melee attacks.  
    * **Attack Type**: A mix of fast slashes and slow but high-damage overhead attacks.  
    * **Patrol**: Roams larger areas, occasionally stopping to scan the environment for threats.  
    * **Altered State**: Increases aggression when the player enters close range.  
    * **Special Move**: Uses a ground slam attack when the player is too far away, creating shockwaves that deal damage in a wide radius.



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