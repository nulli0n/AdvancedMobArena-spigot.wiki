# Arena
You can create interactable signs to join and leave arenas.

**Join Signs:**
1. AMA
2. Join
3. arena_id

Where `arena_id` is your arena unique identifier.

# Kits

**Kit Select:**
1. AMA
2. Kit
3. kit_id

Where `kit_id` is kit unique identifier.

# Stats

**Top Stats Sign:**
1. AMA
2. STAT_TYPE
3. position
4. (Optional) arena_id
Where:
* `STAT_TYPE` is a [Stat Type](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Statistic-Types).
* `position` is a number for the position in top.
* `arena_id` is arena identifier (to display stats for certain arena only).

Place a **Player Head** above the sign, or on a sign block to make it use the skin of the stats player of a sign.
Create an NPC _(You need **Citizens** plugin)_ on a sign block to make it use the skin of the stats player of a sign.