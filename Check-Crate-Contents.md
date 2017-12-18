Supply crates are essential for resupply drops.  Depending on the purpose of the crate, you can fill it in different ways:

## 1. Use Gearscript.

(For more information on Gearscript, see the [Gearscript made fun](./Gearscript-made-fun) page.)

Gearscript contains gear definitions for crates.  This means you can fill up a crate with a single line of code.

1. Spawn your crate and double-click it to open the 'Attributes' page.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Check-Crate-Contents/cc-crate.jpg)

2. Paste the following code into the 'Init' box:

```
["crate_med",this,"blu_f"] call f_fnc_assignGear;
```

This will fill the crate with enough ammo, gear and supplies to re-arm a full squad.

(You can replace `"crate_med"` with `"crate_small"` or `"crate_large"` to fill the crate with more or less supplies.)

(You can replace `"blu_f"` with `"opf_f"` or `"ind_f"` to fill it with enemy or guerilla supplies.)

Note: if you use Gearscript to fill crates, your Gearscript will also apply to admin-spawned supply crates (from the map menu).  Useful knowledge in case your mission has too few resupply crates and you need to re-arm your players.

## Adding on to Gearscripted crates.

Gearscript will override any existing crate contents, so it's difficult to customize a crate if you're using Gearscript.
You can use lines of code to add items to the crate after Gearscript has finished its routine.

1. Find the object you want and add it to a player's loadout.  Export the loadout to find the object's internal name.
(For detailed instructions, see the [Gearscript made fun](./Gearscript-made-fun) page.)

2. Double-click on the crate to open its 'Attributes' page and paste the following code into its 'Init' box _after_ the assignGear line:

```
this addItemCargoGlobal ["rhs_weap_ak74", 1];
```

This line adds one AK-74 to the crate.
Replace `rhs_weap_ak74` with whatever your item's internal name is (see the step above).  Replace the `1` with any number to change the amount of added items.

## Emptying crates.

Crates have contents inside them by default.  If your crate uses Gearscript to fill itself, you should empty it to reduce mission size and load time (slightly).

1. Double-click on your crate to open its 'Attributes' page.

2. Find the 'Equipment Storage' section and click on the 'CLEAR' button.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Check-Crate-Contents/cc-clear.jpg)