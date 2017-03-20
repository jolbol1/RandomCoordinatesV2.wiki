![Hello](http://i.imgur.com/AAKjFOE.png)
***

![Portals](http://i.imgur.com/rIvwyS6.png)

Portals allow players to be randomly teleported upon entering them. These portals can be as big as you want them to be, they just have to be a square area. Portals can be set to only do warps via the config (See Configuration page). WorldEdit is no longer required and/or used. 

**/RC Portal List -** Lists all current portals
**/RC Portal List {World}** - Lists all portals in {World}

---

## How To Make a Portal:

### Step One: The Wand

1. Use command /RC wand to obtain the Random Wand.
2. Left Click to select Position 1 (One corner of the portal)
3. Right Click to select Position 2 (Corner of portal)

**Example of wand selection:**

![Example](https://media.giphy.com/media/iWZQUfC7iBkvm/giphy.gif)

---

### Step Two: Creating

**Must have two corners selected with the wand**

1. Use /RC Portal Create **{Name} {World}**  (See Below What {} Mean)

* **{Name}** is the name you want for the portal

* **{World}** is the world for players to be randomly taken to, and if not specified will default to the current world. 

**Example of portal creation after selection:**

![Example](https://media.giphy.com/media/g1qvb5ShDnKjm/giphy.gif)

**Example of portal creation with specific world:**

![Test](https://media.giphy.com/media/pxzuGpYwm3rfG/giphy.gif)

---

## Deleting a Portal

In order to delete a portal, You must know its name. To see the list of portals use /RC Portal List

1. Use /RC Portal Delete {Name}

* **{Name}** is the name of the portal you want to delete

**Example of deleting a portal:**

![Example](https://media.giphy.com/media/zxLskHnuL6L4c/giphy.gif)

---
## Advanced Creation / Command Usage

The portal commands come with many flags, Allowing you to use the commands in multiple ways.

The compulsory flags are:
- **{Name}** - The name of the portal.
- **Create/Delete/List** - What you want to happen.

Optional:
- **{toWorld}** - The world the portal should randomly teleport them in.
- **{Max}** - Should be a number, Will set the max for teleporting with the portal.
- **{Min}** - Should be a number, Will set the min for teleporting with the portal.
- **{max:{Number}}** - Will set the max for teleporting with the portal.
- **{min:{Number}}** - Will set the min for teleporting with the portal.

### RC portal Create

Examples:
- **/RC portal create portalName** - Will create a portal from the wand, For the world the player is in.
- **/RC portal portalName create** - Same as above, showing multiple variances in command
- **/RC portal create portalName 1000 10** - Same as above, however, the portal now has a custom max of 1000, and min of 200 for the world its teleporting in.
- **/RC portal create portalName 1000** - Same as above, however the portal now has a custom max of 1000, and uses the default min.
- **/RC portal create portalName min:200 max:1000** - Same as above, however, the portal now has a custom max of 1000, and min of 200 for the world its teleporting in.
- **/RC portal create portalName min:200 max:1000 world_nether** - Same as above, however the world we teleport to is world_nether.

These examples should show you that you are able to order these in anyway.

### RC portal list

Using **/RC portal list** will give you all the portals that are created.

However, you can also do **/RC portal list {World}** to see all the portals in {World}