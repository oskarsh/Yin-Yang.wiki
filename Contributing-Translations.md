## What you need
- Qt Linguist
- Cloned repository

## Translation process
0. Run the `build_ui.sh` script from the `scripts` directory.
1. Copy a translation file under `./resources/translations` and rename it to your language and country code.
2. Open your new file with Qt Linguist
3. Go to Edit > Settings and change your target language and country
4. Replace all translations with your translation
5. Once you finished your translations, you can save the file and close Qt Linguist.
6. Rerun `build_ui.sh` and run `main.py` to see if everything worked
7. If you want, you can also translate the README.
7. Create a new pull request