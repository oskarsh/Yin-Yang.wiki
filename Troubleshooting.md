Please try to answer the following Questions, if you still not solved the Problem please write a GitHub Issue

### I cannot install yin-yang

You can check if Yin-Yang installed correctly by typing yin-yang -gui into the terminal.

### First run, does not start

Did you try to run the first time in console without Gui?

Is the config and path created correctly? check ~/.config/yin_yang/yin_yang.json

### My Desktop Environment is not working

check the .json file under

~/.config/yin_yang/yin_yang.json

if "desktop"="undefined" please replace "undefined" with either "kde" or "gtk"


## How do I disable the Sound?

there will be a checkbox in the next version,
workaround: when Yin-Yang is starting to make sounds just block it system wide from doing so again.


### VSCode is not working

There is a Bug in VSCode that on the first start without ever touching any settings there will none be created! Yin-Yang can not help. You can fix this by simply going into VSCode and set a theme manually. Afterwards yin-yang should work.



## Atom is not working

Try to change your theme manually then let Yin-Yang try, sometimes there must be settings created before Yin-Yang can get to work. 

You can check if ~/.atom/config.cson is created and if it is please check if it contains a fields starting with theme

Check if you correctly written the theme inside Yin-Yang this is the most common.

If this is not working please file a bug report.


### GTK3 is not working (KDE only)

Basically the same with VSCode, you need to manually set a GTK Theme first in order for the settings to be created. Yin-Yang will do the rest.

Did you wrote the Theme name correctly, you can check available themes under **Systemsettings › Application-Style › GNOME Application-Style(GTK) › Choose a GTK3-Design**. Inside the Dropdown menu you can see which themes are available. Only GTK3 themes are supported


### Wallpaper is not working

Did you specified the correct images with .jpg or .png extension

KDE ONLY: There could be a bug where the script which handles the wallpaper change does not get bundled correctly. 

