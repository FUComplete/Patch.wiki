# Resized Minimap

For smaller minimap add this to your cheats file:

```
_C0 MinimapHack v1.0 (75%)
_L 0x10042ED4 0x00003F40
_L 0x10042ED8 0x00003F40
_L 0x10042EE0 0x00000165
_L 0x10042EE4 0x00000022
_L 0x10042F04 0x00000165
_L 0x10042F0C 0x00000022
_C0 MinimapHack v1.0 (50%)
_L 0x10042ED4 0x00003F00
_L 0x10042ED8 0x00003F00
_L 0x10042EE0 0x00000188
_L 0x10042EE4 0x00000022
_L 0x10042F04 0x00000188
_L 0x10042F0C 0x00000022
```
First one reduces the minimaps size to 75%, second one 50%. 

**Note: Must be on at boot... if activated while running the game it may cause map rendering issues. Also the base icon does not adhere to the scale modifier.**

# Bonus DLC 

To add bonus DLC to your game:
```
_C0 Enable Bonus DLC ( disable afterward )
// Enable cheat, go to Main Menu and select Options. Change
// any option and save. Disable cheat and revert any changes
// you made in Options menu.
// Note:
// This hooks a save prompt to delay writing the value...
// bypassing a sanity check to prevent save corruption.
// Turn off the cheat before loading your character.
_L D118FCF8 00000054
_L 20A4C0F0 07FFFBFF
```
Please follow the directions to avoid issues.
