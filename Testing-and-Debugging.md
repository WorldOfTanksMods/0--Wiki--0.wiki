# Improving game startup speed

## Install game to SDD drive
You should install the game to SSD drive in order to cut down time spend in while wiating for the game to startup. If you have already installed the game to mechanical hard drive then you just copy and paste game's root folder to another location and start the game from there.

## Skip game launcher
There is no need to execute game using the launcher, you can just execute WorldOfTanks.exe from game's root folder to skip that phase.

## Disable intro movie
The intro movie which is shown after loading screen and before login page can be skipped if you add showStartupMovie tags to %appdata%\Wargaming.net\WorldOfTanks\preferences.xml and set the value to 0, e.g:

    <scriptsPreferences>
        ... other content here ...
        <showStartupMovie>0</showStartupMovie>
    </scriptsPreferences>

