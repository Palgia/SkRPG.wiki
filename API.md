If you want to use the functions of SkRPG or even better, create an addon, everything you need is right here!

# Functions

## ▪ Check stats of a player

**Function**: skRPGCheckStats  
_This function allows checking a player's statistics. It's this function that is called every time the server checks the players._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|player|player|The player targeted by the function|
|eventcall|boolean|If "true", this function activates a custom event that can be used to know when a player has their statistics checked. The default value is "true", but it can sometimes be useful to set it to "false" to avoid infinite loops.|

## ▪ Add amount to a stat

**Function**: skRPGAddStatAmount   
_Allows adding an amount to a specific statistic of a player. Requires specifying the storage type._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|player|player|The player targeted by the function|
|stat|string|The stat targeted|
|amount|integer|The amount to give|
|storage|string|The storage type to use. See [Storage types](https://github.com/Palgia/SkRPG/wiki/Main-config#storage-types) for more information.|
|eventcall|boolean|If "true", this function activates a custom event that can be used to know when a player has their statistics checked. The default value is "true", but it can sometimes be useful to set it to "false" to avoid infinite loops.|

## ▪ Remove amount from a stat

**Function**: skRPGRemoveStatAmount   
_Allows removing an amount from a specific statistic of a player. Requires specifying the storage type._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|player|player|The player targeted by the function|
|stat|string|The stat targeted|
|amount|integer|The amount to remove|
|storage|string|The storage type where the amount will be removed. See [Storage types](https://github.com/Palgia/SkRPG/wiki/Main-config#storage-types) for more information.|
|eventcall|boolean|If "true", this function activates a custom event that can be used to know when a player has their statistics checked. The default value is "true", but it can sometimes be useful to set it to "false" to avoid infinite loops.|

## ▪ Set the amount of a stat

**Function**: skRPGSetStatAmount   
_Allows defining an amount to a specific statistic of a player. Requires specifying the storage type._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|player|player|The player targeted by the function|
|stat|string|The stat targeted|
|amount|integer|The amount to set|
|storage|string|The storage type where the amount will be defined. See [Storage types](https://github.com/Palgia/SkRPG/wiki/Main-config#storage-types) for more information.|
|eventcall|boolean|If "true", this function activates a custom event that can be used to know when a player has their statistics checked. The default value is "true", but it can sometimes be useful to set it to "false" to avoid infinite loops.|

## ▪ Reset the amount of a stat

**Function**: skRPGResetStatStorage  
_Allows resetting the amount of a statistic in a specified storage type. If the specified storage type is "base," the amount will be the same as the "base-amount" parameter defined in the statistic's configuration file._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|player|player|The player targeted by the function|
|stat|string|The stat targeted|
|storage|string|The storage type where the amount will be defined. See [Storage types](https://github.com/Palgia/SkRPG/wiki/Main-config#storage-types) for more information.|

## ▪ Reset the amount of a stat globally

**Function**: skRPGGlobalResetStatStorage  
_Allows resetting the amount of a statistic in all storages_
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|player|player|The player targeted by the function|
|stat|string|The stat targeted|

## ▪ Register your addon

**Function**: skRPGLoadAddon  
_Allows registering a new addon. Must be used with the "skrpg complete loading" event to initialize registration when the script has finished loading. This function is vital for creating an addon._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|addon|string|The addon to register|
|path|string|Path to your .sk|

`Example: skRPGLoadAddonStorage("myaddon", "myaddon.sk") will register a new addon located in Skript/scripts/"`

## ▪ Register extra storage

**Function**: skRPGLoadExtraStorage  
_Allows registering storage types without manually writing them. These will not be included in the config.yml file but will exist. This function is especially useful for addon developers. Must be used with the "skrpg complete loading" event._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|addon|string|The addon used by this function|
|storage|string|The storage's name to register|

`Example: skRPGLoadExtraStorage("myaddon", "test") will register a new storage type "test" from addon "myaddon"`

## ▪ Register extra storage

**Function**: skRPGLoadExtraStat
_Allows registering stats without manually writing them. These will not be included in the config.yml file but will exist. This function is especially useful for addon developers. Must be used with the "skrpg complete loading" event._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|addon|string|The addon used by this function|
|stat|string|The stat's name to register|

`Example: skRPGLoadExtraStat("myaddon", "test-stat") will register a new stat "test-stat" from addon "myaddon"`

# Custom events

## ▪ Loading complete
_This event is called when SkRPG has completely finished loading. This event is necessary for registering addons or storage types._  
**Event**: skrpg complete loading   
**Event-values**: None  

## ▪ Stat updating
_This event is called every time a player's statistics are checked and updated._  
**Event**: skrpgupdatestat
| Event-values (in order)| Description  |
|----------------------- |--------------|
|player|The event-player|
|string|Represents the updated stat|

`It is necessary to use this event to interact with statistics every time they are updated. For example, if you wish to create a script that adds statistics from another source, this event is indispensable. For an example of its use, see the SkRPGItemsAddon addon.`