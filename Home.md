Welcome to the BetterSFX wiki!

This wiki will gide you through the process of creating a soundpack compatible with **BetterSFX**.

# Mod structure

To create a soundpack, one must create the following mod structure.
```
root
├ Main.lua
├ manifest.json
└ assets
  ├ 1x
  │ ├ modicon.png?
  │ └ thumbnail.png
  ├ 2x
  │ ├ modicon.png?
  │ └ thumbnail.png
  └ sounds
    ├ ambientFire1.ogg?
    ├ ambientFire2.ogg?
    ... etc
```

> [!IMPORTANT]
> Note that you can make multiple packs within one mod by calling the utility functions multiple times..

# Utility Functions

> [!IMPORTANT]
> Keep in mind that in both Pack_Vanilla and Pack_Modded, all entries in sound_table (except for modded's second index, in which that is the key to the replaced sound except without the mod prefix) should have the same name as the file in assets/sounds, excluding the file extention.

## BSFX.Pack_Vanilla
This function is used to register a soundpack for vanilla sound replacements in your mod. It takes 1 argument as a table (args).
- `name` - String. The name of the soundpack.
- `description` - Table/String array. The description of the soundpack.
- `authors` - Table/String array. A list of all authors of the soundpack.
- `thumbnail` - String. A thumbnail to be displayed in-game. It should point towards a 71x95 image inside /assets/1x, which sould be the same as 2x. It should exclude the file extension.
- `sound_table` - Table/String array. An array of all sound names that are in the soundpack. It should exclude the file extension. Structure: 
```
sound_table = {
    "1st sound",
    "2nd sound",
    -- and so forth.
}
```
 - `f_extension?` - String. The extension of all sound files in `sound_table`. If not present, `.ogg` is used.

## BSFX.Pack_Modded
This function is used to register a soundpack for modded replacements in your mod. It takes 1 argument as a table (args).
- `name` - String. The name of the soundpack.
- `description` - Table/String array. The description of the soundpack.
- `authors` - Table/String array. A list of all authors of the soundpack.
- `thumbnail` - String. A thumbnail to be displayed in-game. It should point towards a 71x95 image inside /assets/1x, which sould be the same as 2x. It should exclude the file extension.
- `modprefix` - The mod prefix the sound pack replaces. Includes the "_" (Underscore).
- `mod` - The mod whos sound you replace.

> [!Tip]
> This is purely cosmetic.

- `sound_table` - Table/String array. An table of all sound names that are in the soundpack. It should exclude the file extension.
Structure: 
```
sound_table = {
    {"1st sound", "1st modded sound's key without the mod prefix"},
    {"2nd sound", "2nd modded sound's key without the mod prefix"},
    -- and so forth.
}
```
 - `f_extension?` - String. The extension of all sound files in `sound_table`. If not present, `.ogg` is used.
