# gta2-psx-singleplayer-maps
Conversion of PSX singleplayer maps of GTA2. It includes the PSX map landscapes, PSX tiles, and PSX script/missions. We intend to convert Hud briefs and messages as well.

The current goal is to replace old PSX briefs IDs. One example give by these two commands:
```
DISPLAY_BRIEF_NOW (694)
DISPLAY_MESSAGE (122)
```
After converting the id's, we will get
```
DISPLAY_BRIEF_NOW (7095)
DISPLAY_MESSAGE (1125)
```
where the last ones have briefs and message id's compatible with PC gxt.

To get the correct id's you can look and compare the PSX script with the respective PC script. 

The script code is almost similar to most missions. Some exceptions are some industrial district missions, where there are many differences between PC and PSX version. In this case we might need a different approach, such as changing the GXT file.
