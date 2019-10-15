# Entry 1 - Week 5 - 7 October 2019:
First entry to developer diary. Code development started last week but have since created a new project. May need to create a new one again, still getting used to Unity development and finding that some of the things I've done can be done far better. 
Currently following a tutorial for a basic horizontal shooter which I'm slightly modifying for it to be vertical. I reckon the foundation of Marks game can be built with this.

### Next Steps:
* Begin work on sprites for Ultan (need to figure out how to make sprites first...)
* Continue where left off with tutorial (Self-note: 29:00 --> https://www.youtube.com/watch?v=XCOTK-a-1cc)
* Get in touch with Mark about sprites for game I am currently developing. 

# Entry 2 - Week 6 - 14 October 2019:
Have been in touch with both developers involved in project. Ultan has requested a small change for my game in that when the game reaches a certain round the background and music changes. I quite like this change and kinda kicked myself for not thinking of it. Am currently in the process of developing the sprites for him. I have no current changes for Marks game as I am still in basic development of it. Have been in touch about sprites but still no rush. (Note: Have conversations stored in WhatsApp in-case proof on contact is necessary)
As for current game development.
* I have implemented bullet fire and have restricted the amount the player can fire so as to avoid spamming the keys and also to ease memory usage for the game.
* I have implemented enemies that are randomly spawned based on a 50/50 chance of being an asteroid or an enemy

### Next Steps:
* Fix collision
* Score + Health

# Entry 3 - Week 6 - 15 October 2019:
Small update this morning. Spent about 3 to 4 hours debugging between last night and this morning and found my issue. I wrote code for collision but couldn't understand why the enemy spaceship wouldn't enter game-play but the asteroid would. It turns out I may have a tagging issue. When the enemy spaceship spawns it seems to collide with it's own bullet, which means it's out of the game pretty much at spawn. I need to re-evaluate how I want things tagged and go from there.

### Next Steps:
* Tag each item correctly
* Implement fix for collision with enemy spaceship

# Entry X - Week N - Day Month 2019:
Some text here to replace with an entry...

### Next Steps:
* Text
* Text

