### 2.2.7 - Player

The player class, declared as `cas.player`, is used for the player management. This class removes the need for console commands and the `player` command to access or change the data of a player. This class also removes the reliance on numeric slot ID's for player identification and instead uses the instances of itself. The numeric slot ID's given inside the hooks are replaced with the instances of this class. This class does not allow the user to instantiate itself, stuff like instantiation gets handled entirely by the CAS.

**Destructor**

| Description |
| --- |
| Properly disposes of the instance. |

**Static methods**

Method name | Description
--- | ---
`idExists(playerID)` | Checks if the player with the numeric slot ID of `playerID` exists.
`getInstance(playerID)` | Takes in the numeric slot ID of a player identified by `playerID` and returns the instance of `cas.player` associated with this player.
`getPlayers()` | Returns a table consisting of instances of `cas.player` which represent all the players on the server.
`getLivingPlayers()` | Returns a table consisting of instances of `cas.player` which represent all the currently living players.
`getTerrorists()` | Returns a table consisting of instances of `cas.player` which represent all the players that are currently in the team of terrorists. 
`getCounterTerrorists()` | Returns a table consisting of instances of `cas.player` which represent all the players currently in the team of counter-terrorists.
`getLivingTerrorists()` | Returns a table consisting of instances of `cas.player` which represent all the living players currently in the team of counter-terrorists.
`getLivingCounterTerrorists()` | Returns a table consisting of instances of `cas.player` which represent all the living players currently in the team of counter-terrorists.
`getStats(USGNID, stat)` | Returns stats of a player identified by the USGN ID. Equivalent of the [stats](http://cs2d.com/help.php?luacat=player&luacmd=stats#cmd) command in the standard API.

**Instance methods**

Method name | Description
--- | ---
<code>requestClientData(mode&nbsp;[,&nbsp;parameter])</code> | Sends a client data request. The response of the request gets sent to the `clientdata` hook. The `mode` parameter represents what kind of data the server wants from the client. Unlike in the standard API, the `mode` parameter should be a string, not a number. <br>Here is the list of modes:<br>0-`cursoronscreen`,<br>1-`mapscroll`,<br>2-`cursoronmap`,<br>3-`lightengine`,<br>4-`fileloaded`.<br>Refer to the description of the [reqcld](http://cs2d.com/help.php?luacat=player&luacmd=reqcld#cmd) command in the standard API to get more information about what each of the modes mean.
`getSlotID()` | Returns the numeric slot ID of the player.
`getWeapons()` | Returns a table consisting of instances of `cas.item.type` which represent all the weapons the player has.
`openMenu(menuTable)` | Opens up a menu for the player. The `menuTable` parameter has to be a table in the format which represents a menu. [Click here]() to learn how that table should look like.
`playerSound(path)` | Plays a sound file for this player. The `path` parameter should be a correct path to the sound file.
<code>playPositionalSound(path,&nbsp;x,&nbsp;y)</code> | Plays a sound at a certain position (for 3D sound effect) for this player. The `path` parameter should be a correct path to the sound file, the `x` and `y` parameters should represent the position for the sound to be played at.
`stopSound(path)` | Stops a sound file which is playing for this player. The `path` parameter should be a correct path to the sound file.
`getName()` | Returns the in-game name of the player.
`getIP()` | Returns the IP address of the player.
`getPort()` | Returns the port of the player.
`getUSGN()` | Returns the USGN ID of the player.
`getPing()` | Returns the ping of the player.
`getIdleTime()` | Returns the idle time of the player.
`isBot()` | Returns `true` or `false` depending on whether or not the player is a bot.
`getTeam()` | Returns the numeric ID of the team the player is in.<br>List of the numeric ID's of the teams:<br>0 - Spectators<br>1 - Terrorists<br>2 - Counter-Terrorists<br>3 - VIP.
`getSkin()` | Returns the ID of the player skin.
`getPosition()` | Returns two values which represent the coordinates of the player on the X and Y axes respectively.
`getX()` | Returns the coordinate of the player on the X axis.
`getY()` | Returns the coordinate of the player on the Y axis.
`getAngle()` | Returns the angle the player is currently facing.
`getTilePosition()` | Returns two values which represent the tile coordinates of the player on the X and Y axes respectively.
`getTileX()` | Returns the tile coordinate of the player on the X axis.
`getTileY()` | Returns the tile coordinate of the player on the Y axis.
`getHealth()` | Returns the health of the player.
`getArmor()` | Returns the armor of the player.
`getMoney()` | Returns the money of the player.
`getScore()` | Returns the score of the player.
`getDeaths()` | Returns the deaths of the player.
`getTeamKills()` | Returns the team kills of the player.
`getHostageKills()` | Returns the hostage kills of the player.
`getTeamBuildingKills()` | Returns the team building kills of the player.
`getWeaponType()` | Returns an instance of `cas.item.type` which represents the type of the item the player is currently holding.
`hasNightvision()` | Returns `true` or `false` depending on whether or not the player has a night vision goggles.
`hasDefuseKit()` | Returns `true` or `false` depending on whether or not the player has a defuse kit.
`hasGasMask()` | Returns `true` or `false` depending on whether or not the player has a gas mask.
`hasBomb()` | Returns `true` or `false` depending on whether or not the player has a bomb.
`hasFlag()` | Returns `true` or `false` depending on whether or not the player has a flag.
`isReloading()` | Returns `true` or `false` depending on whether or not the player is reloading.
`getCurrentProcess()` | Returns the numeric ID of the current process like reloading, planting, defusing... etc.
`getSprayName()` | Returns the name of the spray logo.
`getSprayColor()` | Returns the color of the spray logo.
`getKickVote()` | Returns the instance of `cas.player` which represents the kick vote candidate of the player, returns `false` if the player has none.
`getMapVote()` | Returns the name of the map this player voted for. Returns an empty string if the player hasn't voted yet. 
`getFavoriteTeam()` | Returns the numeric ID of the player's favorite team.
`getSpeed()` | Returns the speed of the player.
`getMaxHealth()` | Returns the max health of the player.
`isRcon()` | Returns `true` or `false` depending on whether or not the player has logged in with the correct RCon password.
`getFlashedTime()` | Returns the time this player has until the flash effect vanishes.
`IPBan([duration [, reason]])` | Bans the player's IP. The `duration` parameter can either be a string or a number. If it is a number, then the IP will be banned for the given amount of minutes in the range of 1 and 1440. If you want to give a permanent ban, then the `duration` parameter has to be a string with the text `"permanent"`. If you want the IP to be banned for the default temporary ban time (which is set by the `mp_tempbantime` server setting), then the `duration` parameter has to be a string with the text `"default"`. The parameter `reason` is the string of text that will be displayed to the banned player.
`nameBan([duration [, reason]])` | Bans the player's name. The `duration` parameter can either be a string or a number. If it is a number, then the name will be banned for the given amount of minutes in the range of 1 and 1440. If you want to give a permanent ban, then the `duration` parameter has to be a string with the text `"permanent"`. If you want the name to be banned for the default temporary ban time (which is set by the `mp_tempbantime` server setting), then the `duration` parameter has to be a string with the text `"default"`. The parameter `reason` is the string of text that will be displayed to the banned player.
`usgnBan([duration [, reason]])` | Bans the player's USGN ID. The `duration` parameter can either be a string or a number. If it is a number, then the USGN ID will be banned for the given amount of minutes in the range of 1 and 1440. If you want to give a permanent ban, then the `duration` parameter has to be a string with the text `"permanent"`. If you want the USGN ID to be banned for the default temporary ban time (which is set by the `mp_tempbantime` server setting), then the `duration` parameter has to be a string with the text `"default"`. The parameter `reason` is the string of text that will be displayed to the banned player.
`messageToConsole(message [, color])` | Sends a message to the player's console. The parameter `message` is the message to be displayed. The parameter `color` can be used to change the color of the message, it has to be an instance of `cas.color`.
`messageToChat(...)` | Sends a message to the player's chat. The parameters should be a combination of strings and instances of `cas.color`. Strings represent the parts of the message. Instances of `cas.color` represent the color shifts for the message. For example, the following code `player:messageToChat(cas.color.blue, "Hello ", cas.color.red, "world!")` will display the message `"Hello world!"` with the `"Hello"` part being in the color blue while the `"world!"` part will be in the color red.
<code>customKill(killer,&nbsp;weapon,&nbsp;[,&nbsp;weaponImage])</code> | pls 