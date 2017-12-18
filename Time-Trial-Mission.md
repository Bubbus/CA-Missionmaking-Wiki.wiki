## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

A regular CA mission should take two hours to run.  If it's any more, some players get annoyed and leave.  If it's too short, players feel they didn't get enough action.

One tactic to test the time it takes to finish a mission is to time-trial it with a friend, with godmode turned on for you both.
This doesn't sound like it'll work, but it seems to work fairly well from my experience in using it.  The time balances out between the two-man god team and a full CA company because:

* Godmode allows the two players to stand and shoot without fear, effectively acting as a force multiplier.
* Players should still move as if they were vulnerable, to give a better emulation of how the situation might change in real time.
* Players will still take longer than a company to clear out enemy forces, due to aiming time and ammo constraints.
* The company will take longer to move on to new objectives than the players due to medical concerns, logistics, resupply, communication and organizational challenges.

If this method sounds like it'll work for you, here's how to set it up:

1. Create two players.  Make sure they are able to deal with vehicular threats if your mission contains them.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Time-Trial-Mission/tt-2ply.jpg)

2. Select one of them and double click to bring up the Attributes page.
Paste this code into the "Init" box:
```
this setVariable ["ace_w_allow_dam",false,true];
this allowDamage false;
```

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Time-Trial-Mission/tt-code.jpg)

3. Start the mission with your friend.  Ideally you should do this on a dedicated server so you can do the [script-testing procedure](./Test-All-Scripts) at the same time, to save time.

4. Start timing your mission.  Make sure you include all of the following in your time trial:

* **Briefing** - Make sure you keep the briefing short and simple as long briefings annoy people.  If this takes a long time, the mission will need to be shorter to balance out on the two-hour mark.
* **Set-up period** - The time it takes for people to get ready for the mission (take more ammo, get into vehicles, sort out radio channels...) will also remove time for the mission to play through.
* **Mission playtime** - Once the previous stages are cleared, your mission can begin.  If your mission is successfully designed, the time taken to start the briefing and complete the mission will be two hours.