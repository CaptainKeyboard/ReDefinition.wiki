# GameData/ReDefinition/Mods/Scatterer.cfg

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg)

## config `GameData/ReDefinition/Mods/Scatterer.cfg`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L1)

Scatterer (GPL-3.0, Ghassen Lahmar): its main settings as ReDefinition bundles
them. How a value reaches its running object, its node and its file is its
behaviour's; the effects read these as they are built (SkyNode, OceanNode,
ProlandManager): from the next scene on. Every field its file keeps is bundled --
the ones not shown for the reset and the profiles, its TAA and SMAA among them,
which HostStack switches off at run time while the upscaler runs. A build without one of the settings with a title that are not
optional is not the shape these were read from, and Scatterer is not bundled
(required); the rest go alone.

The format: docs/modders/registering-a-mod.md in ReDefinition's repository.

### node `MOD_SETTINGS[scatterer]`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L12)

(documented at its other declaration)

### node `MOD_SETTINGS[scatterer]/KEY[guiKey1]`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L29)

Its window opens on either modifier with either key
(GUIhandler.UpdateGUIvisible), so both pairs stand here. The Keys tab
counts the crossed ones among its conflicts. The pairs are kept on
Scatterer.Instance.pluginData and saved with its own savePluginData
(behaviour). A key without a modifier goes in as its own modifier: a
modifier at None is never held.

### node `MOD_SETTINGS[scatterer]/KEY[guiKey2]`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L38)

Scatterer's window (second): A second combination for Scatterer's own window. Either row's modifier works with either row's key.

### node `MOD_SETTINGS[scatterer]/BUILD[volumetric]`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L50)

Volumetric Clouds' build has its raymarched light shafts among its main
settings; the public build has not (both decompiled).

### node `MOD_SETTINGS[scatterer]/BUILD[public]`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L55)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/DEFAULTS`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L61)

Scatterer 0.878, the public release: the settings' own defaults.

### node `MOD_SETTINGS[scatterer]/DEFAULTS(#2)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L67)

Scatterer 0.908, as Volumetric Clouds ships it.

### node `MOD_SETTINGS[scatterer]/SETTING[useOceanShaders]`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L82)

Ocean: Scatterer's ocean: waves, reflections and refraction. Off: KSP's own water.

### node `MOD_SETTINGS[scatterer]/SETTING[oceanFoam]`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L96)

Foam is an FFT of three more buffers and two foam maps with their mipmaps a
frame, all at the wave grid's size, 64 at Low (OceanWhiteCaps). It costs
little, so every tier keeps it on (0.908's code, decompiled).

### node `MOD_SETTINGS[scatterer]/SETTING[oceanTransparencyAndRefractions]`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L109)

In the public build, transparency and refraction copy the screen for each of
Scatterer's cameras (OceanRenderingHook, in its repository), and every tier
keeps them on. Volumetric Clouds' build traces them "using an SSR-like
method" (its changelog, 3.0.0), and Low switches them off there.

### node `MOD_SETTINGS[scatterer]/SETTING[oceanSkyReflections]`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L118)

Sky reflections: The sky mirrored on the water.

### node `MOD_SETTINGS[scatterer]/SETTING[oceanCaustics]`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L129)

Caustics are a pass on the sun's shadow mask below 6 km. They cost little,
so every tier keeps them on (0.908's code, decompiled).

### node `MOD_SETTINGS[scatterer]/SETTING[oceanLightRays]`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L140)

The light rays are drawn under water only. They cost little, so every tier
keeps them on (0.908's code, decompiled).

### node `MOD_SETTINGS[scatterer]/SETTING[shadowsOnOcean]`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L151)

The shadows on the ocean are passes at half resolution (OceanCommandBuffer).
They cost little, so every tier keeps them on (0.908's code, decompiled).

### node `MOD_SETTINGS[scatterer]/SETTING[oceanPixelLights]`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L163)

In Volumetric Clouds' build the lights on the ocean cost nothing, because its
deferred ocean "removes" the cost (its changelog, 3.0.0). Every tier keeps
them on there (0.908's code, decompiled).

### node `MOD_SETTINGS[scatterer]/SETTING[underwaterLightDimming]`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L172)

Darker under water: Light fades with depth.

### node `MOD_SETTINGS[scatterer]/SETTING[m_fourierGridSize]`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L181)

Wave detail: The resolution of the wave simulation. Higher is finer and slower.

### node `MOD_SETTINGS[scatterer]/SETTING[oceanMeshResolution]`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L191)

Ocean mesh resolution: How many pixels of the screen one cell of the ocean's surface mesh spans. Lower is finer and costs more.

### node `MOD_SETTINGS[scatterer]/SETTING[oceanScreenSpaceReflections]`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L205)

Its screen-space reflections on the ocean are traced along with Deferred's, at
Deferred's resolution, half by default. Profiles below High switch them off.

### node `MOD_SETTINGS[scatterer]/SETTING[fullLensFlareReplacement]`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L214)

Sun flare: Scatterer's flare around the sun, in place of KSP's.

### node `MOD_SETTINGS[scatterer]/SETTING[sunlightExtinction]`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L225)

Sunlight through the atmosphere: Sunlight dims and reddens on its way through the atmosphere, towards sunset most.

### node `MOD_SETTINGS[scatterer]/SETTING[quarterResScattering]`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L237)

Named although Scatterer does not save it: its behaviour drops it, and its
name is then in the log and in the check. Its [Persistent] mark is commented out
in 0.908; `optional`, so a build without the field leaves it out without a word.

### node `MOD_SETTINGS[scatterer]/SETTING[useDithering]`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L245)

Dithering: Breaks up colour banding in the sky and the sea.

### node `MOD_SETTINGS[scatterer]/SETTING[useLowResolutionAtmosphere]`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L254)

Atmosphere tables at low resolution: Scatterer works its atmosphere out into smaller lookup tables: quicker to build and lighter on memory. Its own label offers this for machines where the sky washes out to white.

### node `MOD_SETTINGS[scatterer]/SETTING[disableAmbientLight]`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L262)

No ambient light in scaled space: On: Scatterer takes KSP's ambient light out of the scaled view, so the unlit side of a planet stays dark. Off: KSP's own ambient light there stays as it is.

### node `MOD_SETTINGS[scatterer]/SETTING[useLegacyTerrainGodrays]`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L271)

Legacy light shafts over the terrain: Scatterer's older light shafts over the ground. Needs the long-distance terrain shadows, a shadow resolution set here rather than KSP's own, DirectX 11 and KSP's unified camera; without those it does nothing.

### node `MOD_SETTINGS[scatterer]/SETTING[integrateWithEVEClouds]`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L279)

Atmospheric light on EVE's clouds: EVE's clouds take Scatterer's atmospheric light and colour.

### node `MOD_SETTINGS[scatterer]/SETTING[useRaymarchedCloudGodrays]`

[line 289](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L289)

Light shafts through clouds: Sunbeams through gaps in EVE's volumetric clouds.

### node `MOD_SETTINGS[scatterer]/SETTING[raymarchedGodraysStepCount]`

[line 300](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L300)

Light shaft quality: Steps per light shaft. More is smoother and slower.

### node `MOD_SETTINGS[scatterer]/SETTING[useEclipses]`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L315)

An eclipse is a branch in the atmosphere shaders and one more material on the
planets seen from afar, where a body can cast one (SkyNode). It costs little,
so every tier keeps it on (0.908's code, decompiled).

### node `MOD_SETTINGS[scatterer]/SETTING[useRingShadows]`

[line 326](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L326)

The ring shadows are Kopernicus' rings only. They cost little, so every tier
keeps them on (0.908's code, decompiled).

### node `MOD_SETTINGS[scatterer]/SETTING[terrainShadows]`

[line 335](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L335)

Long-distance terrain shadows: Scatterer's shadow setup: terrain shadows far into the distance.

### node `MOD_SETTINGS[scatterer]/SETTING[unifiedCamShadowsDistance]`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L346)

Terrain shadow distance: How far the long-distance terrain shadows reach, in metres.

### node `MOD_SETTINGS[scatterer]/SETTING[unifiedCamShadowResolutionOverride]`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L358)

Terrain shadow resolution: Resolution of the long-distance shadow map. KSP's own is the game's shadow setting.

### node `MOD_SETTINGS[scatterer]/SETTING[autosavePlanetSettingsOnSceneChange]`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L372)

Every other field its file keeps, not shown -- but for the waves' pull on
vessels, a matter of play.

### node `MOD_SETTINGS[scatterer]/SETTING[overrideNearClipPlane]`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L377)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[nearClipPlane]`

[line 383](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L383)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[oceanCraftWaveInteractions]`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L388)

Waves move vessels: Scatterer's waves lift and rock floating vessels. Needs Scatterer's ocean and DirectX 11.

### node `MOD_SETTINGS[scatterer]/SETTING[oceanCraftWaveInteractionsOverrideWaterCrashTolerance]`

[line 401](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L401)

The public build's only.

### node `MOD_SETTINGS[scatterer]/SETTING[buoyancyCrashToleranceMultOverride]`

[line 407](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L407)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[oceanCraftWaveInteractionsOverrideDrag]`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L413)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[oceanCraftWaveInteractionsOverrideRecoveryVelocity]`

[line 419](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L419)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[waterMaxRecoveryVelocity]`

[line 424](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L424)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[showMenuOnStart]`

[line 429](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L429)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[d3d11ShadowFix]`

[line 434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L434)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[useRaymarchedTerrainGodrays]`

[line 440](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L440)

Volumetric Clouds' build's only.

### node `MOD_SETTINGS[scatterer]/SETTING[raymarchedGodraysScreenshotDenoisingIterations]`

[line 447](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L447)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[useSubpixelMorphologicalAntialiasing]`

[line 453](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L453)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[smaaQuality]`

[line 458](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L458)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[useTemporalAntiAliasing]`

[line 463](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L463)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[taaStationaryBlending]`

[line 468](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L468)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[taaMotionBlending]`

[line 473](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L473)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[taaJitterSpread]`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L478)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[taaSharpness]`

[line 483](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L483)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[disableTaaBelowFrameRateThreshold]`

[line 488](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L488)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[scatteringTonemapper]`

[line 493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L493)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[unifiedCamShadowNormalBiasOverride]`

[line 499](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L499)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[unifiedCamShadowBiasOverride]`

[line 504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L504)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[unifiedCamShadowCascadeSplitsOverride]`

[line 509](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L509)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[dualCamShadowsDistance]`

[line 514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L514)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[dualCamShadowNormalBiasOverride]`

[line 520](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L520)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[dualCamShadowBiasOverride]`

[line 525](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L525)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[dualCamShadowResolutionOverride]`

[line 530](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L530)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/SETTING[dualCamShadowCascadeSplitsOverride]`

[line 536](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L536)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/PROFILE[low]`

[line 551](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L551)

What each graphics profile sets over the defaults: quality settings only. High
is the defaults; a block for it names only what High raises beyond them.
A step only where it saves frame time. What Scatterer's own lower presets
switch off but costs little at Low stays on in every tier (0.908's code,
decompiled). These are foam, caustics, underwater light rays, ring shadows, eclipses,
shadows on the ocean and, in Volumetric Clouds' build, the lights on the
ocean. Each setting's comment gives its cost. Only Volumetric Clouds'
build switches off the transparency and refraction (at Low) and the
screen-space reflections on the ocean (below High).

### node `MOD_SETTINGS[scatterer]/PROFILE[low](#2)`

[line 557](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L557)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/PROFILE[medium]`

[line 565](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L565)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/PROFILE[medium](#2)`

[line 571](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L571)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/PROFILE[ultra]`

[line 579](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L579)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/PROFILE[ultra](#2)`

[line 588](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L588)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/PROFILE[max]`

[line 594](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L594)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/PROFILE[max](#2)`

[line 600](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L600)

(with the comment of the run above)

### node `MOD_SETTINGS[scatterer]/PROFILE[max](#3)`

[line 606](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg#L606)

(with the comment of the run above)

