#### Some basic informations

World Of Tanks python scripts are inside 
* `res`
* `res_bw` 

However, `res_bw` contains BigWorld engine's stuff so most likely you will only use `res`.  
I'm not even sure you can override things inside `res_bw`.  

At the origin, all game modifications were overriding original files in `res` folder and so corrupting the client.  
In order to avoid this situation, Wargaming created  `res_mods` folder where all content is dinamically loaded instead the original files.  
This is obtained adding `res_mods` in `paths.xml` before `res` declaration, so that class loader look inside `res_mods` before `res`.

```xml
<root>
  <Paths>
    <Path>./res_mods/0.9.10</Path>
     ...
     ...
     ...
    <Path>./res</Path>
    <Path>./res_bw</Path>
  </Paths>
</root>
```

However there was another trouble: since each modification consist in a Wot modified file, was not possible use multiple mods.  
As example, let's suppose a player want install a mod X that replace Avatar.py.  
After a while he also want install a mod Y that also replace the same Avatar.py..  
As result the player only has working the last mod installed.  

Then was introduced the mod loader:  
it's composed by 
1. `res_mods/scripts/client/mods/__init__.pyc` (empty file)
2. `res_mods/scripts/client/cameraNode.pyc` (the loader)

The loader look inside `res_mods/scripts/client/mods`  for any `.pyc` file and load it at runtime instead the "startup replacing method".  
This is a great way, since every mod can override a lot of original functions and with a chain system so that other mods still work.  


There are mainly 3 steps to modding python files:

1. Locate the code
2. Create the mod file
3. Compile it

***


##### 1. Locate the code
You need to find a function that you can override with your code.  
At least you should know when and from where the function is called.  
There is not a correct tutorial for this, if you understand the WOT structure it's easier to find what you need just with file names.  
Otherwise you can:

1. use global search on wotsources for some text, for example if you want find code that manage the sixthsense icon then search for "sixthsense" :)
2. iterate over results, check what functions do
3. repeat global search for named variables or named functions

In Ecplise to make a global search select the project wotsources then use the search feature

##### 2. Create the mod file
Let's suppose there is an original file called `tank.py`:

```python
# tank.py
class TankGun:
    def shot(self):
        # ... some code here!
```
Now you would like create a mod to change it behavior,  doesn't matter the file name you choose.  
For example, you would like write in the python.log when you shot.  

```python
# myawesomemod.py
def new_shot(self):
    print "i'm going to shot!"
    return old_shot(self)

old_shot = TankGun.shot
TankGun.shot = new_shot
```
The code is pretty simple:

1. define a new function `new_shot` with same signature as original, and log "i'm going to shot!"
2. save the original function code in `old_shot`
3. inject the new function code

##### 3. Compile it
Compile the mod back in .pyc and move it to `res_mods/scripts/client/mods/`, don't forget the mod loader!
