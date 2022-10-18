You can place chests inside arena regions with specific (custom) items that can be appeared there during the game.

Let's create a few containers for our region. Open editor /ama editor, click on Arena Manager, click on arena, click on Region Manager and select a region, where you would like to add containers.  
Now, click on Region Container Manager:
![](https://iili.io/tTLlNn.jpg)

We already have a few containers there since we created them in [Creating an Arena](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Arena-Creation) guide. If you don't have them created, navigate to that guide to create them.  
Let's make it so one container will contain heal potions, another one - strength potions. Click on first container:
![](https://iili.io/tTLcAX.jpg)

First, we change the maximal amount of items that will be appeared in container, setting it at 3:
![](https://iili.io/tTL0ts.jpg)

Then, we need to set conditions, when our container will be refilled using [Arena Game Events](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Game-Event-Triggers). We make it to refill every 3rd round:
![](https://iili.io/tTLa9t.jpg)

And now, we have to add our items to container:
![](https://iili.io/tTLGVf.jpg)
![](https://iili.io/tTLEoG.jpg)

Item order does not matter, because items will be added randomly on free chest slots.  
And we did the same steps for our second container, but with strength potions. Let's see it in action!
![](https://iili.io/tTLMP4.jpg)
![](https://iili.io/tTLWKl.jpg)

At a start of the 3rd round, our containers got potions inside them. We put 6 potions in each container and make it generate from 1 to 3 at once.