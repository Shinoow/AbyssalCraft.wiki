As of AbyssalCraft **1.9.12** there's now a file in the resource directory `assets/abyssalcraft` named "clientvars.json" which controls some previously hardcoded colors (biomes, crystals, dimension skies to name a few). If you add a copy of that with modified values into your resource pack, those values will be overridden when people use your resource pack (due to how the biome water color property is set, changing that color doesn't take effect until after a full restart).

## Alright, cool, how do I apply this?

Here's a breakdown of the default file with comments for each field (worth noting that comments aren't actually allowed in JSON files, so don't leave them in there):
```
{
    "version": 2, //version of the file, increments whenever I add a new field to the file.
    // If a version 2 file is overridden by a version 1 file from a resource pack,
    // all of the new fields will keep their default values
    "crystalColors": [
        "0xD9D9D9", //Iron
        "0xF3CC3E", //Gold
        "0xF6FF00", //Sulfur
        "0x3D3D36", //Carbon
        "16777215", //Oxygen
        "16777215", //Hydrogen
        "16777215", //Nitrogen
        "0x996A18", //Phosphorus
        "0xD9D9D9", //Potassium
        "0x1500FF", //Nitrate
        "0x19FC00", //Methane
        "0xFF0000", //Redstone
        "0x4a1c89", //Abyssalnite
        "0x00FFEE", //Coralium
        "0x880101", //Dreadium
        "0xFFCC00", //Blaze
        "0xD9D8D7", //Tin
        "0xE89207", //Copper
        "0xD9D9D9", //Silicon
        "0xD9D9D9", //Magnesium
        "0xD9D9D9", //Aluminium (yes, that's how I spell it)
        "16777215", //Silica
        "0xD9D8D9", //Alumina
        "16777215", //Magnesia
        "0xD7D8D9", //Zinc
        "0xD7D8D9", //Calcium
        "0xD9D9D9", //Beryllium
        "16777215"  //Beryl
    ],
    "abyssalWastelandR": 0, //Abyssal Wasteland sky R
    "abyssalWastelandG": 105, //Abyssal Wasteland sky B
    "abyssalWastelandB": 45, //Abyssal Wasteland sky G
    "dreadlandsR": 100, //Dreadlands sky R
    "dreadlandsG": 14, //Dreadlands sky G
    "dreadlandsB": 14, //Dreadlands sky B
    "omotholR": 40, //Omothol sky R
    "omotholG": 30, //Omothol sky G
    "omotholB": 40, //Omothol sky B
    "darkRealmR": 30, //Dark Realm sky R
    "darkRealmG": 20, //Dark Realm sky G
    "darkRealmB": 30, //Dark Realm sky B
    "darklandsGrassColor": "0x17375c", //Darklands grass color
    "darklandsFoliageColor": "0x17375c", //Darklands foliage color
    "darklandsWaterColor": "14745518", //Darklands water color
    "darklandsSkyColor": "0", //Darklands sky color
    "darklandsPlainsGrassColor": "0x17375c", //Darklands Plains grass color
    "darklandsPlainsFoliageColor": "0x17375c", //Darklands Plains foliage color
    "darklandsPlainsWaterColor": "14745518", //Darklands Plains water color
    "darklandsPlainsSkyColor": "0", //Darklands Plains sky color
    "darklandsForestGrassColor": "0x17375c", //Darklands Forest grass color
    "darklandsForestFoliageColor": "0x17375c", //Darklands Forest foliage color
    "darklandsForestWaterColor": "14745518", //Darklands Forest water color
    "darklandsForestSkyColor": "0", //Darklands Forest sky color
    "darklandsHighlandsGrassColor": "0x17375c", //Darklands Highlands grass color
    "darklandsHighlandsFoliageColor": "0x17375c", //Darklands Highlands foliage color
    "darklandsHighlandsWaterColor": "14745518", //Darklands Highlands water color
    "darklandsHighlandsSkyColor": "0", //Darklands Highlands sky color
    "darklandsMountainsGrassColor": "0x17375c", //Darklands Mountains grass color
    "darklandsMountainsFoliageColor": "0x17375c", //Darklands Mountains foliage color
    "darklandsMountainsWaterColor": "14745518", //Darklands Mountains water color
    "darklandsMountainsSkyColor": "0", //Darklands Mountains sky color
    "coraliumInfestedSwampGrassColor": "0x59c6b4", //Coralium Infested Swamp grass color
    "coraliumInfestedSwampFoliageColor": "0x59c6b4", //Coralium Infested Swamp foliage color
    "coraliumInfestedSwampWaterColor": "0x24FF83", //Coralium Infested Swamp water color
    "abyssalWastelandGrassColor": "0x447329", //Abyssal Wasteland grass color
    "abyssalWastelandFoliageColor": "0x447329", //Abyssal Wasteland foliage color
    "abyssalWastelandWaterColor": "0x24FF83", //Abyssal Wasteland water color
    "abyssalWastelandSkyColor": "0", //Abyssal Wasteland sky color
    "dreadlandsGrassColor": "0x910000", //Dreadlands grass color
    "dreadlandsFoliageColor": "0x910000", //Dreadlands foliage color
    "dreadlandsSkyColor": "0", //Dreadlands sky color
    "dreadlandsForestGrassColor": "0x910000", //Dreadlands Forest grass color
    "dreadlandsForestFoliageColor": "0x910000", //Dreadlands Forest foliage color
    "dreadlandsForestSkyColor": "0", //Dreadlands Forest sky color
    "dreadlandsMountainsGrassColor": "0x910000", //Dreadlands Mountains grass color
    "dreadlandsMountainsFoliageColor": "0x910000", //Dreadlands Mountains foliage color
    "dreadlandsMountainsSkyColor": "0", //Dreadlands Mountains sky color
    "purifiedDreadlandsGrassColor": "0x30217A", //Purified Dreadlands grass color
    "purifiedDreadlandsFoliageColor": "0x30217A", //Purified Dreadlands foliage color
    "purifiedDreadlandsSkyColor": "0", //Purified Dreadlands sky color
    "omotholGrassColor": "0x17375c", //Omothol grass color
    "omotholFoliageColor": "0x17375c", //Omothol foliage color
    "omotholWaterColor": "14745518", //Omothol water color
    "omotholSkyColor": "0", //Omothol sky color
    "darkRealmGrassColor": "0x17375c", //Dark Realm grass color
    "darkRealmFoliageColor": "0x17375c", //Dark Realm foliage color
    "darkRealmWaterColor": "14745518", //Dark Realm water color
    "darkRealmSkyColor": "0", //Dark Realm sky color
    "purgedGrassColor": "0xD7D8D9", //Purged grass color
    "purgedFoliageColor": "0xD7D8D9", //Purged foliage color
    "purgedWaterColor": "0xD7D8D9", //Purged water color
    "purgedSkyColor": "0xD7D8D9", //Purged sky color
    "coraliumPlaguePotionColor": "0x00FFFF", //Coralium Plague Potion color
    "dreadPlaguePotionColor": "0xAD1313", //Dread Plague Potion color
    "antimatterPotionColor": "0xFFFFFF", //Antimatter Potion color
    "asorahDeathR": 0, //Asorah death animation R
    "asorahDeathG": 255, //Asorah death animation G
    "asorahDeathB": 255, //Asorah death animation B
    "jzaharDeathR": 81, //J'zahar death animation R
    "jzaharDeathG": 189, //J'zahar death animation G
    "jzaharDeathB": 178, //J'zahar death animation B
    "implosionR": 255, //implosion visual R
    "implosionG": 255, //implosion visual G
    "implosionB": 255,  //implosion visual B
    "coraliumAntidotePotionColor": "0x00ff06", //Coralium Antidote Potion Color
    "dreadAntidotePotionColor": "0x00ff06" //Dread Antidote Potion Color
}
```

I've included an example file here that replaces crystal colors I think? It's 5 years old at the time of writing. 

[Crystal color replacement.zip](https://github.com/user-attachments/files/16192431/Crystal.color.replacement.zip)