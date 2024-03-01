# 📚 Information
Don't be scared by 'script' word here! In AMA, it's very simple to undertstand and use!

Scripts are used to define the arena behavior: spawn mobs (waves), giving rewards, execute commands, etc.  
All scripts are located in `/scripts/` sub-folder of the arena folder. There you can create multiple YAML config files for your scripts.

You can create and edit your scripts using the in-game editor.

Each script has 3 settings:
  * **Arena Event** - Determines, when the script should be executed.
  * **Conditions** - List of conditions to check before run script actions.
  * **Actions** - List of actions to perform with arguments.

# 📜 Script Examples
Basic script to spawn wave named `zombies` in the `main` arena reigion each new round:
```yaml
spawn_zombies:
  Event: WAVE_START
  Conditions:
    default:
    - '[round_number] % 1.0'
    - '[region_unlocked] = main'
  Actions:
  - '[inject_wave] wave:"zombies" region:"main"'
```
Basically, we can translate it as following:
```
When new round starts (Event: WAVE_START)
  if current round number has no remainder when divided by 1 ([round_number] % 1.0),
  and if arena region with ID main is unlocked ([region_unlocked] = main), 
  spawn wave with ID "zombies" in region with ID "main" ([inject_wave] wave:"zombies" region:"main").
```

It may look difficult, but I promise you, once you created a few of your own scripts, you will get it very easy!

More complex script example:
```yaml
reward_script:
  Event: WAVE_END
  Conditions:
    default:
    - '[chance] < 25.0'
    else:
    - '[wave_number] % 3.0'
  Actions:
  - '[give_reward] reward:"heal_potion" target:"PLAYER_ALL"'
  - '[broadcast] message:"All players got a heal potion!" target:"PLAYER_ALL"'
```
We have two condition sections here. The script will be executed when all conditions from, at least, **one of them** are met.

This script will give reward named **heal_potion** to all players on the arena at the end of a round with 25% chance **or** every 3 rounds passed.

# 📃 Arena Events
Here is a list of all arena events you can use in your scripts:
  * `GAME_START` - Called when game started.
  * `GAME_END_WIN` - Called when game ended by reaching the final wave.
  * `GAME_END_LOSE` - Called when game ended by last player's death.
  * `GAME_END_TIME` - Called when game ended due to timeout.
  * `WAVE_START` - Called when a new round starts.
  * `WAVE_END` - Called when all mobs of the current round are killed.
  * `SHOP_LOCKED` - Called when arena shop locked.
  * `SHOP_UNLOCKED` - Called when arena shop unlocked.
  * `SHOP_CATEGORY_LOCKED` - Called when some shop category locked.
  * `SHOP_CATEGORY_UNLOCKED` - Called when some shop category unlocked.
  * `SHOP_ITEM_LOCKED` - Called when some shop product locked.
  * `SHOP_ITEM_UNLOCKED` - Called when some shop product unlocked.
  * `PLAYER_JOIN` - Called when a player joined the arena. Supports **EVENT_PLAYER** target type.
  * `PLAYER_LEAVE` - Called when a player left the arena. Supports **EVENT_PLAYER** target type.
  * `PLAYER_DEATH` - Called when a player died on arena. Supports **EVENT_PLAYER** target type.
  * `MOB_KILLED` - Called when a mob is killed/died. Supports **EVENT_PLAYER** target type.
  * `REGION_LOCKED` - Called when some region locked.
  * `REGION_UNLOCKED` - Called when some region unlocked.
  * `SPOT_CHANGED` - Called when some spot changes its state.

# ↔ Script Conditions
Conditions in scripts are **optional**, but **highly** recommended to have! Without them, your arena mechanics will be too boring.

Your scripts can have as many conditions as you want. Also, each script can have **multiple** condition sections. Script will be executed when **all conditions** from, at least, **one of the sections** are met. This means you can create simple 'if-else' statements in your scripts!

Syntax for all conditions is as follows:
```yaml
[condition] [operator] [value]
```

<blockquote>
⚠ <b>Note:</b> Comparing order in condition is always as in its syntax! So <b>[conditon]</b> object is compared by <b>[operator]</b> with your <b>[value]</b>. Example: <b>[wave_number] > 5</b> will return 'true' if arena wave is above 5.
</blockquote>

<blockquote>
⚠ <b>Note 2:</b> When having multiple condition sections, the check order of them is undefined. It may not evaluate the predicate on all sections if not necessary for determining the result.
</blockquote>

**Operators:**
  * `= (EQUAL)` - Checks if both objects are equal. Applicable to all objects.
  * `!= (NOT_EQUAL)` - Checks if both objects are not equal. Applicable to all objects.
  * `> (GREATER)` - Checks if condition object is greater than provided value. Applicable to numbers only.
  * `< (SMALLER)` - Checks if condition object is smaller than provided value. Applicable to numbers only.
  * `% (EACH)` - Checks if condition object can be divided by provided value without remainder. Applicable to numbers only.
  * `!% (EACH NOT)` - Checks if condition object divided by provided value will have remainder. Applicable to numbers only.

**List of Conditions:**
Condition | Returns | Comment | Example
-- | -- | -- | --
chance | Number in a range of 0.0 to 100.0 | For a classic chance check, use the **SMALLER** operator to your value. | [chance] < 10.0
wave_number | Current arena wave (round). **Outdated!** Please, use **round_number** instead. | | [wave_number] > 10
round_number | Current arena round. You can provide multiple values. | | [round_number] > 10 <br> [round_number] = 1,5,7
players_amount | Amount of players in arena. | | [players_amount] = 1
enemy_mobs_amount | Amount of alive enemy mobs. | | [enemy_mobs_amount] = 0
ally_mobs_amount | Amount of alive allied mobs. | | [ally_mobs_amount] > 0
game_score | Total arena score | Arena score computed by sum up score of each player. | [game_score] > 500
mob_id | Mob identifier (from your mobs plugin, or /mobs/ folder if AMA mob). | Use it only for `MOB_KILLED` event! | [mob_id] = zombie <br> [mob_id] = skeletonking
region_is_empty | - | Checks if there are no players in specified region. | [region_is_empty] = main
region_not_empty | - | Checks if there are any players in specified region. | [region_not_empty] = main
region_locked | - | Checks if region from specified value is locked. | [region_locked] = main
region_unlocked | - | Checks if region from specified value is unlocked. | [region_unlocked] = main
shop_locked | - | Checks if arena shop is locked. | [shop_locked] = true
shop_unlocked | - | Checks if arena shop is unlocked. | [shop_unlocked] = true
shop_category_locked | - | Checks if arena shop category is locked. | [shop_category_locked] = potions
shop_category_unlocked | - | Checks if arena shop category is unlocked. | [shop_category_unlocked] = potions
shop_product_locked | - | Checks if arena shop product is locked. Syntax is: `category:product` | [shop_product_locked] = potions:heal_potion
shop_product_unlocked | - | Checks if arena shop product is unlocked. Syntax is: `category:product` | [shop_product_unlocked] = potions:heal_potion
region_id | Region internal name | Use it only for `REGION_LOCK`, `REGION_UNLOCK` events! | [region_id] = main
shop_category_id | Shop category internal name | Use it only for `SHOP_CATEGORY_LOCK`, `SHOP_CATEGORY_UNLOCK`, `SHOP_PRODUCT_LOCK`, `SHOP_PRODUCT_UNLOCK` events! | [shop_category_id] = potions
shop_product_id | Shop product internal name | Use it only for `SHOP_PRODUCT_LOCK`, `SHOP_PRODUCT_UNLOCK` events! | [shop_product_id] = heal_potion
spot_id | Spot internal name | Use it only for `SPOT_CHANGE` event! | [spot_id] = gate
spot_state_id | Spot state internal name | Use it only for `SPOT_CHANGE` event! | [spot_state_id] = open
spot_in_state | - | Checks if certain spot has a certain state. <br> Syntax is: `spotId:stateId` | [spot_in_state] = gate:open
variable_exist | - | Checks if variable is exists (created). | [variable_exist] = killed_bosses
variable_not_exist | - | Checks if variable not exists (not created). | [variable_not_exist] = killed_bosses
variable_value | Value of the custom varaible. | Syntax: `value:variable_name` | [variable_value] > 10:killed_bosses <br> [variable_value] % 5:killed_mobs

# ▶ Script Actions
Actions defines what your script will do on certain arena event and if all script conditions are met.

You can have as many actions as you want. They are performed in the order as you place them.

Every script action can have the `delay` parameter. It makes certain action to execute **X** ticks **later**. 20 ticks = 1 second.

Syntax for all actions is as follows:
```yaml
[action] [argumnet]:"[value]"
```

<blockquote>
⚠ <b>Note:</b> Be careful! Certain actions may refuse to be performed if they're missing important arguments.
</blockquote>


**Target Types:**
Some actions requires `target` argument, that accepts Target Type. Here is a list of them:
  * `PLAYER_ALL` - All players on arena.
  * `PLAYER_RANDOM` - Random player on arena.
  * `EVENT_PLAYER` - Player involved in certain event (not all actions & events supports this).
  * `GLOBAL` - Not bound to anyone. Used in `run_command` action to execute command by a server.


**List of Actions:**
Action | Arguments | Comment | Example
-- | -- | -- | --
unlock_region | `region` `delay` | Unlocks region with specified id. | `[unlock_region] region:"main"`
lock_region | `region` `delay` | Locks region with specified id. | `[lock_region] region:"main"`
unlock_shop | `delay` | Unlocks arena shop. | `[unlock_shop]`
lock_shop | `delay` | Locks arena shop. | `[lock_shop]`
unlock_shop_category | `shop_category` `delay` | Unlocks arena shop category with specified id. | `[unlock_shop_category] shop_category:"potions"`
lock_shop_category | `shop_category` `delay` | Locks arena shop category with specified id. | `[lock_shop_category] shop_category:"potions"`
unlock_shop_product | `shop_category` `shop_product` `delay` | Unlocks arena shop product with specified id in specified category. | `[unlock_shop_product] shop_category:"potions" shop_product:"heal_potion"`
lock_shop_product | `shop_category` `shop_product` `delay` | Locks arena shop product with specified id in specified category. | `[lock_shop_product] shop_category:"potions" shop_product:"heal_potion"`
give_reward | `reward` `target` `delay` | Gives reward with specified id to specified target(s). | `[give_reward] reward:"apple" target:"PLAYER_ALL"`
run_command | `name` `target` `delay` | Executes specified command on specified target(s). | `[run_command] name:"say Hello!" target:"GLOBAL"`
broadcast | `message` `target` `delay` | Sends specified message to specified target(s). | `[broadcast] message:"&eHello!" target:"PLAYER_ALL"`
change_spot | `spot` `state` `delay` | Changes state of a spot with specified id to a specified state. | `[change_spot] spot:"gate" state:"open"`
refill_supply_chest | `name` `delay` | Refills supply chest with specified id. | `[refill_supply_chest] name:"food"`
adjust_mob_amount | `wave` `amount` `delay` | Increases/Decreases amount of mobs in a wave with specified id. Negative values are allowed. | `[adjust_mob_amount] wave:"zombies" amount:"1"`
adjust_mob_level | `wave` `amount` `delay` | Increases/Decreases levels of mobs in a wave with specified id. Negative values are allowed. | `[adjust_mob_level] wave:"zombies" amount:"1"`
inject_wave | `wave` `region` `spawners` `delay` | Injects wave with specified id to be spawned in specified arena region at specified region spawners. | `[inject_wave] wave:"zombies" region:"main"` <br> `[inject_wave] wave:"zombies" region:"main" spawners:"s1,s2,s3"`
create_variable | `name` `value` `delay` | Creates custom decimal variable with specified initial value and [placeholder](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Internal-Placeholders) to use in arena. | `[create_variable] name:"killed_bosses" value:"0.0"`
set_variable | `name` `value` `delay` | Assigns specified value to **created** custom variable. | `[set_variable] name:"killed_bosses" value:"10"`
inc_variable | `name` `value` `delay` | Increases **created** custom variable for specified amount. | `[inc_variable] name:"killed_bosses" value:"1.0"`
dec_variable | `name` `value` `delay` | Decreases **created** custom variable for specified amount. | `[dec_variable] name:"killed_bosses" value:"1.0"`