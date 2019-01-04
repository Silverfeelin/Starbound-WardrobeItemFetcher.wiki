## Welcome to the Wardrobe Item Fetcher wiki!

### What?

The Wardrobe Item Fetcher is a tool used to scan all clothing items in an asset folder, and create a JSON file that the [Wardrobe mod](https://github.com/Silverfeelin/Starbound-Wardrobe) can read.

The tool is used for the item file in the Wardrobe mod, but it can be used just as easily for clothing from mods.

### Why?

There's no way to dynamically fetch all items in Starbound (as of right now v1.3.4). Because of this, the Wardrobe depends on a list of all items to show to the user. This list of items also contains some additional parameters, which saves the Wardrobe from wasting a bunch of time calling `root.itemConfig` (a rather slow function).

This tool was developed to make it easy to create these files, either for the game assets or for mod assets.  
After setting up the tool, a double click is all that's necessary to update the wardrobe file.

---

In the below image we see how the item fetcher scans a mod folder to create an item file the Wardrobe can use. A patch adds this item file to the Wardrobe.

![](https://i.imgur.com/kER0r5z.png)