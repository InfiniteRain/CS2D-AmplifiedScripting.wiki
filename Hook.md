### 2.2.5 - Hook

The hook class, declared as `cas.hook`, is where the hook functionality of CAS at. Aside from providing the basic hook functionality, it also handles the translation of standard hook parameters into the classes of CAS. For example, the first parameter of `join` hook in the standard API would be the player ID, but in CAS the player ID gets replaced with the player instance, which allows a quicker and more efficient way of controlling the players without using the parse command.

** List of translated parameters **

Standard API parameter | Translated into CAS class | Affected hooks | Notes
--- | --- | --- | ---
Image ID | `cas._image` | `hitzone` | N/A
Player ID | `cas.player` | `attack`, `attack2`, `bombdefuse`, `bombexplode`, `bombplant`, `break`, `build`, `buildattempt`, `buy`, `clientdata`, `collect`, `die`, `dominate`, `drop`, `flagcapture`, `flagtake`, `flashlight`, `hit`, `hitzone`, `hostagerescue`, `join`, `kill`, `leave`, `menu`, `move`, `movetile`, `name`, `objectdamage`, `objectkill`, `objectupgrade`, `projectile`, `radio`, `rcon`, `reload`, `say`, `sayteam`, `select`, `serveraction`, `shieldhit`, `spawn`, `spray`, `suicide`, `team`, `use`, `usebutton`, `vipescape`, `vote`, `walkover` | In case of player ID being 0, the translated value will be `false` and NOT an instance of `cas.player`.
Item type | `cas.item.type` | `buy`, `collect`, `die`, `drop`, `hit`, `hitzone`, `kill`, `projectile`, `select`, `shieldhit`, `walkover` | N/A
Item | `cas.item` | `walkover` | `collect` and `drop` hooks aren't affected since at the time of execution, the items don't actually exist. 


Dynamic Object ID | `cas`