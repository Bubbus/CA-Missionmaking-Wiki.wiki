## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

It's more than likely that you'll want to customize the gear that your players and enemies are wearing and using.  For CA missions, our mission framework has Gearscript, which lets you set a unit's gear with a single line of code.

## Doing Gearscript the proper way.
To use Gearscript as it was intended, Klima has made an excellent video tutorial which you can find [here.](https://www.youtube.com/watch?v=Bh_MIZ5elrU).

Using Gearscript properly has some benefits and downsides:

* Crates and vehicles filled by Gearscript will contain the proper kinds of ammo and gear.
* Admin supply drops will contain the correct gear.
* The default units that come with the framework will be taken care of.
* The unit loadouts aren't easy to customize.
* Finding the right item names can be a pain.
* It's not very fun.

There's another way to use Gearscript, that sacrifices some of the upsides to negate all of the downsides.  There is still some need to do code, but when I do it this way I still have more fun.  Read on if you're interested.

## Doing 'Gearscript' (the fun way).

To do it this way, you will need two things:
1. An advanced text editor (like Notepad++ or Atom).
2. To run Arma 3 in windowed or borderless-windowed mode (otherwise you'll have to wait 10 seconds every time you use the text editor).

### Getting ready...
1. Get your text editor set up and go to your mission folder.  Once you're there, go into 'f', and then go into 'assignGear'.  You'll find a folder full of Gearscripts.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-gearfolder.jpg)

2. If you want to edit friendly units, open up the `f_assignGear_nato.sqf` script.  
* Enemies are `f_assignGear_csat.sqf` and independents are `f_assignGear_aaf.sqf`.  The other scripts aren't really used, but you can rename them to one of the names above to do a quick and easy gear change for the entire team.
* You can see in the picture above there's some files called `opBear-etc` and 'opHome-etc'.  These are Gearscripts which I've made in the past and saved for later use.  If I want to make a mission with Russians in it, I can just rename `opBear-russians-etc` to `f_assignGear_nato.sqf` and I'm already good to go.

3. Search for this line of code in the script you just opened:
```
switch (_typeofUnit) do
```
Everything under that line are Gearscript loadouts.  You want to delete them all so you can put your own ones in.  To do that, find the line directly under the `switch` line which looks like this:
```
// ====================================================================================
```

Once you've found that, select everything from that point downwards until you find this:
```
// LOADOUT: DEFAULT/UNDEFINED (use RIFLEMAN)
```

Delete everything you have selected.  Once you're done, the file will be much shorter and the part directly after the `switch` like should look like this:
```
switch (_typeofUnit) do
{

   default
   {
		_unit addmagazines [_riflemag,7];
		_unit addweapon _rifle;

more stuff under here...
```

The hard part is now done.  Now comes the fun part.

### Abusing Gearscript for fun and profit.

1. Spawn a unit and right-click on it to open the menu.  Click on "Edit loadout...".

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-editld.jpg)

2. The Arsenal will appear, and you can equip your unit however you like.  This is the fun part!
When you're ready, click on the "EXPORT" button.  A box will appear saying 'Data copied to clipboard'.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-santa.jpg)

3. Go to your text editor and paste the loadout into a new, empty text file.
If this worked right, you should see some lines of code.  The first one should look like this:
```
comment "Exported from Arsenal by (your name)";
```
If it does, the next step is easy.

4. Your text editor should have a "Find and Replace" feature.  Use this feature to replace the word `this` with the word `_unit`.

5. Finally, put curly brackets around your code `{` and `}`.  After the last one, put a `;` there.  Before the first one, put `case "my_loadout":` there.

If you're not sure, look at the picture below.  When it's done it should look like this:

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-santacode.jpg)

Your loadout is ready.  Now it's time to add it to the Gearscript and you're done.

6. Copy your loadout code and then go back to your Gearscript.  Paste the loadout directly above the word `default`. 
 (If you did it right, there will be a `{` above your loadout which is connected to the `switch` line.)

To be totally clear, it should look like this:

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-addedgs.jpg)

7. If you did it right, your loadout is now ready to use!  When you get good at this, you will spend more time in the loadouts screen than in the text editor, and using Gearscript will become fun!

You can repeat this process (Steps 1-7) as many times as you like to make new loadouts.  Every time, paste your code underneath the one you pasted before, but always between your last code and the word `default`.

Once you've done that, you might get a bug where the wrong sights appear on your guns.  To fix this, search for this line:
```
#include "f_assignGear_attachments.sqf";
```
Once you find it, delete it.  The bug will be fixed.

### Advanced Gearscript abuse: crates and vehicle loadouts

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

## Using Gearscript on players, vehicles and crates.

1. Go to your Gearscript.  Use your text editor's Find All feature to find the word "case".  You should see something like like this:

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-case.jpg)

Each of those lines is a loadout.  "co" is commander, "crate_small" is a small crate...

2. Go to your player in the mission editor.  Open up the Attributes page and paste this code in the 'Init' box:
```
["co",this] call f_fnc_assignGear;
```
This will turn your player into a commander.  This code knows if the player is a friendly or enemy unit, and will automatically use the correct loadout.  

If you want to force an enemy unit to wear friendly clothes (or some other combination), then use the `"blu_f"` part as shown in Step 3:

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-commander.jpg)

3. Go to a crate or a vehicle.  Paste this code into its 'Init' box:
```
["crate_med",this,"blu_f"] call f_fnc_assignGear;
```
This will fill it with the items which should be in a medium-sized crate.  This should be good enough for almost everything, so you only really need to make a "crate_med" loadout.

Remember to set the "blu_f" part to "opf_f" if it's supposed to be an enemy crate, or "ind_f" for an insurgents' crate.

When you're finished, go into the mission and make sure the loadouts have all the right stuff in them.  I keep forgetting to give players smoke grenades - your blind-spots may differ.