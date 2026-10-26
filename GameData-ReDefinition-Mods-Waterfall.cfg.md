# GameData/ReDefinition/Mods/Waterfall.cfg

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg)

## config `GameData/ReDefinition/Mods/Waterfall.cfg`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L1)

Waterfall (CC BY-NC-SA 4.0): its settings as ReDefinition bundles them. Its
toolbar button is its effect editor's, an authoring tool, and stays.

The format: docs/modders/registering-a-mod.md in ReDefinition's repository.

### node `MOD_SETTINGS[waterfall]`

[line 6](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L6)

(documented at its other declaration)

### node `MOD_SETTINGS[waterfall]/SETTING[EnableLights]`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L16)

Decided as an effect is built -- WaterfallLight sets its light from it,
ModuleWaterfallFX leaves the distortion out while it is off -- so a change
shows with the next vessel or scene at the latest.

### node `MOD_SETTINGS[waterfall]/SETTING[EnableDistortion]`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L27)

Heat distortion: The air shimmers behind hot exhausts.

### node `MOD_SETTINGS[waterfall]/SETTING[AtmosphereDensityExponent]`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L40)

The rest of what its loader reads, for the reset.

### node `MOD_SETTINGS[waterfall]/SETTING[MinimumEffectIntensity]`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L47)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[MinimumLightIntensity]`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L53)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[EnableLegacyBlendModes]`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L59)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[ForceAllControllersAwake]`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L65)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[RandomControllersAwake]`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L71)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[ShowEffectEditor]`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L77)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[DebugModules]`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L83)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[DebugLoading]`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L89)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[DebugSettings]`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L95)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[DebugEffects]`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L101)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[DebugModifiers]`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L107)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[DebugParticles]`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L113)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[DebugMode]`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L119)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[DebugUIMode]`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L125)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[TransparentQueueBase]`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L137)

Its render queues, and the depth they are sorted over (ModuleWaterfallFX
divides the queue depth by it). The sorted ones are read in every LateUpdate
as the effects are sorted for the camera (SetupRenderersForCamera); the
distortion's queue as an engine's renderers are gathered (GatherRenderers),
from the next scene on.

### node `MOD_SETTINGS[waterfall]/SETTING[DistortQueue]`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L144)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[QueueDepth]`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L151)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/SETTING[SortedDepth]`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L158)

(with the comment of the run above)

### node `MOD_SETTINGS[waterfall]/PROFILE[low]`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Waterfall.cfg#L170)

What each graphics profile sets over the defaults: quality settings only. High
is the defaults; a block for it names only what High raises beyond them. Its
distortion stays on in every tier: one copy of the screen a frame, the named
GrabPass its distortion shader shares, while an engine runs.

