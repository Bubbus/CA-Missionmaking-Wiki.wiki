## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

### TO-DO: Since writing this article I have found a better way to do this.  It involves using the ACRE Settings file and just changing the languages around.  If you've reached this page and are interested in learning about that, message me and I'll write an article for it.

If you have a mission which uses troops from different nationalities, you might want to change the ACRE2 Babel languages so that the players 'speak' Russian instead of English, or the enemies speak German instead of Greek.  Here's how:

## Setting up Babel Languages:

1. Look at the code below.  It sets up Babel languages:
```
// Courtesy of PabstMirror; https://www.reddit.com/r/arma/comments/3bpz0v/acre2_babel_help/csouhd9/

// Sets up the languages.  You can have as many languages as you like but to keep it simple, just edit the ones below.
// If you don't know what you're doing here, just edit the long name and leave the short name alone.
// That means, change "English" but don't change "en".  It'll work the same because "en" doesn't appear in-game.
f_available_languages = [
["en", "English"], // The BLUFOR language
["de", "German"], // The OPFOR language
["fr", "French"] // The INDFOR language
];

// Don't edit under here unless you know what you're doing!
{
    _x call acre_api_fnc_babelAddLanguageType;
} forEach f_available_languages;

[] spawn {
    if (!hasInterface) exitWith {};
    if (player != player) then {waitUntil {player == player};};
    if (!alive player) then {waitUntil {alive player};};
	waitUntil {time > 10};

    _languagesPlayerSpeaks = player getVariable ["f_languages", []];

    // This changes the languages each team can speak.  By default, BLUFOR and OPFOR speak just their own languages.
    // INDFOR and CIVs speak their language and BLUFOR language.
    switch (playerside) do {
    case west: {
            if (_languagesPlayerSpeaks isEqualTo []) then {_languagesPlayerSpeaks = ["en"];};
        };
    case east: {
            if (_languagesPlayerSpeaks isEqualTo []) then {_languagesPlayerSpeaks = ["de"];};
        };
    case independent: {
            if (_languagesPlayerSpeaks isEqualTo []) then {_languagesPlayerSpeaks = ["en", "fr"];};
        };
    case civilian: {
            if (_languagesPlayerSpeaks isEqualTo []) then {_languagesPlayerSpeaks = ["en", "fr"];};
        };
    default {
            if (_languagesPlayerSpeaks isEqualTo []) then {_languagesPlayerSpeaks = ["en", "de", "fr"];};
        };
    };
	
    _languagesPlayerSpeaks call acre_api_fnc_babelSetSpokenLanguages;
};
```

Follow the instructions in the code above to configure the languages.  Instructions (and comments) are lines which begin with `//`.

To use this code, you need to save it into your mission folder.  Here's how:

2. Go to your mission folder.  Make a new folder called `scripts`.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Setup-Babel-Languages/bl-folder.jpg)

3. Go into the new folder and create a new file named `vm_gl_acreSetup.sqf`.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Setup-Babel-Languages/bl-script.jpg)

4. Open this new file in Notepad and paste the code above into it.  Save it.

5. Go into the mission editor and go into map mode (press `M`).  Find your logic entities.

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Setup-Babel-Languages/bl-objs.jpg)

6. Double-click on any of the hexagon icons to open up its Attributes page.  Paste the code below into its 'Init' box, after anything that's already in there:

```
[[], "scripts\vm_gl_acreSetup.sqf"] remoteExec ["execVM", -2, true];
```

This line of code will cause the ACRE setup script to run on every player's machine, and they will then be able to speak the right languages.  This will also fix a problem where Zeus players can only speak the INDFOR language - they will not be able to speak all three languages.