Read how to add [Custom Sprites](https://github.com/GithubSPerez/pt-new-level-editor/wiki/Custom-Sprites-&-Tilesets) if you haven't.
## Level gate Variables

When placing a level gate (obj_startgate) you need to set 3 variables:

![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/432fe8b9-3921-4e20-851f-ad90d53c5a25)

* Level name: This is the level that Peppino will get booted to when entering the gate.
* sprite_index: This is the sprite that the Door frame will have. It has the following format:

![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/0d96178b-c541-4b23-a44f-d2ea2b178818)

The first frame should be the actual image that you want the door to be and the second frame is the clip mask for the background.
It's recommended  that you make the sprite the same dimensions as other level gates (192 x 288) and set its offset to the center, otherwise you'll have to figure out what offsets are needed for the door to not be misplaced.

* BGSprite: The sprite for the background of the gate. It has the following format:

![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/4dcaf6c5-4a17-4519-992e-a8cb9c84f1e0)

The frames from 1 to 3 are the background layers, each one is drawn on top of the previous one and have different parallax.
It's recommended that you make this sprite with dimensions 192 x 256 and set its offset to 96 horizontally (center) and 256 vertically (bottom), otherwise the background may get misplaced.
