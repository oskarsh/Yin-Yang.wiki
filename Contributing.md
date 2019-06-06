If you want to join the growing list of contributors this is the place to start. Maybe you are missing some Plugins or catched a bug you would like to resolve on your own.

In order to get you started:
* create a virtualenv with python (optional)
* make sure you have PyQt5 and qtpy installed
* clone the repository
* cd into and run main.py -gui
* now add your Plugin to src/plugins/yourpluginname.py
* add switchToLight() and switchToDark() to your plugins source code
* add the necassary logic for switching
* add the plugin to the imports at src/yin-yang.py (from plugins import yourpluginname)
* call the plugins in the functions switch_to_light() and switch_to_dark() (yourpluginname.switch_to_light())

I would like to switch to an automated plugin system that also supports sh scripts and which can be placed in your Home directory, but for now this is the way it is. 
 