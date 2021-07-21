## What you need for Building
* python3
* pip3 
* PyInstaller
* source code
* dpkg-deb

## Build it yourself!

You will need the latest Pip version (currently pip 20.xx). If you have the 19.X version installed, some crucial build tools will fail to compile.

Inside the build folder, you can find all the necessary parts for building this script:
* yin-yang.desktop file
* icon.png
* yin-yang.yml
* build.sh

Inside the Yin-yang directory, call `./build/build.sh`.
This way it will create a folder called dist and add stuff to the build directory. The output of the AppImage can be found in
`../out/yin-yang*.AppImage`.


## How does it work
Firstly, the script compresses the file into a single binary and makes it executable. It bundles all the assets and libraries which are needed. Then the AppImage will create an .AppDir and copy all the necessary files. Finally, it converts this Directory into an AppImage file.