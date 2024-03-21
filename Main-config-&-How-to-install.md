# How to install

Put all the content in "Put all content in plugins" folder into plugins/  
Put all the content in "Put all content in scripts" folder into plugins/Skript/scripts/  

Reload Skript.

**Done !**

# Main config

This is the main configuration file.  

Everything is explainded inside the file.

```yaml
#Prints informations on the console.
debug: false

#Represents the refresh interval of the players' statistics to continuously check the applied amounts. 
#Indicating 0 disables this.
refresh-time: 5 seconds

#List with all variables you can use to store stats
#Useful if you code some things by yourself
#The variable are {skrpg.player.database::%uuid of player%::%stat%::%storage variable%}
#Example: {skrpg.player.database::Palgia::defense::custom}
storage-variables:
  - "base" #DONT REMOVE THIS
  - "permanent" #DONT REMOVE THIS
  - "temporary" #DONT REMOVE THIS
  - "equipment" #DONT REMOVE THIS
  - "custom"

#List of all the events that update the player's statistics.
#Events: equip-armor, drop, pickup, death, respawn, kill
#You should not change this unless you know what you are doing
update-events:
  - "equip-armor"
  - "drop"
  - "pickup"
  - "death"
  - "respawn"
  - "kill"

#Should mana be enabled ?
#This is needed for Mana and Wisdom stat.
mana-enabled: true

#The base mana amount is in mana.yml in plugins/SkRPG/stats/mana.yml
#Change how often mana should regen
mana-regen-time: 3 seconds
#How much mana should be given when mana-regen-time is triggered
mana-regen-amount: 5

#Custom action bar ?
#You can customize the action bar content below
action-bar-enabled: true

#Content of the action bar
#You can use placeholders: {%stat%-amount}, {%stat%-maxamount}, {health}, {max-health}
action-bar-content: "&c❤ Health {health}&8/&c{max-health}     &a🛡 Defense &f{defense-amount}     <#30b5f8>🪄 Mana &b{mana-amount}&8/&b{mana-maxamount}"

#Enable or disable custom regen system
#You can change the base health in plugins/SkRPG/stats/health.yml
custom-health-regen: true

#Change how often health should regen
health-regen-time: 10 seconds

#How much health should be given each time health-regent-time is triggered
#If this is enabled, stat Vitality will increase the amount
health-regen-amount: 5
```

# Storage types

SkRPG stores a player's statistics in a variable that itself has subcategories.  
They are defined in the config.yml file under the "storage-types" section.

There are four storage types by default
```yaml
storage-variables:
  - "base" 
  - "permanent" 
  - "temporary"
  - "equipment"
  - "custom"
```
| Storage   | Usage                       |
|-----------|-----------------------------|
|base       |Is used to store the base amount given to all players by default. You can change this in the configs of each stat at 'base-amount'|
|permanent       |Useful to store permanent stat bonus given by jobs or skills for example.|
|equipment       |Used in SkRPGItemsAddon to store stats given by items and armor pieces|
|temporary       |Used in SkRPGTemporaryStatsAddon to store temporary stats|

"custom" is not used and is added by default as an example.  
You can use any of these storages and more if you want with the API.

**Note:**  
If you're creating addons, or simply using the API's functions, it's important to stay organized.   
Save the statistics amounts in the appropriate variables.

# Updating statistics

SkRPG uses specific events to continuously update the player's statistics.   
There is also a configurable periodic refresh.

```yaml
refresh-time: 5 seconds
```
By default the server will check all players every 5 seconds. 

This feature exists just in case, to continuously check on players.   
However, since specific events can be configured, it's not necessary to set a high refresh rate. (This could slow down the server.)

```yaml
update-events:
  - "equip-armor"
  - "drop"
  - "pickup"
  - "death"
  - "respawn"
  - "kill"
```

This section details the events that update the player's statistics. It is advised not to change this.

# Custom Health, Health regen and Mana


If you wish, you can configure the players' base health points, the health regeneration system, as well as the mana regeneration system.

Custom health and mana are enabled by default.

## Mana
```yaml
mana-enabled: true
```
This feature will enable the mana.

```yaml
mana-regen-time: 3 seconds
```
Allows determining the refresh time between each mana regeneration.

```yaml
mana-regen-amount: 5
```
Determines the amount of mana given each time the refresh occurs.

## Health regen
```yaml
custom-health-regen: true
```
Enables the custom regeneration system. This replaces Minecraft's basic regeneration.

```yaml
health-regen-time: 10 seconds
```
Allows determining the refresh time between each health regeneration.

```yaml
health-regen-amount: 5
```
Determines the amount of health given each time the refresh occurs.

## Health
Health is treated as a statistic just like all the others.   
To configure it, you need to edit the health.yml file in plugins/SkRPG/stats.

# Action bar

Allows displaying an action bar to all players with the indicated information.

```yaml
action-bar-enabled: true
```
Allows enabling or disabling the action bar.

```yaml
action-bar-content:
```
Allows editing the content of the action bar.
You can use placeholders provided by SkRPG.
* {health}
* {max-health}
* {%stat%-amount}
* {%stat%-maxamount}