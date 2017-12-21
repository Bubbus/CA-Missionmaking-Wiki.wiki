## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

AI Caching is a feature of the framework that improves game speed by deactivating AI when they're far away from any players.  It should be enabled before you release your mission.

## Making sure AI Caching is enabled.

1. Go to your mission folder and find the file named `description.ext`.

2. Open up the file and search for this line:
```
    class f_param_caching
```

3.  Right under that line, you should see `default = 1000;`.  This is the AI Caching distance in meters (default: 1km).

4. Set that number as small as you can according to the visibility on your map, the amount of AI you have and the distance between objectives.
* If your mission is in a jungle or nighttime with no NVGs, you can use a smaller AI Caching distance.
* If your mission has a lot of pre-placed AI, you might want to turn down the Caching distance to have less AI loaded at a time.
* If you have two objectives about 800m apart, it could be a good idea to set the caching distance to 750m so both objectives aren't loaded at the same time.
* If your mission is in open terrain with very long visibility, you might want to make your AI Caching distance larger so players don't try to scout out distant areas and then see AI appear when they get closer.
* Try not to set the caching distance any lower than 700m in normal conditions, because spawning AI becomes more noticeable there.  In jungles and nighttime, you can get away with 400-500m.

## Note about singleplayer.

AI Caching breaks in singleplayer.  All AI are unloaded, even if they're close to you.  This can lead to you being shot by invisible enemies:  they will be cached, but they still exist on some level so they will still shoot at you.

Any AI in your own squad will be unaffected by this - if you lead the squad, your squad can't be cached.

Set the AI Caching distance to `0` when you're making and testing your mission - `0` will disable it.  Remember to set it back to a good value before you release the mission.
