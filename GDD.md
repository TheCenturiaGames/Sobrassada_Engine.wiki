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

[**ANIMATION STATE FLOW**](https://miro.com/app/board/uXjVLtXBxAo=/?moveToWidget=3458764615986927599&cot=14).

Note that in Ríastrad Mode your HP can’t decrease, and thus the “0 hp” condition cannot be met.

**DEFAULT  MODE**

**Movement**
- **Idle**
	- **_Behaviour:_** In Default Mode, Cú Chulainn stands tall with a relaxed but ready posture, his weight slightly shifted onto one leg. His breathing is steady, showcasing his battle-readiness even in stillness.
	- **_List of Animations:_** Idle, animation of the character unmoving in a fixed pose, showing up only his breathing.
	- **_Sound:_** Minimal and subtle, slight breathing or the slight sound of his feet stirring the ground.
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
	- **_Behaviour:_** Temporary berserk state that grants the character greater strength and invulnerability. Cú Chulainn regenerates all his HP and cannot take damage and cannot die. He also gains an area of attack that damages enemies on contact. When entering this mode, the character’s texture changes to a dark shadowy variation of his original colors. 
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

Narrative: The story is guided by the Morrígan, who narrates key events throughout the journey. She offers insights, warnings, and commentary, shaping the player's experience of the world. Provides a constant presence as she follows Cú Chulainn in the form of a crow. The focus is on Cú Chulainn's predetermined fate as told by the Morrígan.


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
Briefing :
==========

World
=====

The world is set in a ancient time where we can find magic and mythical creatures that are found in the Irish mythology. The world is quite large, but it won't be an open world, so the player will have a path that he must follow. The world is composed of Islands, and when facing a ledge that seems impossible to pass, tiles will appear to let the player progress in his travel.

The levels will be divided by sections and there will also be a number of clear landmarks to ease navigation.

Locations
=========

The Location or our story is set in Ireland, in the kingdom of Ulster.

1. The journey begins in Emain Macha, which is the Capital of Ulster.

2. Later we arrive at Muirthemne, which is a open land surrounded by rivers.

3. At the end of the journey in Ardee (Fjord), a magical heavenly inside a waterfall.

- Story/Script/Gamificated script
=================================

Story
=====

Long ago in ancient Ireland, Queen Medb of Connacht and her husband, King Ailill, had a playful argument about who was wealthier. They compared their treasures---gold, jewels, and herds of cattle---and discovered they were perfectly matched. But Ailill had one thing Medb didn't a magnificent white bull called Finnbhennach. Determined not to be outdone, Medb learned of an even greater bull, the brown Donn Cúailnge, which belonged to the town of Ulster.

Medb sent messengers to negotiate for the bull, offering riches and land. But when diplomacy failed, Medb declared war, assembling a massive army to march on Ulster and take the bull by force.

Even though they sought to defend their lands, the warriors of Ulster, however, were affected by a mysterious curse that left them bedridden and unable to fight---except for one: the young hero, Cú Chulainn. Armed with a magical godly spear, made of bones, and unmatched courage, he stood alone at the borders of Ulster, vowing to stop Medb's army.

Cú Chulainn woke suddenly, his heart pounding. The praying room was dark, lit only by the faint, flickering glow of the sacred candles. The air felt wrong---too still, too heavy. He sat up, his hand instinctively reaching for his spear, and looked around.

Something was missing.

His eyes darted to the center of the room, where Donn Cúailnge, the great brown bull, should have been. But the space was empty. The offerings of wheat and flowers lay scattered, trampled into the dirt floor. The air, once alive with the bull's presence, was cold and lifeless.

His stomach dropped. The bull was gone.

Before he could react, he saw something move in the corner of his vision---a shadow that didn't belong.

It was a crow, its dark feathers gleaming in the dim light. The bird perched silently near the door, its glowing purple eyes fixed on him. As he stared at it, the crow cawed, and Cú Chulainn felt a chill run through him. Without a sound, the crow hopped closer to him, and in a moment of surreal clarity, the crow's presence seemed to grow more intense.

And then, in an instant, the crow remained still, watching him silently. The air was heavy with meaning. Cú Chulainn knew it was Morrigan, the goddess of war, who had appeared before him in the form of a crow. But before he could speak, the crow flapped its wings and took flight, disappearing into the shadows.

A strange sound drifted through the walls---crackling flames, followed by frantic screams. Cú Chulainn jumped to his feet, grabbing his spear, and rushed to the doors. When he threw them open, the sight before him made his breath catch in his throat.

His town was burning. The wooden roofs were aflame, casting an eerie red glow across the sky. Thick smoke billowed into the air, and the cries of his people filled the night. Some parts of the town, including bridges, were caught in the inferno, creating impossible gaps and obstacles. There were holes in the roads, no way to cross them.

In the distance, a familiar crow flew across the sky, calling out with a sound that carried a strange, ominous tone. As if in answer to its cry, platforms appeared around the hill of the city, materializing out of thin air. They floated above the ground, forming a path that allowed Cú Chulainn to progress down toward the plaza, stepping over the ruined streets. And then, from the shadows, he saw them---banshees.

These eerie creatures were wailing as they prowled through the town, their faces twisted in pain. Their long, tangled hair whipped around them, their claws reaching for anyone who dared to run. Their piercing shrieks cut through the night, a sound of pure grief and sorrow. But they were not just screaming. As their wails echoed, they sent a shockwave of energy that seemed to deform the air around them.

Cú Chulainn didn't hesitate. He lunged forward, his spear slicing through the air as he cleaved through one of the banshees. The creature screamed as it dissolved into the mist. Another banshee shrieked, coming at him with claws extended, but Cú Chulainn's spear thrust struck true, tearing through its shadowy form.

More banshees appeared, their wails growing louder and more deafening. Cú Chulainn fought with unmatched bravery, never backing down from a challenge. His confidence in his strength and skill kept him focused, even in the face of overwhelming odds. Each strike he delivered was precise and powerful, showcasing his mastery in battle. Though the fight was fierce, he remained steadfast, determined to emerge victorious. Each of the banshees screamed with fury as they swarmed around him, but the warrior's speed and strength were unmatched. The shrieks reverberated around him as he slashed and parried, each blow clearing a path forward.

Cú Chulainn fought his way through the chaos, striking down the banshees with swift, precise blows. No matter how many he killed, more kept comming, emerging from the smoke like shadows. The fire spread, and the land itself seemed to wither.

As he fought, he noticed something even worse. The earth beneath his feet was turning gray, the wheat fields that had fed his town shriveling into dust. The life of the land was fading with every passing moment.

As Cú Chulainn pushed forward, changelings appeared---grotesque, worm-like creatures with snapping heads. They slithered and crawled from the cracks in the earth, attacking anyone who came too close. Cú Chulainn fought them back, his spear flashing through the night, tearing through the changelings' writhing forms. But no matter how many he killed, more seemed to appear.

Then he saw him---Ferdiad. Standing at the plaza just before the gate, his back turned as he led Donn Cúailnge away. The bull, massive and glowing with golden light, caused the earth beneath it to bloom with wheat and life. But wherever the bull stepped, the land behind it withered, turning cold and gray.

Cú Chulainn shouted, "Ferdiad!

But Ferdiad did not answer. The warriors around him formed a tight circle, blocking the way as they followed in perfect formation. The bull was being dragged farther from him, from the town, and Cú Chulainn's heart sank.

Suddenly, memories flooded his mind---images of him and Ferdiad as children, training together, sparring endlessly in the fields under the watchful eye of Scáthach, their master and goddess of war. Cú Chulainn mastering the spear, swift and deadly, while Ferdiad grew strong with his sword and shield. Every lesson from Scáthach had shaped them, each strike and block carrying her wisdom. They had been brothers in all but blood, their bond forged in the heat of battle and friendship. Those memories flashed before his eyes, and for a moment, time seemed to stand still.

But that moment of clarity only fueled his rage. His hands tightened around his spear as an unfamiliar heat spread through his chest. It wasn't just anger---it was something deeper, something primal. A power awakened in him, a power he had never fully understood. His demigod nature surged through him, fueled by the fury of his memories and the injustice of the bull's theft.

The air around him grew heavy. His vision blurred, and his body hummed with raw energy. His blood boiled as dark, orange light began to glow from his body, an aura of power radiating from him. It wasn't just the heat of his anger---it was madness, a storm of rage that crackled in his veins. The ground beneath him trembled as his body transformed. The dark energy around him churned with every heartbeat, surrounding him with an ominous glow, as if the very essence of chaos had infused with his soul. His spear crackled with power as he swung it, cutting through the changelings with effortless force. Each strike was like thunder, sending shockwaves through the air as the monsters dissolved into the darkness.

The plaza, once filled with monsters, was now silent. Cú Chulainn stood, breathing heavily, his body glowing with the remnants of the dark power. His vision was still clouded by madness, but he could not stop. He had to follow Ferdiad, had to stop him from taking the bull.

As he moved toward the gate, the first light of dawn broke over the horizon, casting an eerie glow on the land outside the town. The madness within him slowly began to calm. The dark energy that had once filled his every breath now simmered beneath the surface, like a beast held in check. He could feel the power still coursing through him, but the violent surge that had consumed him earlier faded, leaving behind only the echoes of its presence.

But something shifted inside him, a memory resurfacing. He now knew how to enter that state again. The rage---the power of his bloodline---was a tool he could summon when the need arose. He could feel it there, waiting. And when he needed it again, he would call upon it. It was as much a part of him as his strength and will.

The world outside the town was unlike anything he had seen before. The ground beneath his feet was unfamiliar, jagged, and cracked, leading him to a landscape that seemed to defy all reason. Floating islands drifted in the sky, suspended by some unseen force. Some were massive, others smaller, drifting in mid-air like rocks carried by a current. The land felt like it had been broken, shattered by some great force---whether the bull's power or the wrath of the gods, Cú Chulainn could not say. But it was a world unlike any he had known.

As he approached the edge of the first floating island, the distance to the next one seemed impossible. It was as though the gap between them was too wide to ever cross. He felt the pulse of his power in his veins, but even that wasn't enough to bridge the distance.

Then, from above, he heard the familiar caw.

The crow landed on a nearby rock, its black feathers gleaming in the pale light. Morrigan's presence was unmistakable, her gaze fixed on him with a quiet intensity. Without a word, she hopped off the rock, and Cú Chulainn watched as she soared into the air.

As if by her will, floating tiles appeared beneath his feet, solid and stable, guiding him across the gap. They weren't wide or solid, but each one seemed to appear just as he needed it. Morrigan was helping him---guiding him. Her power flowed through the air like a whisper, unseen yet tangible, assisting him on his journey. Cú Chulainn didn't fully understand how or why, but he knew she was watching over him, even if her motives were unclear.

Cú Chulainn traveled through this land, fighting his way past soldiers and monsters alike. His demigod strength and the fury of his rage were more than enough to crush any enemy that stood in his way. He fought through armies, slaying creatures that seemed to be part of the land itself---twisted, corrupted beasts that existed only to stop him.

But nothing could hold him back.

As Cú Chulainn approached the edge of one of the islands, he saw a wooden bridge stretching across a deep chasm to the next island. It was rickety, old, and seemingly held together by little more than fate itself. Standing at the far end of the bridge, Cú Chulainn spotted Ferdiad with a sad expression on his face.

Cú Chulainn shouted across the gap, "Ferdiad! What are you doing? You can't take the bull any further."

Ferdiad didn't respond. His posture was stiff, his eyes cold, but his hand rested on his sword. Cú Chulainn knew that his friend was not here to talk. The moment was not about words---it was about duty.

Without a word, Ferdiad raised his weapon high. With a single, powerful strike, he cleaved the wooden bridge in two. The planks splintered and fell away, tumbling into the abyss below. Cú Chulainn stood at the edge, staring down at the ocean far below, its waves crashing violently against the jagged rocks. The chasm stretched wide and deep, the sea below so vast that it seemed to swallow everything around it.

The bridge was gone. His way forward was blocked. Cu Chulainn saw Morrigan as the crow flying in the sky, but she didn't help him this time.

But Cú Chulainn wasn't one to give up. His eyes scanned the surroundings, and he saw another path---a narrow way across the chasm made of balancing rocks. The stones floated precariously in the air, teetering as though they were held by invisible hands. It was dangerous, but it was the only way forward.

With a steady breath, Cú Chulainn stepped onto the first rock, feeling the earth beneath him hum with the power of the land. He balanced carefully, each step deliberate. The rocks swayed beneath him, shifting as if alive, but Cú Chulainn didn't falter. He moved steadily across the gap, one step at a time, until he reached the other side.

As he moved away from the rocks, he spotted something ahead---a glimmer of water cascading down from high above. He followed the sound, the mist cooling his face, and soon the roar of the waterfall grew louder. Cú Chulainn's eyes widened as he approached it. Behind the veil of water, hidden in plain sight, was the entrance to a cave.

And just as he stepped closer, he saw Ferdiad. His old friend entered the cave, his figure disappearing into the shadows beyond the waterfall. Cú Chulainn knew this was where the journey had led him. He had to follow.

Without hesitation, Cú Chulainn approached the waterfall, feeling the spray as he neared. The entrance behind the cascade seemed to pulse with an ancient energy, the magic in the air thick and tangible. The cave's entrance was dark, almost like it was waiting for him, its mystery calling out to him.

As Cú Chulainn stepped through the waterfall, he found himself entering the mouth of the cave. The air was cool, and the sound of rushing water echoed around him. The cave's walls were rough and weathered, a reminder of the passage of time. The light from the waterfall filtered into the space, casting dancing shadows across the floor.

But as he walked deeper into the cave, the path before him opened wide. The walls receded, and the cave gave way to a vast pool of water. The surface was still, a reflective mirror of the darkness above. The shallow water stretched out in all directions, forming a circle that seemed to close in around them. It was an arena of sorts, an open battleground forged by the cave itself.

Cú Chulainn's eyes scanned the area. The roof of the cave above them had a wide hole, and through it, the sky and stars above were visible. The stars shone brightly, casting their cold light down into the arena. Their glow illuminated Ferdiad's form, standing in the center of the water.

Cú Chulainn's gaze locked onto Ferdiad. His old friend stood in the dim light, his expression unreadable. But something was different this time. Ferdiad didn't raise his weapon, didn't meet Cú Chulainn with the fury of battle. Instead, he lowered his sword to the ground, his mighty shield held in front of him. The silence between them was heavy, and Cú Chulainn felt the weight of it.

Ferdiad didn't want to kill him. He didn't want this fight. The shield was all that stood between them---nothing more. The shield, once a symbol of their shared history, now marked the barrier between their destinies.

Cú Chulainn stepped forward, his heart heavy with the knowledge of what was to come. It was a fight between brothers, a fight neither of them truly wanted.

Within the cave itself, another battle raged in the shadows. The bulls---the godly forces of power and nature---clashed, charged at each other, their massive bodies crashing together in a violent struggle unseen by the warriors. Their horns met with thunderous force, sparks igniting in the darkness with each collision. The echoes of their battle intertwined with the ringing of steel, their struggle a mirror of the conflict between Cú Chulainn and Ferdiad.

The clash was quick. Ferdiad's shield was strong, but Cú Chulainn's strikes were fierce and relentless. The two fought with the weight of their memories pressing on them, neither truly wishing to strike the other down. In the end, it was Ferdiad who fell, his shield cracked and his body battered.

Ferdiad had lost the first round, his shield shattered and his body battered. He lay on the cold stone, gasping for air, his strength nearly gone. Cú Chulainn stood over him, his spear lowered but still ready, his expression torn between anger and determination.

From the shadows of the cave, Morrígan emerged, her black wings folding gracefully as she perched on a jagged rock. Her piercing gaze swept over the scene before she extended her wing toward Ferdiad. Without a word, her power enveloped him in a gentle, shimmering light.

Under Morrígan's magic, Ferdiad's wounds began to heal, his strength returning with every passing moment. His shattered shield and battered armor restored themselves, gleaming as if newly forged. Slowly, he rose to his feet, standing tall once more, his expression resolute but still carrying the weight of their shared past.

The two warriors locked eyes, and in that moment, they understood each other---there was no hatred here, only the inevitable duty of their battle. Ferdiad raised his shield with renewed strength, and Cú Chulainn adjusted his grip on his spear, the tension between them palpable.

Their clash resumed, even fiercer than before. Cú Chulainn's spear darted like a viper, each strike aimed at Ferdiad's weak points, while Ferdiad's shield absorbed the force of his blows. The ring of metal and the rhythm of their movements filled the cave, a deadly dance of skill and resolve.

As the battle wore on, Ferdiad called upon the water around them. The shallow pools at their feet responded, rising in controlled currents that swept toward Cú Chulainn. Ferdiad wielded the water with precision, his movements fluid and deliberate, guided by his training and sheer willpower.

Cú Chulainn fought back with equal determination, his spear slicing through the waves, his focus unwavering. Blow after blow, the two warriors pushed each other to the limits, their mastery honed under Scáthach's guidance shining through.

In the end, it was Cú Chulainn's relentless ferocity that broke through. With a final, mighty thrust, his spear struck true, piercing Ferdiad's defenses. Ferdiad staggered, the water around him stilling as he fell to his knees. He collapsed into the shallow pools, his breath labored but his gaze steady, meeting Cú Chulainn's with a mix of pride and sorrow.

Morrígan, still watching from her perch, gave no sign of approval or regret. Her gaze lingered on the fallen warrior, a knowing glint in her eyes, as if she had foreseen every moment leading to this. The echoes of the battle still rang through the cave, but beneath them, something deeper had been orchestrated---an unseen hand guiding fate itself. She simply turned and disappeared into the shadows, her work complete, leaving the two warriors alone---one standing, the other fallen, but both forever marked by the battle they had fought.

As Cú Chulainn stood over him, gasping for breath, his attention was drawn to the background. The bulls, too, had been caught in their own battle, struggling against each other in the distance. The brown bull had fallen first, its body limp and lifeless on the ground. The white bull, weakened from the struggle, was now falling as well. Its exhaustion had overtaken it, and it collapsed beside its companion, its breath shallow, its strength spent.

Cú Chulainn watched as the bulls died, the weight of it all sinking in. He had fought and killed his own friend, and now the bulls---symbols he had to protect---had also been reduced to lifeless corpses. He couldn't bring himself to feel victorious. There was no triumph in this.

And then, from the shadows of the cave, a dark figure emerged. Morrígan, her black wings stretching wide, landed softly on the bodies of the dead bulls. Her feet barely touched the ground before the bulls began to fade, their forms vanishing into nothingness under her silent, potent magic. She stood there, still as stone, her cold gaze fixed on the scene.

Her wings fluttered once, the only sign of movement as the bulls completely disappeared, leaving only the faintest trace of their presence. Morrígan's eyes gleamed with quiet satisfaction, as though the entire spectacle had been little more than a piece of entertainment for her. There was no need for words. She had already claimed what she wanted, and with a final glance, she vanished into the shadows of the cave.

A cold emptiness filled the air, and Cú Chulainn's heart ached as the full weight of his actions bore down upon him. The battles, the bloodshed, the choices---none of them had brought him closer to victory. He had been caught in a web, a string of events that led to his own destruction.

Morrigan's voice echoed in his mind, a reminder of her manipulation. Her true nature had always been elusive, her intentions masked by the guise of guidance and protection. She had never cared for him, or for the land. She had used his anger, his power, to further her own twisted goals.

As he knelt, his eyes fell upon the lifeless bodies of Ferdiad and the bulls. There was no joy, no satisfaction in this moment. Only the hollow recognition that he had become part of Morrigan's game. The goddess of war had played her part, and now Cú Chulainn was left to face the consequences.

In the quiet aftermath, the only sound that remained was the gentle lapping of the water at his feet. The darkness around him seemed to pulse, alive with the energy of his failure. He had once been the hero of Ulster, a shining beacon of hope. Now, he was but a shadow of what he had been, a man broken by his choices.

The stars above flickered, their light distant and cold. The night stretched on, as if time itself had slowed, allowing Cú Chulainn to reflect on the path that had led him here. He had fought for honor, for glory, but in the end, he had lost everything that truly mattered.

But as the weight of it all threatened to crush him, Cú Chulainn knew something deeper still. He was a warrior, a hero of prophecy, bound by forces far greater than himself. The death of Ferdiad, the death of the bulls, and the destruction it had caused, could not be undone. He could not retreat.

His fate had been written in the stars, in the blood of the earth, and in the madness that fueled his power. He could feel the prophecy creeping closer, like a shadow on the horizon. He had been warned that his time would come, that death would call for him before his work was complete. Yet here he stood---fighting, tormented---but unwilling to allow his friend's death to be in vain. No matter how torn he felt, he had to carry on, knowing that every step forward brought him closer to the prophecy's fulfillment.

The true cost of peace, Cú Chulainn realized, was something only he could understand. It was not just the loss of friends, the bloodshed, or the destruction, but the heavy burden of knowing that sometimes, a hero must pay the price of his own fate. The prophecy had foretold of a warrior who would rise to lead, but at the cost of his own life---who would save his people, yet never see the peace he fought for. He was that warrior, and though he could not escape it, he did so willingly, knowing that peace would come only through his sacrifice.

Cú Chulainn, the hero, would not back down. His destiny was sealed. With a heavy heart, he turned from the battle and began his journey back to the village. He knew the people awaited him, and though his soul was torn, his resolve remained unshaken. His heartache would remain his alone to bear, but his duty was to those he fought for. With each step, he steeled himself for the path ahead, where his destiny awaited, and where he would face whatever came, all for the greater good.

### Script /Gamificated script
Game script
===========

#### TITLE: THE ULSTER CYCLE

- **OPENING CINEMATIC (PRE-RENDERED CUTSCENE)**

The story of the bulls and the kingdoms is introduced, providing context for everything that is unfolding

#### LEVEL 1-1: TUTORIAL

- **CINEMATIC (PRE-RENDERED CUTSCENE)**

o **SCENE 1: **An altar inside a cave, surrounded by water. The camera starts focused on *Cú Chulainn* as he wakes up. As he rises, the camera zooms out, revealing the entire altar.

- **GAMEPLAY SEGMENT: **Initiation.

- **OBJECTIVE:** Learn to move and find the exit of the altar..

- **GAMEPLAY:** In the level, you start by learning to move around the altar. From leaving the altar until reaching a more open area.

- **OBSTACLE:** The platforms are separated, preventing further progress.

- **GAMEPLAY SEGMENT: **Dash.

- **OBJECTIVE:** Retrieve your weapon and escape the cave.

- **GAMEPLAY:** The dash mechanic is introduced, allowing the player to traverse certain distances and reach distant platforms.\
Right after learning the dash, the player encounters a mushroom, which, when interacted with, will restore health.

- **OBSTACLE**: The path is blocked by rocks, preventing further progress.

- **GAMEPLAY:** By taking an alternate path, *Cú Chulainn* will find his spear, which they can pick up, return, and destroy the debris to continue toward the cave exit.\
As Cu Chulainn exits the cave, he finds himself in a house being looted by an enemy.

- **COMBAT SECTION: **Human enemy -- *Queen Medb's Warriors* (the player learns the basic combat mechanics).

After the battle ends, the character *Morrigan* is introduced for the first time.

After finishing her dialogue, Cu Chulainn leaves the house.

#### LEVEL 1-2: VILLAGE

- **GAMEPLAY SEGMENT: **Village defense.

- **OBJECTIVE:** Defend the village.

- **GAMEPLAY:** Cu Chulainn advances through the houses until he reaches a barricade.

- **OBSTACLE:** There is a flaming obstacle that prevents Cu Chulainn's progress.

- **COMBAT SECTION: **Immediately after, a group of enemies appears---the same ones Cu Chulainn encountered inside his house. After defeating them all, the barricade that was on fire is extinguished, allowing him to break through and continue.

- **GAMEPLAY:** As he continues advancing, he encounters another barricade, and the platform he is standing on begins to move across the mountain.

- **COMBAT SECTION:** Throughout the platform's journey, Cu Chulainn must face enemies that keep appearing until the platform reaches its destination. He must endure waves of enemies without leaving the platform.

- **GAMEPLAY:** At the end of the combat section, he will be able to break the obstacle and continue through a resting segment. Along the way, there are platforms he must jump across using dashes until he reaches a water mill.

- **CINEMATIC (IN-GAME CUTSCENE)**

o **SCENE 1: **Cu Chulainn climbs onto one of the blades of the water mill and carefully descends along it until he reaches the lower platform.

- **GAMEPLAY**: Cu Chulainn advances until he reaches the market.

- **CINEMATIC (IN-GAME CUTSCENE)**

o **SCENE 2:** When he arrives at the market, Cu Chulainn encounters his friend Ferdiad, who flees, collapsing a wall in his wake. Cu Chulainn is then ambushed by a group of enemies, which makes him angry, and he activates his transformation, Ríastrad.

- **COMBAT SECTION:** Cu Chulainn learns to fight with his new transformation and faces all the enemies that appear, until none remain.

- **GAMEPLAY:** After defeating them, he can destroy the wall that Ferdiad demolished and leave the village.

#### LEVEL 2-1: PLAINS

- **CINEMATIC (PRE-RENDERED CUTSCENE)**

o **SCENE 1:** Stage on fire, burned, half-destroyed, and rocky. Cu Chulainn runs, leaving the city behind, trying to chase Ferdiad until he reaches a path full of rocks.

- **GAMEPLAY SEGMENT**: Morrigan dialogue..

- **OBJECTIVE: **Explore the new area and find out where Ferdiad has fled.

- **GAMEPLAY:** After leaving the city, there is a moment of tranquility in which Cu Chulainn can explore the new area he has just arrived in. In this zone, Morrigan is waiting for him, as she has something to say (dialogue sequence).\
Near Morrigan, there is a cliff where Cu Chulainn can take a look.

- **CINEMATIC (IN-GAME CUTSCENE)**

o **SCENE 2:** Cu Chulainn approaches the edge of the cliff as the camera gradually pulls away. While this happens, the miniboss of the level can be seen in the distance, along with Ferdiad fleeing.

- **GAMEPLAY SEGMENT**: Ambush.

- **OBJECTIVE: **Explore the fields.

- **GAMEPLAY:** While exploring the area, Cu Chulainn goes down some stairs until he reaches some fields, where along the way he sees an area he cannot access. Further ahead, he arrives at an open area with multiple paths.

- **OBSTACLE:** Cu Chulainn is ambushed while exploring.

- **COMBAT SECTION: **Enemy "x"

- **GAMEPLAY SEGMENT**: Path 1.

- **OBJECTIVE: **Explore the left path.

- **GAMEPLAY:** By exploring the left path, he reaches the previously seen area that was inaccessible, where he finds a reward.

- **OBSTACLE:** Cu Chulainn is ambushed while exploring.

- **COMBAT SECTION: **Enemy "x"

After defeating all the enemies, a platform appears that connects the combat area with the path he had taken before reaching the fields.

- **GAMEPLAY SEGMENT**: Path 2.

- **OBJECTIVE: **Explore the right path.

- **GAMEPLAY:** By exploring the right path, he reaches an open area with several crop fields, pillars, and stones of various shapes that seem to have something in common. The area is blocked by stones that prevent him from continuing on the path.

- **OBSTACLE:** Cu Chulainn is attacked upon arrival.

- **COMBAT SECTION: **Enemy "x"

- **GAMEPLAY SEGMENT**: Stones puzzle.

- **OBJECTIVE: **Solve the puzzle to open the path.

- **GAMEPLAY:** Cu Chulainn must interact with the stones and arrange them in a specific pattern so that their shapes connect, causing the stone blocking the path to move aside.

- **GAMEPLAY SEGMENT**: Miniboss.

- **OBJECTIVE: **Reach the place where Ferdiad was seen fleeing.

- **GAMEPLAY:** Cu Chulainn crosses a bridge, while Morrigan taunts him, attempting to intimidate him and instill fear - storytelling-.

On the other side of the bridge, a completely different scene awaits. Everything is in ruins, the atmosphere grim and eerie. Upon reaching an open area, Cu Chulainn discovers that Ferdiad is no longer there. In his place stands a monstrous creature, which attacks him as soon as it sees him.

- **OBSTACLE:** A miniboss is waiting for him, preventing him from continuing on his path.

- **COMBAT SECTION: **Miniboss

After defeating the enemy, Cu Chulainn continues his journey, heading toward the far end of the combat arena.

#### LEVEL 2-2: CLIFF

- **GAMEPLAY SEGMENT**: Graveyard.

- **OBJECTIVE: **Find Ferdiad

- **GAMEPLAY:** After the previous miniboss, there are moments of calm where Cu Chulainn arrives at a graveyard. There, Morrigan is waiting for him to speak with him.

- **OBSTACLE:** Upon leaving the graveyard, Cu Chulainn encounters Ferdiad.

- **GAMEPLAY SEGMENT**: Boss.

- **OBJECTIVE: **Drain enough of his health until he flees.

- **GAMEPLAY:** Cu Chulainn and Ferdiad fight in a relatively small area, where Ferdiad uses standard attacks to keep Cu Chulainn at bay. He does not fight at full strength, instead testing Cu Chulainn's abilities.

- **OBSTACLE:**

- **GAMEPLAY SEGMENT**: Puzzle.

- **OBJECTIVE: **Remove the rocks blocking the path.

- **GAMEPLAY:** 

- **OBSTACLE:**

- **GAMEPLAY SEGMENT**: High grass.

- **OBJECTIVE: **Find the path to reach the other end of the tall grass area.

- **GAMEPLAY:** Morrigan begins to fly over the tall grass, causing it to disappear and revealing a clear path for Cu Chulainn. He must follow her to avoid getting lost, but if he strays from the path, he may discover hidden items.

- **OBSTACLE:** He is ambushed multiple times by groups of enemies.

- **COMBAT SECTION: **Enemy "x". Several enemies appear from different sides and at various moments, surprising Cu Chulainn and ambushing him.

- **CINEMATIC (IN-GAME CUTSCENE)**

o SCENE 1: The camera focuses on Ferdiad and zooms in. Ferdiad cuts the ropes of the bridge, causing it to collapse and preventing Cu Chulainn from reaching him. Immediately after, he steps into the waterfall within the cliff.

- **GAMEPLAY SEGMENT**: Bridge.

- **OBJECTIVE: **Cross to the other side of the bridge.

- **GAMEPLAY:** Since he cannot cross the bridge, Cu Chulainn must find an alternative route. This involves performing parkour by using his dash ability to jump between rocks atop the cliff until he reaches the other side of the bridge. Upon succeeding, he enters the waterfall, where his final battle against Ferdiad awaits.

- **OBSTACLE:** Ferdiad cuts the bridge, preventing Cu Chulainn from continuing.

#### BOSS LEVEL

- **GAMEPLAY SEGMENT:** Find Ferdiad.

- **OBJECTIVE:** Find Ferdiad to face him in battle.

- **GAMEPLAY:** Cu Chulainn advances through the interior of the Fjorn, which features storytelling elements in the statues scattered throughout the area. As he moves forward, he finds several mushrooms that allow him to recover all the health he had previously lost. Eventually, he reaches an open area where Ferdiad is waiting for him

- **CINEMATIC (IN-GAME CUTSCENE)**

o **SCENE 1: **The camera focuses on Ferdiad as he engages in a conversation with Cu Chulainn.

- **COMBAT SECTION:** 1st phase.

- **OBJECTIVE:** Reduce Ferdiad's health by 50%.

- **GAMEPLAY:** Cu Chulainn must lure Ferdiad into attacking certain stones in the combat arena to open a path to another area.

- **COMBAT SECTION:** 2nd phase.

- **OBJECTIVE:** Dodge the debris and reach the final combat chamber

- **GAMEPLAY:** Ferdiad moves to another area, causing debris to fall throughout the cave.

Cu Chulainn must traverse a path filled with platforms while dodging falling debris from the cave ceiling using dashes.

- **COMBAT SECTION:** 3rd phase.

- **OBJECTIVE: **Defeat Ferdiad.

- **GAMEPLAY:** Cu Chulainn and Ferdiad face off in their final battle, where Cu Chulainn must defeat him while dodging both his attacks and the debris that continues to fall into the arena.

Ferdiad will perform a ground-shattering attack, temporarily breaking parts of the platform and reducing the space available to stand on.

In each corner of the arena, there is a pillar. If Ferdiad destroys one, a mushroom will appear, allowing Cu Chulainn to recover health.

Amidst the falling debris, three runes will appear: the Rune of Friendship, the Rune of Travel, and the Rune of War. Cu Chulainn must lure Ferdiad into attacking and destroying them. With each shattered rune, a seal begins to form on the ground. Once the seal is fully completed, the final cinematic begins.

- **ENDING CINEMATIC (PRE-RENDERED CUTSCENE)**

o **SCENE 2: **A ray of light shines into the cave, illuminating Ferdiad's lifeless body. Cu Chulainn approaches, picking him up with a heavy heart, mourning what he has just done. Regret fills his voice as he wishes he hadn't been forced to take his friend's life.

Gently, he lays Ferdiad's body on the ground, his gaze filled with grief as he whispers:

"We were heart-companions.

We were comrades in the woods.

We were men who shared a bed.

We were men who shared a shield."
### Characters*, CHAR and voice's description, Character Bios (short and long versions),Dialogues
**CÚ CHULAINN**

**General:**

 **Role:** Main protagonist (playable character).

 **Name:** Cú Chulainn (born Sétanta).

 **Age:** 17.

 **Sex:** Male.

 **Race:** Irish Celtic demi-god.

 **Class:** Ulster warrior.

**Weapon**: Gáe Bulg.

 **Alignment:** Chaotic good.

**Background:** He is the son of the [god Lugh](https://www.youtube.com/watch?v=OcKzuw99CSo) and the mortal woman Deichtine (*Conchobar mac Nessa's sister). At age 7 he earned his nickname (Cú Chulainn) by killing the hound of Culann. He was raised among the warriors of Ulster and was trained by the warrior goddess Scáthach. From an early age, he showed unmatched skill and courage, becoming Ulster's greatest champion. It was prophesied that if he chose the path of a warrior, he would be remembered as the greatest at the cost of a short life.

**Character Bio (Short Version):**

Cú Chulainn is a young, scrawny warrior with a heart full of ambition. On a quest to recover the stolen Brown Bull of Cooley, he seeks to prove himself worthy of the legendary title he has yet to fully embrace. Balancing his warrior's path with his humanity is his greatest challenge.

**Character Bio (Long Version):**

He is the son of the god Lugh and the mortal woman Deichtine. At age 7 he earned his nickname (Cú Chulainn) by killing the hound of Culann. He was raised among the warriors of Ulster and was trained by the warrior goddess Scáthach. From an early age, he showed unmatched skill and courage, becoming Ulster's greatest champion. It was prophesied that if he chose the path of a warrior, he would be remembered as the greatest at the cost of a short life.

 **Personality:**

**Strengths: **Confident, loyal and impulsive.

**Flaws: **Individualism, prone to anger and reckless behavior.

**Motivation: **He lives for his own code of honor and wants to be recognized as Ireland's greatest warrior.

**Core traits:**

**Strength:** Superhuman, enhanced during the Ríastrad mode.

**Dexterity:** Lightning-fast reflexes.

**Resilience:** High with a low healing factor. Cú Chulainn gains invulnerability during Ríastrad mode.

**Charisma:** Inspires fear.

**Appearance:**

**Height:** Short around 160 cm.

**Build:** Thin and lean.

**Hair:** Shoulder-length, messy, dark brown at the roots, blood red in the middle and golden yellow at the ends.

**Eyes:** Wolf-like yellow amber color, normal pupil in the middle surrounded by six small pupils.

**Style:** Modernized Irish attire that shows his warrior class and confidence.

**Other traits:** 4 "dimples" (yellow, green, crimson and blue) placed under each eye in a line from the inner corner to the outer corner, slightly pointy ears, short claw shaped fingernails and battle scars in his arms (references fight against dog).

**Color palette:** Warm autumn colors (orange, green, brown and gold) not very saturated. Sun, day and predator inspo.

**THE MORRÍGAN**

**General:**

**Role:** Narrator and guide (NPC).

**Name:** The Morrígan.

**Age:** Ageless.

**Sex:** Female.

**Race:** Irish Celtic Goddess.

**Weapon:** Magic.

**Attributes:** Prophecy, war, death and sovereignty.

**Alignment:** Chaotic neutral.

**Background:** Originally the protector of the Kingdom of Ulster, Morrígan was tricked into an unfair horse race, forcing her to surrender the Brown Bull to Ulster. Feeling betrayed, she decided to gift the White Bull to the rival kingdom of Connacht. When she learned that Queen Medb, ruler of Connacht, sought to steal the Brown Bull, Morrígan cast the Pangs of Ulster curse to aid in its theft. Once the bull was stolen, she decided to guide the only warrior unaffected by the curse, Cú Chulainn, toward the bull, for her own amusement.

**Character Bio (Short Version):**

The Morrígan is a powerful Celtic goddess associated with fate, war, and death. In her crow form, she watches over Cú Chulainn's journey, acting as both his guide and a secret antagonist. Though she aids him at times, her true intentions remain unclear, as she has her own motives tied to the unfolding of fate. The Morrígan is a figure of mystery---her involvement in Cú's life will shape both his destiny and the consequences of his actions.

**Character Bio (Long Version):**

The Morrígan is a figure of ancient power, a goddess with dominion over fate, war, and death. In Celtic mythology, she is often depicted as a shape-shifter, most famously taking the form of a crow or raven, a bird of omen and battle. Her presence looms large over Cú Chulainn's quest, appearing to him, sometimes offering guidance, sometimes challenging him.

Her motives are complex and rooted in the deep mysteries of fate. While she offers help to Cú Chulainn at times, her ultimate allegiance lies with the forces that shape destiny, and she cannot be trusted to act out of pure kindness. The Morrígan is not a straightforward ally or enemy---she is a guide in the sense that she pushes Cú toward his fate, but often at great cost.

She is deeply tied to the cyclical nature of life and death, and her actions are driven by a desire to ensure that the natural order of the world, especially in times of war, is maintained. While her presence may feel ominous, she is not a villain in the traditional sense, but rather an embodiment of the unpredictable and unavoidable forces of fate.

As Cú Chulainn faces the consequences of his actions, the Morrígan is there, watching, influencing, and shaping the events that unfold. Her ultimate goal is not to destroy Cú, but to ensure that the prophecies and destinies of gods and mortals are fulfilled---whether Cú is ready for them or not.

**Personality:**

**Strengths:** Unpredictable, cunning and intelligent.

**Flaws:** Impulsive, vengeful and indifferent to mortal suffering.

**Motivation:** She wishes to entertain herself as she takes revenge on the kingdom of Ulster and plays with mortals' lives.

**Core traits:**

**Charisma:** Natural overwhelming presence.

**Appearance (crow form):**

**General: **Average-size crow.

**Color palette:** Dark purple hues with hints of black.

**More info about her manipulation and lore**

Morrigan's manipulation in the myth of Táin Bó Cúailnge is subtle yet powerful, woven through her interactions with Cú Chulainn and other key figures in the story. As a goddess of fate, war, and sovereignty, she is deeply connected to the forces that shape the destiny of warriors and kingdoms. Her manipulation often works through her ability to influence events from behind the scenes, guiding the outcomes of battles and the fates of the characters involved. Here's how her manipulation plays out:

Disguises and Transformations: Morrigan often appears in various forms to affect Cú Chulainn's actions and thoughts. She first meets him when she offers him her aid in battle, but he rejects her, which causes her to become angered. In retaliation, she appears in different guises---sometimes as an old woman, a crow, a cow, or even a wolf. Each of these forms allows her to interact with the warriors and steer them toward certain outcomes, whether through direct intervention or subtle influence. Her shape-shifting is a reflection of her power and ability to influence events from all sides.

Manipulation of Cú Chulainn's Fate: Morrigan is not just an observer of Cú Chulainn's destiny; she actively tries to manipulate it. Her most direct involvement comes after Cú Chulainn rejects her offer of love and alliance. Out of spite, she works against him, using magic to disrupt his battles and attempts to alter his fate. She uses her powers to sow confusion and doubt, appearing at crucial moments to sway the warrior's mind or disturb his focus. Despite her interference, Cú Chulainn remains resolute, showing his own strength of character, which further emphasizes Morrigan's role in trying to shape his destiny.

Influence Through Prophecy: As a goddess who can foresee the future, Morrigan is deeply tied to the prophecies that shape the course of events. She may not directly cause Cú Chulainn's downfall, but she is aware of it, and through her actions, she subtly nudges things along. Her knowledge of the prophecy surrounding Cú Chulainn's death---and the inevitability of it---makes her an even more potent manipulator. While she doesn't reveal the prophecy to him directly, her interference in his life suggests that she is trying to ensure that the course of fate remains on track.

Psychological Warfare: One of Morrigan's most effective tools is her psychological manipulation. She plays on Cú Chulainn's emotions, particularly his pride, fear, and rage. Her mocking behavior and taunts feed into his sense of honor and challenge, pushing him to take on dangerous feats and confrontations. Morrigan understands the psychological weaknesses of those she targets, and she uses them to her advantage, forcing her victims into situations where their fates are sealed, whether they realize it or not.

Subtle Guiding Hand in Battle: In the Táin Bó Cúailnge, Morrigan's magic is also employed in the battles themselves. Though not directly involved in the fighting, her influence is felt through the shifting tides of war. She has the power to manipulate animals, elements, and the environment, which she uses to aid or hinder the warriors. Whether she creates obstacles or helps to enhance the abilities of her chosen champions, her presence is felt in the flow of the battle.

**Character Voice Description:**

The Morrígan's voice is ethereal and haunting, carrying a sense of ancient power. When she speaks, her tone is deliberate, with a mystical cadence that suggests she knows more than she lets on. There is a certain coldness to her voice, often detached, as though she is both above the mortal world and deeply entwined with it. When she offers advice, it is never simple---it always feels like a puzzle that must be unraveled. Her words can be both soothing and unsettling, reflecting her dual nature as a goddess who is both nurturing and destructive. In moments of tension, her voice sharpens, carrying the weight of inevitability.

**FERDIAD**

**General:**

**Role:** Main boss (NPC).

**Name:** Ferdiad.

**Age:** 19.

**Sex:** Male.

**Race:** Irish human.

**Weapon:** Bullhide Shield and sword

**Class:** Connacht warrior.

**Alignment:** Lawful good.

**Background:** Ferdiad is a warrior of Connacht, a skilled fighter that trained alongside Cú Chulainn under the Scottish goddess Scáthach. He is Cú Chulainn's equal in combat and fights with a sword as his primary weapon. As the protagonist's best friend and foster-brother, Ferdiad shares a deep bond with Cú Chulainn. Under orders from Queen Medb, Ferdiad must steal the Brown Bull of Cooley and protect it as it travels to Connacht. Queen Medb gets Ferdiad to accept this quest by tricking him while drunk.

**Character Bio (Short Version):**

Ferdiad is a skilled warrior known for his nearly impenetrable armor made from sea monster skin. His defense is so strong that only Cú Chulainn's Gáe Bolg spear can break through it. Ferdiad wields a large shield, using it both for defense and long-range attacks. Though he is powerful, he doesn't want to fight Cú Chulainn, his former friend. Despite this, fate forces them into battle, and Ferdiad's reluctance to fight makes the confrontation even more tragic.

**Character Bio (Long Version):**

Ferdiad is a powerful warrior, and his armor, made from the skin of a sea monster, makes him nearly invincible. His shield, made from bullhide, is his weapon of choice. It allows him to defend himself and even attack from a distance. Ferdiad's armor is so strong that only the Gáe Bolg, Cú Chulainn's legendary spear, can pierce it.

Ferdiad was once a close friend of Cú Chulainn, but now they are forced to fight each other in war. He doesn't want to fight Cú---he would rather protect his friend than harm him---but duty and fate have other plans. Ferdiad's bull stampede attack is a powerful move where he channels the energy of a charging herd, overwhelming his enemies. However, he only uses it when pushed to the limit.

Even though Ferdiad is strong and skilled, he struggles with the idea of fighting Cú Chulainn. Their bond makes the battle between them deeply painful for him.

               **Personality:**

**Strengths:** Honorable, loyal and responsible.

**Flaws:** Naivety in trusting authority, reluctance to challenge it and is unable to seek help.

**Not so secret weakness:** Gets drunk very easily.

**Motivation:** Ferdiad is driven by his duty to Queen Medb but struggles with his bond with Cú Chulainn. In the final battle, he fights to delay Cú

               **Core traits:**

**Strength:** Human strength enhanced by armor.

**Dexterity:** Good reflexes, but slow movements.

**Resilience**: Nearly invulnerable thanks to the armor.

**Charisma:** Golden retriever vives.

**Appearance:**

**Height**: 180 cm

**Build:** Strong.

**Hair**: Short *with undercut*, curly and spiky.

**Eyes**: sad-looking green *gray (with tears) * eyes.

**Style:** earrings, full coverage horn-skin armor *and deer skull mask (based on Irish elk) with a crack on top of right eye and cloth laces that connect to earrings*.

**Other traits**: freckles *a dimple under each corner of the mouth and a scar on top of right eye*.

**Color palette**: cold colors (purple *dark blue*, silver). Moon, night and prey inspo.

- Dialogues
===========

**Morrigan**: *Ah, Medb and Ailill. A game of pride, a dance of wealth. They bickered, they fought, but in the end, it was all about one thing---who had the better bull. How delightful. Ailill's white bull Finnbhennach, how splendid, how perfect. But Medb---oh, how she seethed. You know how it goes, don't you? Jealousy eats away at the soul, and so, Medb sought the brown bull, Donn Cúailnge.*

**Morrigan**: *Ah, yes, war. The quickest route to bloodshed. And so it begins. Medb sends forth her army, her forces strong, her intentions clear. But alas, the warriors of Ulster are under a curse. Weak and bedridden, their champions helpless. Only one stands free---Cú Chulainn, the child of prophecy. I wonder... will he live up to his legend?*

**Morrigan**: *Oh, the thrill of battle. The banshees are relentless, but so is he, isn't he? You, dear player, will control his fate now. Strike them down, or let them overwhelm him. The choice is always yours.*

**Morrigan**: *A bit tricky, isn't it? You must keep your wits about you, for they never stop coming. Can you manage it? Or will Cú Chulainn fall to their relentless assault?*

**Morrigan**: *I wonder... does Cú Chulainn have the strength to resist his own rage? Or will he let it consume him and strike down the one he once called a friend? Choose wisely, for fate is a cruel thing to challenge.*

**Morrigan**: *Trust me, dear player. I know what lies ahead. But then again, what's the fun if you don't make your own decisions? Choose wisely, for each step is a step toward destiny.*

**Morrigan**: *One step at a time, dear player. The rocks are treacherous, but the end is near. Will you make it across, or will the abyss claim you?*

**Morrigan**: *A cave, hidden behind a waterfall. How romantic. How tragic. Ferdiad stands, shield in hand, ready for battle. No words between them, no time for pleasantries. The battle is upon them, and I? I watch with great amusement. How will this play out? Only you can decide.*

**Morrigan**: *Will Cú Chulainn's rage take over, or will he try to reason with his old companion? You know the stakes. Choose carefully, for Ferdiad will not hold back.*

**Morrigan**: *The first clash. It's as though the earth itself trembles with their fury. Ferdiad's shield, so mighty, so strong. Cú Chulainn's spear, so quick, so sharp. The battle rages on, and with each strike, the distance between them closes. Will Cú Chulainn's fury overwhelm him, or will Ferdiad's defenses hold strong?*

**Morrigan**: *The water is his weapon now, but Cú Chulainn is no weakling. This will be the true test of strength. Will he overcome his old friend? Or will he fall, consumed by the same madness that brought him this far?*

**Morrigan**: *You've played the game. You've made your choices. But now? Now, the weight of it all is on your shoulders. Stand tall, or crumble beneath the weight of your own guilt.*
### Barks



## Level Design
###First-Time User Experience (FTUE)**
-------------------------------------

Tutorial -- how the game introduces each gameplay or feature to the player

Tutorial Level 1

**Movement** - The player is introduced with the movement mechanics at the start of the game. The letters (W, A, S, D) will appear on the screen, telling the player to use them. After he uses most of them the next steps of the tutorial will continue.

**Dash** - The player sees a seemingly impossible hole which he needs to dash through to progress the level.

**Attack** - Seeing the first enemy, the player gets the chance to use his normal attack.

**Ability's** - After the first enemy, a couple of enemies could be found not long after, where the player gets the chance to use his ability's.

**Ultimate Ability-**

**Mushrooms** -- The player can pick up this item by coming close to it. The green indicator will show that the player is close enough to pick it up and use it. After he uses it, he will gain back a portion of his health.

**Enemy-** In the final room the player will have to face off with an opposing creature that will attack him. He must use all the learned mechanics to defeat them and survive.

**Narrator** - At the end of the level he is introduced to Morrigan who will keep him company and be the narrator of this game

Level 1

**Falling debris** - the raid causes some rocks and house parts to fall into the area.

**Fire** - hurts the character.

**Morrígan enchant** - Morrígan says the fight is too easy and enchants enemies (aura vfx) making drop exploding runes during their attack.

**Ambush** - some enemies are hidden inside houses. When the player approaches the area, they come out of them to attack the player.

**Barricades** - fiery obstacles block your way and hurt you. Once enemies in that area have been defeated, fire disappears, and player is able to break the barricade to advance.

**Transformation** (**Ríastrad**) - In the middle of the level, an in game cutscene will player showing Ferdiad escaping with the bull. Once cutscene is over, the player is shown an audio and visual cue to enter this mode. After the first transformation a bar will appear indicating to the player the rage charge, where the player can activate the ability once again, after the meter is full.

Level 2 part 1

**Puzzle** - The player will see some rocks that are different from the ones seen during the level. Near them there will be a door similar to those rocks so the player can imagine that those rocks work together with that door.

**Miniboss/Boss** -- A cinematic will play introducing the boss. After that a huge orange bar will appear on the lower part of the players screen showing the bosses health, and above that his name. Dealing damage to him will lower his health and when it reaches 0, the player wins. Every boss in the game has unique fighting style.



###Metrics
---------

Define the size for every element in game (doors, covers, space for combats...).

Tilles: 1m*1m

Player: 1.6m* 0.8m*0.6m

Dash: 2.5 m

Holes: 2m

Combat space:

Cover:

###Nomenclature
---------

Define the name for the levels and for every element in the scene.

(This just for the beginning to know which assets go where, so it should be a short and simple name)

Tutorial lvl 1: Tutorial

Level 1: Capital

Level 2: Lands

Boss: Fjord

(See Eli's naming convention for every mesh)

- Define your environmental language before you start building anything,

§ list of mechanics that can interact with the environment and their rules and color coding: Moving (run/walk), Jumping, Take cover...

**Moving: **Let's the player move around in the environment.

**Dash:** Some impossible optical can be passed by a dash, which moves the player super-fast in the targeted direction.

**Destroying the environment: **Some element of the environment can be broken by attacking it, either by the player or the enemy.

**Puzzles:** They change the environment by opening pathways for the player.

**Game world**: How the game is structured (macro-level), Locations, color, mood (keywords). It can be visually explained with diagrams or flow charts.

###LDD(** **Levels)-Level Design Document:**
-------------------------------------------

Breakdown description of each level: play duration, time of day, weather, music (...),

Win/Lose conditions,

List of gameplay elements: enemies, pickups, items (...)

Details on the levels purpose in terms of progression and story.

#### Tutorial lvl 1:

**Location: **The Praying room

**Color:** Brown.

**Mood (keywords):** Mystical, Magic, Mysterious, Ruined, Confused.

**Play duration:** 3:30 minutes, 3 without cinematic.

**Time of day:**  Twilight.

**Weather:** No weather (interior).

**Music (broad description):** In the ruins / cave area, the music could be calm, giving a vibe of uncertainty, confusion and mystic, as the protagonist passes out and wakes up to find the bull has disappeared. While the music plays, there should also be good ambient sound to make it more immersive. After leaving the cave and entering the interior of the house, the music could change something a bit more intense, as the player would be entering in combat.

Song in the house-<https://www.youtube.com/watch?v=l2mAEr0Ggb0&list=PLM7zZ2LWnTOsPRiXLiYolLqMNNuKoiHoB>

Song in the cave-<https://www.youtube.com/watch?v=eGPuSQN2t3o&list=PLHN-dyL3TxcLmAjCTTt0hZ070eBeMQWHF&index=8>

or <https://www.youtube.com/watch?v=iqkQRgGdAPo>

**List of gameplay elements:**

**\
**

|

**Enemies**

 |

**Traps**

 |

**Pickups**

 |

**Items**

 |
|

Changeling

 |  |

Weapon

(Gáe Bulg)

 |

Terrain

Cave

Stairs

House

 |

Rocks

Vegetation

Debris

 |
|  |

Mushrooms

 |

Temple

Statues

 |

Barrels

Boxes

Torches

 |

**Progression**

*Game: *This level is designed to teach the basic mechanics of the character, which would be the movement mechanics (Moving and Dash) and survival mechanics (Attacking and Healing).

*Story:* The player will learn the backstory of the kingdoms and that the bulls were stolen and that our hero is a skilled warrior in combat and in movement. And also, he must find a way to escape the cave and discover what has happened outside.

**Win/lose condition:**

- **Lose condition:**

Lose all health (Not healing with the mushrooms and dying by the enemies).

Falling of the map (Failing the dash)**.**

- **Win conditions**

Finish all the obstacles.

#### Lvl 1:

**Location: **Inside the Capital of Ulster, Cooley.

**Color:** Red.

**Mood (keywords):** Chaos, destruction and urgency.

**Play duration:** 5 minutes with cinematic, 4:30 minutes without cinematic.

**Time of day:** Sunrise.

**Weather:** Clear sky with some clouds.

**Music (broad description):** Celtic metal. Example: (00:30 min) <https://www.youtube.com/watch?v=U5u9glfqDsc>

**\
**

**List of gameplay elements:**

**\
**

|

**Enemies**

 |

**Traps**

 |

**Pickups**

 |

**Items**

 |
|

Changeling

 |

Fire

 |

Mushrooms

 |

Mountain

Terrain

Islands

 |

Clouds

Rocks

River

Vegetation

Debris

 |
|

Banshee

 |

Falling debris

 |

Pickups that enemies drop after you defeat them

 |

Bridges

Broken bridge

Watermill

Chariot

 |

Vases

Barrels

Boxes

 |
|  |

Morrígan enchant

 |

Pickups that drop after breaking an item

 |

Wooden supports

Houses

City gates

Walls

Barricades

 |

"Dead" people

Ulster warriors

 |

**Progression**

*Game: *This level is designed to show the player the following:

1. Introduction of some traps such as the falling debris (this one will be reused for the boss fight), fire (previously foreshadowed in tutorial, maybe used in tutorial as well), Morrígan enchant and ambush (both may be used on the next levels).

2\. Use of barricades to force the player to fight.

3\. Use dash mechanic to cross broken bridge.

4. After breaking vases, barrels and boxes, you get pickup items.

5. First appearance of Ferdiad with the bull, the boss of the game.

6\. Animated cutscene that shows Cú Chulainn and Ferdiad's training.

7. City gates collapse (barricade).

8. First Ríastrad transformation for last platform.

*Story:* The player finds out that his city was attacked by monsters and that a curse has been cast on the people living there with the suffering of Ulster warriors on the ground all around the city. After fighting the creatures, he finds out that the opposing kingdom is behind this, seeing that his friend, Ferdiad, and the enemy's army are leaving with the bull. The player will after that learn about their friendship and backstory, and that our hero has a hidden ability. Infusing his demigod powers with anger he enters a state of pure chaos where he becomes stronger and more violent. Defeating the last remaining enemies, we would see that the city is built on the mountain where the river we see through the story is born.

**Win/lose condition:**

- **Lose condition:**

Lose all health (Not healing with the mushrooms and dying by the enemies).

Falling of the map (Failing the dash)**.**

- **Win conditions**

Level 1: Reach the city gates.

#### Lvl 2 part 1:

**Location: **Muirthemne, The river of Ulster

**Color:** Green.

**Mood (keywords):** Calm, Relax, Will to explore, Epic

**Play duration:** Around 10 minutes

**Time of day:** Morning/Midday.

**Weather:** Clear sky.

**Music (broad description):** Epic Adventure music. As the game is based in Nordic mythology, the music should be too. During the miniboss the music changes for an action music.

**List of gameplay elements:**

**\
**

|

**Enemies**

 |

**Traps**

 |

**Pickups**

 |

**Items**

 |
|

Human Soldier

 |

Ambush

 |

Mushrooms

 |

Mountain

Terrain

Islands

 |

Clouds

Rocks

River

Vegetation

Debris

 |
|

Human Archer

 |

Morrígan enchant

 |

Pickups that enemies drop after you defeat them

 |

Bridges

Broken bridge

Bridge Monoliths

 |

Broken bull statue

Stones telling the story (in the last bridge before boss battle)

Stone faces

Puzzle stones

 |
|

Ellen Trechend

 |  |

Pickups that drop after breaking an item

 |

Rock stairs

Rock fences

Barricades

 |  |

**Progression**

*Game: *As it is the first part of the second level is a place to relax from combat (as the player comes from a big battle) and center more in story and puzzles. There's a couple of enemies to not forget about combat and at the end the player encounters the miniboss which is an opportunity to test everything learned so far.  There is also a puzzle where the player will see some rocks that are different from the ones seen during the level. Near them there will be a door similar to those rocks so the player can imagine that those rocks work together with that door. Solving the puzzle will let the player progress.

*Story:* The player finds out the world he's surrounded by.  See ancient stones and magic will give a sense of

**Win/lose condition:**

- **Lose condition:**

Lose all health (Not healing with the mushrooms and dying by the enemies).

Falling of the map (Failing the dash)**.**

- **Win conditions**

Level 2 part 1: Defeat the miniboss.

**\
**

#### Lvl 2 part 2:

**Location: **Tír na nÓg, The Land of Eternal Youth

**Color:** Gray.

**Mood (keywords):** Terrifying, dangerous and unpredictable.

**Play duration:** 6 minutes with cinematic, 5:30 minutes without cinematic.

**Time of day:** Afternoon.

**Weather:** Cloudy and fogy (rain).

**Music (broad description):** Celtic spooky music. Example: (18:00 min) [**https://www.youtube.com/watch?v=U5u9glfqDsc**](https://www.youtube.com/watch?v=U5u9glfqDsc)

**List of gameplay elements:**

**\
**

|

**Enemies**

 |

**Traps**

 |

**Pickups**

 |

**Items**

 |
|

Soldiers

 |

Ice mist

 |

Mushrooms

 |

Mountain

Terrain

Islands

 |

Clouds

Normal rocks

Sharp rocks

Ocean

 |
|

Dullahan

 |

Skeleton hands

 |

Pickups that enemies drop after you defeat them

 |

Bridges

Broken bridge

Debris

 |

Vegetation

Tall grass

 |
|  |

Ambush

 |

Pickups that drop after breaking an item

 |

Stone Houses

Graves

Statues

 |

"Dead" people

Ulster warriors

Weapons

 |

**Progression**

*Game: *The player goes through more enemies, and has to maneuver more complicated obstacles.

*Story:* The player looks at the other side of the magical world which is darker and gloomier. He also finds Ferdiad destroying a bridge with a sword, so he has to go a different more dangerous direction. In the end he finds himself standing in front of the entrance of the boss arena.

**Win/lose condition:**

- **Lose condition:**

Lose all health (Not healing with the mushrooms and dying by the enemies).

Falling of the map (Failing the dash)**.**

- **Win conditions**

Reach the waterfall.

#### Boss:

**Location: **Fjord

**Color:** Dark Blue.

**Mood (keywords):** Bittersweet, Intense, Tragic.

**Play duration:** 4 minutes, 3:30 minutes without cinematic

**Time of day:** Midnight.

**Weather:** Overcast sky after rain, with some sunlight passing through clouds..

**Music (broad description):** Tragic, Heavenly and Melancholic. A soundtrack with string instruments, percussion, and sorrowful vocals. There is a thing called (Keening (Irish: caoineadh, pronounced [ˈkiːnʲə]) is a traditional form of vocal lament for the dead in the Gaelic Celtic tradition, known to have taken place in Ireland and Scotland.) The Cranberries vocal singer Dolores O'riordan is said to be using this method in their songs. Very powerful stuff!

With this we can establish an emotional ambience. The music could intensify during key moments of the battle to emphasize the tragedy.

|

**Enemies**

 |

**Traps**

 |

**Pickups**

 |

**Items**

 |
|

Ferdiad

 |  |

Mushrooms

 |

Terrain

Islands

Cave

 |

Stars

Rocks

Pawn

Vegetation

 |
|  |

Bridges

Broken bridge

Chariot

 |

Barrels

Boxes

Debris

 |

**Progression**

*Game: *This is the final battle where the player has to use all he knows and do his best to beat the game.

*Story:* At the beginning, a cinematic will play showing Morrigan and her character, and briefly explaining her intentions. After entering the arena, the player has to face Ferdiad and protect the stolen bull. During the battle neither of the characters don't want to fight, but the battle must have a winner, which will directly influence their kingdoms ass well.

Defeating his friend, he finds out that both the bulls are dead, and the so-called victory was for nothing.

After that a cinematic will play showing the renovated city, and our hero still proceeding it, but with a sad expression on his face, still thinking about his late friend.

**Win/lose condition:**

- **Lose condition:**

Lose all health (Not healing with the mushrooms and dying by the enemies).

Falling of the map (Failing the dash)**.**

- **Win conditions**

Defeating the final boss.

**\
****\
**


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