Wave Amplificators allows you to increase/decrease mobs difficulty during the game by increasing it's level and amount. Mob attributes depends on the mob level, which you can change in mob config. MythicMobs mob levels is also supported.

Let's create an amplificator for our zombies wave that we created in [Creating an Arena](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Arena-Creation) guide. This amplificator will increase amount of mobs for each few arena rounds.  
Open /ama editor, click on Arena Manager, select an arena, click on Wave Manager -> Waves, select a wave, and click on Wave Amplificators:
![](https://iili.io/tu0f1I.jpg)

Click on New Amplificator:
![](https://iili.io/tu0KqN.jpg)

Enter unique amplificator name (do not use spaces and special characters), let's say amp1:
![](https://iili.io/tu0qgt.jpg)

Amplificator created, but it does nothing. Let's fix it. Click on amplificator in GUI:
![](https://iili.io/tu03sp.jpg)

To define when this amplificator will have effect, we use [Arena Game Events](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Game-Event-Triggers). In our case we make it to 'trigger' every 2 rounds:
![](https://iili.io/tu0CdX.jpg)

Now, we have to set which mob setting it will affect. In our case we make it to increase amount of each mob in a wave by 1:
![](https://iili.io/tu0n7n.jpg)

Note: Amount value are applied to all mobs of a wave, so in our wave zombies we have by default 4 zombies and 1 zombie villager. So, when amplificator is triggered, it became to 5 zombies and 2 zombie villagers.
Let's try it in game!
![](https://iili.io/tu0oes.jpg)

On second round amount of mobs is increased from 5 to 7 as we planned.