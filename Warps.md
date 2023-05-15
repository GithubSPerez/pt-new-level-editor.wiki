![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/71d9cee6-81cd-49fa-8b92-ca65370132da)

Warps are objects that send the player from one room to another.

The Letter objects from A to G are placement indicators, which are then used by warp objects to know where Peppino will end up.

## Hallways
The most basic warp object is obj_hallway. It instantly warps the player on collision.

![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/e3641b5c-aabc-429e-8f9f-fe9a0e893ad4)

obj_hallway has these 2 variables:
* targetRoom: which room to send the player to
* targetDoor: the letter indicator in which to position the player once the warp is triggered

## Secret eye portals and Lap 2 portal
The Secret eye portal and the Lap 2 portal work in a similar way, but you just need to specify their targetRoom because they have specific position indicator objects (called secretportalstart and lapportalentrance respectively)

![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/567716ff-8fec-4830-b3cb-b1152a8ad4b5)

The Secret eye portal has an additional variable that needs to be set to true if it should act as an exit point for a secret room, it's the way the game has of differentiating between Secret entrances and Secret exits. When an eye is set to be an exit, you don't need to specify its target room.

![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/7539f37a-bb4a-45ae-a154-55496567f243)

## Doors and the Pizza box
![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/40ee6c46-a7af-46a3-a101-6461207e8673)

For these, you need to specify their targetRoom but their letter indicator is set automatically to whichever indicator object is colliding with them, as shown in the screenshot.


