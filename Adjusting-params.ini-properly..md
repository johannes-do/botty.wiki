Params.ini will need to be adjusted each time you switch to a different character type. 

EVERY OPTION YOU CHANGE IN PARAMS MUST MATCH WHAT YOU HAVE SET IN GAME.  

**There's a lot of information here, so please read through carefully if you are new to this.**
***


Open your params.ini file. Which will be located in your botty file, in the config folder.

![](https://user-images.githubusercontent.com/20713301/148300798-c1a2a0ff-a280-4611-a131-51d2fdc91fbc.png)


Scroll down a little bit you'll see [routes].  Change the value of each to what you want to run.   I.E. If you want to run trav, set run_trav=0 to run_trav=1.    etc.

  After that we'll get to the [char] section, if you're running a light sorc, keep the value at light_sorc.  If you're running blizz, set the value to blizz_sorc, if you're running hammerdin, set value to hammerdin.....etc.   

From there, change your casting_frames to what is neede for your in game casting rate. If you are over 75% faster casting rate, it should be set to 10 or 11.   If you are over 125%  faster casting rate it can be set to 9 or 10. That being said, if you have a very slow pc &/or internet, i'd recommend addin 2-3 values to either of these, regardless of ingame FCR.  For more information on breakpoints, please visit #guides channel in the discord

Still in the [char] section, we'll need to know how many loot columns you have in-game.  The loot columns, which are counted as "Open spaces" for the bot to collect, identify and stash loot, will be counted from the left side of your inventory to the right.  There's a picture guide also in the wiki sidebar for this.

After loot columns, you'll want to make sure these various keybindings are matching in-game keybindings.     show_items=alt, inventory_screen=i, force_move=e, tp=f9, stand_still=capslock, show_belt=k.      With these, all can be changed to whatever you want, except your stand_still. It must be set to anything OTHER than shift.   Shift alone must be reserved purely for your heal merc keybind, since your heal merc keybind cannot be changed in-game to another option. 

Once all of that is assigned properly, and MATCHING in game keybindings.. We can move on.     

Does your character have a Call to Arms weapon, which provides battle orders and battle commands?  If so we can set cta_available to =1.      After that we'll need to check if our weapon_switch keybind is set properly. Default in params is, X.      Default BO is f7, default BC is f6.     Make sure whatever you change these to is reflected in your in-game keybindings. 

Moving on, optional configs are usually set and don't need to be changed.    So we're going to skip these purely for the sake of time.   



Passing down to builds, it'll start with sorceress.  If you're not using a sorceress, you'll want to move down to the class you use.    that being said, everything here should be very self explanatory, set your teleport, and other related spells to MATCH what you have ingame.  If you have frozen armor set to=jkfds, it should be the same in this file, params.ini.  Make sure everything matches, as should the earlier code with stand_still and what not. 

This relates as well to hammerdin, trapsin, blizz, light sorc, and any further additions of classes.

From here, nothing else should be changed in params.ini.   


you can open pickit.ini and change specifics there, =0 wont pick up that item, =1 will pick up the item, =2 will pick up the item and alert you to your discord hook you specified.  

If you would like to set up discord hooks for alerts, there is a Wiki Sidebar guide for this as well.