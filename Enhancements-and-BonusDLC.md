# Resized Minimap

For smaller minimap add this to your cheats file:

```
_C0 MinimapHack v1.1 (75%)
_L 0x10042ED4 0x00003F40
_L 0x10042ED8 0x00003F40
_L 0x10042EE0 0x00000165
_L 0x10042EE4 0x00000022
_L 0x10042F04 0x00000165
_L 0x10042F0C 0x00000022
_L 0x10044300 0x0000425C
_L 0x10044314 0x000001A4
_L 0x10044318 0x0000005E
_C0 MinimapHack v1.1 (50%)
_L 0x10042ED4 0x00003F00
_L 0x10042ED8 0x00003F00
_L 0x10042EE0 0x00000188
_L 0x10042EE4 0x00000022
_L 0x10042F04 0x00000188
_L 0x10042F0C 0x00000022
_L 0x10044300 0x0000420C
_L 0x10044314 0x000001B2
_L 0x10044318 0x0000004A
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
_L 0xD118FCF8 0x00000054
_L 0x20A4C0F0 0x07FFFBFF
```
Please follow the directions to avoid issues.

# HUD Off Above 40 HP

This makes it so that when above 40 HP the HUD will not be displayed, below 40 HP HUD will be shown.
```
_C0 HUD Off Above 40 HP
_L 0xE0046167 0x0125A5A0
_L 0xE1010029 0x308AF464
_L 0x01200EBC 0x00000001
_L 0xE1010028 0x208AF464
_L 0x01200EBC 0x00000000
```