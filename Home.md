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
# Utility Functions

## BSFX.Pack_Vanilla
> [!NOTE]
> One can make multiple packs within one mod by calling this function multiple times.

This function is used to register a soundpack. It takes 1 argument as a table (args).
- `name?` - String. The name of the soundpack.
- `description?` - Table/String array. The description of the soundpack.
- `authors?` - Table/String array. A list of all authors of the soundpack.
- `thumbnail?` - String. A thumbnail to be displayed in-game. It should point towards a 71x95 image inside /assets/1x, which sould be the same as 2x. It should exclude the file extension.
- `sound_table?` - Table. An array of all sound names that are in the soundpack. It should exclude the file extension.
  - `key` - The sound key one is replacing
  - `file?` - The file used for the sound. If absent, `key` is used

Further information in [SMODS.Sound](https://github.com/Steamodded/smods/wiki/SMODS.Sound)
```lua
sound_table = {
    { key = "sound_key", file = "sound_file", pitch = 0.7, volume = 0.6, sync = false },
}
```
 - `f_extension?` - String. The extension of all sound files in `sound_table`. If not present, `.ogg` is used.