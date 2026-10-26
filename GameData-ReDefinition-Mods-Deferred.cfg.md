# GameData/ReDefinition/Mods/Deferred.cfg

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg)

## config `GameData/ReDefinition/Mods/Deferred.cfg`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg#L1)

Deferred (GPL-3.0, Ghassen Lahmar): its settings as ReDefinition bundles them.

Its settings are the instance its main-menu add-on loads in Start from the
Deferred node (Deferred.settings). Nothing ever writes them to disk: what is
set here is set again at every start, and what the reset sets holds for the run.
At every scene load it sets up the screen-space reflections from them
(OnSceneLoaded, HandleCameras) and hands the ambient values to its shaders as
globals, which show at once when set. It has no toolbar button. Without either of
its two reflection switches, it is not bundled (required).

The format: docs/modders/registering-a-mod.md in ReDefinition's repository.

### node `MOD_SETTINGS[deferred]`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg#L13)

(documented at its other declaration)

### node `MOD_SETTINGS[deferred]/SETTING[useScreenSpaceReflections]`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg#L20)

Screen-space reflections: Shiny surfaces reflect what is on screen.

### node `MOD_SETTINGS[deferred]/SETTING[useHalfResolutionScreenSpaceReflections]`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg#L34)

Deferred has no window and no file of its own: set from here at every
start, by the profiles and the reset -- no row shows it.

### node `MOD_SETTINGS[deferred]/SETTING[ambientBrightness]`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg#L48)

For the reset, not shown: its ambient light and dithered transparency, the
look a visual pack decides; its SMAA in the editors, which HostStack switches
off at run time while the upscaler runs; the keys of its debug window.

### node `MOD_SETTINGS[deferred]/SETTING[ambientTint]`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg#L57)

(with the comment of the run above)

### node `MOD_SETTINGS[deferred]/SETTING[useDitheredTransparency]`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg#L66)

(with the comment of the run above)

### node `MOD_SETTINGS[deferred]/SETTING[useSmaaInEditors]`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg#L73)

(with the comment of the run above)

### node `MOD_SETTINGS[deferred]/KEY[guiKey]`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg#L83)

Its window opens on both modifiers and the key together
(Deferred.OnGUI: GetKey(guiModifierKey1) && GetKey(guiModifierKey2) &&
GetKey(guiKey)), so one modifier goes into both members, and with none the
key itself (modifiers = all).

### node `MOD_SETTINGS[deferred]/SETTING[capReflectionProbeRefreshRate]`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg#L102)

With a cap on, Deferred writes KSP's own GameSettings at every scene load
(HandleStockProbe) and KSP saves those. Switching the cap off again does
not raise what it lowered. KSP's reflection settings here follow the caps
its config file holds (KspBehaviour). A cap set for one run would leave that
lowering for good.

### node `MOD_SETTINGS[deferred]/SETTING[capReflectionProbeResolution]`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg#L107)

(with the comment of the run above)

### node `MOD_SETTINGS[deferred]/PROFILE[low]`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg#L115)

What each graphics profile sets over the defaults: quality settings only. High
is the defaults; a block for it names only what High raises beyond them.

### node `MOD_SETTINGS[deferred]/PROFILE[ultra]`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg#L120)

(with the comment of the run above)

### node `MOD_SETTINGS[deferred]/PROFILE[max]`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Deferred.cfg#L125)

(with the comment of the run above)

