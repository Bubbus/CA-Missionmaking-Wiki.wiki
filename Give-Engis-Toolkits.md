## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

Engineers need toolkits to repair vehicles.  If an Engineer doesn't have a toolkit, he's just another infantryman.

There's a few different ways to give engis toolkits:

## 1. Use Gearscript to give them a toolkit.  

### (See [Gearscript made fun](./Gearscript-made-fun)).

## 2. Use a line of code to add a toolkit to their uniform.
If you don't want to deal with Gearscript, you can add a toolkit to whatever the unit's loadout will be with a line of code.

1. Select the engineer and double-click to open the Attributes page.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Give-Engis-Toolkits/mkeng-1.jpg)

2. Under the assignGear line, paste this line of code:
`(uniformContainer player) addItemCargoGlobal ["Toolkit", 1];`

(If you don't know about assignGear, check out the [AssignGear page.](./AssignGear))

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Give-Engis-Toolkits/toolkit-addline.jpg)

If the engineer's uniform is already full, this will overload the uniform.  This has no serious implications, but if the engineer dumps some gear out of the uniform they will not be able to fit it back in until the toolkit is removed again.

## 3. Put the toolkit in their vehicle.

If the engineer is expected to travel around with a vehicle, you can just put the toolkit into the vehicle.  The engineer can then retrieve the toolkit from the vehicle when needed.

1. Select the vehicle and double-click on it to open the Attributes page.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Give-Engis-Toolkits/toolkit-selveh.jpg)

2. Under the assignGear line, paste this line of code:
`this addItemCargoGlobal ["Toolkit", 1];`

(If you don't know about assignGear, check out the [AssignGear page.](./AssignGear))

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Give-Engis-Toolkits/toolkit-vehline.jpg)

Most vehicles which use assignGear will have a toolkit anyway.  Do this if you want to be sure.
If a vehicle already has a toolkit, this will simply give it a 2nd toolkit.  If this is acceptable to you then the problem is solved.


## 4. Put a toolkit in all vehicles.

Like above, but for every vehicle.  This means the engineer doesn't need to carry a heavy toolkit around all the time - whenever a vehicle needs help, the engineer can use the vehicle's toolkit.