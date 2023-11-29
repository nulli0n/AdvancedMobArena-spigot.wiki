# 🛠 Server Software
**AdvancedMobArena** is compiled under **Spigot** and should work fine on all of it forks:
* **Recommended:** Spigot, Paper
* **Compatible:** Spigot, Paper, Purpur, Pufferfish
* **Not Supported:** MultiPaper, Folia

All other softwares are untested and not guaranteed for the plugin work. Use it at your own risk. No support will be given.

<blockquote>
⚠ <b>Warning:</b> Do NOT use software, that allows you to combine plugins and mods! They are very unstable and more likely will cause only more issues.
</blockquote>

# ⚙ Server & Java Versions
To run **AdvancedMobArena**, you must have at least **Java 17** installed. For supported server versions, please see the table below:

Server Version | Compatibility | Info
-- | -- | --
1.20.2 | 🟢 Best | Native. Will produce best results.
1.20.1 | 🟢 Best | Native. Will produce best results.
1.19.4 | 🟢 Best | Will produce best results.
1.19.3 | 🔴 No | Use 1.19.4
1.19.2 | 🔴 No | Use 1.19.4
1.18.2 | 🟡 Decent | Some features may be unavailable.
1.17.1 | 🔴 No | Dropped. Upgrade to 1.18+

<blockquote>
⚠ <b>Disclaimer:</b> There are no guarantees for the plugin features to work for clients connected from lower versions using ViaBackwards/ViaRewind and similar plugins.
</blockquote>

<blockquote>
📄 <b>Side Note:</b> Also, consider getting rid of plugins compiled under legacy (<1.13) API for better performance.
</blockquote>

# 🔗 Hard Dependencies
You must install the [NexEngine](https://github.com/nulli0n/NexEngine-spigot/releases) plugin to run **AdvancedMobArena**. The plugin will not start without it.

<blockquote>
<b>Note:</b> Always install the <b>latest</b> release of engine plugin when it says in plugin updates, even if you already have it installed with the same version.
</blockquote>

# 🧩 Optional Plugins
There are a few integrations with other plugins available to improve your experience with **AdvancedMobArena**. They all are completely optional!

Plugin | Description
-- | --
[Vault](https://www.spigotmc.org/resources/34315/) | Allows you to use your economy plugin as a currency provider for AMA.
[CoinsEngine](https://www.spigotmc.org/resources/84121/) | Allows you to use it as a currency provider for AMA. ⭐ **Recommended**
[PlayerPoints](https://www.spigotmc.org/resources/80745/) | Allows you to use it as a currency provider for AMA.
[Citizens](https://www.spigotmc.org/resources/13811/) | Allows you to display player skins when placing NPCs above [Stats Signs](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Setup-Arena-Signs).
[HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays) | Allows you to create dynamic holograms for Arenas, Kits, Regions and Stats, using the **/ama hologram** command.
[DecentHolograms](https://www.spigotmc.org/resources/96927/) | Allows you to create dynamic holograms for Arenas, Kits, Regions and Stats, using the **/ama hologram** command.
[PlaceholderAPI](https://www.spigotmc.org/resources/6245/) | Provides a few more [Placeholders](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/PlaceholderAPI) to use in other plugins. You don't need to install any expansions, it's already packed in the plugin.
[ProtocolLib](https://www.spigotmc.org/resources/1997/) | Allows to create and use **Arena Scoreboards**.
[MythicMobs](https://www.spigotmc.org/resources/5702/) | Allows you to use it as a **Mob Provider** to spawn custom mobs.
[BossMania](https://www.spigotmc.org/resources/87464/) | Allows you to use it as a **Mob Provider** to spawn custom mobs.
[EliteMobs](https://www.spigotmc.org/resources/40090/) | Allows you to use it as a **Mob Provider** to spawn custom mobs.
[EssentialsX](https://www.spigotmc.org/resources/9089/) | Auto-disable **GodMode** when join arenas.
[SunLight](https://www.spigotmc.org/resources/67733/) | Auto-disable **GodMode** and **Scoreboard** when join arenas.
[mcMMO](https://www.spigotmc.org/resources/64348/) | Allows you to disable skills and experience on certain arenas.
[MMOCore](https://www.spigotmc.org/resources/70575/) | Can be used as a **Level Provider** for arena Join Level Requirements.
[CombatPets](https://www.spigotmc.org/resources/100360/) | Bring pets on the arena (or prevent it).
[MCPets](https://www.spigotmc.org/resources/97628/) | Bring pets on the arena (or prevent it).
[AdvancedPets](https://www.spigotmc.org/resources/99971/) | Bring pets on the arena (or prevent it).

# ❌ Incompatible/Unsupported Plugins

**PLEASE NOTE**  
Any plugins that spawns entities inside the arena region may cause arena progress to "stuck" until removed. For example, sit/chairs plugins spawns invisible armor stands, which will be detected by AMA as arena mobs. There is no real way to detect if spawned entities are not arena mobs because of many factors. For example, we **can** detect if **arena** is about to spawn mobs, but what if arena mobs are MythicMobs actually, which can summon other mobs at any time? In this case we have no way to detect this and those mobs will be ignored. So, for best results, create a special world for your arena(s), where all cosmetic/pet plugins will be disabled.

Plugin | State | Reason
-- | -- | --
CMI (Holograms) | 🔴 Won't support | Messy API
DecentHolograms | 🟡 Minor | Arena holograms are not clickable. Use `HolographicDisplays` if you want them to be.