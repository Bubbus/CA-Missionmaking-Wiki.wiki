## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

### Advanced Gearscript abuse: crates and vehicle loadouts.

Doing the process above is a great way to make perfectly customized loadouts.  One of the downsides is that crates and vehicles don't have the right items in them anymore.  You can fix this easily with the following process - and if you do it exactly right then it'll work for admin supply drops too!  

1. Look at the loadouts you made before.  You will see some lines which do things like `addItemToUniform` and `addItemToBackpack`.  These are usually things like ammo, bandages and grenades.  I've highlighted some examples below:

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-items.jpg)

Every item that you can put in a loadout can also be added to a crate or a vehicle.  Including uniforms and weapons!

2. Copy the names of items which you want to put into a crate or vehicle. These usually look like `"ACE_morphine"` or `"rhs_mag_smaw_HEDP"`.  Make a list of these names, like the one I've made below:

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-list.jpg)

3. Change each of the lines in your list (for example, `"ACRE_PRC152"`), change it so it looks like this:
```
_unit addItemCargoGlobal ["ACRE_PRC152", 2];
```
This is now a line of code which adds your item to the crate.  In this example, it adds two ACRE radios to the crate.

You can do this by hand, but if your text editor supports 'Regular Expressions' (Notepad++ does this!) then you can use this instead:
```
Find: ^(.+)$
Replace: _unit addItemCargoGlobal [\1, 2];
```
This will do the hard work for you when your Find and Replace window is set to 'Regular Expressions' mode.  If you don't know what this means, just do it by hand!

4. Finally, copy and paste the code below, and then paste your list inside it:
```

case "crate_med":
{
	clearWeaponCargoGlobal _unit;
	clearMagazineCargoGlobal _unit;
	clearItemCargoGlobal _unit;
	clearBackpackCargoGlobal _unit;

	// PASTE YOUR LIST RIGHT HERE

}
```

When you're finished, it should look like this:

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-cratelist.jpg)

You're done!  This is a Gearscript loadout which works on crates and vehicles instead of players.  You can paste it into the Gearscript beside your player loadouts and it'll work fine.

A `"crate_med"` means a medium-sized crate.  You should fill this with enough to supply a full-sized squad.  Admin supply drops use `"crate_med"`, so whatever you put in here will be used for those too.  
This will also usually be a good amount of items for a vehicle too, so you only need to make a `"crate_med"` loadout for everything (unless you also want to make special crates with special weapons inside...).

## Using Gearscript on players, crates and vehicles.
Find out how to actually apply Gearscript to things with the steps below:
