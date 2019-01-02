> If you're using this tool for assets that are not yours (and plan to distribute it as a mod), please make sure that the developer is okay with this. Some details of the clothes will be redistributed in your mod, which may not be something the mod developer wants.  
> Specifically, the patch holds details such as the item name, asset path and color options for each clothing piece found. Nothing too important, but it's still best to make sure.

## Quick Navigation

* [Patching the Wardrobe](#patching-the-wardrobe)
* [Mod dependency](#mod-dependency)
* [Setting up the script](#setting-up-the-script)
* [Creating and Updating the file](#creating-and-updating-the-file)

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

# Mod dependency

##### *One-time procedure*

To ensure this patch is properly applied, the Wardrobe will need to be loaded prior to your mod.

* Open your `_metadata` or `.metadata` file.
* Add `Wardrobe` to the `includes` array.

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


# Setting up the script

###### *One-time procedure*


### Windows

* In the application folder, create a new batch file (`myWardrobeMod.bat`) with the following code:

```bash
dotnet WardrobeItemFetcher.dll -i "C:\Path\To\Assets" -o "C:\Path\To\YourMod\wardrobe\yourFile.json" --overwrite
```

* Replace `C:\Path\To\Assets` with your mod folder.
  * You can also target `pak` files, such as `C:\Path\To\Assets.pak`.
* Replace `C:\Path\To\YourMod\wardrobe\yourFile.json` with the location to save the Wardrobe item file to.
  * Remember `yourFile.json` from [Patching the Wardrobe](#patching-the-wardrobe)? Use the same file name here!

### macOS / Linux

* In the application folder, create a new shell script (`myWardrobeMod.sh`) with the following code:

```bash
dotnet WardrobeItemFetcher.dll -i "/Path/To/Assets" -o "/Path/To/YourMod/wardrobe/yourFile.json" --overwrite
```

* Replace `/Path/To/Assets` with your mod folder. 
  * You can also target `pak` files, such as `C:\Path\To\Assets.pak`.
* Replace `/Path/To/YourMod/wardrobe/yourFile.json` with the location to save the Wardrobe file to.
  * Remember `yourFile.json` from [Patching the Wardrobe](#patching-the-wardrobe)? Use the same file name here!
* Make the script executable with the following terminal command: `chmod +x myWardrobeMod.sh`.

# Creating and Updating the file

You can simply run the script to create or update the Wardrobe file. This assumes the path to the mod assets doesn't change and that the directories leading up to the output file exist.