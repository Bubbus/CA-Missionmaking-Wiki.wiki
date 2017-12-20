## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

SafeStart is a feature which stops players killing eachother at the start of the mission.  It does this by deleting bullets and grenades before they can be fired or thrown.

You should have a SafeStart period in your mission in case players accidentally shoot at eachother or throw the wrong grenade.

## Enabling SafeStart

1. Go to your mission folder and find the file named `description.ext`.

2. Open up the file and search for this line:
```
    class f_param_mission_timer
```

3. Right under that line, you should see `default = 5;`.  This is the SafeStart period in minutes (default: 5 minutes).

4. Set this value to however long you think it'll take for your players to be ready to move out.  Include time for players to visit supply crates, set up radio channels and perform squad briefings.