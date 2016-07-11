Welcome to the Maze-Escape wiki
## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
Escape the maze. Beat different levels. 

#### Gameplay Mechanics
The game screen moves with a blue circle controlled by the player. Swipe up, down, left or right to apply impulse on the circle in the same direction. Explore the maze and get objects to exit. Beat one level to enter the next. 

#### Level Design
A typical level would contain a locked door before the exit, a key and traps. In harder levels, the scene is dark except a circular area around the player. Find torches in the maze to expand the area. 
[Back to top ^](#)

---

### Technical

#### Scenes
* The start menu
Contains a start button that leads to the Game scene that contains the highest level unlocked and a "levels" button that leads to the level-selection scene
* Level-selection
Contains ordered buttons that leads to the game scene with increasing levels. 
* Game
The Game scene contains a blue circle that represents the player, a camera node, a level node and a reference node, all of which are at the center. The maze for specific levels can be added to the level node. The reference node refers to an image that blocks the scene except the circular area around the blue circle. 

#### Controls/Input
Motion of the ball controlled by swipe gestures (up, down, left or right)

#### Classes/SKS
* Classes
  * No custom class needed
* SKS
  * Trap, torch, view-blocker, key piece and levels 

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your game_
* Enable swipe gestures, design the easiest levels and add the key&door feature and trap. Add the view-blocker&torch feature if possible. 

#### Week 2
_finishing a playable build_
* Complete the blocker feature, add key piece and teleport features, code all the features added and complete the playable version.

#### Week 3
* Design more levels and complete simple tutorial. 

#### Week 4
* Add the start menu and the level-selection menu. Add pause button and time counter to the game scene. Enable fastest escape record. 

#### Week 5
_starting the polish_
* Animations, sound effects, user testing and adjustments. 

#### Week 6
_submitting to the App Store_
* Social features (optional), more user testing, final polishing. 

[Back to top ^](#)