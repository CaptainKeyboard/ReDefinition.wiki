# GameData/ReDefinition/Mods/TUFX.cfg

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/TUFX.cfg)

## config `GameData/ReDefinition/Mods/TUFX.cfg`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/TUFX.cfg#L1)

TUFX (GPL-3.0 except where noted): its scene profiles as ReDefinition bundles
them. Where a choice is kept and applied is its behaviour's. The main menu's
choice is in its configuration, every other scene's in the loaded save, and a
choice for the game is set into every save as it loads. Following a choice made
in its own window is its behaviour's too. The profiles' contents, which its window edits, are
authoring, not a player's setting, and stay its own. Its button is made through
ToolbarControl, as "TUFX". Without one of its seven scenes it is not bundled
(required).

The format: docs/modders/registering-a-mod.md in ReDefinition's repository.

### node `MOD_SETTINGS[tufx]`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/TUFX.cfg#L12)

(documented at its other declaration)

### node `MOD_SETTINGS[tufx]/DEFAULTS`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/TUFX.cfg#L27)

With Volumetric Clouds: its author's profile, with ambient occlusion and no
antialiasing, in every scene (its Readme: "Use my TUFX profile ... select the
profile ingame from TUFX menu").

### node `MOD_SETTINGS[tufx]/ALL_PROFILES`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/TUFX.cfg#L40)

And every graphics profile sets it there: Volumetric Clouds is made with its
ambient occlusion.

### node `MOD_SETTINGS[tufx]/SETTING[profileFlight]`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/TUFX.cfg#L52)

Profile in flight: TUFX's post-processing profile. In the scene it is for it changes at once, elsewhere when that scene is shown.

### node `MOD_SETTINGS[tufx]/SETTING[profileMap]`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/TUFX.cfg#L62)

Profile in the map view: TUFX's post-processing profile. In the scene it is for it changes at once, elsewhere when that scene is shown.

### node `MOD_SETTINGS[tufx]/SETTING[profileInternal]`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/TUFX.cfg#L72)

Profile in IVA: TUFX's post-processing profile. In the scene it is for it changes at once, elsewhere when that scene is shown.

### node `MOD_SETTINGS[tufx]/SETTING[profileEditor]`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/TUFX.cfg#L82)

Profile in the editors: TUFX's post-processing profile. In the scene it is for it changes at once, elsewhere when that scene is shown.

### node `MOD_SETTINGS[tufx]/SETTING[profileSpaceCenter]`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/TUFX.cfg#L92)

Profile in the space centre: TUFX's post-processing profile. In the scene it is for it changes at once, elsewhere when that scene is shown.

### node `MOD_SETTINGS[tufx]/SETTING[profileTrackingStation]`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/TUFX.cfg#L102)

Profile in the tracking station: TUFX's post-processing profile. In the scene it is for it changes at once, elsewhere when that scene is shown.

### node `MOD_SETTINGS[tufx]/SETTING[profileMainMenu]`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/TUFX.cfg#L113)

Kept in its configuration, for the game as a whole.

### node `MOD_SETTINGS[tufx]/SETTING[ShowToolbarButton]`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/TUFX.cfg#L127)

Whether TUFX shows its button: its Start asks it as the game starts, before
ModuleManagerPostLoad has read its configuration into it (TexturesUnlimitedFXLoader,
1.1.1, decompiled), so it always holds its initialiser then.

