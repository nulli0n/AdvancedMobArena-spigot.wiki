* `advancedmobarena.*` - Full plugin access.
    * `advancedmobarena.creator` - Allows to create signs and edit arena region's territory.
    * `advancedmobarena.command` - Grants access to all the plugin subcommands.
        * `advancedmobarena.command.balance` - Grants access to **/ama balance** command.
        * `advancedmobarena.command.balance.others` - Grants access to **/ama balance** command on other players.
        * `advancedmobarena.command.currency` - Grants access to **/ama currency** command (without sub-commands).
        * `advancedmobarena.command.currency.give` - Grants access to **/ama currency give** command.
        * `advancedmobarena.command.currency.take` - Grants access to **/ama currency take** command.
        * `advancedmobarena.command.editor` - Grants access to **/ama editor** command.
        * `advancedmobarena.command.forceend` - Grants access to **/ama forceend** command.
        * `advancedmobarena.command.forcestart` - Grants access to **/ama forcestart** command.
        * `advancedmobarena.command.join` - Grants access to **/ama join** command.
        * `advancedmobarena.command.hologram` - Grants access to **/ama hologram** command (without sub-commands).
        * `advancedmobarena.command.hologram.add` - Grants access to **/ama hologram add** command.
        * `advancedmobarena.command.hologram.remove` - Grants access to **/ama hologram remove** command.
        * `advancedmobarena.command.leave` - Grants access to **/ama leave** command.
        * `advancedmobarena.command.list` - Grants access to **/ama list** command.
        * `advancedmobarena.command.reload` - Grants access to **/ama reload** command.
        * `advancedmobarena.command.region` - Grants access to **/ama region** command.
        * `advancedmobarena.command.score` - Grants access to **/ama score** command.
        * `advancedmobarena.command.shop` - Grants access to **/ama shop** command.
        * `advancedmobarena.command.skipwave` - Grants access to **/ama skipwave** command.
        * `advancedmobarena.command.spectate` - Grants access to **/ama spectate** command.
        * `advancedmobarena.command.spot` - Grants access to **/ama spot** command.
    * `advancedmobarena.arena.*` - Allows to join any arena.
        * `advancedmobarena.arena.[arena]` - Allows to join specified arena.
    * `advancedmobarena.kit.*` - Allows to purchase and use any kit.
        * `advancedmobarena.kit.[kit]` - Allows to purchase and use specified kit.
    * `advancedmobarena.bypass` - Bypass all the plugin restrictions.
        * `advancedmobarena.bypass.arena` - Bypass all arena restrictions.
            * `advancedmobarena.bypass.arena.join.ingame` - Allows to join the arena during the active game.
            * `advancedmobarena.bypass.arena.join.payment` - Bypasses arena join payments.
            * `advancedmobarena.bypass.arena.join.level` - Bypasses arena level requirements.
            * `advancedmobarena.bypass.arena.game.commands` - Allows to use any commands in arena.
        * `advancedmobarena.bypass.kit` - Bypass all kit restrictions.
            * `advancedmobarena.bypass.kit.cost` - Bypasses kit cost.