Open the editor /ama editor and click on Arena Manager:
![](https://iili.io/tTgUva.jpg)

Now click on New Arena:
![](https://iili.io/tTg83F.jpg)

Enter unique arena identifier (do not use spaces and special characters), let's type tutorial:
![](https://iili.io/tTggyJ.jpg)

We created basic config for our arena. Click on it in GUI:
![](https://iili.io/tTgSYg.jpg)

We need to create 'playable' zones for the arena, where mobs will be spawned, click on Region Manager:
![](https://iili.io/tTg6jR.jpg)

Click on New Region:
![](https://iili.io/tTg4Tv.jpg)

Enter unique region identifier (do not use spaces and special characters), let's type default:
![](https://iili.io/tTgPQp.jpg)

We created a config for our first arena region, now we need to setup it, click on region in GUI:
![](https://iili.io/tTgsCN.jpg)

Click on Region Setup Kit:
![](https://iili.io/tTgLGI.jpg)

We got special items to define region locations, let's start with region cuboid selection using Region Cuboid Selector:
![](https://iili.io/tTgQ4t.jpg)

Select two corners for region cuboid by left and right click on blocks:
![](https://iili.io/tTgt3X.jpg)
![](https://iili.io/tTrhSn.jpg)

Now, set player spawn location with Region Spawn Tool. Stay at a block, where you want set spawn, and use right-click with item in hand:
![](https://iili.io/tTrWFt.jpg)
![](https://iili.io/tTrXcX.jpg)

Now, add mob spawn locations using Region Spawner Tool. Click on block(s), where you want mobs to spawn (use right click on the same block to remove mob spawner):
![](https://iili.io/tTrMPI.jpg)
![](https://iili.io/tTrNAG.jpg)

Almost done, we also have Region Hologram Tool and Region Container Tool. The first one is not needed right now, let's use the second one. Take Region Container Tool in a hand and place some chests somewhere inside the region:
![](https://iili.io/tTrw9s.jpg)

Now right-click on them with the same tool in hand:
![](https://iili.io/tTrONf.jpg)

These chests can be used to generate some items inside them during the game on certain conditions.
Now select Exit/Save Tool and use it with right-click.
Region is almost done. Now click on Region Default to set region as default region:
![](https://iili.io/tTret4.jpg)

Default region is a region, where players are spawned when the game starts, default region is always active for the first arena wave.
Now, return to arena main editor menu and click on Wave Manager:
![](https://iili.io/tTr8V2.jpg)

Then click on Waves:
![](https://iili.io/tTrvol.jpg)

We need to define waves with mobs for our arena to spawn them in regions. Click on New Wave:
![](https://iili.io/tTrSPS.jpg)

Enter unqiue wave identifier (do not use spaces and special characters). We will use this identifier when adding waves in our regions. Let's type zombies:
![](https://iili.io/tTrgK7.jpg)

We created a wave, but it does not contains any mobs, let's add some. Click on wave in GUI:
![](https://iili.io/tTrrl9.jpg)

Click on Wave Mobs:
![](https://iili.io/tTrPHu.jpg)

Click on New Mob:
![](https://iili.io/tTr4Se.jpg)

In chat, you will see list of all available mobs (the ones from /mobs/ directory, and ones from MythicMobs if you have it installed). Let's select zombie and zombie_villager:
![](https://iili.io/tTriAb.jpg)

Now, we have two mobs in our wave. Let's change amount for normal zombies to 4, and spawn chance for villager ones to 30:
![](https://iili.io/tTrsNj.jpg)
![](https://iili.io/tTrLDx.jpg)
![](https://iili.io/tTrZoQ.jpg)

Ok, we created our first wave. Now we need to add to our region. Return back to arena main menu and click on Region Manager. Click on created region (default in our case) and click on Region Wave Manager:
![](https://iili.io/tTrtVV.jpg)

Here we should provide which arena waves we would like to spawn in this region. We have only one wave now, so we'll use it. Click on New Wave:
![](https://iili.io/tTrDiB.jpg)

In chat, you will see a list of all available arena waves. Click on wave we just created, zombies:
![](https://iili.io/tTrmKP.jpg)

Also, starting from version 7.5.6 you can provide multiple arena wave ids for the region wave. In game it will randomly select and spawn only one of them, bringing more dynamics to your arena.  
We added arena wave to our region, now we have to specify at which region spawners it will spawn mobs and at which conditions. Click on region wave in GUI:
![](https://iili.io/tTrpl1.jpg)

You can see Game Triggers button, which is used to define spawn conditions. You can make it to spawn at specified rounds. As it's the only wave in arena, we will make it to spawn each round.  
Click on Game Triggers. In chat, you will see a list of all available events/triggers. For now only WAVE_START trigger is supported. See [Arena Game Triggers](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Game-Event-Triggers) for more details about trigger values.  
We will type WAVE_START %1, which means each one (regarding to arena round number) round; %2 means each two, etc:
![](https://iili.io/tTryUF.jpg)

Now click on Wave Spawners. In chat, you will see a list of all region spawners available. Names of spawners are generated depends on the block type and amount of spawners for that block.
We have only two spawners in our region and will use both of them:
![](https://iili.io/tT4HHg.jpg)
![](https://iili.io/tT4JRa.jpg)

Return to region editor menu and click on Inactive button to enable our region. It should became green meaning we setup it proreply:
![](https://iili.io/tT4dOJ.jpg)

Our region is ready, but we also need to setup arena lobby and spectate locations. Return to arena editor and click on Arena Setup Kit:
![](https://iili.io/tT42Dv.jpg)

We got a few tools to setup global arena locations. Stay on a block, where you want to set certain location and use item with right-click:
![](https://iili.io/tT4FxR.jpg)
![](https://iili.io/tT4KVp.jpg)

Leave location is not necessary to setup if you want players to return back to their previous location instead of a special one.
Now use Exit Tool.
Basically our arena is ready for the first tests, enable it in editor:
![](https://iili.io/tT4fiN.jpg)

Let's try it out! Type /ama join tutorial:
![](https://iili.io/tT4BfI.jpg)

It's working! Now you have knowledge about creating basic arena. See other guides for more advanced setup.