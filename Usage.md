# Preparing assets

If you have a packed mod, you'll need to unpack it first. Don't know how? Please refer to [the tutorial on the PlayStarbound forums](https://community.playstarbound.com/threads/how-to-successfully-pack-and-unpack-pak-files.66649/).

When running the application the directory and all subdirectories will be scanned for clothes (files with the extensions `.head`, `.chest`, `.legs` and `.back`).

# Setting up a script

* [Windows](#windows)
* [macOS](#macos--linux)
* [Linux](#macos--linux)

## Framework-dependent

If you installed the .NET Core Runtime and downloaded the framework-dependent release, you might know that you run apps with the `dotnet` terminal command.

Follow the instructions for your operating system, but replace `"WardrobeItemFetcher.exe"` (Windows) or `./WardrobeItemFetcher` (macOS/Linux) with `dotnet WardrobeItemFetcher.dll`.

## Windows 

* In the application folder, create a new batch file (`something.bat`) with the following code:
```
"WardrobeItemFetcher.exe" -i "C:\Path\To\Assets" -o "C:\Path\To\wearables.json.patch" -p --overwrite
```
* Replace `C:\Path\To\Assets` with your mod folder. This folder will be checked for clothing assets.
* Replace `C:\Path\To\wearables.json.patch` with the location to save the Wardrobe patch file to.
  * This can be any location. You can move the file into the correct location later.
  * For easier updating, it is recommended to choose `C:\Path\To\YourMod\wardrobe\wearables.json.patch`.

You can now create the patch file by running the batch script.

## macOS / Linux

* In the application folder, create a new shell script (`something.sh`) with the following code:
```
./WardrobeItemFetcher -i "/Path/To/Assets" -o "/Path/To/wearables.json.patch" -p --overwrite
```
* Replace `/Path/To/Assets` with your mod folder. This folder will be checked for clothing assets.
* Replace `/Path/To/wearables.json.patch` with the location to save the Wardrobe patch file to.
  * This can be any location. You can move the file into the correct location later.
  * For easier updating, it is recommended to choose `/Path/To/YourMod/wardrobe/wearables.json.patch`.
* Make the script executable with the following terminal command: `chmod +x something.sh`.

You can now create the patch file by running the shell script (`./something.sh` in terminal).

# Applying the Patch

The generated `wearables.json.patch` file must be placed in the correct location for the Wardrobe mod to recognize it.

* In your mod folder, create a new folder `wardrobe`.
* Place the `wearables.json.patch` file in this folder.
  * If your patch file does not match this name, please change it.

## Separate mod

If you're not the developer of the mod, there might not be a need to worry! You could create a new mod that adds the clothes.

> Please make sure that the developer is okay with this before distributing your mod. Some details of the clothes will be redistributed in your mod, which may not be something the mod developer wants.  
> Specifically, the patch holds details such as the item name, asset path and color options for each clothing piece found. Nothing too important, but it's still best to make sure.

* Create a new mod folder.
* Create a text file `_metadata` with the following code:
```
{
  "author" : "YourName",
  "name" : "Wardrobe-SomeMod",
  "friendlyName" : "Wardrobe - Some Mod",
  "description" : "Wardrobe Patch for Some Mod.",
  "includes" : ["Wardrobe"],
  "version" : "1.0.0"
}
```
* Change the `author`, `name`, `friendlyName` and `description` as desired.

You now have a working mod without any assets. Follow the instructions under [Applying the Patch](#applying-the-patch) to add the patch to your mod.