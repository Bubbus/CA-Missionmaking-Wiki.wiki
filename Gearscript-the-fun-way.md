## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

### TO-DO: Make a similar article for ACE Arsenal.  ACE Arsenal trims a few steps away from the process below.  If you've reached this page and want to know about ACE Arsenal loadouts, message me and I'll write an article for it.

## Doing 'Gearscript' (the fun way).

To do Gearscript this way, you will need two things:
1. An advanced text editor (like Notepad++ or Atom).
2. To run Arma 3 in windowed or borderless-windowed mode (otherwise you'll have to wait 10 seconds every time you use the text editor).

### Getting ready...
1. Get your text editor set up and go to your mission folder.  Once you're there, go into `f`, and then go into `assignGear`.  You'll find a folder full of Gearscripts.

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

Delete everything you have selected.  Once you're done, the file will be much shorter and the part directly after the `switch` line should look like this:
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

1. Go into Arma's main menu and open up the Virtual Arsenal.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-virtarse.jpg)

2. The Arsenal will appear, and you can equip your unit however you like.  This is the fun part!
When you're ready, click on the "EXPORT" button.  A box will appear saying 'Data copied to clipboard'.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-sweater.jpg)

3. Go to your text editor and paste the loadout into a new, empty text file.
If this worked right, you should see some lines of code.  The first one should look like this:
```
comment "Exported from Arsenal by (your name)";
```
If it does, the next step is easy.

4. Your text editor should have a "Find and Replace" feature.  Use this feature to replace the word `this` with the word `_unit`.

5. Finally, put curly brackets around your code `{` and `}`.  After the last one, put a `;` there.  Before the first one, put `case "my_loadout":` there.

If you're not sure, look at the picture below.  When it's done it should look like this:

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-sweatercase.jpg)

Your loadout is ready.  Now it's time to add it to the Gearscript and you're done.

6. Copy your loadout code and then go back to your Gearscript.  Paste the loadout directly above the word `default`. 
 (If you did it right, there will be a `{` above your loadout which is connected to the `switch` line.)

To be totally clear, it should look like this:

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-sweaterscript.jpg)

7. If you did it right, your loadout is now ready to use!  When you get good at this, you will spend more time in the loadouts screen than in the text editor, and using Gearscript will become fun!

You can repeat this process (Steps 1-7) as many times as you like to make new loadouts.  Every time, paste your code underneath the one you pasted before, but always between your last code and the word `default`.

## "It's not working!"
* Make sure your loadout names are entirely lower-case.  A loadout named `"Diver"` will not work, but a loadout named `"diver"` will work.

* Make sure to do the `_user` Find + Replace step for your loadout only, not for the whole gearscript file.  If you run that on the whole file, it will break.  Make sure to follow the steps above in the order that they are shown.

* Don't forget the semi-colon at the end of `case "my-loadout":`.

## "My attachments are messed up!"

Once you've done all of the above, you might get a bug where the wrong sights appear on your guns.  To fix this, search for this line near the bottom of your gearscript file:
```
#include "f_assignGear_attachments.sqf";
```
Once you find it, delete it.  The bug will be fixed.

### Why does this work?

That line of code links to another script, which removes all of your weapons' attachments (like scopes and suppressors) and replaces them with some default attachments found in the gearscript.  

This makes lots of sense if you're using gearsscript properly because it lets you set every weapon's attachments very quickly, but we're not using gearscript properly at all and we set up our attachments in the arsenal, so it just gets in our way.

If you're interested, you can find these default attachments at the top of your gearscript.  They look like this:
```
// ATTACHMENTS - PRIMARY
_attach1 = "acc_pointer_IR";	// IR Laser

...

_scope1 = "optic_Holosight";	// Holosight

...

// Default setup
_attachments = [_attach1,_scope1]; // The default attachment set for most units, overwritten in the individual unitType
```

## Note about crates
If you follow this guide, some supply crates will have the wrong items inside.  It's very fixable though, just follow the steps below:
### > [Advanced Gearscript abuse: crates and vehicle loadouts](./Fun-gearscript:-crates-and-vehicles)