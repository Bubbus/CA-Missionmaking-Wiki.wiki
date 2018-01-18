## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

Sometimes nobody will be willing to step up as commander (CO) to lead the players through the mission.  This can become a problem if nobody else wants to take on the burden.  In these cases there is precedent for the Zeus player to act as the CO and you should be prepared for it.

## Setting up Zeus CO ability.

1. Spawn a player somewhere in the center of the mission area.  Make sure he's close enough to every part of the mission area that he will be able to use his radio to contact the players (generally within a 10km radius).

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/CO-as-Zeus/cz-zeusply.jpg)

2. Go to the player, right click on him and select `Edit Loadout...`.

The most important thing to do here is give him a long-range radio.  Go to the player's backpack and put an `AN/PRC-117F` radio in there.  This is an extra-long-range radio which has a minimum range of 10km.

3. Look at the code below.  This makes the player unkillable and invisible, but still allows you to use his radio:
```
// Makes sure this only runs on the server machine.
if (!isDedicated) exitWith {};

[this] spawn
{
	params ["_unit"];

	// Disables ACE damage, like backblasts.
	_unit setVariable ["ace_w_allow_dam", false, true];
	[_unit, ["ace_w_allow_dam",false,true]] remoteExec ["setVariable", 0, true];
	
	// Disables most other damage, like gunshots and explosions.
	[_unit, false] remoteExec ["allowDamage", 0, true];

	// Hides and freezes the player.
	_unit hideObjectGlobal true;
	_unit enableSimulationGlobal false;
};
```

To use this, copy and paste it into the player's Attributes page (in the 'Init' box).

4. Your Zeus player is now ready to use in-game.  

When you go into the slotting screen, pick this unit and then press your Zeus button (default `Y`) when you're in-game.  You will be able to communicate with squad leaders, fire-team leaders and vehicle commanders.

### Always remember to follow the steps in the ['Zeus as voted admin'](./Zeus-as-voted-admin) page to make sure you can use Zeus with this unit.

## NOTES:

* There is a chance that when you do this, your radio will sound like garbled noise.  This is because of ACRE2's Babel system, which thinks that you're on a different team and so it makes you speak a 'different language'.  To solve this problem, see the ['setup Babel languages'](./Setup-Babel-Languages) page.

* Sometimes Zeus won't work even if you're a voted-in admin.  This is a weird glitch which can usually be fixed by going back into the slotting screen, re-selecting your Zeus slot and then re-joining the mission.