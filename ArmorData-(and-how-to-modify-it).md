As of **AbyssalCraft 2.0.0-ALPHA-8**, Skeleton Goliaths now wear armor.

This itself isn't the important bit here, but the underlying system enabling it is. **AbyssalCraft 2.0.0-ALPHA-9** introduced a way to _dynamically_ add and/or replace armor textures and/or colors for the Ghoul model (Depths Ghoul, Anti-Ghoul and Omothol Ghouls) and the Skeleton Goliath model by including a file in the resource directory ``assets/<modid>`` named "ac_armordata.json". This is mod-agnostic, so you can use "assets/minecraft". Mod developers should just use the resource directory for their own mod.

The dynamic part of it is that you can do this in a Resource Pack, or if you're a mod developer, by simply including a JSON file in ``assets/<modid>``, with relevant data for colors and/or textures for your armor 'materials'.

## Alright, cool, how do I apply this?

Every armor Item (helmet, chestplate, leggings, boots), has a material associated with it (which is what determines stats in-game). The ArmorData system uses said material to map a piece of armor to a specific texture and/or color, so that when a mob with a custom model wears a piece of armor from a specific set, gets the correct texture (or just color if there isn't a custom texture for that model).

The logic for modifying that uses the material name to find said material and do the thing. The following is a list of material names from Vanilla and AbyssalCraft:
* LEATHER
* CHAIN
* IRON
* GOLD
* DIAMOND
* Abyssalnite
* Dread
* Coralium
* CoraliumP
* Depths
* Dreadium
* DreadiumS
* Ethaxium

The following is the JSON file structure (with comments, but don't use comments in the actual JSON file):
```
{
    "colors": [
        {
            "material": "", // material name, case-insensitive
            "color": "" // color, use something like https://colorpicker.me/ to pick a color, then use the syntax '0xFFFFFF',
                        // where 'FFFFFF' is the color you get from whatever color-picker you use
        }
    ],
    "ghoulTextures":[ // ghoul textures go here
        {
            "material": "", // material name, case-insensitive
            "texture_1": "", // first armor texture goes here, with the path being "modid:folder/path/to/texturename.png"
            "texture_2": "", // second armor texture goes here, with the path being "modid:folder/path/to/othertexturename.png"
            "overlay": true, // sets if the texture has an overlay, omit or set to false if it doesn't.
                             // texture path will be expected to be "modid:folder/path/to/texturename_overlay.png"
            "colored": true // determines if the texture can be colored (with colors defined above, or otherwise)
        }
    ],
    "skeletonGoliathTextures":[ // skeleton goliath textures go here
        {
            "material": "", // material name, case-insensitive
            "texture_1": "", // first armor texture goes here, with the path being "modid:folder/path/to/texturename.png"
            "texture_2": "", // second armor texture goes here, with the path being "modid:folder/path/to/othertexturename.png"
            "overlay": true, // sets if the texture has an overlay, omit or set to false if it doesn't.
                             // texture path will be expected to be "modid:folder/path/to/texturename_overlay.png"
            "colored": true // determines if the texture can be colored (with colors defined above, or otherwise)
        }
    ]
}
```

I've included an example Resource Pack (that I used for testing the feature). It doesn't use the _overlay_ or _colored_ functions.

[ArmorData test.zip](https://github.com/user-attachments/files/16192110/ArmorData.test.zip)

All sections are optional, so if you only want to add some colors, you only need to include the **colors** section in your JSON file. But if you add textures for a materials, you need to include two textures (and overlay textures if you're using overlays).

The way things load, anything added through JSON files will replace anything added programmatically (so basically everything I've added).