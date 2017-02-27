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

--Progression Report--  
A. Implemented the ability to defeat enemies, enemy spawner, better enemy AI and started work on a failure state.  
B. I Coded the "defeat enemy" script, as well as configuring colliders to work with the script. Basic functionallity on Enemy Spawner object.  
C. Implement full death screen, including scene change. Adding main menu scene and ability to respawn.  
D. Edit Player Death script to call death screen scene and editing default scene to start scene. 