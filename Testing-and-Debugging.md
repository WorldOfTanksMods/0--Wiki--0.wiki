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

## Turning on game's debug logging
By default WoT logs to `python.log` only INFO and higher level log events. To see `DEBUG` level log events, you need to modify `scripts\common\debug_utils` module. Assuming you have already decompiled game's sources, open debug_utils.py in a text editor and find statements:
```python
if CURRENT_REALM == 'DEV':
    _logLevel = LOG_LEVEL.DEV
elif CURRENT_REALM == 'ST':
    _logLevel = LOG_LEVEL.ST
elif CURRENT_REALM in ('CT', 'SB'):
    _logLevel = LOG_LEVEL.CT
elif IS_CLIENT:
    _logLevel = LOG_LEVEL.RELEASE
else:
    _logLevel = LOG_LEVEL.SVR_RELEASE
```
Change the second to last statement from `_logLevel = LOG_LEVEL.RELEASE` to `_logLevel = LOG_LEVEL.DEV`, and then compile it into `debug_utils.pyc` file. Install the file to `<game root>\res_mods\version>\scripts\common` folder.

Here's a fast powershell script to do the modification and installation in one go:
```powershell
# Adjust these paths for your environment and game's version
$WOT_SOURCES="C:\Path\To\WoT\Sources"
$WOT_RES_MODS="C:\Games\World_of_Tanks\res_mods\0.9.20.0"
```
```powershell
cd "${WOT_SOURCES}\scripts\common"
cat "${WOT_SOURCES}\scripts\common\debug_utils.py" | %{$_ -Replace "_logLevel = LOG_LEVEL.RELEASE", "_logLevel = LOG_LEVEL.DEV"} | Out-File "${env:TEMP}\debug_utils.py" -Encoding utf8
python -m py_compile "${env:TEMP}\debug_utils.py"
mkdir "${WOT_RES_MODS}\scripts\common"
cp "${env:TEMP}\debug_utils.pyc" "${WOT_RES_MODS}\scripts\common"
```
