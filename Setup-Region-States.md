You can lock/unlock certain regions during the game. It can be useful to create map progression, where players should reach final location and fighting with different mobs on the way; creating special zones for boss rounds; and so on!

Let's consider a simple example about forcing players to move to the next arena region after some rounds.  
We created a new region by the same steps as in [Creating an Arena](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Arena-Creation) guide, named it second. Now we have to specify conditions, when this region will be available for playing.

Open /ama editor, click on Arena Manager, select an arena, click on Region Manager and select the newly created region.  
First, let's make it LOCKED at start of a game using [Arena Game Events](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Game-Event-Triggers):
![](https://iili.io/tTZlCG.jpg)

Then, let's make it UNLOCKED at end of the 3rd round:
![](https://iili.io/tTZ7TX.jpg)

Now, we need to make our first region LOCKED at end of the 3rd round, so players will have a time to move to the second one instead of instant teleporting:
![](https://iili.io/tTZaQs.jpg)

And make it UNLOCKED at a game start, because we defined events for locking:
![](https://iili.io/tTZT2p.jpg)

Also, we can create hologram (if you have HolographicDisplays installed) to display state of the second region. We can do it using the Region Hologram Tool from Region Setup Kit of our second region:
![](https://iili.io/tTZG3l.jpg)

Let's check how it's going!
![](https://iili.io/tTZVvS.jpg)

Our first region gets locked and arena suggests us to move to the next unlocked one.