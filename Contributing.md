If you want to join the growing list of contributors this is the place to start. Maybe you are missing some Plugins or catched a bug you would like to resolve on your own.

---
If you haven't done this already, set up your project:
* create a virtualenv with python (optional)
* make sure you have PyQt5 and qtpy installed
* clone the repository
* cd into and run main.py to test if everything works
---

There are two ways to change the theme in an application:
1. Developing a script that changes config files or runs a command (a plugin in Yin & Yang)
2. Develop an extension for the application where you want to change the theme, and trigger it by communicating with Yin & Yang



## Plugins

Plugins provide a way to directly change the theme by either running a command or
change a value in a config file.

Each plugin is a class in `src/plugins` and extends the class `Plugin` in `_plugin.py`.
Write your code to set any theme by overwriting the method `set_theme()`.
Make sure that all preconditions are correct, e.g. you can use this code:

```python
if not (self.available and self.enabled):
    return

if not theme:
    raise ValueError(f'Theme \"{theme}\" is invalid')
```

There are two subclasses of the `Plugin` class that you should use if suitable:
- `PluginCommandline`: A plugin which switches the theme through a terminal command. See `kvantum.py`.
- `PluginDesktopDependent`: A plugin that behaves differently on different desktops. See `wallpaper.py`.

You also need to create an instance of your plugin in _/src/plugins/__init__.py_. Use the same structure as the other plugins.
After that, you must create a section in the default config, optionally with a default theme that is available if the plugin is available. If there is no such default theme, use an empty string.

Finally, make sure that you test your plugin and that all unit tests run successfully.


### GUI

By default, each plugin has its own section in the plugins window,
with one simple text input to set the desired theme.

If you want to provide a combo box instead, you can simply implement the property method `available_themes`. Any other widget can be used by overriding either
- `get_widget()` if you want to edit the whole widget
- `get_input()` if you only want to use different inputs for the light and dark theme.
See `wallpaper.py` for example, it replaces the `lineEdits` with `buttons`.


### Testing

Automatic tests check that your plugin has the expected behavior. However, to test that your `set_theme()` method works, you have to do the following:
1. Enable your plugin (via UI or the config file stored in `~/.config/yin-yang/yin-yang.json`).
2. Change the `False` in `tests/test_plugins.py: test_set_theme_works()` to `True`. Make sure you do not commit this change later.
2. Run `tests/test_plugins.py`.

Additionally, you can do the following:
- use [assertions](https://docs.python.org/3/reference/simple_stmts.html#the-assert-statement):
  ```python
  assert boolean_statement, 'Optional message if statement is false'
  ```
- use the python console
- use the logger



## Communication

If you need to update the theme from an external application, you can do the following:

1. Add the following sections to the config file, where `<plugin>` is the name of your plugin:
   - `<plugin>Enabled: bool`
   - `<plugin>LightTheme: string`
   - `<plugin>DarkTheme: string`
1. Call `communicate.py` as a process from your application.
2. Write your application name into stdin of that process.
3. Read the response from stdout. It should be a JSON object with the following data:

```json
{
  "enabled": true,
  "dark_mode": true,
  "scheduled": true,
  "themes": ["light_theme", "dark_theme"],
  "times": [1615881600, 1615924800]
} 
```

- `enabled` is true if your plugin is enabled.
  If not, the response only contains `enabled` and `dark_mode`
- `dark_mode` is true if the system is currently using a dark theme
- `scheduled` is true if the theme changes automatically.
  If not, the response does not contain the times section.
- `themes` is a list of the preferred themes as strings.
- `times` is a list of the times when the theme changes.
  These are Unix times in seconds since the epoch, and always "surround" the current time.
  This enables your external application to calculate the preferred theme directly and
  compare it to `dark_mode` if you want.
  > For example, the times provided above would be the times when called on `2021-03-16 13:31:05`.

### Testing

To test if `communicate.py` gives the desired output,
got to the directory where you cloned this repo and open a terminal.
The following is an example output for Firefox:

```
$ python
> import communicate.py
> communicate.send_config('firefox')
{'enabled': True, 'dark_mode': True, 'scheduled': True, 'themes': ['firefox-compact-light@mozilla.org', 'firefox-compact-dark@mozilla.org'], 'times': [1620756000, 1620795600]}

```
