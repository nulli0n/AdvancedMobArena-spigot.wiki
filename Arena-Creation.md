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

Okay, let's create out first arena! Open editor and follow the instructions:
1. Click on `Arena Editor`.
2. Click on `Create an Arena`.
3. You will be prompted to enter arena identifier. Let's use `tutorial`.
4. We created blank arena configuration. It complains about some things we need to setup in next steps.
5. Click it.

<div align="center">
<img src="https://iili.io/HXDFhOP.png">
<img src="https://iili.io/HXDFX5B.png">
<img src="https://iili.io/HXDFOWg.png">
</div>

# 🌍 Creating First Region
We need to define an area for our arena where mobs and players will be spawned. In this example we have a very simple square arena. We will expand it in next tutorials. For now, follow the instructions:
1. Click on `Region Manager`.
2. Click on `Create Region`.
3. You will be prompted to enter region identifier. Let's use `main`.
4. Region created. It also complains about some things needs to be fixed.
5. Click it.

<div align="center">
<img src="https://iili.io/HXDFvqJ.png">
<img src="https://iili.io/HXDFesa.png">
<img src="https://iili.io/HXDF80v.png">
</div>

<hr>

Now, we need to define region area and create spawn points:
1. Click on `Region Setup Kit`.
2. You will get a set of tools. Read their descriptions to get a usage idea.
3. Approx result you can see below.
4. When you're done, use the `Save Tool` to return in Editor.

<div align="center">
<img src="https://iili.io/HXDFSgR.png">
<br>
<img src="https://iili.io/HXDFr5N.png">
<img src="https://iili.io/HXDFgJp.png">
<img src="https://iili.io/HXDF6bt.png">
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

# 🧭 Setup Arena Locations
Also we need to define a few global locations for our arena:
1. Return to `Arena Editor`.
2. Click on `Arena Setup Kit`.
3. You will get a set of tools. Like with **Region Setup Kit**, read their descriptions and use to set arena locations.
4. Approx result you can see below.

<div align="center">
<img src="https://iili.io/HXDFsXn.png">
<br>
<img src="https://iili.io/HXDFt1f.png">
</div>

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