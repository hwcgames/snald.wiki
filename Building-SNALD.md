## Prerequisites
You need to have Godot installed. SNALD should, in theory, work on most Godot 3 versions, but the game is guaranteed to work on version 3.4.1.

You also need to install Git to download and maintain a local copy of the SNALD source code.

## Obtaining a copy of SNALD's source code

* Choose a directory on your system where the SNALD source code should reside.
  * Something like `~/Documents/Code` on Linux or MacOS, or `C:\Users\You\Documents\Code` on Windows.
* Open your system's terminal.
  * On windows, press Win+R and type `cmd`. If you have WSL enabled, you may also use that.
  * On any other system, the terminal is an application called Terminal, Konsole, XTerm, etc.
* In your system's terminal, type `cd`, followed by a space and the path to the directory you chose, then hit the "enter" or "return" key.
  * `cd ~/Documents/Code`
  * `cd C:\Users\You\Documents\Code`
* Type `git clone https://github.com/hwcgames/snald` and hit "enter"
* SNALD's source code should now exist in the directory you chose.

## Building using a POSIX shell. (MacOS, Linux, etc.)
These instructions mirror the build script `build.sh`.
* Create a build directory, save it as an environment variable for future steps
```bash
export BUILD_DIR=./build/$(uname) # Will output "Linux", "Darwin", etc.
mkdir -p $BUILD_DIR
```
* Instruct Godot to build the game
```bash
if [ $(uname) == "Darwin" ]; then
	export GODOT_PROFILE="Mac OSX"
	export EXTENSION="app"
else
	export GODOT_PROFILE="Linux/X11"
	export EXTENSION="run"
fi
godot --export "$GODOT_PROFILE" $BUILD_DIR/snald.$EXTENSION
```
* Copy map files to the build directory
```bash
mkdir -p $BUILD_DIR/maps
cp maps/*.map $BUILD_DIR/maps
```
* Copy supporting libraries
```bash
if [ $(uname) == "Darwin" ]; then
	export EXTENSION="dylib"
else
	export EXTENSION="so"
fi
find addons -name *.$EXTENSION -exec cp {} $BUILD_DIR \;
```
* Profit!

## Building on Windows
~~i have no idea lol~~
1. Export the game to some directory in the Godot editor
2. Copy the maps directory to wherever you exported the game
3. Copy all of the dlls you can find in the addons directory there
4. Pray

## Building automatically
The SNALD source code includes workflows for Github Actions. If you declare an Actions secret `ITCHIO_DEPLOY` and edit the itchio steps in our workflows to match your account, it *should* work okay.