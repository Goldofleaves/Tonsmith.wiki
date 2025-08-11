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
This function is used to register a soundpack in your mod. It takes 4 parameters:
- `name` - String. The name of the soundpack.
- `desc` - Table. The description of the soundpack.
- `thumb` - String. A thumbnail to be displayed in-game. It should point towards an image with resolution 71 x 95 inside /assets/1x, which sould be the same as 2x. It should exclude the file extension.
- `sound_table` - Table. An array of all sound names that are in the soundpack. It should exclude the file extension. **Only .ogg files are supported.**