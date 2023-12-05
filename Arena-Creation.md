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

<div align="center">
<img src="https://iili.io/JIqLj0Q.png">
<img src="https://iili.io/JIqLhqx.png">

</div>

# 🧭 Setup Arena
Each arena must have protection zone (so it can't be destroyed and no mobs will spawn there) with lobby and spectate locations for players.

To do that:
1. Open (click) the arena.
2. Click on `Setup Kit`.
3. Use `Protection Zone Tool` to select two corners to cover the whole arena map.
4. Use `Spectate` and `Lobby` tools to set spectate and lobby locations. Location is set from your position and direction.
5. Use `Exit/Save Tool` to save changes.
6. Approx result you can see below.

<div align="center">
<img src="https://iili.io/JIqLwgV.png">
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

<div align="center">
<img src="https://iili.io/JIqtkeS.png">
<img src="https://iili.io/JIqtvm7.png">
</div>

<hr>

First, select region zone:
1. Open (click) the region.
2. Click on `Setup Kit`.
3. Use `Cuboid Selector` tool to select two region corners.
4. Use `Player Spawn Tool` to set spawn location for players. Location is set from your position and direction.
5. Use `Save Tool` to save changes and return to editor.
6. Approx result you can see below.

<div align="center">
<img src="https://iili.io/JIqtSI9.png">
<img src="https://iili.io/JIqtUXe.png">
<br>
<img src="https://iili.io/JIqtPrx.png">
<img src="https://iili.io/JIqt61j.png">
</div>

<hr>

Regions need mob spawn locations to spawn mobs here.

* Spawners are splitted by groups, this allows you to use different sets of spawn locations depends on your needs.
* Each group can have as many spawners as you want.

Let's create 2 spawner groups: `sides` and `center`. First one is for regular mobs, the last one is for bosses:
1. Click on `Mob Spawners`.
2. Click on `New Group`.
2.1 Enter `sides`.
2.2 Repeat step #2 and enter `center`.
3. Click on `sides` and select spawn locations using `Spawner Tool`.
3.1 Repeat step #3 for `center` group.
4. Approx result you can see below.

<div align="center">
<img src="https://iili.io/JIqtgLu.png">
<img src="https://iili.io/JIqt4qb.png">
<img src="https://iili.io/JIqtsdQ.png">
<br>
<img src="https://iili.io/JIqtZmP.png">
</div>

<hr>

Finally, make sure region is set as default one and make it active:
<div align="center">
<img src="https://iili.io/JIqtL7V.png">
<img src="https://iili.io/JIqtDI1.png">
</div>

# 🌊 Creating Waves
Arena playground is configured and ready. Now arena needs "waves" - preconfigured mob groups.

Let's create a few waves: `zombies` - with zombies, `spiders` - with spiders, and `boss` - with just one wither skeleton:
1. Click on `Wave Manager`.
2. Click on `Waves`.
3. Click on `New Wave`.
4. Enter wave identifier. Repeat this for `zombies`, `spiders` and `boss` waves.
6. (Optionally) Set wave icons by drag & drop icon item on them.

<div align="center">
<img src="https://iili.io/JIqtbhF.png">
<img src="https://iili.io/JIqtmLg.png">
<br>
<img src="https://iili.io/JIqtyBa.png">
<img src="https://iili.io/JIqD9EJ.png">
</div>

<hr>

Created waves are empty - they have no mobs in them. Let's fix that:
1. Click a wave.
2. Click on `Add Mob`.
3. A new entry will appear. It says `null` since it don't yet know which mob we want to use.

<blockquote>
You may notice the <b>Provider</b> field. If you have <a href="https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Compatibility">Compatible</a> custom mob plugins installed, you will be able use them as providers to spawn custom mobs. By default internal <b>AMA</b> provider is used with mobs created in <b>/mobs/</b> sub-folder.
</blockquote>

4. Select mob provider (if needed), set mob name, start amount, level and spawn chance.
5. Approx result used in this tutorial you can see below.

<div align="center">
<img src="https://iili.io/JIqDHrv.png">
<img src="https://iili.io/JIqDd2R.png">
<img src="https://iili.io/JIqD27p.png">
<br>
<h2>Zombies Wave</h2>
<img src="https://iili.io/JIqD3kN.png">
<img src="https://iili.io/JIqDFpI.png">
<br>
<h2>Spiders Wave</h2>
<img src="https://iili.io/JIqDfIt.png">
<img src="https://iili.io/JIqDqhX.png">
<br>
<h2>All Waves</h2>
<img src="https://iili.io/JIqDBQn.png">
</div>
<br>

# ⚙ Creating Scripts
Arena is almost ready to play! The only thing left is to create scripts to spawn waves. If you still haven't checked the [Scripts](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Arena-Scripts) page, it's a good time to!

In this tutorial:
* Arena will spawn `zombies` wave every round.
* Arena will spawn `spiders` wave every 2 rounds.
* Arena will spawn `boss` wave on 3rd round only.

Let's do that:
1. Click on `Arena Script Manager`.
2. Click on `New Category`.
4. Let's call it `waves`. Category name does not really matter, name it as you wish, but it's recommened to keep your scripts sorted.
5. Category created. Open (click) it.

<div align="center">
<img src="https://iili.io/JIqDx4f.png">
<img src="https://iili.io/JIqDoEG.png">
</div>

<hr>

This category will be used for spawn scripts only. But this is not mandatory.

Let's create spawn scripts:
1. Open (click) a category.
2. Click on `New Script`.
3. Enter script identifier. Repeat this for `spawn_zombies`, `spawn_spiders` and `spawn_boss` scripts.
4. (Optional) Set script icons by drag & drop icon items on them.
5. All scripts created with `WAVE_START` event by default. Mobs ususally spawned when round starts, so keep it unchanged.

<div align="center">
<img src="https://iili.io/JIqDTYl.png">
<img src="https://iili.io/JIqDI24.png">
</div>
<hr>

Scripts need conditions to execute it only when needed:
1. Right click the `spawn_zombies` script to edit conditions.
2. Click on `New Section`. Learn more about it on [Scripts](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Arena-Scripts) page.
3. Section name does not really matter, so name it just `default`, but don't create multiple sections with the same name in one script.
4. Click a section to add a new condition.
5. Select `round_number` from a list in chat and add operator `%` with value `1`. So your chat input should look like: `round_number % 1`.

Repeat these steps for `spawn_spiders` and `spawn_boss` scripts using the following conditions:
* **spawn_spiders**: `round_number % 2`
* **spawn_boss**: `round_number = 3`

<div align="center">
<img src="https://iili.io/JIqDuv2.png">
<img src="https://iili.io/JIqDApS.png">
<br>
<img src="https://iili.io/JIqD5T7.png">
<img src="https://iili.io/JIqDYQe.png">
</div>

<hr>

Script has conditions, but it does nothing, since it has no actions. Let's fix that:
1. Return from conditions editor.
2. Left click the `spawn_zombies` script to open actions editor.
3. Click on `New Action`.
4. Select or type `inject_wave`.
5. Action added. It has a few parameters needs to be filled: `region`, `spawners` and `wave`. Learn more about action parameters on the [Scripts](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Arena-Scripts) page.
6. Click an action to open parameters editor.
7. Click on `region` and select region name from chat. In this tutorial arena has only `main` region created.
8. Click on `spawners` and select `sides` spawner group name from chat.
9. Click on `wave` and select `zombies` wave name from chat.

Repeat these steps for `spawn_spiders` and `spawn_boss` scripts using the following parameters:
* **spawn_spiders**: `region` = main, `spawners` = sides, `wave` = spiders.
* **spawn_boss**: `region` = main, `spawners` = center, `wave` = boss.

<div align="center">
<img src="https://iili.io/JIqDcCu.png">
<img src="https://iili.io/JIqD04j.png">
<img src="https://iili.io/JIqDNCg.png">
<h2>Final Scripts</h2>
<img src="https://iili.io/JIqDjZF.png">
<br>
<img src="https://iili.io/JIqDOGa.png">
<br>
<img src="https://iili.io/JIqDe6J.png">
</div>

# 🕹 Test Time
Finally, our very-very basic arena is done and ready to play, don't forget to enable it first:
<div align="center">
<img src="https://iili.io/JIqDv3v.png" border="0">
</div>

And let's see our mob waves in game:
<div align="center">
<img src="https://iili.io/JIqD8aR.png">
<img src="https://iili.io/JIqDSvp.png">
<img src="https://iili.io/JIqDUyN.png">
</div>

It's working! Now you have basic knowledge about arena creation. Hope you and your playrs will enjoy your creations!

Follow other tutorials to create more complex and dynamic arenas.