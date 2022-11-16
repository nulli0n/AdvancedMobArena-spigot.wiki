# Overview
In AdvancedMobArena you can use different currencies per arenas, kits and shops.  
Each currency has it's own config file located in the `/currency/` plugin sub-folder.  
For each supported external currency plugin, a config file will be created automatically on the plugin load.
Currency identifier is the same as currency file name (without extension).

# Available Currencies
A list of plugins/currencies available to be used as a Shop Currency:
* `Coins` - Built-in currency that uses player arena coins.
* `Vault` - With a compatible Economy plugin allows to use it as a currency.
* `PlayerPoints` - Uses points from the PlayerPoints plugin.
* `GamePoints` - Uses points from the GamePoints plugin.