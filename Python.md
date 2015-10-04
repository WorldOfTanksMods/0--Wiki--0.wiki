#### Usefull software
suggested:

* [Eclipse](https://eclipse.org/) 
* [PyDev (eclipse plugin)](http://www.pydev.org/manual_101_install.html)
* [wotmodme] (http://rghost.net/69xh4Znv8)

optional:
* [Git client](https://git-scm.com/download/win)
* [python 2.7](https://www.python.org/download/releases/2.7/)
* [PjOrion](http://www.koreanrandom.com/forum/topic/15280-pjorion-%D1%80%D0%B5%D0%B4%D0%B0%D0%BA%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D1%8F-%D0%B4%D0%B5%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D1%8F-%D0%BE%D0%B1%D1%84/)


#### Creating the environment
This tutorial explain how set up a great environment to make and share mods in fastest way.  
The best practice is to have:

* a folder containing wot sources(to be updated at every patch)
* a folder containing mods
* a eclipse worspace linked to mods
* eclipse workspace importing sources folder for reference
* a git repository initied in mods folder

It's assumed that the main directory is your `C:/Users/Yournick`. 

***
 

##### 1) Setting up folders
In C:/Users/Yournick,  extract [wotmodme] (http://rghost.net/69xh4Znv8) inside a folder named "wotsources", and repeat for a folder named "wotmods".  
You should see something like  

1. `C:/Users/Yournick/wotmods/files`
2. `C:/Users/Yournick/wotsources/files`

In wotsources, check for `1_load_wot_files.bat` and open it with text editor:  
Replace `C:\Games\World_of_Tanks` for your Wot path and close.  
Run it and files likes .py, .xml , .def will be copied in `wotsources/originals/` folder.  
Then click on `2_decompile.bat`, that will decompile all python files and decrypt xml files in `wotsources/uncompyled`.  


##### 2) Creating workspace

1. Install [Eclipse](https://eclipse.org/)  and [PyDev (eclipse plugin)](http://www.pydev.org/manual_101_install.html).  
2. Press on File->New->Other..-> PyDev project  
3. insert your favorite project name  
4. uncheck `Project Contents->Use Defaults` and browse to your `C:/Users/Yournick/wotmods/files`  
5. as project type select Python and as Grammar Version select 2.7  
6. select "create links to existing sources"  and press next  
7. select add sources and browse to 2. `C:/Users/Yournick/wotsources/files`, press finish  

You should see something like this  
![](http://i.imgur.com/9Qx37sV.png)  

It could be confusing, so some .bat can be removed as follow:  
![](http://i.imgur.com/RwYDAUh.png)

.bat are working from inside Eclipse too,so:

* click on `wotmods2/wotsources/1_load_wot_files.bat` to load wot files to `wotmods2/wotsources/files/originals`
* click on `wotmods2/wotsources/2_decompile.bat` to decompile wot files to `wotmods2/wotsources/files/decompiled`
* click on `wotmods2/wotsources/4_clean_all.bat` to delete content of `wotmods2/wotsources/files/`

and

* click on  `wotmods2/3_recompile.bat` to compile your mods to `wotmods2/recompiled`
* click on  `wotmods2/4_clean_all.bat ` to delete content of `wotmods2/files/` 

##### 3) github repository  
After created your account on [GitHub](https://github.com/) and installed [Git client](https://git-scm.com/download/win) ,open the github cmd and go inside  
`C:/Users/Yournick/wotmods`  
Then follow these steps: 
[https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/)
