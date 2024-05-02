Mechanics

### Movement ### 

The movement is controlled by a custom script utilizing movement modelled off of 2D games such as Celeste and Hollow Knight. The controller uses a 2D rigidbody and Vector 2 movement inputs on a 2D TileMap.

### Player ###

The player uses Left and Right basic movement inputs for Horizontal movements. Up movement Inputs control the player Jump height and speed.

### Jump ###

Spacebar Key inputs control the player jump based on when and how long the key is pressed down for
Coyote Jump: Coyote Jump allows the player to Jump for a short amount of time after leaving a platform. 
Jump Time: Holding the Jump key down for a longer period of time allows the player to jump higher.

### Interaction ###

The player can use the 'E' key to interact with various types of objects
* Examine Interactions: Examinable items or Environment elements create a pop up window with an image and a description window when the player interacts with them. eg. Objects such as Signs or objects of interest.
* Pick Up Interactions:
* Grab Interactions: Grab Interactions are items that can be held by the player in their hand to help complete puzzles or interact with other world elements. eg. Lanterns to light up dark areas

### NPC Interaction ###
* When the player walks into the trigger for an NPC they will begin to speak to the player with pop up dialogue boxes.
* Players can hit the F key or Left click the continue dialogue button to advance dialogue
* NPCs will give the player information about an area or help with certain puzzle elements