## What you need for Building
* python3
* pip3 
* PyInstaller
* source code
* dpkg-deb

## Build it yourself!

You will need the latest Pip Version currently pip 20.xx. If you have the 19.XX version installed some crucial build tools will fail to compile.

Inside the build folder you can find all the necassary parts for building this script
* yin-yang.desktop file
* icon.png
* yin-yang.yml
* build.sh

Inside the Yin-yang directory call
`./build/build.sh` 
this way it will create a folder called dist and adds stuff the the build directory. The output of the AppImage will be found in
`../out/yin-yang*.AppImage`


## How does it work
Firstly the scripts compresses the file into a single binary and makes it executable. It bundles all the assets and libraries which are needed. Then the AppImage will create a .AppDir and copy all the necassary files. Finally it converts this Directory inside a AppImage file.