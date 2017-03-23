![Logo](http://i.imgur.com/AAKjFOE.png)
***

# Random Commands:

Below is the basic usage of these commands, See further down for Advanced usage.

* **/RC** - When used, the player will teleport to a random location using the world's settings for maximum and minimum

* **/RC Player {Name} {World} {Max} {Min}** - When used, you will teleport {Name} to a random location

* **/RC All {World} {Max} {Min}** - Teleports all players on server to a random location (A different one for each)

* **/RC Warp {World}** - Teleport the player to a random warp (See Warps for More)
* **/RC Warp {Player}** - Teleports {Player} to a random warp.
* **/RC Warp {World} {Player}** - Combines both above examples.


* **{World} {Max} {Min} are not required, but can be specified if wanted. E.g., You can just do /RC Player {Name}**
---
## RC Player / RC {PlayerName}
This command also comes with multiple flags and usage methods.

- The Only Tag You need to run this command is {Name}.

** FOR /RC {playerName} COMMAND USAGE IS THE SAME AS /RC player JSUT WITHOUT player AT START **


Optional Flags include:
- **{Max}** - The maximum coordinate they can teleport too, Must be a number.
- **{Min}** - the minimum coordinate they can teleport too, Must be a number.
- **{max:{Number}}** - The same as Max, but used to be placed after the min.
- **{min:{Number}}** - The same as Min, But can be on its own or placed before max.


Here are some examples

**Examples**

- **/RC player Jolbol1 world 1000 200** (This will randomly teleport Jolbol1 in World with a Max of 1000 and a min of 200)

This could also be ordered/written like so:
- **/RC player world 1000 200 Jolbol1**
- **/RC player world Jolbol1 1000 200**
- **/RC player 1000 world Jolbol1 200**
- **/RC player 1000 Jolbol1 world 200**
- **/RC player Jolbol1 world min:200 max:1000**

Again, many of these flags are optional. 

Basic usage could just be /RC Player Jolbol1 - This would teleport Jolbol1 randomly within his current world, and with the Max/Min settings defined in the config.

Further Examples:
- **/RC player Jolbol1 min:200** - would teleport Jolbol1 in his current world with a min of 200
- **/RC player Jolbol1 1000** - would teleport Jolbol1 in his current world with a max of 1000
- **/RC player Jolbol1 custom_world** - would teleport Jolbol1 into custom_world with the default settings for that world
- **/RC player Jolbol1 custom_world 1000 200** - would teleport Jolbol1 into custom_world with a max of 1000 and min of 200
---
## RC All
This command also comes with multiple flags and usage methods.

- The Only Tag You need to run this command is {Name}.

Optional Flags include:
- **{Max}** - The maximum coordinate they can teleport too, Must be a number.
- **{Min}** - the minimum coordinate they can teleport too, Must be a number.
- **{max:{Number}}** - The same as Max, but used to be placed after the min.
- **{min:{Number}}** - The same as Min, But can be on its own or placed before max.
- **{toWorld}** - The world that you'd like them to teleport in.
- **{fromWorld}** - To world whom players you'd like to teleport. (When this is used, only the players from that world will teleport.)
- **{to:{World}}** - The world that you'd like them to teleport in, used so you can place this after from.
- **{from:{World}}** - To world whom players you'd like to teleport.When this is used, only the players from that world will teleport. Used to be placed before the to world (See Examples)


Here are some examples

**Examples**

- **/RC all world 1000 200** (This will randomly teleport all players on the server randomly in World, with a max of 1000 and a min of 200)

This could also be ordered/written like so:
- **/RC all 1000 200 world**
- **/RC all min:200 1000 world**
- **/RC all min:200 max:1000 world**
- **/RC all 1000 world 200**
- **/RC all min:200 world 1000**

Again, many of these flags are optional. 

Basic usage could just be /RC All - This would teleport all players on the server, within their world respectively.

Further Examples:
- **/RC all world_nether world** - would teleport all players in world, to world_nether
- **/RC all 1000 200** - Would teleport all players within their worlds respectively with a max of 1000 and min of 200
- **/RC all from:world to:world_nether** - Would teleport all players from World to world_nether
- **/RC all from:world to:world_nether** 1000 200** - would teleport all players from world to world_nether with a maximum of 1000 and minimum of 200.
---
### {Max} and {Min}

This sets the boundary for teleporting, Maximum means that they cannot randomly teleport to a location beyond that coordinate and Minimum means they cannot teleport to a location before that coordinate. This creates a square boundary.

The maximum and minimum are a distance, for example, if the maximum and minimum are set to 1000 and 10 respectively, it will mean they can only teleport within 10 and 1000 blocks of the centre, not within the coordinates 10 1000!.

**Example, If Max was set to 1024 and min set to 200, the player could only go to a destination in the green zone.**

![Example](http://i.imgur.com/265yW9U.png)

**As stated above, the Max-Min are a distance, so if the centre was set to X: 100, Z: 100 the above would still be true, but the centre coord would be 100, 100 (See World Settings for More)**
