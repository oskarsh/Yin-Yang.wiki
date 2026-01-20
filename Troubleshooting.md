<details><summary> <b>This plugin is not working!</b> </summary>

- If the plugin has a manual text input, make sure you spelled everything correct (including casing)
- Try to manually set a theme in the application itself, then try again
- Take a look into the issues list if you can find your problem there. Notably:
  - VSCode creates a config file that Yin & Yang can't read
  - For Konsole, you need to create a new profile and set it as default
  - Flatpak apps might need additional permissions. For example, Okular needs to own `org.kde.*` in the session bus.
- Report that issue to us, so we can take a look at it

</details>

<details><summary> <b>I can't see this plugin!</b> </summary>

This happens when either:
- Your desktop is unsupported (see our [README](https://github.com/oskarsh/Yin-Yang#features) for a list of supported desktops)
- The application is not detected, which means that the config files are installed in a directory unknown to Yin & Yang. Please open a new issue and tell us how you installed the app, so we can take a look at it.

</details>


<details><summary> <b>The Konsole Plugin does not work</b> </summary>

```
# create a directory here if there isn't one
sudo mkdir /usr/share/konsole
```

Remember to create a fresh new profile and set it as the default one, then close and reopen Konsole. 
Opening a new window isn't enough, **you will need to terminate any running processes** before plugin setup can be finalized.

</details>