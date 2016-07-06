![Logo](http://i.imgur.com/AAKjFOE.png)
***

# World Settings

Using these commands, you can adjust the Max, Min and center for a specific world. By default they use the Max and Min in the config and the center is the spawn location.

---

### What is the Max, Min and Center?
This sets the boundary for teleporting, Maximum means that they cannot randomly teleport to a location beyond that coordinate and Minimum means they cannot teleport to a location before that coordinate. This creates a square boundary.

The maximum and minimum is a disntance, for example if the maximum and minimum are set to 1000 and 10 respectively, it will mean they can only teleport within 10 and 1000 blocks of the center, not within the coordinates 10 to 1000.

**Example, If max was set to 1024 and min set to 200, the player can only go to a destination in the green zone.**

![Example](http://i.imgur.com/265yW9U.png)

**As stated above, the Max Min are a distance, so if the center was set to X: 100, Z: 100 the above would still be true, but the center coord would be 100, 100 (See World Settings for More)**

---

### Center
**Setting the center:**

1. Stand in the location where you want the center to be and use command, **/RC set {World} center** - where **{World}** is the current world

**Deleting the center:**

1. Use the command /RC set **{World}** center remove

---

### Max / Min

**Setting the Max/Min:**

1. Use the command /RC set {World} {Max/Min} {Number} - where {Number} is the Max/Min value you would like

Example: /RC set world max 1000

**Removing the Max/Min:**

1. Use the command /RC set {World} {Max/Min} global

Example: /RC set world max global

---
