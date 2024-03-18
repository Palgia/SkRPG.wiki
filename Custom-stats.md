# Default statistics

More than 15 statistics are provided by default with the script!

| Stat   | Config name | Effect           |
|--------|-------------|------------------|
|Defense|defense|Reduces the damage taken by the indicated amount (Example: having 15 defense reduces the damage taken by 15 points).|
|Strength|strength|Increases damage by the indicated amount (Example: having 15 strength increases damage by 15 points).|
|Speed|speed|Increases movement speed|
|Health|health|Increases max health|
|Vitality|vitality|Increases health given from regeneration. Works best if custom-health-regen in config.yml is enabled|
|Regeneration|regeneration|Reduces the refresh time for health point regeneration, allowing for faster regeneration. Works only if custom-health-regen is set to true in config.yml.|
|Crit chance|crit_chance|Increases the damage of critical hits. This does not affect Minecraft's base critical hits but the one directly included in SkRPG.|
|Crit damage|crit_damage|Increases the damage of critical hits activated by the crit_chance statistic.|
|True damage|true_damage|Allows for dealing raw damage, without taking into account armor, potion effects, or anything else that could influence the outcome.|
|Lifesteal|lifesteal|Defines the chances of recovering a certain percentage of health points with each attack.|
|Dodge|dodge|Defines the chances of dodging physical attacks, which cancels the received damage.|
|Wisdom|wisdom|Accelerates the natural regeneration of mana. Works only if mana-enable is set to true in config.yml.|
|Mining fortune|mining_fortune|Defines the chances of getting more loot when mining ores.|
|Foraging fortune|foraging_fortune|Defines the chances of getting more loot when mining wood.|
|Farming fortune|farming_fortune|Defines the chances of getting more loot when harvesting crops.|
|Breaking power|breaking_power|Has no concrete use other than an example in stats.sk that prevents mining obsidian if the player does not have this statistic at least at level 3. Use this statistic if you wish for your own scripts.|

# How it works

To make a statistic work, you need basic knowledge in Skript.  
The operation of each statistic is found in the stats.sk script in plugins/SkRPG/.

Find more information about creating your own stats in the API section of the wiki.

# Editing stats

In plugins/SkRPG/stats, you will find all the .yml files that define the statistics.  
Here is a typical configuration file:

```yaml
#The ID of the stat, to use it with commands or functions
#DO NOT USE SPACES !! USE _ instead !
#Example: some_stat
id: "example_stat"

#Display name to show in lore etc.
display-name: "&aexample_stat"

#The type of the stat
#CHANCE -> Use this if your statistic needs to work with a percentage chance (useful for loot chance statistics, for example).
#PERMANENT -> Use this if your statistic applies permanently. Useful for defense or strength statistics that need to activate with each damage received.
type: permanent

#The maximum level the stat can reach
max-level: 100

#Value can be negative ?
#Negative statistics will have an inverse effect.
can-be-negative: true

#Base amount given to the player by default
base-amount: 0
```