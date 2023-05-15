## Warps
![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/71d9cee6-81cd-49fa-8b92-ca65370132da)

Warps are objects that send the player from one room to another.

The Letter objects from A to G are placement indicators, which are then used by warp objects to know where Peppino will end up.

The most basic warp object is obj_hallway. It instantly warps the player on collision.

![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/e3641b5c-aabc-429e-8f9f-fe9a0e893ad4)

obj_hallway has these 2 variables:
* targetRoom: which room to send the player to
* targetDoor: the letter indicator in which to position the player once the warp is triggered

The Secret eye portal and the Lap 2 portal work in a similar way, but you just need to specify their targetRoom because they have specific position indicator objects (called secretportalstart and lapportalentrance respectively)

![image](https://github.com/GithubSPerez/pt-new-level-editor/assets/16352918/567716ff-8fec-4830-b3cb-b1152a8ad4b5)
