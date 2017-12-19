## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

## Using Gearscript on players, vehicles and crates.

1. Go to your Gearscript.  Use your text editor's Find All feature to find the word "case".  You should see something like like this:

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-case.jpg)

Each of those lines is a loadout.  "co" is commander, "crate_small" is a small crate...

2. Go to your player in the mission editor.  Open up the Attributes page and paste this code in the 'Init' box:
```
["co",this] call f_fnc_assignGear;
```

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-commander.jpg)

This will turn your player into a commander.  This code knows if the player is a friendly or enemy unit, and will automatically use the correct loadout.  

If you want to force an enemy unit to wear friendly clothes (or some other combination), then use the `"blu_f"` part as shown in Step 3:

3. Go to a crate or a vehicle.  Paste this code into its 'Init' box:
```
["crate_med",this,"blu_f"] call f_fnc_assignGear;
```
This will fill it with the items which should be in a medium-sized crate.  This should be good enough for almost everything, so you only really need to make a "crate_med" loadout.

Remember to set the "blu_f" part to "opf_f" if it's supposed to be an enemy crate, or "ind_f" for an insurgents' crate.

When you're finished, go into the mission and make sure the loadouts have all the right stuff in them.  I keep forgetting to give players smoke grenades - your blind-spots may differ.