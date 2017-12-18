## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

If you create or download a script to use in your mission, make sure you test it out.  SQF is a fickle scripting language and is liable to fail in ways you don't expect until it's too late.

## How to test:

1. SQF has no formal testing tools, so you will need to test it by hand.  Generally, I start doing this by loading up the mission in singleplayer and using the script as it was intended.  Then I use it as it is not intended.  Do not assume that the players will know how to use the script, and assume they will do the worst things at the worst times.  Exercise these options, and find the places where the script breaks.

2. Once you've done this, do it again in a multiplayer session.  You might find that the scripts act differently - this is because in singleplayer, there is only one network side - the client side.  On a multiplayer session, there is a client side and a server side - this means things the client knows might not be known by the server, and the other way around also.  If the server tries to use client knowledge, it will fail and break.  This is the most common mode of failure for scripts in a multiplayer context.

3. Once you've done this, do it again on a dedicated server with you and a friend.  You might find that the script acts differently here also - in a self-hosted multiplayer session, there is specific information that may still be shared between your client side and your server side for performance reasons.  On a dedicated server, the client side and the server side are at their least-connected states and all information must be transmitted through the network.  Network lag is also an issue here - things which were instantly known by each side are now delayed between the sides, code which assumes objects exist on both sides at the same time and in the same state may break.

(Step 2 exists only to reduce inconvenience if you have no dedicated server which you can upload missions to - in this case you might ping the Missionuploaders tag a lot before your mission is bug-free.  If you have a personal server to test on, feel free to skip Step 2.)

4. Be mindful of Global execution.
Code pasted into the Attributes page of an object will be executed globally.  This means the code will travel to every player in the game and be run on their game.  It will also run on the server, so every piece of the game is affected by the code.  This is useful in many cases, but if you aren't thinking about it it can hurt you in ways you don't expect.  This is why I recommend to test your mission with a friend - it will help to catch issues where global execution is happening where you don't expect it, or not happening when you do expect it.  

* To control where execution occurs, use [remoteExec](https://community.bistudio.com/wiki/remoteExec).
* For an example of where 4 can become dangerous, see the [Make spawners serverside](./Make-Spawners-Serverside) page.
