![Logo](http://i.imgur.com/AAKjFOE.png)
***

# Config.YML

#Teleport Settings

MaxCoordinate: 5000 - Sets the outer boundary for randomly teleporting. ([Click Here for More](https://github.com/jolbol1/RandomCoordinatesV2/wiki/World-Settings#what-is-the-max-min-and-center))

MinCoordinate: 0 - Sets the minimum coordinate that the random location must exceed. ([Click Here for More](https://github.com/jolbol1/RandomCoordinatesV2/wiki/World-Settings#what-is-the-max-min-and-center))

CooldownTime: 5

InvulTime: 10

TimeBeforeTeleport: 5

MaxAttempts: 20

RandomOrg: false

StopOnMove: true

StopOnCombat: true

ChunkLoader: false

Sound: ENTITY_ENDERDRAGON_FLAP

Effect: ENDER_SIGNAL

BannedWorlds:
 - world_the_end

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
