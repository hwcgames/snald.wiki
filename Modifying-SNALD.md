## Prerequisites

* You must be able to [build SNALD.](Building-SNALD.md)
* You must have basic programming knowledge, and basic competency in the Godot editor.
* You should have [TrenchBroom](https://trenchbroom.github.io/) installed on your computer.
* If you use Windows, you need to enable the Windows Subsystem for Linux. SNALD is developed on a Linux system, so all of our build tools primarily target Linux.
* You should have an account on Github, and a basic understanding of Git.

## Licensing

You must publish the source code for any modifications you make to SNALD. No, you may not encrypt or obfuscate it, nor may you work around the requirement in any way. You may gate source access behind the purchase of the game since you're only distributing it to those people who own it, but you may not put any measures in place, legal or technical, to prevent owners of the game from distributing the source code themselves.

You might have concerns about this, but they are ultimately moot. There aren't any major DRM solutions that support Godot anyway, so piracy isn't made any harder by concealing the source code. Reverse-engineering the game would also still be fairly trivial, since even with Godot's encryption options, the decryption key has to be stored alongside the game for it to run.

## Creating a fork of SNALD

1. Visit https://github.com/hwcgames/snald in your web browser.
2. Click the "fork" button in the top right. You can name the fork whatever you like, but you should remember what you name it.
3. Clone your fork the same way you cloned SNALD, but replace SNALD's URL with your fork's.
4. Start a terminal in the fork's directory.
5. Run `git remote add upstream https://github.com/hwcgames/snald/` to add the original SNALD source code as a remote.
6. You now have a fork of SNALD fully ready for modding.

## Setting up TrenchBroom

1. create `snald_folder.tres` to allow automatically generating FGD files for SNALD. See an example `snald_folder.tres` below.
```
[gd_resource type="Resource" load_steps=5 format=2]

[ext_resource path="res://icon.png" type="Texture" id=2]
[ext_resource path="res://addons/qodot/src/resources/game-definitions/trenchbroom/trenchbroom_game_config_folder.gd" type="Script" id=3]
[ext_resource path="res://fgd.tres" type="Resource" id=4]
[ext_resource path="res://snald_file.tres" type="Resource" id=5]

[resource]
script = ExtResource( 3 )
export_file = false
trenchbroom_games_folder = "Your TrenchBroom game definitions folder. Like ~/.TrenchBroom/games or C:\Users\You\TrenchBroom\Games."
game_name = "SNALD"
icon = ExtResource( 2 )
game_config_file = ExtResource( 5 )
fgd_files = [ ExtResource( 4 ) ]
```
2. Open the Godot editor, and check the "export_file" box on `snald_folder.tres`. This will generate a game definition file for SNALD in your TrenchBroom games folder.

## Editing the game

More specific modding tips are out-of-scope for this document, but I'll demonstrate how to change the logo text in the "About Doors OS" window.

1. Open the Godot editor
2. Select the Label under the LogoWindow node in `menu.tscn`.
3. Change its text to your liking.
4. Exit the godot editor.
5. "Commit" your changes using Git.
6. Run `bash patch.sh upstream/main main` to generate a mod file.
   * You should probably replace `upstream/main` with the version of the game your fork is based on, like `upstream/0.0.15`. This will prevent issues where your mod package would unnecessarily include old assets.
7. Your mod should be present at `./build/diff/update.zip`, and can be loaded by placing it in the mods folder of a stock SNALD installation.
   * Alternatively, you could build a full distribution of your game using the instructions for [Building SNALD](Building-SNALD.md).