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

## ▪ Disable player's action bar temporarily

**Function**: skRPGDisableActionBarDuration  
_Allow disabling player's action bar for an amount of time._  
_Can be useful if you want to send action bar messages without_  
_stacking multiple displays_
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|player|player|The player targeted by the function|
|time|timespan|How much time action bar should be disabled|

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

## ▪ Register extra stats

**Function**: skRPGLoadExtraStat
_Allows registering stats without manually writing them. These will not be included in the config.yml file but will exist. This function is especially useful for addon developers. Must be used with the "skrpg complete loading" event._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|addon|string|The addon used by this function|
|stat|string|The stat's name to register|

`Example: skRPGLoadExtraStat("myaddon", "test-stat") will register a new stat "test-stat" from addon "myaddon"`

## ▪ Configure extra stat

**Function**: skRPGLoadExtraStatParameters  
_This function is used with 'skRPGLoadExtraStat,' which allows you to create your own statistics without writing them in the configuration files. Therefore, this function serves to define the parameters of the statistic that are supposed to be indicated in the configuration files._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|addon|string|The addon used by this function|
|stat|string|The stat's name to register|
|parameterName|list|All parameters by their name|
|parameterValue|list|All values of each parameter|

> To configure a statistic, you need to create two distinct lists: the first contains the names of the parameters (display-name, max-level, base-amount...) and the other contains their values ("test-stat", 30, 0...). Be careful to indicate the values in the same order between each list.

> See all parameters of a stat: [Stat parameters](https://github.com/Palgia/SkRPG/wiki/Custom-stats#how-it-works)

``` yaml
#Example:

#Note that you don't need to set the 'id' parameter.
set {_param-names::*} to "display-name", "base-amount", "max-level", "can-be-negative", "type"
set {_param-values::*} to "my-stat", 0, 50, false, "PERMANENT"
#All parameters have their values in the same order.

skRPGLoadExtraStatParameters("myaddon", "my-stat", {_param-names::*}, {_param-values::*})
#Using the function to register all parameters.
``` 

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

# How to create my addon

Creating an addon for SkRPG is very simple. Just follow these steps:

## Register the name and path

Listen to the event 'skrpg complete loading' in order to register your addon just after SkRPG has finished loading its main config.  
Then, use the function [skRPGLoadAddon](https://github.com/Palgia/SkRPG/wiki/API#-register-your-addon) to register the name and the path of your skript.

``` yaml
#Example
on skrpg complete loading:
    skRPGLoadAddon("MyAddon", "SkRPG/Main/Addons/MyAddon.sk")
```
⚠ **It is recommended to place your addons in SkRPG/Main/Addons to ensure that all scripts are started in the correct order.**

## That's it !
Just remember that using some functions requires an addon as the first parameter.  
Just use the name of your addon you've registered before.