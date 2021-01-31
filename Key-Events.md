**How to create a listener for Key events**

All keyboard events are checked and decipher in script/client/game.py

First, you need to create an event handler that's the same as the `handleKeyEvent` in `game.py`
```py
import game
old_handleKeyEvent = game.handleKeyEvent
```
Then you need to create your own logic in a new event handler containing `old_handleKeyEvent` in it
```py
def new_handleKeyEvent(event):
    # Custom code here
    return old_handleKeyEvent(event)
```
All available attribute of `event` are:
```
.isKeyDown()       # Return boolean
.key               # Return int
.isRepeatedEvent() # Return boolean
.isShiftDown()     # Return boolean
.isCtrlDown()      # Return boolean
.isAltDown()       # Return boolean
```
**NOTE**
You can use the `game.convertKeyEvent()` function to get all the attributes of `event`
```
isDown, key, mods, isRepeat = game.convertKeyEvent(event)
```
Where `mods` is: `1` if `.isShiftDown()`;
                 `2` if `.isCtrlDown()`;
                 `4` if `.isAltDown()`;
                 `0` if nothing is pressed but the key.
You can also get all the key code from `import Keys`. **You can find a list of keys from** `/scripts/client/Keys.pyc`

Example Code:
```py
import Keys
print(Keys.KEY_V) # Return 47
```
Final Example Code:
```py
import BigWorld, game
from gui import SystemMessages

old_handler = game.handleKeyEvent
def new_handler(event):
    isDown, key, mods, isRepeat = game.convertKeyEvent(event)
    if isDown and mods == 0:
        SystemMessages.pushMessage(key)
    old_handler(event)
    return
game.handleKeyEvent = new_handler
```