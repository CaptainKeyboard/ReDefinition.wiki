# GameData/ReDefinition/Mods/Firefly.cfg

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Firefly.cfg)

## config `GameData/ReDefinition/Mods/Firefly.cfg`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Firefly.cfg#L1)

Firefly (GPL-3.0, MirageDev): its settings as ReDefinition bundles them.

Its settings are ModSettings.I, a dictionary of ConfigFields filled from the
ATMOFX\_SETTINGS node after ModuleManager's pass. Its window's "Save overrides to
file" writes them to GameData/Firefly/ModSettings.cfg
(SettingsManager.SaveModSettings), and a value set here is saved the same way.
Read through its indexer, as its own code reads them (AtmoFxModule): the
strength and the trail length every frame, the bow shock with the effect's
material properties, the particles when a vessel's effects are built. What a
path cannot say -- its window's text, its keys -- is its behaviour's.

The hdr\_override setting, which forces the cameras' HDR as its camera manager
starts, is bundled for the reset only and not shown. The upscaler picks its
shader set by the camera's HDR when it attaches.

The format: docs/modders/registering-a-mod.md in ReDefinition's repository.

### node `MOD_SETTINGS[firefly]`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Firefly.cfg#L18)

(documented at its other declaration)

### node `MOD_SETTINGS[firefly]/SETTING[strength_base]`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Firefly.cfg#L30)

Re-entry glow strength: How bright the plasma of re-entry glows.

### node `MOD_SETTINGS[firefly]/SETTING[length_mult]`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Firefly.cfg#L43)

Re-entry trail length: How far the plasma trail streams behind the craft.

### node `MOD_SETTINGS[firefly]/SETTING[bowshock]`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Firefly.cfg#L57)

Firefly's "disable\_" switches show the other way round: on is on.

### node `MOD_SETTINGS[firefly]/SETTING[particles]`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Firefly.cfg#L68)

Re-entry particles: Sparks and embers. Takes effect when a vessel's effects are built.

### node `MOD_SETTINGS[firefly]/SETTING[hdr_override]`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Firefly.cfg#L80)

(with the comment of the run above)

### node `MOD_SETTINGS[firefly]/PROFILE[low]`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Firefly.cfg#L89)

What each graphics profile sets over the defaults: quality settings only. High
is the defaults; a block for it names only what High raises beyond them.

