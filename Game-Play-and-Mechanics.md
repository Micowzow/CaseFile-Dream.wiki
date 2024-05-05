## Description ##
CaseFile Dream is a puzzle-based platformer focusing on exploring within a time limit. Inspired by games like Hollow Knight and Celeste, CaseFile Dream includes dynamic parallax effects to immerse the player in its dream-like world. While being a platformer, the game is not action-based, with no combat elements besides dodging enemies. And, while under the clock, the game relies on players' concentration to solve puzzles and explore strategically. It is a story game with an active narrative. With a quick mind and good platforming skills, players can find new clues (or memories) to understand the game's plotline and solve the mystery.

## First Five Minutes ##
After opening the game, the players are presented with the main menu. Most of the screen is pitch black aside from an open window, which lets bright light shine in. Here, the main character's silhouette is outlined as they stand in front of the door, inviting the player to play and explore the world ahead of them. The menu screen has three buttons: Play, Pause and Exit. The player can navigate the main menu with the mouse and left-click to select the buttons. Pressing the Play button will lead players into the tutorial room and the beginning of the game. The Exit button will close the game. 

The first level is a basic tutorial for the game. A timer will appear at the top of the screen to push a sense of urgency onto the player. They must complete the level inside of the timer. It also acts as an estimate for how long the gameplay is. Other UI elements, aside from WASD, which appears next to the character, are immediately introduced through in-game text when the player presses play. These guidelines showcase how to interact and solve the puzzles. We do not currently have a controls section in the game's settings, so having the text on screen to direct the player is critical. The objective is not revealed until the player enters the next area and interacts with the Church. 

The main gameplay introduces immediately the importance of _light_ to the game. When players enter the game, they are encouraged to interact with different forms of light to solve puzzles. The first light comes from a firefly, which allows them to light their first candle with a bright blue flame. Very clearly, by teaching the player how to access light through the candle, the game is introduced with a puzzle system: players must use the light in some way. Upon doing so, players can run around with their now-lit candle. The left side is blocked, but the right continues forward, leading them to their first block: the door. Players can only pass the door by jumping to the window and placing their lights. After doing so, they meet their first enemy, whom they must dodge, and their first elevator. If the player runs into the enemy, the player will respawn at the beginning of the game. However, if dodged, the player can progress to the elevator. By using the Q button, players can remove their light from the candle holder to power the elevator mechanism, leading them further into the map. Here, it reveals to the player one of the uses of the light: to access new and inaccessible areas. Without light, you cannot progress. However, after using the firefly's light to open the door, their candle is unlit, and players must return to the beginning to relight their candle. Returning with the light, players can access the elevator. After taking the elevator up, the player is met with three options: another elevator, a lantern that holds another colour of light, and an old man who instantly says hello. From here, the player must choose which way to go: to explore or talk to the man, to gather more fire, or to try to work the elevator. These choices are a large part of the gameplay and continue throughout the tutorial level. At the end of the level players will have discovered a hole in the ceiling in which they can climb to access a new area: The Cathedral. 

### Controls and Mechanics ###
* Pick up candle: E
* Use light: Q
* Walking: WASD
* Continue Dialogue: Left click/F

### Movement ### 
The movement is controlled by a custom script utilizing movement modeled off of 2D games such as Celeste and Hollow Knight. The controller uses a 2D rigidbody and Vector 2 movement inputs on a 2D TileMap.

### Player ###
The player uses Left and Right basic movement inputs for Horizontal movements. By holding W (the Up movement input), players can control their Jump height and speed.

### Jump ###
The Spacebar Key inputs control the player jump based on when and how long the key is pressed down for
Coyote Jump: Coyote Jump allows the player to Jump for a short amount of time after leaving a platform. 
Jump Time: Holding the Jump key down for a longer period of time allows the player to jump higher.

Levels: Each level will have a different theme to the other to symbolise different areas and creatures in the dream Forest. The first level: The Tutorial is themed around the outskirts and underground of the Forest. It features large overgrown tree roots and cave systems that lead up towards trees in the next scene.

### Interaction ###
The player can use the 'E' key to interact with various types of objects
* Examine Interactions: Examinable items or Environment elements create a pop up window with an image and a description window when the player interacts with them. eg. Objects such as Signs or objects of interest.
* Pick Up Interactions:
* Grab Interactions: Grab Interactions are items that can be held by the player in their hand to help complete puzzles or interact with other world elements. eg. Lanterns to light up dark areas
* Elevators
* Doors

### NPC Interaction ###
* When the player walks into the trigger for an NPC they will begin to speak to the player with pop up dialogue boxes
* Players can hit the F key or Left click the continue dialogue button to advance dialogue
* NPCs will give the player information about an area or help with certain puzzle elements

## Candles and Flames ##
* fireflies at start (cannot unlock doors but can unlock elevators)
* different flames to unlock certain doors
* three flames at once
* game-play: being strategic and exploring the map to find the different flames to access more

## Hazards and Enemies ##
Death Pit: Players have the opportunity to fail their jumps and fall out of the map which kills them. Any light they have picked up remains with them. The aim is to utalise death to help exploration. Players are supposed to die and fail their jumps. The map is dark making platforming difficult. By dying, players realise what works and what does not after repeated deaths.
Enemies: We have one current moving enemy located on solid assets. For instance, the ground and platforms. Upon touching him players will instantly die. 
Combat: Currently there is not any fighting mechanics. Gameplay is focused on platforming. 
Countdown Timer: When the timer runs out players will respawn at the beginning of the game, effectively dying.

## Waypoints ##
Upon death players will respawn at the last waypoint they clicked on. These waypoints include Spawn and each Beacon.