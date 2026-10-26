# GameData/ReDefinition/Mods/PersistentRotation.cfg

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/PersistentRotation.cfg)

## config `GameData/ReDefinition/Mods/PersistentRotation.cfg`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/PersistentRotation.cfg#L1)

Persistent Rotation Upgraded (GPL-3.0, Markus Appel, linuxgurugamer): its settings as
ReDefinition bundles them. Its source read at tag 1.9.2.1.

Its interface lives in flight only. Interface, a flight add-on with a static
instance, keeps whether its window shows (disabled, which its toolbar button
toggles). It saves that with its window's places to PluginData/Config.cfg
(SaveGUI, also as the flight scene ends). Data, likewise a flight add-on, keeps
the default reference body per save with the vessels' data (Data.Save, at every
game save). Its toolbar button, which only toggles the window, is hidden
(ToolbarHides): the window's row stands here instead. Its default is the row's
value, inverted into disabled: shown, as disabled starts false.

Left out: the visibility mode, which its Awake ignores -- it makes its toolbar
button in every mode -- and the windows' places, which are its own.

The format: docs/modders/registering-a-mod.md in ReDefinition's repository.

### node `MOD_SETTINGS[persistentrotation]`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/PersistentRotation.cfg#L18)

(documented at its other declaration)

### node `MOD_SETTINGS[persistentrotation]/SETTING[window]`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/PersistentRotation.cfg#L27)

Persistent Rotation window: Shows Persistent Rotation's window in flight, where each vessel's rotation and momentum are kept through time warp.

### node `MOD_SETTINGS[persistentrotation]/SETTING[defaultReference]`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/PersistentRotation.cfg#L41)

Default reference body: What a vessel keeps its rotation against when Persistent Rotation first meets it: None keeps it fixed in space, Dynamic against the body it orbits. Its window picks another for each vessel.

### node `MOD_SETTINGS[persistentrotation]/SETTING[visibilityMode]`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/PersistentRotation.cfg#L56)

(with the comment of the run above)

