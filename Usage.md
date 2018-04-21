# Usage

This page will explain how to use the Wardrobe Item Fetcher to create a file containing items for the Wardrobe to use.

After following the instructions on this page you'll have a click-and-run script set up that will update your file, making it easy and quick to update the file for the Wardrobe mod whenever items are added or changed in your mod.

#### Disclaimer

If you're using this tool for assets that are not yours (and plan to distribute the output as a mod), please make sure that the developer is okay with this. Some details of the clothes will be redistributed in your mod, which may not be something the mod developer wants.  

Specifically, the patch holds details such as the item name, asset path and color options for each clothing piece found. Nothing too important, but it's still best to make sure.



## Quick Navigation

* [Patching the Wardrobe](#patching-the-wardrobe)
* [Preparing assets](#preparing-assets)
* [Setting up a script](#setting-up-a-script)

# Patching the Wardrobe

###### *One-time procedure*

This step is unrelated to the Wardrobe Item Fetcher, but is necessary to make the Wardrobe recognize your item file.

* Create a file `wardrobe.config.patch` in `yourMod/wardrobe/` with the following code:

```json
[
  {
    "op": "add",
    "path": "/mod/-",
    "value": "yourFile.json"
  }
]
```

* Replace `yourFile.json` with a file name relevant to your mod. For example, `avali.json` would be a good name for the Avali (Triage) mod.
  * Remember this file name as you'll need it later!

You've now set up the Wardrobe patch, but things might still go wrong!  
To ensure this patch is properly applied, the Wardrobe will need to be loaded prior to your mod.

* Open your `_metadata` or `.metadata` file.
* Add `Wardrobe` to the `includes` array.
  * If your metadata file does not contain an includes array, make one.

```json
{
  "author" : "YourName",
  "name" : "Wardrobe-SomeMod",
  "friendlyName" : "Wardrobe - Some Mod",
  "description" : "Wardrobe Patch for Some Mod.",
  "includes" : ["Wardrobe"],
  "version" : "1.0.0"
}
```

# Preparing assets

If you have a packed mod, you'll need to unpack it first.  
Don't know how? Please refer to the [tutorial on the PlayStarbound forums](https://community.playstarbound.com/threads/how-to-successfully-pack-and-unpack-pak-files.66649/).

# Setting up a script

###### *One-time procedure*

Setting up a script is different for every release type.  
If you don't know what this means, you probably haven't read the [[Installation]] page yet.

Follow the steps for your type of the Wardrobe Item Fetcher.

* [Framework-dependent](#framework-dependent)
* [Self-contained](#self-contained)
  * [Windows](#windows)
  * [macOS](#macos--linux)
  * [Linux](#macos--linux)

## Framework-dependent

If you installed the .NET Core Runtime and downloaded the framework-dependent release, you might know that you run apps with the `dotnet` terminal command.

Follow the instructions for your operating system, but replace `"WardrobeItemFetcher.exe"` (Windows) or `./WardrobeItemFetcher` (macOS/Linux) with `dotnet WardrobeItemFetcher.dll`.

## Self-contained

### Windows

* In the application folder, create a new batch file (`something.bat`) with the following code:

```bash
"WardrobeItemFetcher.exe" -i "C:\Path\To\Assets" -o "C:\Path\To\YourMod\wardrobe\yourFile.json" --overwrite
```

* Replace `C:\Path\To\Assets` with your mod folder. This folder will be checked for clothing assets.
* Replace `C:\Path\To\YourMod\wardrobe\yourFile.json` with the location to save the Wardrobe file to.
  * Remember `yourFile.json` from [Patching the Wardrobe](#patching-the-wardrobe)? Use the same file name here!

You can now create the wardrobe file by running the batch script.

When changes are made to the target directory, simply run the script again to update your wardrobe file.

### macOS / Linux

* In the application folder, create a new shell script (`something.sh`) with the following code:

```bash
./WardrobeItemFetcher -i "/Path/To/Assets" -o "/Path/To/YourMod/wardrobe/yourFile.json" --overwrite
```

* Replace `/Path/To/Assets` with your mod folder. This folder will be checked for clothing assets.
* Replace `/Path/To/YourMod/wardrobe/yourFile.json` with the location to save the Wardrobe file to.
  * Remember `yourFile.json` from [Patching the Wardrobe](#patching-the-wardrobe)? Use the same file name here!
* Make the script executable with the following terminal command: `chmod +x something.sh`.

You can now create the wardrobe file by running the shell script (`./something.sh` in terminal).

When changes are made to the target directory, simply run the script again to update your wardrobe file.
