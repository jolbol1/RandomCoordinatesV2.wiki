![Logo](http://i.imgur.com/AAKjFOE.png)
***

# Bonus Chests
As of version 5.8, these have been re-written and are far more advanced. Follow the steps below to learn how to get started.

___
## Creating your own bonus chest file
Within the RandomCoords folder, you will find a folder called BonusChests. Within this, Create a YML with the name you would like the chest to be called. (_ will be replaced with spaces when tilteling the chest).

Provided in this file is a file called BonusChestExample.yml. Do not write to this file. It will be overridden. If you would like to make your own chest, please create a new yml file.

Here's an example item:

![](https://i.imgur.com/gJLQXaU.png)

Lots of this should be self-explanatory but there are a few cool features I will go through now.

### Odds
The odds option is the odd that it will spawn in a chest.

For example above the item has odds of 45, meaning it will spawn in a chest 45% of the time.

### Random Data, Amount and Durability
For the data, amount and durability options, you can make it randomise the value. This allows you to randomise the number within 2 bounds you choose. This can be seen for example with the durability of the above pickaxe. The 1:1500 means that the plugin will set the durability to a random value between 1:1500.

Just a note, For data tags, only randomise this for things such as wool etc that have data tags. Also, make sure to cap this at the max data allowed for the item for example wool would be 1:16 to get a random wool colour.

### Player names and Player Heads
Placing &p in the item name, lore or SkullOwner will allow for the plugin replace this with the players name who is receiving the chest. For example:

![](https://i.imgur.com/dgqtZXv.png)

Here is a player head example:

![](https://i.imgur.com/peuc3cq.png)

## BonusChestConfig.yml
This is the file that controls the bonus chests for all the worlds you'd like.

On the first load, this will be blank. This is due to the need for you to add you own bonus chest file.


`BonusChestExample:`

`- world`

Above, for example, will set world's bonus chest to BonusChestExample.yml
