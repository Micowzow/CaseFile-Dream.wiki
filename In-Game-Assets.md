# Tiles

## Tilesets
- all tiles must be 32 by 32 pixels.
- each tileset should be contained in its own .png file.
- Tilesets meant to be decorations specifically for another tileset should be named after their main tileset Eg. tilesetBricksDecor.

### importing Tileset to unity
see [Importing Into Unity](https://github.com/Micowzow/CaseFile-Dream/wiki/Animations#importing-into-unity)

## Proportions
- the main character is small for the world around them, items that could be comfortably carried by other characters are about as big as the main character 
- rule of thumb, regular sized carryable props such as candles or books should be around one block (32*32) in size
![regular sized character, main character, items that can be carried by main character](https://github.com/Micowzow/CaseFile-Dream/assets/163104465/b44ee9fc-0225-499b-ad82-bf2f7bc33924)

### 

## Environment
- Environment assets are kept in the ArtAssets -> Environment folder in the unity project and will be separated into level folder
- Environment assets are separated into layers
1.  BG3
1.  BG2
1.  BG1
1.  MG
1.  FG1
1.  FG2
*   Layering system is used for the parallax system of the camera
*   Background layers that appear further away have a higher float parallax value and get lower values the closer they are to the player e.g BG3 = 2f, BG2 = 1f
*   Foreground elements work with negative float values and get higher as they move away from the player e.g. FG1 = -1f, FG2 = -2f

## Lighting
* Lighting system work off of the Unity 2DURP lighting system
* 2D lights are used and must have the Unity 2D lighting script attached to them in order to work
* Level lighting is set to sorting layers for each background and foreground layer
* Player and platforms have their own separate Global lighting layer
* When creating a Light assign it to the targeted sorting layer that it is affecting

## Particle Systems

particle systems are placed in the Particles folder inside the Prefabs folder

any particle system is to be turned into a prefab

[This Tutorial](https://youtu.be/Oo6ktMZzzhg?si=qQNPJsjGPt3LmpOq) goes through all settings relevant to particle effects made
