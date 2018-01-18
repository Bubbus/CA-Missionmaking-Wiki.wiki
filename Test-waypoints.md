## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

If you give waypoints to a pre-placed vehicle or squad, they may not work.  Here's some common problems:

1. Your waypoints might not be assigned to the right unit.

Drag your crew out of the vehicle by clicking on their icons and then dragging them.  Your crew should look similar to the image below.  All crew belong to the same squad, and the vehicle commander is the squad commander.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Test-waypoints/tw-crew.jpg)

If it's done right, a black line should go from the commander to the first waypoint when the crew are taken out of the vehicle.

2. Your vehicle commander might be unable to issue orders.

Double-click on your vehicle commander to open his Attributes page.  Make sure his Rank is set higher than the other crewmen.  Then make sure he is in the commander's seat of the vehicle.  If the vehicle doesn't have a commander's seat, then he should be put into the driver's seat instead.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Test-waypoints/tw-crewpos.jpg)

3. Your vehicle route might have a `HOLD` waypoint in it.

`HOLD` waypoints are useful to make a unit wait until an event happens.  Sometimes you can accidentally put a `HOLD` waypoint in a patrol route, and then get confused by your vehicle holding still for no reason.  Look for this situation - you can delete a waypoint without breaking the route, so just delete the `HOLD` waypoint here.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Test-waypoints/tw-hold.jpg)

4. Your driver might be AI Cached.

AI Caching may interfere with vehicle crews.  To test if this is happening to your vehicle's crew, open your vehicle commander's Attributes page and paste this line of code into the 'Init' box:
```
(group this) setVariable ["f_cacheExcl", true];
```
This will make the whole crew immune to AI Caching.  If this fixed the problem, keep it.  Otherwise, remove the line again to make sure the crew gets cached properly.

5. If all else fails, you might still be able to salvage the situation.  Try making the squad leader the driver instead of the commander.  This gives the leader direct control over the vehicle, which can sometimes fix the problem.