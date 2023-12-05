# 🏟 Arena Structure
Before we can start, let me explain a bit of arenas structure.

All arenas consists of 'regions', aka playable zones. Each region has its own cuboid selection to determine its borders and create map protection. They can be used in many ways: creating boss rooms, different & dynamic mob spawnings, complete dungeon systems, etc. But if your arena has simple sqaure/ellipse shape with no extra rooms, a one single region will be enough for you.

Arenas are driven by internal [Script System](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Arena-Scripts) (don't be scared, it's really simple!). Spawning mobs (waves), giving rewards, unlocking regions, etc. all are done with these scripts. This will give you a lot of possibilities and freedom in your creations. **Please, check it out before start!**

<blockquote>
<b>⚠ Note:</b> Some buttons in the editor may change their positions/names with updates, but the creation process will stay the same.
</blockquote>

# 🧱 Creating Arena
When creating and managing your arenas, you will use in-game editor all the time. It's important to do things using the editor instead of plain config editing. To open editor type `/ama editor`.

<blockquote>
<b>Note:</b> In the most cases when creating things for arenas, you will be prompted to enter identifiers for them. You may find it annoying after some time, but it's very important to give you maximum control over your arena. These identifiers will be used when creating scripts for your arena, so choose them wisely.
</blockquote>

Time to create your first arena! Open editor (/ama editor) and follow the steps:
1. Click on `Arenas`.
2. Click on `New Arena`.
3. You will be prompted to enter arena identifier. Let's use `tutorial`.
4. Arena configuration created. Let's make it working.
5. Open (click) the arena.

<div align="center">
<img src="https://iili.io/JIqLj0Q.png">
<img src="https://iili.io/JIqLhqx.png">
<img src="https://iili.io/JIqLwgV.png">
</div>

# 🧭 Setup Arena
Each arena must have protection zone (so it can't be destroyed and no mobs will spawn there) with lobby and spectate locations for players.

To do that:
1. Click on `Setup Kit`.
2. Use `Protection Zone Tool` to select two corners to cover the whole arena map.
3. Use `Spectate` and `Lobby` tools to set spectate and lobby locations. Location is set from your position and direction.
4. Use `Exit/Save Tool` to save changes.
5. Approx result you can see below.

<div align="center">
<img src="https://iili.io/JIqtwg4.png">
<br>
<img src="https://iili.io/JIqte72.png">
<img src="https://iili.io/JIqtOdl.png">
<img src="https://iili.io/JIqtj1f.png">
</div>

# 🌍 Creating Arena Region
Each arena must have at least one region (aka playable zone). This is where mobs and players are spawned and fighting.

* You can create as many regions as you want. 
* Regions are useful for map progression, different mob spawns, boss fights, etc.
* Regions must be inside arena protection zone.

Region creation steps:
1. Click on `Region Manager`.
2. Click on `New Region`.
3. You will be prompted to enter region identifier. It will be used later in arena scripts, so name it wisely and remember it! Let's use `main`.
4. Region created. Let's make it working.
5. Open (click) the region.

<div align="center">
<img src="https://iili.io/JIqtkeS.png">
<img src="https://iili.io/JIqtvm7.png">
<img src="https://iili.io/JIqtSI9.png">
</div>

<hr>

First of all, select region zone:
1. Click on `Setup Kit`.
2. Use `Cuboid Selector` tool to select two region corners.
3. Use `Player Spawn Tool` to set spawn location for players. Location is set from your position and direction.
4. Use `Save Tool` to save changes and return to editor.
5. Approx result you can see below.

<div align="center">
<img src="https://iili.io/JIqtUXe.png">
<br>
<img src="https://iili.io/JIqtPrx.png">
<img src="https://iili.io/JIqt61j.png">
</div>

<hr>

Now, set our region as default one and enable it (make sure it does not complain about any problems):

<div align="center">
<img src="https://iili.io/HXDF4eI.png">
<img src="https://iili.io/HXDFizX.png">
</div>

<blockquote>
<b>Note:</b> Default region is the first place, where players will spawn on game start. Make sure your region bounds are valid and covers all your arena/room including floor.
</blockquote>

# 🌊 Creating Waves
Arena zone and locations are set. But no mobs will be spawned there. Let's fix that by creating a simple wave with zombies:
1. Go to `Arena Editor`.
2. Click on `Arena Wave Manager`.
3. Click on `Create Wave`.
4. You will be prompted to enter wave identifier. Let's call it `zombies`.
5. Wave created. Now open (click) it.

<div align="center">
<img src="https://iili.io/HXDFZqG.png">
<img src="https://iili.io/HXDFLss.png">

<img src="https://iili.io/HXDFDg4.png">
<img src="https://iili.io/HXDFmdl.png">
</div>

<hr>

Each wave is simply a set of mobs to be spawned together. Our wave don't have any yet, let's add a few ones:
1. Click on `Add Mob`.
2. A new entry will appear. We have to assign some mob with it since it's `null`.
3. Left click it and select `zombie` from a list of suggested values.
4. Create another mob for `zombie_baby`.
5. Also, we set amount of `zombie` mob to `4`, amount of `zombie_baby` to `2` and a chance for `zombie_baby` of `25%`.
6. Approx result you can see below.

<div align="center">
<img src="https://iili.io/HXDFp72.png">
</div>
<br>

You may notice the `Provider` field. If you have [Compatible](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Compatibility) custom mob plugins installed, you will be able use them as providers to spawn custom mobs. By default internal `AMA` provider is used with mobs created in `/mobs/` sub-folder.

# ⚙ Creating Scripts
Our first arena is almost done! The only thing left is to create a script to spawn our wave. If you still haven't checked out the [Scripts](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Arena-Scripts) page, it's a good time to!

We will spawn our `zombies` wave every time a new round starts. Let's start:
1. Go to `Arena Editor`.
2. Click on `Arena Script Manager`.
3. Click on `Create Category`.
4. You will be prompted to enter identifier. Let's call it `waves`, - where we make scripts for your waves.
5. Category created. Open (click) it.

<div align="center">
<img src="https://iili.io/HXDK9m7.png" border="0">
<img src="https://iili.io/HXDFyeS.png" border="0">
<img src="https://iili.io/HXDKJI9.png" border="0">
</div>
<hr>

Category names does not really matter. They exist to help you organize your scripts. Let's create a script for our wave:
1. Click on `Create Script`.
2. You will be prompted to enter identifier. Let's call it `spawn_zombies`.
3. Script created. It has `WAVE_START` event by default. Exactly what we need in this case.
4. Now, we need to add conditions and actions to it.

<div align="center">
<img src="https://iili.io/HXDKdXe.png" border="0">
<img src="https://iili.io/HXDK2Lu.png" border="0">
</div>
<hr>

Since we want to spawn our zombies **every** new round, we need a condition to check the current round number. In this case we will do it using the `% (EACH)` operator comparing to `1`:
1. Right click our script for conditions editor.
2. Click on `Create Conditions Section`. Learn about sections on the [Scripts](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Arena-Scripts) page.
3. You will be prompted to enter identifier. It does not really matter, so just type `default`.
4. Section created. Left click it to add a new condition.
5. You will be prompted to enter condition. Type `round_number % 1`.
6. Condition is added.

<div align="center">
<img src="https://iili.io/HXDKFqb.png" border="0">
<img src="https://iili.io/HXDKK1j.png" border="0">
<img src="https://iili.io/HXDKfrx.png" border="0">
</div>
<hr>

Now we need to add a script action that will spawn our wave:
1. Return from conditions editor.
2. Left click our script for actions editor.
3. Click on `Create Action`.
4. You will be prompted to enter action name. Select or type `inject_wave`.
5. Action added. As you can see, it has two parameters: `wave` and `region`. Learn more about action parameters on the [Scripts](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Arena-Scripts) page.
6. Let's assign `wave` with our `zombies`, and `region` with our `main` region. Note: In this tutorial we created region named `main`, if you used other name, make sure to use replace it here.
7. Approx script result you can see below.

<div align="center">
<img src="https://iili.io/HXDKBdQ.png" border="0">
<img src="https://iili.io/HXDKNv2.png" border="0">
<img src="https://iili.io/HXDKj24.png" border="0">
<img src="https://iili.io/HXDKX4f.png" border="0">
<img src="https://iili.io/HXDKwYl.png" border="0">
</div>

# 🕹 Test Time
Finally, our very-very basic arena is done and ready to play, don't forget to enable it first:
<div align="center">
<img src="https://iili.io/HXDFjb1.png" border="0">
</div>

And let's see our zombies in game:
<div align="center">
<img src="https://iili.io/HXDFNzF.png" border="0">
</div>

It's working! Now you have basic knowledge about arena creation. Hope you and your playrs will enjoy your creations!

Follow other tutorials to create more complex and dynamic arenas.