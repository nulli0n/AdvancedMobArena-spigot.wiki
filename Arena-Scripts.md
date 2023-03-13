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

# Arena Events
Here is a list of all arena events you can use in your scripts:
  * ** ** - Called when .
  * ** ** - Called when .
  * ** ** - Called when .
  * ** ** - Called when .
  * ** ** - Called when .
  * ** ** - Called when .
  * ** ** - Called when .
  * ** ** - Called when .
  * ** ** - Called when .