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

# BSFX.Pack
This function is used to register a soundpack in your mod. It takes 1 argument as a table (args).
- `name` - String. The name of the soundpack.
- `description` - Table/String array. The description of the soundpack.
- `authors` - Table/String array. A list of all authors of the soundpack.
- `thumbnail` - String. A thumbnail to be displayed in-game. It should point towards a 71x95 image inside /assets/1x, which sould be the same as 2x. It should exclude the file extension.
- `sound_table` - Table/String array. An array of all sound names that are in the soundpack. It should exclude the file extension.
 - `f_extension?` - String. The extension of all sound files in `sound_table`. If not present, `.ogg` is used.