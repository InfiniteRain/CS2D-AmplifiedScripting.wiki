### 2.2.6 - Item

The item class, declared as `cas.item`, is used for CS2D item management. This class removes the need of using parse commands to affect the item or annoying `item` command to extract the information from the item. Instead, it uses user friendly methods. The instances of `cas.item` usually come from hooks or from the `cas.item.getItems()` method. This class does not allow the user to instantiate itself, stuff like instantiation gets handled entirely by the CAS.

**Destructor**

| Description |
| --- |
| Properly disposes of the instance. |

**Static methods**

Method name | Description
--- | ---
`idExists(itemID)` | Checks if the item with the ID (actual ID of the item in the standard API) of `itemID` exists.
`getInstance(itemID)` | Takes in the item ID identified by `itemID` and returns the instance of `cas.item` associated with this item.
`getItems()` | Returns a table of all the items (instances of `cas.item`) on the server.

**Instance methods**

Method name | Description
--- | ---
`getItemID()` | Returns the item ID of the item.
`getName()` | Returns the name of the item.
`getType()` | Returns an instance of `cas.item.type` which represents the type of the item.
`getPlayer()` | Returns an instance of `cas.player` which represents the player this item is being carried by. Returns `false` if the item is not being carried by any player.
`getAmmo()` | Returns the maximum ammo supply of the item.
`getAmmoin()` | Returns the current ammo supply of the item.
`getMode()` | Returns the right click mode of the item.
`getPosition()` | Returns two values which represent the coordinates of the item on the X and Y axes respectively.
`getX()` | Returns the coordinate of the item on the X axis.
`getY()` | Returns the coordinate of the item on the Y axis.
`hasFadeoutTimer()` | Returns true if the item has a fadeout timer. The item has a fadeout timer when the item was dropped by a player. Exceptions are when the server has a setting which prevents the items from fading out or when the server is on a gamemode which prevents the items from fading out.
`getDropTimer()` | Returns how long ago (in seconds) the item was dropped.
`remove()` | Removes the item.
<code>setAmmo(ammoin,&nbsp;ammo)</code> | Sets the ammo of the item. If either of arguments are set to false, then the ammo in the corresponding slot won't get changed.

**Examples**

    WALKOVER = cas.hook.new("walkover", function(player, item, itemType, ain, a, mode) 
        player:messageToChat(item:getName())
    end)

---

[Section 2.2.6.1 - Item Type]()