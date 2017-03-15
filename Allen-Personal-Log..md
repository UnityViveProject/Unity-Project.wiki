1/39 - 2/3

* All other team members have used Vive
* Had meeting on Thursday the 2nd to discuss possible implementations
* Looked through SteamVR library / plugin documentation for Unity engine
* Updated repository, deleted Fall 2016 data and updated with new 3D unity environment

2/6 - 2/10

* Met with other team members in 241 to finalize implementation idea.
* Incorporated VR functionality into Unity test area with surprising amount of success.
* Interviewed potential client about the project

2/11-2/18

* Met with other team members in 241 to go over design images with other team members
* Added Sword model and colliders to both player object and sword. NPC characters now stop when hitting the player collider and can be moved around with the sword collider.
* Started coding scripts in C# to allow sword to be "equipped" via a trigger press, and to delete enemy objects when    they contact the sword collider. Neither script finished as of 2/18.

2/19-2/24  
* Completed delete enemy script and implemented, sword now able to "defeat" enemies.
* Created "Enemy-Spawner" object that will create a set number of enemies upon game start.
* Continued writing "equip weapon" script. Still requires bug testing before it can be implemented.
* Met with other team members in 241 to better tweak enemy AI, no longer has to have a target manually set, but automatically tracks player when Enemy is created.
* Worked with other team members to fine tune and bug fix the Enemy-Spawner.
* Worked with other team members to create a preliminary failure state. Currently deletes player object when an enemy collides with player collider (Not sword collider). Should fix soon, currently very disorienting.

2/25-3/13
* Fixed enemy spawner functionality, will now spawn enemies every few seconds rather than only once upon scene initialization.  
* Added rudimentary "Score" system, currently player is unable to see current score, score increments upon every run of the "Kill Enemy" script.  
* Added in intro area and respawn area, with touch activated buttons.
* Began work on more advanced enemy AI that can "teleport" (translate enemy X and Y coordinates in relation to players X coordinate). Currently unpredictable, will require more testing and logic fixing.
* Downloaded "skeleton enemy" model from Unity asset store, hope to replace current "Ethan" model once animations are mapped.

--Progression Report--  
A. Changed enemy spawner behavior to use coroutines and the "WaitForSeconds" function. Replaced previous sword model with a custom made 3D model to improve performance. Made edits to geography of game area to improve performance. Began work on alternate enemy approach patterns with AI, needs more time and testing before implementation.
  
B. I began work on improving enemy AI, as well as creating the "Start" and "Death" scenes, as well as coding the transitions. Downloaded "skeleton enemy" model, and created easily used prefabs of "Player" game object and "Enemy" game objects. Created primitive "Score" system. implemented ability to exit game from "Death" scene. created first full alpha build.
  
C. Work on enemy tracking, (AI currently seems to track collider object, not player object) Complete the teleporting enemy AI, Fully implement "Skeleton" model in place of "Ethan" model. make scoring system visible to player and carry over between scenes.
  
D. I will be primarily working on the enemy AI and scoring system 