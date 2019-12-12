# Entry 20 - Week 14 - 12 December 2019:
This is my final entry to the developer diary. I have commented my code, included references, and removed some redundant code. This project was interesting and, as much as I was against the idea of not doing my own game, I ended up quite liking it. I just hope my submission is fine and I've met the requirements of the project. The only thing I was unable to include were the meetings Mark and I had, as they were mostly through spoken word after class. Now onto the next submission... 

# Entry 19 - Week 14 - 10 December 2019:
Have implemented an audio slider which works quite well in the settings page. Think Mark just wanted an all inclusive thing, the doc looks that way anyway (Where sound and music are on the one control).. will ask him tomorrow. Have also implemented this into the pause menus on each scene but haven't fully tested it, think it's a little buggy but it works so I might just have to leave it as is.
Want to add a control scheme and some text to the settings but I think that's his game done.
I won't have time to implement some of his features such as an upgrade screen and my current points system doesn't actually do anything but need to move on with other assignments.

### Next Steps:
* Wrap up and finalise

# Entry 18 - Week 14 - 10 December 2019:
With the help of a classmate I was able to get the shooting working for enemies. Did some restructuring on the enemies health, speed and firerate.
Implemented a pause menu but has a few bugs, working on a fix. Want to get the settings menu working also.

# Entry 17 - Week 14 - 9 December 2019:
Went about making the 6 levels that Mark wanted. This almost resulted in disaster. I copied in a new image with a the same name and unity shit the bed. It completely broke the editor and I got a 'guild is uninitialised' error. After about 2 hours of trying to sort out the meta-data and other subsequent bits I needed I finally have the levels implemented with their respective backgrounds. Gonna modify the waves now to add the difficulty.
Sound is proving to be a pain also, but working on it.

### Next Steps:
* Mobile
* Store Score -- Might not get that done
* Enemy shooting -- This is still yet to be done

# Entry 16 - Week 14 - 7 December 2019:
Added some sound into the game: shooting sounds, menu and main game-play music. Having issue trying to add in sound for when the enemy is destroyed.

# Entry 15 - Week 13 - 7 December 2019:
Created prefabs of all the different types of enemies. Shooting is still an issue. Added a score counter.

# Entry 14 - Week 13 - 6 December 2019:
Discussed with Mark about the game design, have a few ideas for points and score that differs from his document. 
Have made a main menu. Want to make a settings menu and add some more in game UI elements.

# Entry 13 - Week 10 - 13 November 2019:
Met with Mark today, he quite likes the direction the game is going and was please to see the prototype. Need to apply myself to the remainder of the projects so this will be parked for a while.

# Entry 12 - Week 10 - 11 November 2019:
Currently working on getting the round and wave UI working. Animation is proving to be fairly tedious... Got it working but it's a little buggy

# Entry 11 - Week 10 - 10 November 2019:
Fixed the minor GUI issue with the status bar so now both player and enemy have that aspect working. Implemented a wave spawner and round system. 

### Next Steps:
* Main Menu
* More GUI
* Flesh out round ideas
* Begin work on creating prefabs of all sprites

# Entry 10 - Week 9 - 6 November 2019:
Got it so the player can now respawn if they are killed. Need to implement a life system, shouldn't be too hard.

# Entry 9 - Week 9 - 5 November 2019:
Mark liked the sprites and have agreed to go forward with them. Development environment fixed, mountain of a mole-hill... Added better collision detection but is still in early phases. Added player damage, can now abstract and add to enemies.

### Next Steps:
* Continuing work on collision and destruction

# Entry 8 - Week 9 - 5 November 2019:
Sent sprites to Mark for his game, awaiting feedback. Managed to make a mess of my development environment for Unity so naturally all development is halted until this is fixed. Shouldn't take too long. 

### Next Steps:
* Fix Unity

# Entry 7 - Week 9 - 4 November 2019:
Starting from ground up again. Better testing planned. Background is implemented and generic one is prefabbed. Also changed the order of entries to newest to oldest.

### Next Steps:
* Add player - Shoot + deal damage
* Add enemy - take damage

# Entry 6 - Week 9 - 4 November 2019:
Have fully designed the sprites. Still have the same functionality code but the plan is to start from a better base level this time and to get a single playable level. Need to redo the prefabs but need to look at refactoring some of the code first.

### Next Steps:
* Re-build prefabs
* Re-build enemy spawner

# Entry 5 - Week 9 - 4 November 2019:
Designed my own sprites and glad I did because I'm after finding a lot of bugs after I implemented them. Building up a new level from the ground up because I feel the code base can be better. I think I could abstract things more and I also need to get used to pre-fabing everything I use. 

### Next Steps:
* Build remaining sprites

# Entry 4 - Week 9 - 4 November 2019:
Spent a lot of time away from this project trying to get other projects done. Don't have as much time as I would like to work on everything, especially due to having to work weekends and 1 day per week. Currently working on adding some UI stuff. Will be working on this heavily for the week so hoping I can get some form of start to finish prototype done for the deadline. Mark has sent audio but no sprites. Also, I re-read his document and there is no mention as to how many enemies spawn per round or how long the rounds are... Will need to design my own implementation for this.

### Next Steps:
* More UI
* Collision
* Full prototype in work

# Entry 3 - Week 6 - 15 October 2019:
Small update this morning. Spent about 3 to 4 hours debugging between last night and this morning and found my issue. I wrote code for collision but couldn't understand why the enemy spaceship wouldn't enter game-play but the asteroid would. It turns out I may have a tagging issue. When the enemy spaceship spawns it seems to collide with it's own bullet, which means it's out of the game pretty much at spawn. I need to re-evaluate how I want things tagged and go from there.

### Next Steps:
* Tag each item correctly
* Implement fix for collision with enemy spaceship

# Entry 2 - Week 6 - 14 October 2019:
Have been in touch with both developers involved in project. Ultan has requested a small change for my game in that when the game reaches a certain round the background and music changes. I quite like this change and kinda kicked myself for not thinking of it. Am currently in the process of developing the sprites for him. I have no current changes for Marks game as I am still in basic development of it. Have been in touch about sprites but still no rush. (Note: Have conversations stored in WhatsApp in-case proof on contact is necessary)
As for current game development.
* I have implemented bullet fire and have restricted the amount the player can fire so as to avoid spamming the keys and also to ease memory usage for the game.
* I have implemented enemies that are randomly spawned based on a 50/50 chance of being an asteroid or an enemy

### Next Steps:
* Fix collision
* Score + Health

# Entry 1 - Week 5 - 7 October 2019:
First entry to developer diary. Code development started last week but have since created a new project. May need to create a new one again, still getting used to Unity development and finding that some of the things I've done can be done far better. 
Currently following a tutorial for a basic horizontal shooter which I'm slightly modifying for it to be vertical. I reckon the foundation of Marks game can be built with this.

### Next Steps:
* Begin work on sprites for Ultan (need to figure out how to make sprites first...)
* Continue where left off with tutorial (Self-note: 29:00 --> https://www.youtube.com/watch?v=XCOTK-a-1cc)
* Get in touch with Mark about sprites for game I am currently developing. 