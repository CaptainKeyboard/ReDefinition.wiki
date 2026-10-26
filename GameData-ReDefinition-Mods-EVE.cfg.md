# GameData/ReDefinition/Mods/EVE.cfg

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg)

## config `GameData/ReDefinition/Mods/EVE.cfg`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L1)

EVE Redux (MIT) in the build with raymarched volumetric clouds: its cloud
quality settings as ReDefinition bundles them. How a value reaches its node, its
statics and the light volume is its behaviour's. The clouds are rebuilt once a
frame after a change, as EveCompatibility does it, because a renderer still
rendering in the frame would set itself up again just before it is destroyed. The non-tiling
noise, which the cloud layers read as they are set up, has the whole quality node
applied anew, as EVE's window's Apply does (behaviour). The map view fade is read
as the clouds draw and needs no rebuild.

Without the raymarched build, or without the members to save with, EVE is left
alone, its button included -- as without one of its three required settings:
a quality object of another shape.

The format: docs/modders/registering-a-mod.md in ReDefinition's repository.

### node `MOD_SETTINGS[eve]`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L16)

(documented at its other declaration)

### node `MOD_SETTINGS[eve]/BUILD[volumetric]`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L30)

The build this registration is for: EVE Redux with raymarched volumetric clouds, told
by the class it has (ModRegistration.BuildNodeName).

### node `MOD_SETTINGS[eve]/SETTING[temporalUpscaling]`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L42)

From the fewest pixels rendered to every pixel, against the order of its enum:
x1 on the right.

### node `MOD_SETTINGS[eve]/SETTING[renderCloudsInReflectionProbes]`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L57)

Clouds in reflections: The volumetric clouds show in KSP's reflection probes.

### node `MOD_SETTINGS[eve]/SETTING[mapViewCloudFade]`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L69)

Fade clouds in the map view: 2D cloud layers and their shadows fade as the map view approaches a planet.

### node `MOD_SETTINGS[eve]/SETTING[nonTiling3DNoise]`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L83)

The rest of the quality object, for the reset and the profiles. Of it the window
shows the two sound volumes, a matter of play rather than of quality.

### node `MOD_SETTINGS[eve]/SETTING[screenshotModeDenoisingIterations]`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L93)

The static is spelt with a capital S, the object's field not.

### node `MOD_SETTINGS[eve]/SETTING[ambientVolume]`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L101)

Cloud ambience volume: The wind, rain and snowstorm sounds in EVE's volumetric clouds. KSP's master and ambience volume turn them down further only below half.

### node `MOD_SETTINGS[eve]/SETTING[lightningVolume]`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L118)

Thunder volume: The thunder of EVE's lightning, from the next strike on. KSP's master and ambience volume turn it down further only below half.

### node `MOD_SETTINGS[eve]/SETTING[lightVolumeSettings.horizontalResolution]`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L135)

(with the comment of the run above)

### node `MOD_SETTINGS[eve]/SETTING[lightVolumeSettings.verticalResolution]`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L145)

(with the comment of the run above)

### node `MOD_SETTINGS[eve]/SETTING[lightVolumeSettings.stepCount]`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L155)

(with the comment of the run above)

### node `MOD_SETTINGS[eve]/SETTING[lightVolumeSettings.directLightTimeSlicing]`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L165)

(with the comment of the run above)

### node `MOD_SETTINGS[eve]/SETTING[lightVolumeSettings.ambientLightTimeSlicing]`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L175)

(with the comment of the run above)

### node `MOD_SETTINGS[eve]/SETTING[lightVolumeSettings.timewarpRateMultiplier]`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L185)

(with the comment of the run above)

### node `MOD_SETTINGS[eve]/REQUIRES`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L199)

Volumetric Clouds' Readme, step 3: "Use my TUFX profile or your profile of
choice with ambient occlusion enabled". Judged as TUFX renders a
name: its loaded profile of that name, or its empty one where it has none.

### node `MOD_SETTINGS[eve]/PROFILE[low]`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L214)

What each graphics profile sets over the defaults: quality settings only. High
is the defaults; a block for it names only what High raises beyond them. The
clouds stay in the reflection probe in every tier. At KSP's refresh Low, which
Deferred's cap holds and every profile sets where that cap is off, the probe
renders at most one of its faces a frame (FlightReflectionProbe,
ReflectionProbeTimeSlicingMode.IndividualFaces).

### node `MOD_SETTINGS[eve]/PROFILE[medium]`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L219)

(with the comment of the run above)

### node `MOD_SETTINGS[eve]/PROFILE[ultra]`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L224)

(with the comment of the run above)

### node `MOD_SETTINGS[eve]/PROFILE[max]`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/EVE.cfg#L229)

(with the comment of the run above)

