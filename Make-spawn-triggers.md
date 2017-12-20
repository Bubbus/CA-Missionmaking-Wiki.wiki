## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

When you're making a mission you can place AI enemies very easily.  This is useful for placing snipers, VIPs and special units, but every AI that exists takes up server time.  If you have too many AI out at a time, the server will slow down and the game will become laggy.

You can use Poulern's excellent spawn-scripts to make AI spawn only when they're needed.  Usually, you want to do this when players get within a certain distance of an objective - this tutorial focuses on this scenario, but you can use spawn-scripts in any situation you can think of.

When using these spawn-scripts, there are some things you must keep in mind or bad things will happen.  These are listed at the bottom of this page.

## Getting started:
1. Find out what your mission's AI Caching Distance is.  

(To learn about AI Caching, [click here.](./AI-Caching)) 

I usually set mine to 1km, and that's what I'll be using throughout this tutorial.  Wherever I use 1km or 1000m, replace this with your mission's AI Caching distance.

2. Create some Gearscript loadouts for your mission.

(To learn about Gearscript, [click here.](./Gearscript-made-fun)) 

Make a list of your loadout names and keep them handy, you'll need them later.

### To complete the tutorial below, you will need:

1. An advanced text editor (like Notepad++ or Atom).
2. To run Arma 3 in windowed or borderless-windowed mode (otherwise you'll have to wait 10 seconds every time you use the text editor).

## Making spawn triggers.

1. Go into Map mode (press M).  Then go into the Triggers menu on the right-hand side (press F3).

You'll see a few triggers listed.  Select the 500m one and drag it onto the map.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Make-spawn-triggers/mt-trigger.jpg)

2. Double-click on the trigger's flag icon to open its 'Attributes' page.  Find the `Variable Name` text-box and use it to give this trigger a unique name.  In this example, I've called the trigger `port_city_west`.  Copy this name with `CTRL+C` - you'll need it later.

After that, change the size of the trigger to be 50m less than your AI Caching distance.  Mine is 1000m, so my trigger will be 950m wide from its center to its edge.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Make-spawn-triggers/mt-varname.jpg)

3. Go to your text editor and open a new page.  Make a list of the units you want to spawn, using the Gearscript loadouts you made earlier.  The list should have all loadout names quoted (like `"ar"`) and the list should be wrapped in square brackets `[` and `]`.

When you're done, it should look like the code below:
```
["ftl", "ar", "aar", "lat", "r", "r"]
```
This is the squad of infantry that will spawn with your trigger.

4. Decide how your AI will behave when they spawn in.

There are many spawn-scripts which make the AI do different things when they spawn.  They can charge, defend, attack or do nothing.  This tutorial will focus on attacking infantry.  You can see how to use the other types [here.](./Spawnscript-types)

5. To make infantry which attack, they need two things:
* A place to spawn.
* A place to attack.

We can pinpoint these places with Empty Markers.

Go to the Markers sidebar (press F6).  Search for the word `empty` to find the Empty Marker.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Make-spawn-triggers/mt-empty.jpg)

These are special markers which don't show up on the map when the mission runs.  Drag one onto the map, near the center of your marker.

If you copied the trigger's name from earlier, you can paste it into the marker's name and put a number on the end.  I called my marker `port_city_west_1`.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Make-spawn-triggers/mt-mkname.jpg)

6. Create a new Empty Marker at the place your squad should attack.  Give it a name - I called mine `port_city_west_attack`.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Make-spawn-triggers/mt-mknames.jpg)

7. Look at the line of code below.  This makes my 6-man squad spawn at `port_city_west_1` and then try to attack `port_city_west_attack`.
```
[["ftl","ar","aar","lat","r","r"], "port_city_west_1", "port_city_west_attack", "opf_f", east] spawn ca_fnc_spawnattack;
```
Remove the first three parts and put your squad list, spawn marker and attack marker there instead.

The `"opf_f"` and `east` parts are important.  The `"opf_f"` means they should be given enemy gear, and the `east` means they should also act like enemies.  You can mix these around to make traitors `"blu_f", east` or defectors `"opf_f", west`.

8. Copy the line of code you just made and paste it into the trigger's Attributes page, in the `On Activation` box.

After that, make sure to tick the `Server Only` tick-box.

Finally, set the `Activation` and `Activation Type` boxes.  I set mine to `BLUFOR` and `Present`, so the trigger will activate when a friendly player enters the trigger.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Make-spawn-triggers/mt-pasted.jpg)

This is everything you need to make a spawn trigger.  When any player enters the trigger circle, the squad will spawn.

## Advanced spawn triggers.

Sometimes you don't want just one squad to spawn.  To add more squads, follow the steps above and then do the following:

1. Click on your spawn marker and copy it (press `CTRL+C`).  Paste the marker a few times (`CTRL+V`).  If your marker ends in a number like mine, the number will go up by 1 for each new marker.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Make-spawn-triggers/mt-multitrigger.jpg)

2. Look at the code below.  This is a wrapper for multiple spawn-scripts which spaces them out

## WATCH OUT FOR THESE BAD THINGS!