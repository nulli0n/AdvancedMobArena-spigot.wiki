In this example we will create a new region for the arena we created in [Creation Tutorial](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Arena-Creation). This region will be locked until round #3 is completed. Also, we will spawn spiders in that room instead of zombies.

<blockquote>
<b>🔒 Lockable:</b> You can lock/unlock certain regions during the game. It can be useful to create map progression, where players should reach final location and fighting with different mobs on the way; creating special zones for boss rounds; and so on!
</blockquote>

Steps to create region are the same, here is an image of how it looks:
<div align="center">
<img src="https://iili.io/HXDaEBf.png" alt="1.1" border="0">
</div>
<hr>

To prevent players entering this region until round #3 is completed, we created two [Scripts](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Arena-Scripts) to **lock** region on game start, and **unlock** when round #3 is completed:
<div align="center">
<img src="https://iili.io/HXDacIn.png" alt="1.3" border="0">
<img src="https://iili.io/HXDaYmX.png" alt="1.4" border="0">
</div>
<br>

And another one for a new wave `spiders` we created similary to `zombies` one. With a few extra conditions to check if our `second` region is unlocked and if there are any players inside it:
<div align="center">
<img src="https://iili.io/HXDalXs.png" alt="1.2" border="0">
</div>

In-game test:
<div align="center">
<img src="https://iili.io/HXDa0LG.png" alt="1.5" border="0">
</div>