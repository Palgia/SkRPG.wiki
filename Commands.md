The main command is **/skrpg**. Use **/skrpg help** for help in-game.

| First argument   | Other arguments | Usage | Example |
|------------------|-----------------|-------|---------|
|seestats|`<player> [<true/false>] [<stat>]`|Allows viewing all statistics or a particular statistic of a player. Indicating "true" provides the list of all storage types and their amounts.|`/skrpg seestats Palgia true defense`|
|addstat|`<player> <stat> <amount> <storage>`|Adds an amount to a stat of a player, in the specified storage.|`/skrpg addstat Palgia defense 10 permanent`|
|removestat|`<player> <stat> <amount> <storage>`|Remove an amount from a stat of a player, in the specified storage.|`/skrpg removestat Palgia defense 10 permanent`|
|setstat|`<player> <stat> <amount> <storage>`|Set a stat of a player, in the specified storage.|`/skrpg setstat Palgia defense 10 permanent`|
|statlist|_No arguments_|See all stats loaded by SkRPG and addons|`/skrpg statlist`|
|storagelist|_No arguments_|See all storage types loaded by SkRPG and addons|`/skrpg storagelist`|
|info|_No arguments_|Shows info about SkRPG and loaded addons|`/skrpg info`|