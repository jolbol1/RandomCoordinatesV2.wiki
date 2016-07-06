![Logo](http://i.imgur.com/AAKjFOE.png)
***

# Config.YML

#Teleport Settings

MaxCoordinate: 3000

MinCoordinate: 1000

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

CheckingRadius: 20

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

OnJoin: true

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
