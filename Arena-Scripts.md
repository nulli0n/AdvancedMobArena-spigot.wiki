<blockquote>
<b>Note:</b> This is a feature of upcoming <b>v7.8.0</b> update.
</blockquote>

# 📚 Information
Don't be scared by 'script' word here! In AMA, it's very simple to undertstand and use!

Scripts are used to define the arena behavior: spawn mobs (waves), giving rewards, execute commands, etc.  
All scripts are located in `/scirpts/` sub-folder of the arena folder. There you can create multiple YAML config files for your scripts.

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
    - '[wave_number] % 1.0'
    - '[region_unlocked] = main'
  Actions:
  - '[inject_wave] wave:"zombies" region:"main"'
```
Here we used **mod** operator to check if current arena wave number can be divided by 1 with no remainder, so it will be true for each new round.
Also, we checked if the **main** arena region is unlocked, so mobs spawned there will be accessible for players.

Then, we added an action to **inject** (spawn) wave to the arena with **wave** and **region** arguments. It's simple, isn't it?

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
  * `PLAYER_JOIN` - Called when a player joined the arena.
  * `PLAYER_LEAVE` - Called when a player left the arena.
  * `PLAYER_DEATH` - Called when a player died on arena.
  * `MOB_KILLED` - Called when a mob is killed/died.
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

**Operators:**
  * `= (EQUAL)` - Checks if both objects are equal. Applicable to all objects.
  * `!= (NOT_EQUAL)` - Checks if both objects are not equal. Applicable to all objects.
  * `> (GREATER)` - Checks if condition object is greater than provided value. Applicable to numbers only.
  * `< (SMALLER)` - Checks if condition object is smaller than provided value. Applicable to numbers only.
  * `% (EACH)` - Checks if condition object can be divided by provided value without remainder. Applicable to numbers only.
  * `!% (EACH NOT)` - Checks if condition object divided by provided value will have remainder. Applicable to numbers only.


**List of conditions:**
Condition | Returns | Comment | Example
-- | -- | -- | --
chance | Number in a range of 0.0 to 100.0 | For a classic chance check, use the **SMALLER** operator to your value. | [chance] < 10.0
wave_number | Current arena wave | | [wave_number] > 10
players_amount | Amount of players in arena | | [players_amount] = 1
enemy_mobs_amount | Amount of alive enemy mobs | | [enemy_mobs_amount] = 0
ally_mobs_amount | Amount of alive allied mobs | | [ally_mobs_amount] > 0
game_score | Total arena score | Arena score computed by sum up score of each player | [game_score] > 500
region_locked | - | Checks if region from specified value is locked | [region_locked] = main
region_unlocked | - | Checks if region from specified value is unlocked | [region_unlocked] = main
shop_locked | - | Checks if arena shop is locked | [shop_locked] = true
shop_unlocked | - | Checks if arena shop is unlocked | [shop_unlocked] = true
shop_category_locked | - | Checks if arena shop category is locked | [shop_category_locked] = potions
shop_category_unlocked | - | Checks if arena shop category is unlocked | [shop_category_unlocked] = potions
shop_product_locked | - | Checks if arena shop product is locked. Syntax is: `category:product` | [shop_product_locked] = potions:heal_potion
shop_product_unlocked | - | Checks if arena shop product is unlocked. Syntax is: `category:product` | [shop_product_unlocked] = potions:heal_potion
region_id | Region internal name | Use it only for `REGION_LOCK`, `REGION_UNLOCK` events! | [region_id] = main
shop_category_id | Shop category internal name | Use it only for `SHOP_CATEGORY_LOCK`, `SHOP_CATEGORY_UNLOCK`, `SHOP_PRODUCT_LOCK`, `SHOP_PRODUCT_UNLOCK` events! | [shop_category_id] = potions
shop_product_id | Shop product internal name | Use it only for `SHOP_PRODUCT_LOCK`, `SHOP_PRODUCT_UNLOCK` events! | [shop_product_id] = heal_potion
spot_id | Spot internal name | Use it only for `SPOT_CHANGE` event! | [spot_id] = gate
spot_id | Spot state internal name | Use it only for `SPOT_CHANGE` event! | [spot_state_id] = open