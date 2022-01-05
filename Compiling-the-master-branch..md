**WARNING:** Items that are NOT RELEASED, in this master branch, _can_ be **UNSTABLE**. Unattended use is **not** recommended. 
***

First and foremost, I recommended to install this master in a fresh folder. Or delete your old botty file entirely. To reduce possibility of errors.

**_`YOU WILL NEED GIT FOR WINDOWS AND PYTHON INSTALLED`_**

Git for windows- https://gitforwindows.org

Python- https://www.python.org

After those are installed.. Instructions are as follows.

1: Search for cmd program in your windows search tool. And run it as admin.

![](https://user-images.githubusercontent.com/20713301/148295796-feae1253-55fc-4b3f-9dac-5f84cb7c5038.png)

3: In the CMD prompt you now have open, you'll want to set the root to where you want the botty file to be.  Most prefer desktop, so in the CMD prompt we'll type this out.    

cd c:\users\YourUserName\desktop   (change YourUserName) to what your pcs username is. 

You can also open the directory in file explorer and highlight the upper bar to copy the path.  And in the CMD just type cd then paste that directory.

![](https://user-images.githubusercontent.com/20713301/148301882-d2e4068b-7c4b-4c5a-81e5-1ead8ab561b7.png)

![](https://user-images.githubusercontent.com/20713301/148302061-5b5da182-ac9e-40b6-9d3a-1a1fa2711cff.png)

4: Now that the root is set we can run a few commands in the CMD.  


`git clone https://github.com/aeon0/botty.git`

`cd botty`

`conda env create environment.yml`

`conda activate botty`

`python src/main.py`

Let this run till it stops, once it stops it should be on the line c:\Users\Usernamehere\desktop\botty>python src/main.py

![](https://user-images.githubusercontent.com/20713301/148297365-332b57a7-4889-48da-9c0b-4b7cbf576c5f.png)

Next we'll press enter and your screen should show:

![](https://user-images.githubusercontent.com/20713301/148297372-edf4fbca-0c97-4ee2-a2fe-21ea7c450fc4.png)

Once your screen looks like above, with diablo fully closed, we can press f9 to adjust the graphic settings.  Then once the CMD prompt reads "Adapted settings successfully. You can now restart D2R" We can press f12 to stop botty. Hit escape to get rid of the little "Enter command number:" popup, and press the up arrow once to bring back python src/main.py. Hit enter to start the bot up again. 

![](https://user-images.githubusercontent.com/20713301/148297653-30f682b1-3c03-4a01-8cd2-e885430fa73d.png)

Now at this menu we can open d2r, go to the character select screen and make sure you have the character you want to use selected.    Now if you press f11, assuming you have already adjusted keybindings and character type in params.ini, the bot will begin.  A guide for params.ini setup will be in the wiki sidepanel.

![](https://user-images.githubusercontent.com/20713301/148297372-edf4fbca-0c97-4ee2-a2fe-21ea7c450fc4.png)


Once all this is set, you can run the bot from the run.bat file located in the botty folder.





