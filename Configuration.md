![Logo](http://i.imgur.com/AAKjFOE.png)
***

# Config.YML

#Teleport Settings

**MaxCoordinate: 5000** - Sets the outer boundary for randomly teleporting. ([Click Here for More](https://github.com/jolbol1/RandomCoordinatesV2/wiki/World-Settings#what-is-the-max-min-and-center))

MinCoordinate: 0 - Sets the minimum coordinate that the random location must exceed. ([Click Here for More](https://github.com/jolbol1/RandomCoordinatesV2/wiki/World-Settings#what-is-the-max-min-and-center))

**CooldownTime: 5** - Sets the cooldown, aka the time after using the command they can use it again

**InvulTime: 10** - The time after teleporting that the player is invulnerable from health loss

**TimeBeforeTeleport: 5** - How long it takes after the command is typed, for them to be teleported.

**MaxAttempts: 20** - The number of times the plugin will generate a new location, if one is found to be unsafe. e.g If one types the /RC command, and the random coord generated is unsafe, it will check for a new location. This is the amount of times it will do so.

**RandomOrg: false** - Changes the method of generating random coordinates to use Random.Org instead? Why? ([See Here](https://github.com/jolbol1/RandomCoordinatesV2/wiki/Truly-Random-Explanation))

**StopOnMove: true** - If the player moves after typing the command, it will not teleport them

**StopOnCombat: true** - If the player loses health after using the command, it will not teleport them

**ChunkLoader: false** - USE WITH CAUTION: It will constantly try to generate the chunk that the player teleports to if not already loaded.

**Sound: ENTITY_ENDERDRAGON_FLAP** - What sound plays after teleporting ([See Here for Sounds](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html))

**Effect: ENDER_SIGNAL** - What effect plays after teleporting ([See Here for Effects](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Effect.html))

**BannedWorlds:** - If a world is on this list, You cannot randomly teleport there
 
**- world_the_end**

#Safety Checks

CheckingRadius: 100

Factions: false

GriefPrevention: false

AvoidPlayers: false

Towny: false

WorldBorder: false

WorldGuard: false

VanillaBorder: true

Regions:
 - example

#On Join Features

OnJoin: false

OnJoinCommand: none

BonusChest: false

BonusChestItems:
 - WOODEN_SWORD

# Teleport Method, Can be random or warps

Command: random

All: random

Others: random

Portals: random

Signs: random

Join: random

#Economy Settings

CommandCost: 0

PortalCost: 0

#Warp Settings

WarpCrossWorld: true

#Limiter Settings

Limit: 0

LimitSign: true

LimitPortals: true

LimitWarps: true

LimitCommand: true
