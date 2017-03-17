![Logo](http://i.imgur.com/AAKjFOE.png)
***

![Skyblock](https://i.imgur.com/4EOrNan.png)
--
# What Does This Do?
Put simply; It will spawn a block (configurable) below the player, ensuring that they won't fall into the void. 
This is useful for those who use custom world generators, as my plugin will think that there is a block there, but upon teleporting the custom, the generator will take over and remove said block.

Along with this, The worlds this works in can be customised. Furthermore, there is an auto-remove feature meaning that when the player is off the block, it will disappear (2.5 blocks away to be more precise).

---
## Example
![](https://media.giphy.com/media/JfXNcTTdiwbNS/giphy.gif)
---
## Configuration
Within the RandomCoords folder, You will find a file called SkyBlockSave.yml this is where the configuration for this feature is done.

* **SkyBlock: BEDROCK** - This is the block that you would like to appear underneath the player
* **AutoRemove: true** - Whether or not you would like the block to disappear once the player is of it (Like in above example)
* **SkyBlockWorlds:** - The words that you want this feature to be used in.


## End Worlds?
My plugin can work to find random coordinates in the end world without throwing players into the void. This method, however, can be slow. If you add end worlds to the SkyBlockWorlds, It will override this function and allow them to be teleported into the void, with a block below them obviously. This is far quicker and I recommend it.

