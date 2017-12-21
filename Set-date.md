## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

The first thing a player sees when they start a mission is the date, time and location that they're in.  If these aren't correct, the mission's immersion could be broken from the very beginning.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Set-date/sd-sittext.jpg)

## Setting the date.

1. Go to the Attributes drop-down at the top of the editor screen, and select `Environment...` (can also press `CTRL+I` as a hotkey).

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Set-date/sd-env.jpg)

2. Set the date and time at the top of the page.  Different dates can have different sunrise/set times, which can be useful for dusk or dawn missions.  Some dates also have different phases of the moon, which can be good for night-time missions without NVGs.  In the picture below, Saturday has a full moon!

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Set-date/sd-moon.jpg)

## Changing the date.

Maybe you want to change the date mid-mission.  I did this in a mission where we travel through time to kill Hitler.  You can do so like this:

1. Think of how to change the date.

You can have it as a timed event, a scroll-action on an admin's screen, or as a trigger.  I'm going to use a trigger here which changes the date to tomorrow, 1 minute after the area is captured.

2. Use this line of code to change the date:
```
setDate [1940, 8, 12, 12, 32];
```
This sets the date to the 12:32 PM on the 12th of August, 1940.  You can see more information [by clicking here](https://community.bistudio.com/wiki/setDate).

This will set the date without any effects or description - it'll just pop.  If you want to change this, keep going.

3. Add a time-changing effect.  I've put an effect below:
```
[] spawn 
{
	// Don't run visual effects on the server!
	if (isDedicated) exitWith {};
	
	// Blur the screen in 0.1 seconds, with a strengh of 6.
	"dynamicBlur" ppEffectEnable true;   
	"dynamicBlur" ppEffectAdjust [ 6 ];
	"dynamicBlur" ppEffectCommit 0.1;     

	// White-out the screen in 0.1 seconds.
	titleText [" ", "WHITE OUT", 0.1];
	
	// Play big booming sounds!  The first one is high-pitched and the 2nd one is low-pitched.
	playSound3d ["WW2\Assets_s\Weapons\SoundFrameWork_s\tails\cannon\Forest_close_2.wss", player, false, getPos player, 5, 2];
	sleep 0.1;
	playSound3d ["WW2\Assets_s\Weapons\SoundFrameWork_s\tails\cannon\Forest_close_2.wss", player, false, getPos player, 5, 0.5];
	
	// Let the screen stay white for a second.  I use this time to hide AI spawning in.
	sleep 1;
	
	// Fade the player's vision back in, over 6 seconds.
	titleText [" ", "WHITE IN", 6];
	
	// Un-blur the vision over 10 seconds (by setting the strength to 0).
	"dynamicBlur" ppEffectAdjust [ 0 ];  
	"dynamicBlur" ppEffectCommit 10;
	
	// Wait until the blur has faded.
	sleep 10;
	
	// Disable the blur effect once we're done with it.
	"dynamicBlur" ppEffectEnable false;   
	
	// Show some cool action movie situation text.
	["OPERATION FLASHBACK", "Omaha Beach", "12/08/1940"] spawn BIS_fnc_infoText; 
		
};
```

This makes a big flash of light and a loud booming sound, and blurs the screen for a while after the light fades.  This is good for a time-travel machine, but maybe not a good effect for just waiting as time passes by.  

You can change this effect by changing `WHITE` to `BLACK`, deleting the `"dynamicBlur"` lines, and deleting the `playSound3d` lines.  

You can also play with the time each effect takes - for example, the `WHITE OUT` effect takes 0.1 seconds to fully fade in.

The last line in the code is special - it shows lines of text in the corner of the screen which appear and disappear like an old action movie.  Very cool, and also lets the players know what just happened.