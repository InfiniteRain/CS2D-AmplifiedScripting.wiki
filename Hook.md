### 2.2.5 - Hook

The hook class, declared as `cas.hook`, is where the hook functionality of CAS at. Aside from providing the basic hook functionality, it also handles the translation of standard hook parameters into the classes of CAS. For example, the first parameter of `join` hook in the standard API is the player ID, but in CAS the player ID gets replaced with the player instance, which allows a quicker and more efficient way of controlling the players without using the parse command.

**List of translated parameters**

Standard API parameter | Translated into | Affected hooks | Notes
--- | --- | --- | ---
Image ID | `cas._image` | `hitzone` | N/A
Player ID | `cas.player` | `attack`, `attack2`, `bombdefuse`, `bombexplode`, `bombplant`, `break`, `build`, `buildattempt`, `buy`, `clientdata`, `collect`, `die`, `dominate`, `drop`, `flagcapture`, `flagtake`, `flashlight`, `hit`, `hitzone`, `hostagerescue`, `join`, `kill`, `leave`, `menu`, `move`, `movetile`, `name`, `objectdamage`, `objectkill`, `objectupgrade`, `projectile`, `radio`, `rcon`, `reload`, `say`, `sayteam`, `select`, `serveraction`, `shieldhit`, `spawn`, `spray`, `suicide`, `team`, `use`, `usebutton`, `vipescape`, `vote`, `walkover` | If the parameter represents a non-existent player, the translated value becomes `false`.
Item type | `cas.item.type` | `buy`, `collect`, `die`, `drop`, `hit`, `hitzone`, `kill`, `projectile`, `select`, `shieldhit`, `walkover` | If the parameter represents a non-existent item type, the translated value becomes `false`.
Item | `cas.item` | `walkover` | `collect` and `drop` hooks aren't affected since at the time of execution, the items don't actually exist. 
Dynamic Object ID | `cas.dynObject` | `build`, `die`, `hit`, `hitzone`, `kill`, `objectdamage`, `objectkill`, `objectupgrade`, `shieldhit` | N/A
The entity position | `cas.entity` | `triggerentity`, `usebutton` | In the standard API, the parameters used to represent an entity is `x` and `y`. In CAS, the `x` gets replaced with the instance of `cas.entity` while the `y` gets set to `nil`.
Client data transfer mode | `string` | `clientdata` | In the standard API, the client data transfer modes were declared in numbers. In CAS, they get translated into strings in the following way:<br>0-`cursoronscreen`,<br>1-`mapscroll`,<br>2-`cursoronmap`,<br>3-`lightengine`,<br>4-`fileloaded`.

**Constructor**

Parameters | Description
--- | ---
<code>new(hook,&nbsp;func&nbsp;[,&nbsp;priority&nbsp;[,&nbsp;label]])</code> | Hooks the function `func` to the `hook` hook. The `hook` parameter should be a string representing the hook. In CAS the names weren't changed, so use the hook names found in the standard API. Note that the `func` has to be a function, not a string! The `priority` parameter is used to define the priority of this hook's execution. The `label` parameter is used to set a custom label for the hook. The label appears in the console when the hook is defined/freed, similarly to how it is in the standard API.