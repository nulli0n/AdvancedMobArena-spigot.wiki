For playing on arena, you can reward players by giving them custom items and executing commands. Rewards can be given to all players or to a random one. Every reward has a list of conditions when it will be given. Also, you can set if reward should be given in game instantly, or after the game, and set the reward chance.

Let's create a simple reward that will give us an apple for each wave end.

Open /ama editor, click on Arena Manager, select an arena, and click on Reward Manager:
![](https://iili.io/tTbqT7.jpg)

Click on New Reward:
![](https://iili.io/tTbKpS.jpg)

Reward is created. Let's change it a bit. Click on reward in GUI:
![](https://iili.io/tTbFv2.jpg)

Change reward name to Apple:
![](https://iili.io/tTb3Yl.jpg)

Toggle reward 'late' state to give it right in game:
![](https://iili.io/tTbBj9.jpg)

Set reward chance to 100%:
![](https://iili.io/tTboCu.jpg)

Add an apple to reward items list:
![](https://iili.io/tTbz4j.jpg)
![](https://iili.io/tTbxEb.jpg)

Now, set the [Game Events](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Game-Event-Triggers) when reward will be given. We will give it on each wave end, so WAVE_END %1:
![](https://iili.io/tTbuYQ.jpg)

Let's try it!  
![](https://iili.io/tTbAvV.jpg)

We got our apple!