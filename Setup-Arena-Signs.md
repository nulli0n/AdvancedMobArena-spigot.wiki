# Sign Format
The first two lines must be always as following:
1. AMA
2. Sign_Type

For next lines and sign types, please see below.

# Sign Types
* `ARENA_JOIN`: Joins the specified arena. Type **arena identifier** on the 3rd line.
* `ARENA_LEAVE`: Leave the arena.
* `ARENA_SHOP`: Open the arena shop.
* `ARENA_READY`: Toggle your ready state.
* `KIT`: Selects the specified kit. Type **kit identifier** on the 3rd line.
* `KIT_SELECTOR`: Opens Kit Selector GUI.
* `KIT_SHOP`: Opens Kit Shop GUI.
* `STATS`: Displays the highest score for specified stat. Type [Stat Type](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Statistic-Types) on the 3rd line. Type **score position** on the 4th line with arena identifier: `1:my_arena`.
* `STATS_OPEN`: Opens your Stats GUI.

# Stats Sign Tips
* Place a **Player Head** above the sign, or on a sign block to make it use the skin of the stats player from a sign.  
* Create an NPC _(You need **Citizens** plugin)_ on a sign block to make it use the skin of the stats player from a sign.