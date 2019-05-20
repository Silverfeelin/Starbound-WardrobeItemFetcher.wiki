<h2>This page holds information regarding the use of the Wardrobe Item Fetcher.<br/>
For a more streamlined experience, please refer to the [[Add on Maker]] page.</h2>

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

* In the application folder, create a new batch or shell file (`myWardrobeMod.bat` or `myWardrobeMod.sh`).

**Windows**
```bash
dotnet WardrobeItemFetcher.dll -i "C:\Path\To\Assets" -o "C:\Path\To\YourMod\wardrobe\yourFile.json" --overwrite
```

**macOS / Linux**
```bash
dotnet WardrobeItemFetcher.dll -i "/Path/To/Assets" -o "/Path/To/YourMod/wardrobe/yourFile.json" --overwrite
```

* Set the asset path (`-i`) to your mod folder containing the clothing assets. Don't end the path with a slash!
  * You can also target `pak` files.
* Set the output path (`-o`) to the location you wish to save the Wardrobe item file to.
  * Remember `yourFile.json` from [Patching the Wardrobe](#patching-the-wardrobe)? Use the same file name and path here!
* *Optional:* Additional item parameters can be added with `--parameters "parameterName,otherParameter"`.
* For macOS / Linux, you might need to make the shell script executable.
  *  `chmod +x myWardrobeMod.sh`.

# Creating and Updating the file

You can simply run the script to create or update the Wardrobe file. This assumes the path to the mod assets doesn't change and that the directories leading up to the output file exist.