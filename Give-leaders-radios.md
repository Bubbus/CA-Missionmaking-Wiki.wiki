## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

### TO-DO: Add ACRE Config tutorial for reliable class-based radios - it's the best and easiest way to guarantee working radios.  If you've reached this page and want to know about the ACRE Config settings, message me and I'll write an article for it.

Leaders need radios to communicate over distance.  Simple, right?  But it gets forgotten more often than we'd like.  Here's a run-down:

## Radios made simple.

1. Regular infantry radios.

Normal, non-leadership troops don't need long-range radios.  They should be given `AN/PRC-343` radios - these are short-range radios which are tuned to the squad network.  They can talk to eachother, but not to the command network.

2. Leadership radios.

Commanding troops should be given long-range radios.  These include Fire-team leaders, Squad leaders, Vehicle commanders and all members of the Command squad.

These troops should be given `AN/PRC-152` radios - these are long-range radios which are tuned into the command network.  They can talk to each-other, but not to the squad network.  This means that Fire-team leaders and Squad leaders should have both radios: an `AN/PRC-343` and an `AN/PRC-152`.  This allows them to talk to other commanders, and also to their squad members.

3. Very long range communications.

If you have a special forces squad or some other infantry team which operates a very long distance from other troops (more than 3-5km away), then they need a larger radio.  In this case, the Commander and the squad's leader should be given `AN/PRC-117F` radios.  These are radios tuned to the command network, but with a 10-20km range.  They're like `AN/PRC-152`s, but bigger.

## How to add these radios.

By default, all troops are given an `AN/PRC-343` radio by the ACRE2 mod.  Some leaders are given an `AN/PRC-152` radio, but this seems to be less reliable.  To make sure each leader gets the correct radio, follow the process shown in Step 2 of the ['Give Engineers Toolkits'](https://github.com/Bubbus/CA-Missionmaking-Wiki/wiki/Give-Engis-Toolkits#2-use-a-line-of-code-to-add-a-toolkit-to-their-uniform) page (of course, giving them radios instead of toolkits).

Here are the game's internal names for each radio - in the process linked above, replace the toolkit with one of these:

* `ACRE_PRC343` - use this for the `AN/PRC-343` radio.
* `ACRE_PRC152` - use this for the `AN/PRC-152` radio.
* `ACRE_PRC117F` - use this for the `AN/PRC-117F` radio.

After you do this, some leaders might have two radios instead of one radio.  This is better than them not having any radios at all - they can just drop the spare one.