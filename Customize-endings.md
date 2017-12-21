## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

Custom endings aren't necessary, but they do look cool.  Well-written ones add a sense of accomplishment to the mission, and can explain more about how the mission ends.

## Customizing the endings.

1. Go to the mission folder and find the file named `description.ext`.

2. Search the file for the word `End1`.  You will see something like this:

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Customize-endings/ce-ends.jpg)

3. Change the `title` and `subtitle` to whatever you like.  These will show up on screen when the ending is triggered.

The `description` shows up in the ending statistics screen, which usually isn't shown for long after a mission ends.  Try not to put important information in here because a lot of people will miss it.

Don't feel like you need to customize all the endings - at least one should be left unchanged as a 'generic' ending in case nothing really fits or a technical issue occurs.

## Using the endings

1. Make sure you're an admin.  You can do this by voting yourself as an admin by typing this into Arma's chat dialog:
```
#vote admin my-name-goes-here
```

2. Go into the map screen when the mission should end, and go to the Briefing section.  You will see an Admin sub-section there.  Go into the Admin section and you will see the endings listed there.  Click on one to trigger it.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Customize-endings/ce-mapscreen.jpg)

3. If you can't see this, you might have been kicked out of the admin slot.  This can happen if someone with an admin password takes your place.

To get the endings section back, you can't just vote yourself as admin again.  You need to go back to the slotting screen and _then_ vote yourself as admin again, and then join the mission again.  This takes a while, so it might be better to just tell the players that the mission has ended, and then use the following chat-command to end it:
```
#missions
```

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Customize-endings/ce-stalker.jpg)