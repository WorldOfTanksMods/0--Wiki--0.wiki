# Custom Buttons in Notification Area
If you don't know how to send notifications in WoT yet, I suggest you go back and read it [here](https://github.com/WorldOfTanksMods/0--Wiki--0/wiki/Notification-Center).

## Creating a button:
First, you need a texture for your button, you can create an image in the configs folder in res_mods:
```
📁res_mods
   📁configs
      📑IlikeButts.png
```
Now, in the python's code, you can send a button with:
```python
from gui import SystemMessages
SystemMessages.pushMessage("<a href='http://example.com'><img src='img://../configs/IlikeButts.png'></a>")
# (you have to wait until the game loads of course)
```
## Custom button events:
If you want your button to trigger a custom python script. First, wtf is wrong with you? But you can do that by creating a custom click event listener:
```python
from gui import SystemMessages
from notification.NotificationListView import NotificationListView

def new_clickHandler(self, typeID, entityID, action):
  if action.startswith('HolyButts'):
    sendMoreButtJokes()
  else:
    old_clickHandler(self, typeID, entityID, action)

old_clickHandler = NotificationListView.onClickAction
NotificationListView.onClickAction = new_clickHandler

def sendMoreButtJokes():
  # your code here
```
However, the button should have an event emitter as well! Look at me, I'm the new button now:
```python
from gui import SystemMessages
SystemMessages.pushMessage("<a href='event:HolyButts'><img src='img://../configs/IlikeButts.png'></a>")
```
The href should starts with `event:` and the custom action name you defined in your `new_clickHander`