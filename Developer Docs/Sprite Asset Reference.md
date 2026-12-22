# Sprite Asset Reference
This page is intended for developers creating and working with visual assets (pixel sprites and character portraits).
## Pixel Art Sprites
### Image Format
Make sure animations are exported as a **sprite sheet**. In general, make the size of each frame a **multiple of 16** like 16x16, 32x32, 64x64, etc.
### Import Location
Put all pixel art sprites in Assets -> Sprites -> Enemies/Tiles/Weapons depending on what it is.
Follow convention of existing folder structure.
![Pixel Location](Images/Pixel%20Location.png)

### Import Settings
Pixel art sprites should be imported with the following settings:
- Pixels Per Unit set to **16**
- Filter Mode set to "**Point (no filter)**"
- Compression set to **None**
In the case of sprite sheets, **Open Sprite Editor** to slice the sprite sheet into individual frames.

![Pixel Import](Images/Pixel%20Import.png)

---
## Character Portraits

### Import Location
Put all character portraits in Assets -> Sprites -> Character Art
![Portrait Location](Images/Portrait%20Location.png)

### Import Settings
Full resolution character art can be imported with default settings. This means allowing for filters and compression. For reference, these settings are:
- Pixels Per Unit set to **100**
- Filter Mode set to **Trilinear**
- Compression set to **High Quality**

These can be tweaked as needed if the image looks weird. Note that a higher filter mode can lead to more blur and a higher compression can lead to discoloration, which is particularly noticeable on pixel art but not so much for high resolution sprites.
![Portrait Import](Images/Portrait%20Import.png)
