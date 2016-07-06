![Logo](http://i.imgur.com/AAKjFOE.png)
***

# Random Commands:

* **/RC** - When used, the player will teleport to a random location using the worlds settings for maximum and minimum

* **/RC Player {Name} {World} {Max} {Min}** - When used, you will teleport {Name} to a random location

* **/RC All {World} {Max} {Min}** - Teleports all players on server to a random location (A different one for each)

* **/RC Warp {World}** - Teleport the player to a random warp (See Warps for More)

* **{World} {Max} {Min} are not required, but can be specified if wanted. e.g You can just do /RC Player {Name}**

---

### {Max} and {Min}

This sets the boundary for teleporting, Maximum means that they cannot randomly teleport to a location beyond that coordinate and Minimum means they cannot teleport to a location before that coordinate. This creates a square boundary.

The maximum and minimum is a disntance, for example if the maximum and minimum are set to 1000 and 10 respectively, it will mean they can only teleport within 10 and 1000 blocks of the center, not within the coordinates 10 1000!.

**Example, If max was set to 1024 and min set to 200, the player can only go to a destination in the green zone.**

![Example](http://i.imgur.com/265yW9U.png)

**As stated above, the Max Min are a distance, so if the center was set to X: 100, Z: 100 the above would still be true, but the center coord would be 100, 100 (See World Settings for More)**
