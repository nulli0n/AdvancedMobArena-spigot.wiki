There is a bunch of placeholders related to certain plugin objects, which you can use in configs and messages.

<blockquote>
⚠ <b>Warning:</b> These placeholders are available inside the plugin configs only! Click <a href="https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/PlaceholderAPI">here</a> for a list of <b>PlaceholderAPI</b> placeholders.
</blockquote>

**Arena Placeholders:**
* `%arena_id%` - Arena unique identifier (file name).
* `%arena_name%` - Arena display name.
* `%arena_permission%` - Arena permission node.
* `%arena_real_players%` - Amount of all active players on the arena.
* `%arena_ghost_players%` - Amount of spectators on the arena.
* `%arena_dead_players%` - Amount of dead players on the arena.
* `%arena_alive_players%` - Amount of alive players on the arena.
* `%arena_players_max%` - Amount of maximum allowed players on the arena.
* `%arena_mobs_alive%` - Amount of alive mobs on the arena.
* `%arena_mobs_left%` - Amount of mobs that are not spawned yet.
* `%arena_mobs_total%` - Total amount of mobs for the current arena wave.
* `%arena_wave_number%` - Number of the current arena wave.
* `%arena_wave_next_in%` - Amount of seconds before the next wave starts.
* `%arena_end_countdown%` - Amount of seconds before arena will stop and reset.
* `%arena_timeleft%` - Time until the game autimatically ends.
* `%arena_score%` - Total game score (score of all players).
* `%arena_var_[name]%` - Displays formatted value of the custom variable.
* `%arena_raw_var_[name]%` - Displays custom variable value without any formation.

**Arena Player Placeholders:**
* `%player_name%` - Player name.
* `%player_is_ready%` - Player lobby ready state.
* `%player_lives%` - Amount of player lives.
* `%player_streak%` - Current player kill streak.
* `%player_streak_decay%` - Seconds until kill streak resets.
* `%player_kills%` - Amount of mobs killed.
* `%player_kit_name%` - Player kit name.
* `%player_score%` - Player score.

**Arena Region Placeholders:**
* `%region_id%` - Region unique identifier (file name).
* `%region_name%` - Region display name.
* `%region_active%` - Displays if region is enabled in the config.
* `%region_default%` - Displays if region is default region.
* `%region_state%` - Displays current region state.
* `%region_triggers_locked%` - Displays conditions for region to be locked.
* `%region_triggers_unlocked%` - Displays conditions for region to be unlocked.

**Arena Reward Placeholders:**
* `%reward_name%` - Reward display name.
* `%reward_is_late%` - Displays if reward is given after the game.
* `%reward_chance%` - Displays reward obtain chance.
* `%reward_commands%` - Displays commands that reward executes.
* `%reward_target_type%` - Displays reward target type.
* `%reward_triggers%` - Displays reward triggers.

**Arena Shop Product Placeholders:**
* `%shop_product_id%` - Product unique identifier.
* `%shop_product_name%` - Product display name.
* `%shop_product_description%` - Product description.
* `%shop_product_currency%` - Product currency name.
* `%shop_product_commands%` - Commands that product executes.
* `%shop_product_applicable_kits%` - List of kits allowed to purchase this product.
* `%shop_product_price%` - Product price.
* `%shop_product_icon_type%` - Displays product icon material name.
* `%shop_product_triggers_locked%` - Displays conditions for product to be locked.
* `%shop_product_triggers_unlocked%` - Displays conditions for product to be unlocked.

**Arena Shop Category Placeholders:**
* `%shop_category_id%` - Category unique identifier.
* `%shop_category_name%` - Category display name.
* `%shop_category_description%` - Category description.
* `%shop_category_applicable_kits%` - List of kits allowed to use this category.
* `%shop_category_icon_type%` - Displays category icon material name.
* `%shop_category_triggers_locked%` - Displays conditions for category to be locked.
* `%shop_category_triggers_unlocked%` - Displays conditions for category to be unlocked.

**Arena Spot Placeholders:**
* `%spot_id%` - Spot unqiue identifier (file name).
* `%spot_name%` - Spot display name.
* `%spot_active%` - Displays if spot is enabled in the config.

**Arena Wave Placeholders:**
* `%arena_wave_id%` - Wave unique identifier.
* `%arena_wave_mobs%` - List of mob ids included in this wave.

**Arena Wave Amplificator Placeholders:**
* `%wave_amplificator_id%` - Amplificator unique identifier.
* `%wave_amplificator_value_amount%` - Amplificator value for mobs amount.
* `%wave_amplificator_value_level%` - Amplificator value for mobs level.

**Arena Kit Placeholders:**
* `%kid_id%` - Kit unique identifier (file name).
* `%kit_name%` - Kit display name.
* `%kit_description%` - Kit description.
* `%kit_currency%` - Kit currency name.
* `%kit_permission%` - Kit permission node.
* `%kit_is_default%` - Displays if kit is default kit.
* `%kit_is_permission%` - Displays if kit requires a permission.
* `%kit_commands%` - Displays commands that kit executes on select.
* `%kit_potion_effects%` - Displays potion effects that kit gives to a player.
* `%kit_cost%` - Displays kit cost.
* `%kit_is_available%` - Displays if kit is available for use on the arena.
* `%kit_icon_material%` - Displays kit icon material name.

**Stats Score Placeholders:**
* `%score_position%` - Score position in a top list.
* `%score_name%` - Score player name.
* `%score_amount%` - Score amount.
* `%score_stat_type%` - Score Stat Type.