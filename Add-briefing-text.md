## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

If your briefing will take a few minutes, you can give the players something to read.  The framework makes this a little easier to do.

If you haven't written a back-story and objectives in your mission slotting post, it might take more time than it's worth to set this up.  However if you have those texts already, this won't take long.

## Adding briefing text.

1. Go to your mission folder, then open the `f` folder.  Then open the `briefing` folder.  You'll see different kinds of briefing.  Open the `f_briefing_west.sqf` file to get the players' briefing.

2. This looks like a complicated code file, but you only need to know two things:
* You only need to look for lines like this:
```
*** Insert mission credits here. ***

*** Insert information on administration and logistics here. ***

*** Insert very short summary of plan here. ***
```
When you see one of these lines, you can delete everything between the stars and put your text in there.  When you're done, delete the stars too or they'll appear in-game.
* Put this tag at the end of every line in your text:
```
<br/>
```
This code file ignores new lines unless they have this tag just before or just after them.

Here's an example of my edited briefing file (picture is cut-off on the right-hand side):
![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Add-briefing-text/at-code.jpg)

And here's how it looks in-game:
![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Add-briefing-text/at-briefing.jpg)