#### 2.2.6.1 - Item Type

The item type class, declared as `cas.item.type`, is a subclass of `cas.item` which is used for easier item type representation as well as more user friendly information extraction. All existing item types are represented by the static fields of this class. So for example, if you want to get the reload time of a laser, instead of writing `itemtype(45, "reload")` you write `cas.item.type.laser:getReloadTime()`. It does make the line a tad bit longer, but with that you don't have to memorize the type ID's of the items. It also makes the code way more readable. This class does not allow the user to instantiate itself, stuff like instantiation gets handled entirely by the CAS.

As stated above, each of the item types is represented by a static field, as shown in a table below.

**Item types represented by the static fields**

Field name | Corresponding item
--- | ---
<code>cas.item.type.glock</code> | Glock
<code>cas.item.type.sg550</code> | SG550
<code>cas.item.type.galil</code> | Galil
<code>cas.item.type.laser</code> | Laser
<code>cas.item.type.knife</code> | Knife
<code>cas.item.type.chainsaw</code> | Chainsaw
<code>cas.item.type.awp</code> | AWP
<code>cas.item.type.deagle</code> | Deagle
<code>cas.item.type.p90</code> | P90
<code>cas.item.type.rpglauncher</code> | RPG Launcher
<code>cas.item.type.mac10</code> | Mac 10
<code>cas.item.type.medicarmor</code> | Medic Armor
<code>cas.item.type.tacticalshield</code> | Tactical Shield
<code>cas.item.type.xm1014</code> | XM1014
<code>cas.item.type.ak47</code> | AK-47
<code>cas.item.type.m249</code> | M249
<code>cas.item.type.medkit</code> | Medikit
<code>cas.item.type.elite</code> | Elite
<code>cas.item.type.gold</code> | Gold
<code>cas.item.type.plantedbomb</code> | Planted Bomb
<code>cas.item.type.lasermine</code> | Laser Mine
<code>cas.item.type.grenadelauncher</code> | Grenade Launcher
<code>cas.item.type.lightarmor</code> | Light Armor
<code>cas.item.type.famas</code> | Famas
<code>cas.item.type.redflag</code> | Red Flag
<code>cas.item.type.satchelcharge</code> | Satchel Charge
<code>cas.item.type.p228</code> | P228
<code>cas.item.type.g3sg1</code> | G3SG1
<code>cas.item.type.usp</code> | USP
<code>cas.item.type.flare</code> | Flare
<code>cas.item.type.kevlarhelm</code> | Kevlar+Helm
<code>cas.item.type.bomb</code> | Bomb
<code>cas.item.type.mine</code> | Mine
<code>cas.item.type.rocketlauncher</code> | Rocket Launcher
<code>cas.item.type.nightvision</code> | Night Vision
<code>cas.item.type.airstrike</code> | Air Strike
<code>cas.item.type.gasmask</code> | Gas Mask
<code>cas.item.type.machete</code> | Machete
<code>cas.item.type.fiveseven</code> | Five-Seven
<code>cas.item.type.money</code> | Money
<code>cas.item.type.he</code> | HE
<code>cas.item.type.m3</code> | M3
<code>cas.item.type.ump45</code> | UMP45
<code>cas.item.type.kevlar</code> | Kevlar
<code>cas.item.type.portalgun</code> | Portal Gun
<code>cas.item.type.stealthsuit</code> | Stealth Suit
<code>cas.item.type.defusekit</code> | Defuse Kit
<code>cas.item.type.coins</code> | Coins
<code>cas.item.type.superarmor</code> | Super Armor
<code>cas.item.type.gasgrenade</code> | Gas Grenade
<code>cas.item.type.heavyarmor</code> | Heavy Armor
<code>cas.item.type.armor</code> | Armor
<code>cas.item.type.blueflag</code> | Blue Flag
<code>cas.item.type.m134</code> | M134
<code>cas.item.type.flamethrower</code> | Flamethrower
<code>cas.item.type.bandage</code> | Bandage
<code>cas.item.type.secondaryammo</code> | Secondary Ammo
<code>cas.item.type.primaryammo</code> | Primary Ammo
<code>cas.item.type.smokegrenade</code> | Smoke Grenade
<code>cas.item.type.molotovcocktail</code> | Molotov Cocktail
<code>cas.item.type.snowball</code> | Wrench
<code>cas.item.type.gutbomb</code> | Gut Bomb
<code>cas.item.type.flashbang</code> | Flashbang
<code>cas.item.type.m4a1</code> | M4A1
<code>cas.item.type.wrench</code> | Wrench
<code>cas.item.type.fnf2000</code> | FN F2000
<code>cas.item.type.tmp</code> | TMP
<code>cas.item.type.aug</code> | Aug
<code>cas.item.type.scout</code> | Scout
<code>cas.item.type.claw</code> | Claw
<code>cas.item.type.mp5</code> | MP5
<code>cas.item.type.sg552</code> | SG552

**Static methods**

Method name | Description
--- | ---
`typeExists(typeID)` | Checks if the item with the numeric type ID of `typeID` exists.
`getInstance(typeID)` | Takes in the numeric item type identified by `typeID` and returns the instance of `cas.item.type` associated with this item.

**Instance methods**

Method name | Description
--- | ---
`getType()` | Returns the numeric type ID of the item.
`getName()` | Returns the name of the item.
`getDamage()` | Returns the damage dealt by the item.
`getFirstScopeDamage()` | Returns the damage dealt by the first scope of the item. If the item does not have the first scope, error will be thrown.
`getSecondScopeDamage()` | Returns the damage dealt by the second scope of the item. If the item does not have the second scope, error will be thrown.
`getSecondaryAttackDamage()` | Returns the damage dealt by the secondary attack mode. If the item does not have the secondary attack mode, error will be thrown.
`getFireRate()` | Returns the fire rate of the item.
`getReloadTime()` | Returns the reload time of the item.
`getAmmo()` | Returns the amount of ammo that can be carried with the item.
`getAmmoIn()` | Returns the amount of ammo that can be put into the weapon.
`getPrice()` | Returns the price of the weapon.
`getRange()` | Returns the firing range of the item.
`getDispersion()` | Returns the firing dispersion of the item.
`getHUDSlot()` | Returns the HUD slot of the item.
`getRecoil()` | Returns the recoil of the item.
`spawn(x, y)` | Spawn the item on the position identified by the `x` and `y` parameters.
<code>spawnProjectile(player,&nbsp;x,&nbsp;y,&nbsp;flyDistance,&nbsp;angle)</code> | Spawns a projectile, owner of which is identified by the `player` parameter, position of which is identified by the `x` and `y` parameters, fly distance of which is identified by the `flyDistance` parameter and angle of which is identified by the `angle` parameter.

**Examples**

    WALKOVER = cas.hook.new("walkover", function(player, item, itemType, ain, a, mode) 
        player:messageToChat(itemType:getName())
    end)

---

[Section 2.2.7 - Player]()