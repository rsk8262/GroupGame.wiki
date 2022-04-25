# Table of Contents
[1. Assets](https://github.com/rsk8262/GroupGame/wiki/Technical-Design-Document#asset-list)

* [i. Unity Store](https://github.com/rsk8262/GroupGame/wiki/Technical-Design-Document#unity-store)
* [ii. Self Made](https://github.com/rsk8262/GroupGame/wiki/Technical-Design-Document#self-made)

[2. Class Assignments](https://github.com/rsk8262/GroupGame/wiki/Technical-Design-Document#class-assignments)

[3. UML Diagram](https://github.com/rsk8262/GroupGame/wiki/Technical-Design-Document#uml)

[4. Coding Guidelines](https://github.com/rsk8262/GroupGame/wiki/Technical-Design-Document#coding-guidelines)

[5. Game Glossary](https://github.com/rsk8262/GroupGame/wiki/Technical-Design-Document#game-glossary)

[6. Branching Policy](https://github.com/rsk8262/GroupGame/wiki/Technical-Design-Document#branching-policy)

[7. Other](https://github.com/rsk8262/GroupGame/wiki/Technical-Design-Document#other)

# Asset List

## Unity Store:

* Character Pack: Zombie Sample
    * Zombie model, animations
    * https://assetstore.unity.com/packages/3d/characters/humanoids/fantasy/character-pack-zombie-sample-131604

* Free zombie character sounds
    * Zombie sounds
    * https://assetstore.unity.com/packages/audio/sound-fx/creatures/free-zombie-character-sounds-141740

* Low poly Treasure pack
    * objectives/chests in the game
    * https://assetstore.unity.com/packages/3d/props/low-poly-treasure-chest-pack-126963

* Maze generator
    * The backbone for the maze generated within the game (modified by Qadeem)
    * https://assetstore.unity.com/packages/tools/modeling/maze-generator-38689

* POLYGON weapons
    * Weapons utilized within this project
    * https://assetstore.unity.com/packages/3d/props/guns/polygon-weapons-157724

* Post-apocalypse Gun demo
    * Sounds for the rifle
    * https://assetstore.unity.com/packages/audio/sound-fx/weapons/post-apocalypse-guns-demo-33515

* Simple Modern Crosshairs
    * 2D crosshair bitmap
    * https://assetstore.unity.com/packages/2d/gui/icons/simple-modern-crosshairs-pack-1-79034

* Weapons of choice
    * Pistol sound
    * https://assetstore.unity.com/packages/audio/sound-fx/weapons/weapons-of-choice-free-101807

* Background image from https://wallpaper-house.com/data/out/5/wallpaper2you_58448.jpg

## Self-made
* Animations for player
* Spawners for game
* Rigging for weapons
* Camera for viewing

# Class Assignments
**All classes were made and programmed by Cloudhax23/Qadeem**
* Active Weapon - The currently active weapon and management of the player
* EnemyAI - handles the animations and behavior of the AI
* EnemyAI_SoundController - handles the sounds the AI makes
* EnemySpanwer - the AI spawner/cluster manager
* HealthBar - relates to the visible health bars in 3D on top of AI
* HealthBarPlayer - the player's 2D health bar shown on the main Canvas
* PlayerManager - handles the player-related events
* Spinner - Spins objects 360degrees in intervals. 
* TopDownController - primary logic module for handling top-down movement and animation triggering
* Weapon - class that is assigned to each weapon that allows for firing and animating
* WeaponPickUp - A trigger manager for weapon sphere collection 
* WeaponSpawner - the weapon spawner/cluster manager

# UML
![](https://github.com/rsk8262/GroupGame/blob/main/UML%20class.png)

# Coding Guidelines
* All code is organized based on in-class conventions
* This can be seen with the materials, animations, controlled, etc.
* All file names are capitalized for each participating word
* Camel case is used for variable naming
* Consistency of naming conventions due to a single programmer
* Categorical Hierarchy is established 

# Game Glossary
* Zombie - Equates to NavMeshAgent or AI within the game context
* Player - refers to the player class
* PlayerTransform - refers to the player's transform
* Animation - refers to rigging/animations contained within this game

# Branching Policy
* As an individual developer, I established a branching policy based on the features of the game that are being implemented. For example, the game manager integration would have a branch referred to as "feature/game-manager". 
* All features are merged into the dev branch
* Dev is tested thoroughly and merged into main.

# Other
* The assets list does NOT include standard Unity Assets that are free to use. These include particle systems and VFX supplied by Unity.
