## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

It's more than likely that you'll want to customize the gear that your players and enemies are wearing and using.  For CA missions, our mission framework has Gearscript, which lets you set a unit's gear with a single line of code.

## Doing Gearscript the proper way.
To use Gearscript as it was intended, Klima has made an excellent video tutorial which you can find [here.](https://www.youtube.com/watch?v=Bh_MIZ5elrU).

Using Gearscript properly has some benefits and downsides:

* + Crates and vehicles filled by Gearscript will contain the proper kinds of ammo and gear.
* + Admin supply drops will contain the correct gear.
* + The default units that come with the framework will be taken care of.
* - The unit loadouts aren't easy to customize.
* - Finding the right item names can be a pain.
* - It's not very fun.

There's another way to use Gearscript, that sacrifices some of the upsides to negate all of the downsides.  Read on if you're interested.

## Doing 'Gearscript' (the fun way).

To do it this way, you will need two things:
1. An advanced text editor (like Notepad++ or Atom).
2. To run Arma 3 in windowed or berderless-windowed mode (otherwise you'll have to wait 10 seconds every time you use the text editor).

### Getting ready...
1. Get your text editor set up and go to your mission folder.  Once you're there, go into 'f', and then go into 'assignGear'.  You'll find a folder full of Gearscripts.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-gearfolder.jpg)

2. If you want to edit friendly units, open up the 'f_assignGear_nato.sqf' script.  
* Enemies are 'f_assignGear_csat.sqf' and independents are 'f_assignGear_aaf.sqf'.  The other scripts aren't really used, but you can rename them to one of the names above to do a quick and easy gear change for the entire team.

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
If this worked right, you should see some lines of code.  The first like should look like:
```
comment "Exported from Arsenal by (your name)";
```
If it does, the next step is easy.

4. Your text editor should have a "Find and Replace" feature.  Use this feature to replace the word `this` with the word `_unit`.

5. Finally, put curly brackets around your code `{` and `}`.  After the last one, put a `;` there.  Before the first one, put `case "my_loadout":` there.

When it's done it should look like this:

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-santacode.jpg)

Your loadout is ready.  Now it's time to add it to the Gearscript and you're done.

6. Go back to your Gearscript.  You can copy your code and paste it into the blank space before the word `default`. 
 (If you did it right, it will also come after the `{` which is under the `switch (_typeofUnit) do` line.  It will be between the `{` and the word `default`.)

To be totally clear, it should look like this:

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Gearscript-made-fun/gs-addedgs.jpg)

7. If you did it right, your loadout is now ready to use!  When you get good at this, you will spend more time in the loadouts screen than in the text editor, and using Gearscript will become fun!

You can repeat this process (Steps 1-7) as many times as you like to make new loadouts.  Every time, paste your code underneath the one you pasted before, but always in the space between your last code and the word `default`.

Once you've done that, you might get a bug where red-dot sights appear on your guns.  To fix this, search for this line:
```
#include "f_assignGear_attachments.sqf";
```
Once you find it, delete it.  The bug will be fixed.  That line was meant to work with the original gearscripts, and doesn't work with the way we're doing things.

### Advanced Gearscript abuse: crates and vehicle loadouts

Doing the process above is a great way to make perfectly customized loadouts.

1. Look at the loadouts you made before.  You will see some lines which do things like `addItemToUniform` and `addItemToBackpack`.  These are usually things like 