#### Description:
In this tutorial we explain how edit the battleloading.swf in order to enable the HTML rendering for player's name on battle loading screen.

#### Screenshots:  
[example of using html to show colors](http://oi61.tinypic.com/t98w7p.jpg)

#### Required software:  
[JPEXS](https://www.free-decompiler.com/flash/)  
[7-Zip](http://www.7-zip.org/)

#### Let's start

We must ask to us: Why html is not working?  
There are 3 possible causes:  

1. inside actionscript, the data is assigned as `field.text ="some"`. In this case any html code is shown, for example you see `"<b>sometext</b>"` instead of   **sometext**
2. inside actionscript, the data is assigned as `field.htmlText="some"` but a text format is also provided like `field.setTextFormat(txt_fmt);`. In this case any html code is rendered, but  your style is ignored since text format is used.
3. inside python there is WG's code adding or removing html tags.

First of all we must be sure that the cause of not working html is inside flash files and not in python ones.  
To accomplish this check, we inspect the python file appointee to manage the view.  
As it's behavior suggest, we search for   
_gui/scaleform/daapi/view/battle_loading.py_  
and inside it for some json data that will be sent to flash files. 
Indeed, we find this function making a json data with all required informations:  

```python
def _makeItem(self, vInfoVO, viStatsVO, userGetter, isSpeaking, actionGetter, regionGetter, playerTeam, isEnemy, squadIdx, isFallout = False):
        player = vInfoVO.player
        vTypeVO = vInfoVO.vehicleType
        dbID = player.accountDBID
        user = userGetter(dbID)
        if user:
            isMuted = user.isMuted()
        else:
            isMuted = False
        alias = 'vm_enemy' if isEnemy else 'vm_ally'
        return {'accountDBID': dbID,
         'isMuted': isMuted,
         'isSpeaking': isSpeaking(dbID),
         'vehicleID': vInfoVO.vehicleID,
         'prebattleID': vInfoVO.prebattleID,
         'vehicleStatus': vInfoVO.vehicleStatus,
         'playerStatus': vInfoVO.getPlayerStatusInTeam(playerTeam=playerTeam),
         'squadIndex': squadIdx,
         'vehicleAction': actionGetter(vInfoVO.events),
         'vehicleIcon': vTypeVO.iconPath,
         'vehicleName': vTypeVO.shortName,
         'vehicleGuiName': vTypeVO.guiName,
         'playerName': player.getPlayerLabel(),
         'igrType': player.igrType,
         'clanAbbrev': player.clanAbbrev,
         'region': regionGetter(dbID),
         'vehicleType': vTypeVO.getClassName(),
         'teamColor': self.app.colorManager.getColorScheme(alias).get('aliasColor'),
         'vLevel': vTypeVO.level,
         'isFallout': isFallout}
```
	
However there isn't code removing or adding html tags,so the problem is inside actionscript. (We could also use `print` to check values on python.log)  

Let's open _res/packages/gui.pkg_ and copy in your desktop _gui/flash/battleloading.swf_ .(AS2)  
Then open it with JPEXS.  

**Important rule:**
Do not spend time to edit content of net-org-scaleform folders since they are placed only as reference for compilator, doesn't matter what there is inside: swfs are merged on application start.  

After understanding a bit how flash file is structured, we note the 

* `LeftItemRenderUI`
* `RightItemRenderUI`

both extending `net.wg.gui.lobby.battleloading.PlayerItemRenderer` that has the `textField` field appointed to show the player name.  
Investigating we find a function `update()` called on `draw()` as follow:

```actionscript
override protected function draw() : void
{
    this.update();
    super.draw();
}
```

The problem is that inside `update()` function  the `textField` is formatted from this code

```actionscript
App.utils.commons.formatPlayerName(textField,App.utils.commons.getUserProps(this._model.playerName,this._model.clanAbbrev,this._model.region,this._model.igrType));
```

We can't edit this `commons.formatPlayerName` function as we said for references, also we can't edit `update()` function in the extended class since it's private.  
The solution is to override the `draw()` function with a new one inside both `LeftItemRenderUI` and `RightItemRenderUI`.  
The new function must set clean data to textField.htmlText with 3 goals:

1. unvalidate `setTextFormat()`
2. remove html tags added by WG
3. remove the double dots (..) for long names

We also set a property to texfField to automatically increase it's width if needed.  
We have to override also setData, since `this._model` is private.

This is the added code for `LeftItemRenderUI`

```actionscript
override public function setData(param1:Object) : void
{
    this._modelx = null;
    if(param1 != null)
    {
        this._modelx = VehicleInfoVO(param1);
    }
    super.setData(param1);
}
      
override protected function draw() : void
{
    super.draw();
    if(this._modelx != null && initialized)
    {
        textField.autoSize = "left";
        textField.htmlText = this._modelx.playerName;
    }
}
```

This is the added code for `RightItemRenderUI`
```actionscript
override public function setData(param1:Object) : void
{
    this._modelx = null;
    if(param1 != null)
    {
        this._modelx = VehicleInfoVO(param1);
    }
    super.setData(param1);
}
      
override protected function draw() : void
{
    super.draw();
    if(this._modelx != null && initialized)
    {
        textField.autoSize = "right";
        textField.htmlText = this._modelx.playerName;
    }
}
```

So, 

1. click on these files
2. click on edit
3. add the code
4. press save button
5. press save icon
6. move the battleloading.swf to res_mods/gui/flash
7. restart wot.