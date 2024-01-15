The main plugin command name can be changed in the `config.yml`. By default it's `advancedmobarena` or `ama`.

**[]** - Optional, **<>** - Required

<!--Flag **-s** will make silent command execution (target player won't be notified).-->

* `/ama [help]` - List of all plugin commands.
* `/ama reload` - Reload the plugin.
* `/ama coins [help]` - List of all coins sub-commands.
    * `/ama coins add <player> <amount>` - Add coins to a player.
    * `/ama coins remove <player> <amount>` - Remove coins off a player.
    * `/ama coins set <player> <amount>` - Set coins amount for a player.
    * `/ama coins balance [player]` - View [player's] coins balance.
* `/ama hologram [help` - List of all hologram sub-commands.
    * `/ama hologram add` - Add hologram for certain arena stuff.
    * `/ama hologram remove` - Remove arena stuff hologram.
* `/ama editor` - Open AMA Editor.
* `/ama forceend <arena>` - Force stop the arena.
* `/ama forcestart <arena>` - Force start the arena.
* `/ama join [arena]` - Join the arena.
* `/ama kit [help]` - Kit commands.
    * `/ama kit add <player> <kit>` - Add kit to a player account.
    * `/ama kit remove <player> <kit>` - Remove kit off a player account.
* `/ama leave` - Leave the arena.
* `/ama list` - Open Arena list GUI.
* `/ama region <lock/unlock> <region>` - Lock or unlock the arena region.
* `/ama score <add/take/set> <player> <amount>` - Modify player's game score.
* `/ama setactive <arena> <true/false>` - Enable/Disable the arena.
* `/ama shop` - Open arena shop.
* `/ama skipround [arena] [amount]` - Skip specified amount of rounds for arena.
* `/ama spectate <arena>` - Spectate the arena.
* `/ama spot state <spot> <state>` - Change arena's spot state.