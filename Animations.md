# Sprite Animations 
should be made in aseprite and exported into separate sprite sheets

[Tutorial for Aseprite Animations](https://youtu.be/B0enS9BJne4) 

size of cells should be consistent throughout animations of the same character 

naming format : sheetCharacterAnimationWidth-Height eg sheetMaincharacterWalk64-64

See [Naming Conventions](https://github.com/Micowzow/CaseFile-Dream/wiki/Naming-Conventions) for more asset type naming formats


![sheetMainCharaWalk64-64](https://github.com/Micowzow/CaseFile-Dream/assets/163104465/3b6d4826-c4b7-4715-8bd4-6293bd5d03ad)

---------
![sheetMainCharajump64-64](https://github.com/Micowzow/CaseFile-Dream/assets/163104465/5ac6c0b6-2dc2-41fe-8ae4-52e94af5214d)

-----
![sheetMainCharaIdle64-64](https://github.com/Micowzow/CaseFile-Dream/assets/163104465/6b2048db-3653-4af5-8fb5-c23204839a5e)


## Importing Into Unity

![import settings inspector unity](https://github.com/Micowzow/CaseFile-Dream/assets/163104465/ad5a4fe5-bc91-4d41-9336-bb3ce8045766)

After the PNG is brought into unity head into the inspector, change sprite mode to Multiple and head into the editor

![unity sprite editor](https://github.com/Micowzow/CaseFile-Dream/assets/163104465/f165d6a9-2bb8-4b16-bc9f-176e8a7dd39b)

In the Sprite Editor click on slice, set type to Grid By Cell Size, and input the size of the Sprite Cells into pixel Size Width and Height
- if naming conventions are followed, the width and height will be the last two numbers in the files name respectively


