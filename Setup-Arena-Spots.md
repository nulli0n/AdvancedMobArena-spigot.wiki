In AdvancedMobArena, we can create spots, a special places, that can be changed during the game at certain conditions. Such feature allows you to dynamically change the arena environment, creating opening/closing doors and other cool things!

Let's create a spot, that will open/close the gate to our second region we created in [Region Lock/Unlock State](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Setup-Region-States) guide.
Open /ama editor, click on Arena Manager, select an arena, and click on Spot Manager:  
![](https://iili.io/tuRPb2.jpg)

Click on New Spot:
![](https://iili.io/tuR4R4.jpg)

Enter unique spot name (do no use spaces and special characters), let's use gate:
![](https://iili.io/tuR6Ol.jpg)

Spot is created. Now we have to define cuboid spot area, where we change our blocks. Click on spot in GUI:
![](https://iili.io/tuRrJf.jpg)

Click on Spot Cuboid Tool to get a cuboid selector:
![](https://iili.io/tuRLW7.jpg)

Set two corners for spot area like we did it with regions in [Creating an Arena](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Arena-Creation) guide:
![](https://iili.io/tuRQs9.jpg)

Cuboid is defined. Now we have an area, where we will build different spot stats. Click on Spot States:
![](https://iili.io/tuRD0u.jpg)

Click on New State:
![](https://iili.io/tuRtfe.jpg)

Enter unique state name (do not use spaces and special characters). First state will be opened:
![](https://iili.io/tuRbUb.jpg)

State created. Let's set the [Game Events](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Game-Event-Triggers) when this state will be used. Our region is unlocked at end of the 3rd wave, so we will use the same trigger:
![](https://iili.io/tuRpJj.jpg)

Now let's rebuild this gate to make it 'opened'. Click on a state with Shift+Left and start building:
![](https://iili.io/tuRy5x.jpg)

We removed a few iron bars and changed red block to green ones.  
Now we create a closed state, doing the same steps. For triggers, we will use GAME_START true and WAVE_START 4 to close gate at game start and when the 4th is started, as our first region will be locked at that wave:
![](https://iili.io/tu59OQ.jpg)
![](https://iili.io/tu5HbV.jpg)

Don't forget to enable our spot:
![](https://iili.io/tu5dzB.jpg)

Let's try it now!
![](https://iili.io/tu52WP.jpg)
![](https://iili.io/tu5KqF.jpg)

Our gate is working!