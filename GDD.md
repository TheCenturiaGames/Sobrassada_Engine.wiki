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