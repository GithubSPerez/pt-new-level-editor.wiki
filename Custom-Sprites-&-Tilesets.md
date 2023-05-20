All custom sprites go into the sprites folder present in your tower directory.

![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/b3d2028b-5cb1-4f98-8acb-7f5399dc4b2d)

## Sprite files
Sprites are composed of 2 files:
* [sprite name].png: this is the sprite's image.
* [sprite name].ini: this contains all of the sprite's attributes like frames and offsets, although it's not necessary if you just want to add a single image as a sprite.

Sprites with multiple frames are handled as a horizontal strip, you need to specify either the number of frames or the width of one frame so the sprite gets loaded correctly. That's what the .ini file is for.

![pepmaker](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/e42207ee-7158-4f2a-8580-6017a992a41b)

## Sprite .ini structure (and how to add a tileset)
    [properties]
    images : number of frames the sprite has*
    image_width : width in pixels of a single frame*

    [offset]
    centered : boolean, if set to 1 then offsets are set relative to the center of the image
    x : the x origin of the sprite
    y : the y origin of the sprite

    [tileset]
    size : the size in pixels of one tile, counts as both width and height**

*The "images" property and "image_width" property are interchangeable, if you set one you don't need the other.

**If the tileset size is NOT omitted from the .ini file, the sprite will automatically count as a tileset. Also, tile sizes that aren't 32x32 will automatically get scaled up to fill that space in-game.

Here's some examples of a sprite's .ini file:

![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/a3460afa-29a7-4c85-bfa0-dcfc3dcf375b)
![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/236a599e-81b8-4fe5-b574-ffddfd9454d6)
![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/3c985aa5-3c6a-40d0-9071-b615dd178d97)



