## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

### TO-DO: An update was made to ACE which makes it much easier to do this now.  It's very easy to find, but if you're interested in learning more then message me and I'll write an article about it.

Vehicles in combat will be damaged.  It's a fact.  When it happens, an engineer should have all the supplies he needs to fix the damage and get the vehicle back in the fight.

By default, a tracked vehicle carries one spare track, and a wheeled vehicle carries one spare wheel.  This is often not enough to repair the vehicle, so you should make more spares available.

You can either add spares to a logistics vehicle or to the fighting vehicles, depending on if your mission contains a logistics/engineering team or simply has a crewman assigned as an engineer.  The procedure below is similar in both cases, just targeting different vehicles:

1. Find the vehicle you want to add spares to, and double-click it bring up the Attributes page.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Add-Repair-Supplies/rs-selveh.jpg)

2. Find the 'Variable Name' field at the top of the page, and give it a unique name.  I called my vehicle `example_apc`.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Add-Repair-Supplies/rs-varname.jpg)

3. Close the page, and go to the 'Systems' panel on the right hand side (can use F5 as a hotkey).  Search for the word 'spare' to find the Add Spare Parts module.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Add-Repair-Supplies/rs-spareobj.jpg)

4. Click the module and then click next to the vehicle to add it to the world.  Double-click on this new module to open up its Attributes page.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Add-Repair-Supplies/rs-placeobj.jpg)

5. In this page, you can point out the vehicle you want to add parts to, select the kind of spare parts to add, and the amount of parts to add.  In the example below, I added three spare wheels to my `example_apc`.  The APC already has one spare wheel by default, so after this it will have four spare wheels.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Add-Repair-Supplies/rs-attribs.jpg)

6. To reduce the amount of work needed to do this for more vehicles, you can share this module with many vehicles.  To do this, add their names to the 'List' input.  In the example below, `example_apc`, `a_different_apc` and `a_car` each get an additional three spares.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Add-Repair-Supplies/rs-list.jpg)

## Max cargo size

Be aware that vehicles have a default cargo capacity.  Trying to add more spare parts than the vehicle can carry will not work.  To change this, double-click the vehicle and go to the 'ACE Options' section of the Attributes page.  In the example below, I have given my `example_apc` 8 cargo spaces, which is enough for a full set of 8 tires.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Add-Repair-Supplies/rs-cargo.jpg)