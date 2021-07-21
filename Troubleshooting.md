Please try to answer the following Questions.

### I cannot install yin-yang
You can check if Yin-Yang installed correctly by typing `yin-yang` into the terminal.

### First run, does not start
Is the config and path created correctly? Check _~/.config/yin_yang/yin_yang.json_.

### My Desktop Environment is not working
Check the config file under _~/.config/yin_yang/yin_yang.json_.
If the key "desktop"="undefined", please replace "undefined" with either "kde" or "gtk".

## How do I disable the Sound?
There will be a checkbox in the next version. For now, you can just set `soundEnabled` in the config file (again, under _~/.config/yin_yang/yin_yang.json_) to `false`.

### VS Code is not working
It is likely that VS Code left a malformed config file behind that python can not read. Please check and correct, if necessary, your config file. It should be one of these files:
- _~/.config/Code/User/settings.json_
- _~/.config/VSCodium/User/settings.json_
- _~/.config/Code - OSS/User/settings.json_
- _~/.config/Code - Insiders/User/settings.json_
Search for brackets that are not closed, missing commas or too many commas (i.g. on the last line followed by closing bracket).

## Atom is not working
Try to change your theme manually then let Yin-Yang try it, sometimes settings must be created before Yin-Yang works. 
You can check if _~/.atom/config.cson_ is created. If it is, please check if it contains a field starting with the theme.

Check if you have correctly written the theme inside Yin-Yang, this is the most common issue.

If this is not working, please file a bug report.

### GTK3 is not working (KDE only)
Basically the same with VS Code, you need to manually set a GTK Theme first in order for the settings to be created. Yin & Yang will do the rest.

Have you written the theme name correctly? You can check available themes under **System settings › Application-Style › GNOME Application-Style(GTK) › Choose a GTK3-Design**. Inside the Dropdown menu, you can see which themes are available. Only GTK3 themes are supported.


### Wallpaper is not working

Have you specified the correct images with `.jpg` or `.png` extension?

KDE ONLY: There could be a bug where the script which handles the wallpaper change does not get bundled correctly.