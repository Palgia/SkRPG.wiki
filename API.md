# API

If you want to use the functions of SkRPG or even better, create an addon, everything you need is right here!

## Functions

### ▪ Check stats of a player

**Function**: skRPGCheckStats  
_This function allows checking a player's statistics. It's this function that is called every time the server checks the players._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|player|player|The player targeted by the function|
|eventcall|boolean|If "true", this function activates a custom event that can be used to know when a player has their statistics checked. The default value is "true", but it can sometimes be useful to set it to "false" to avoid infinite loops.|

### ▪ Add amount to a stat

**Function**: skRPGAddStatAmount   
_Allows adding an amount to a specific statistic of a player. Requires specifying the storage type._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|player|player|The player targeted by the function|
|stat|string|The stat targeted|
|amount|integer|The amount to give|
|storage|string|The storage type to use. See [Storage types](https://github.com/Palgia/SkRPG/wiki/Main-config#storage-types) for more information.|
|eventcall|boolean|If "true", this function activates a custom event that can be used to know when a player has their statistics checked. The default value is "true", but it can sometimes be useful to set it to "false" to avoid infinite loops.|

### ▪ Remove amount from a stat

**Function**: skRPGRemoveStatAmount   
_Allows removing an amount from a specific statistic of a player. Requires specifying the storage type._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|player|player|The player targeted by the function|
|stat|string|The stat targeted|
|amount|integer|The amount to remove|
|storage|string|The storage type where the amount will be removed. See [Storage types](https://github.com/Palgia/SkRPG/wiki/Main-config#storage-types) for more information.|
|eventcall|boolean|If "true", this function activates a custom event that can be used to know when a player has their statistics checked. The default value is "true", but it can sometimes be useful to set it to "false" to avoid infinite loops.|

### ▪ Set the amount of a stat

**Function**: skRPGSetStatAmount   
_Allows defining an amount to a specific statistic of a player. Requires specifying the storage type._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|player|player|The player targeted by the function|
|stat|string|The stat targeted|
|amount|integer|The amount to set|
|storage|string|The storage type where the amount will be defined. See [Storage types](https://github.com/Palgia/SkRPG/wiki/Main-config#storage-types) for more information.|
|eventcall|boolean|If "true", this function activates a custom event that can be used to know when a player has their statistics checked. The default value is "true", but it can sometimes be useful to set it to "false" to avoid infinite loops.|

### ▪ Reset the amount of a stat

**Function**: skRPGResetStatStorage  
_Allows resetting the amount of a statistic in a specified storage type. If the specified storage type is "base," the amount will be the same as the "base-amount" parameter defined in the statistic's configuration file._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|player|player|The player targeted by the function|
|stat|string|The stat targeted|
|storage|string|The storage type where the amount will be defined. See [Storage types](https://github.com/Palgia/SkRPG/wiki/Main-config#storage-types) for more information.|

### ▪ Reset the amount of a stat globally

**Function**: skRPGGlobalResetStatStorage  
_Allows resetting the amount of a statistic in all storages_
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|player|player|The player targeted by the function|
|stat|string|The stat targeted|

