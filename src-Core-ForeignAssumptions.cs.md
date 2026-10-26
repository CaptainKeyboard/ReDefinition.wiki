# src/Core/ForeignAssumptions.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs)

## class `ReDefinition.Core.ForeignAssumptions`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L21)

Everything ReDefinition takes for granted about other mods' code, in one
place: each with what it names, the code it was checked against, and what
happens where that changed (ForeignAssumption). Every one that falls back
where the code changed (WhenChanged.Fallback) is asked (Holds) by the class
that relies on it before it does, and so are some kept on a change. The
others are kept on a change and name only what their class looks up by
reflection itself. They are not asked: that class stands aside where something
named is missing (a hook whose method is gone is not installed, a feature
whose field is gone stays off), so Broken would change nothing there. For
them the entry is what the report says. ForeignAssumptionReport says what
came of each in KSP.log and in the diagnostics window, and tools/checks/check\_foreign\_code.ps1
checks the whole catalogue against the installed mods outside the game.

The fingerprints are those of the builds named beside each; a new build of a
mod whose code changed shows here as Changed until its new code has been read
and the fingerprint added.

### constant `ReDefinition.Core.ForeignAssumptions.Camera`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L24)

Full names of the Unity and system types the entries below pass as parameter and field types.

### constant `ReDefinition.Core.ForeignAssumptions.Material`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L25)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.Mesh`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L26)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.ColorType`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L27)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.RenderTexture`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L28)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.ComputeBuffer`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L29)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.CommandBuffer`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L30)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.CameraEvent`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L31)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.Shader`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L32)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.Bool`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.Int`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L34)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.Double`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L35)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.Float`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.StringType`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L37)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.EveClouds`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L40)

Full names of the mods' types several entries name.

### constant `ReDefinition.Core.ForeignAssumptions.EveToScreen`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L41)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.EveProperties`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L42)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.Godrays`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L43)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.ScattererTaa`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumptions.EveCloudJitter`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L52)

EVE 3.2.2 (volumetric build, Atmosphere.dll): while it prepares a camera's
clouds in OnPreRender it takes the projection without jitter from
VRUtils.GetNonJitteredProjectionMatrixForCamera for its rays' reprojection
and keeps it for the next frame (EveCloudMotion). A postfix hands it the
jittered one only inside OnPreRender: where OnPreRender does something else
with it, the clouds could be misplaced.

### field `ReDefinition.Core.ForeignAssumptions.EveCloudMotion`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L67)

EVE binds the reconstruction's outputs: colour, motion vectors, distance.
Scatterer's reconstruction writes the motion vectors as the change in
viewport position, below -1 where there is none (Scatterer-EVE/
ReconstructRaymarchedClouds, disassembled from Scatterer 0.908's
scatterershaders-directx). CloudMotionVectors reads them. A changed
binding or shader could hand it something else under the same name.

### field `ReDefinition.Core.ForeignAssumptions.ScattererCloudReconstruction`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L79)

The other half of it: Scatterer's reconstruction shader, which only its
version can tell.

### field `ReDefinition.Core.ForeignAssumptions.EveCloudComposite`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L88)

EVE's cloud composite: its fade and the cloud shell's radii, which EVE
sets on the material only, so a renamed one would read as 0 unseen.

### field `ReDefinition.Core.ForeignAssumptions.EveShadows`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L99)

EVE's screen-space cloud shadows and its renderers, sized anew for the
upscaler's cameras (EveCompatibility).

### field `ReDefinition.Core.ForeignAssumptions.ScattererGodrays`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L114)

Scatterer's raymarched godrays, sized by its own fractions for the
upscaler's cameras (ScattererCompatibility): Init sets the fractions, which
are read back, and every size written here is checked by name.

### field `ReDefinition.Core.ForeignAssumptions.ScattererGodrayHistory`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L132)

Their history read with point filtering: a postfix on OnPreCull sets one texture
of godraysRT's pair to Point and the other to Bilinear, chosen by useFlipBuffer as
OnPreCull leaves it (ScattererCompatibility.AfterPreCull; RaymarchedGodraysRenderer
.OnPreCull, Scatterer 0.908, decompiled). Where OnPreCull uses them otherwise, the
filter could land on the wrong one, unseen.

### field `ReDefinition.Core.ForeignAssumptions.ScattererTemporalAa`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L144)

Scatterer's TAA, turned off while the upscaler runs, with the motion vector
shader it installs and the globals it feeds that shader (HostStack).

### field `ReDefinition.Core.ForeignAssumptions.ScattererSmaa`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L163)

Scatterer's SMAA, turned off the same way: its command buffer taken off the
camera at its own event, and its "initialized" reset so that it attaches the
buffer again when switched back on (HostStack; SubpixelMorphologicalAntialiasing,
Scatterer 0.908, decompiled).

### field `ReDefinition.Core.ForeignAssumptions.DeferredSmaa`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L174)

Deferred's SMAA, which it adds to the editors' Main Camera, turned off as
Scatterer's: the same fields (SubpixelMorphologicalAntialiasing, Deferred 1.3.5,
decompiled).

### field `ReDefinition.Core.ForeignAssumptions.ScattererOceanMask`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L184)

Scatterer's ocean in the upscaler's masks: its G-buffer depth and its
switch for the current camera, globals Scatterer sets.

### field `ReDefinition.Core.ForeignAssumptions.ScattererOceanReflections`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L195)

Scatterer's ocean takes the raytraced reflections where Deferred's are held
(RtCamera, the ocean's reflections). This rests on its G-buffer as Deferred's
reflections read it, and on its switch for them, which it reads with Deferred's
ssrOutput (OceanCommandBuffer, Scatterer 0.0908).

### field `ReDefinition.Core.ForeignAssumptions.ScattererOceanSun`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L206)

The strength of Scatterer's sun glint on the ocean, which it sets on its ocean's
material once, from its node's field (OceanNode.InitOceanMaterial), and which the
raytraced sun's and moons' glints stand in for (SeaHighlights).

### field `ReDefinition.Core.ForeignAssumptions.DeferredReflections`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L219)

Deferred's reflections shader, of which ReDefinition carries a changed copy
for the raytraced camera (ReDefinitionDeferredReflections.shader, from
Deferred 1.3.5): the globals it reads, which Deferred sets. Its shading
beyond them only the version can tell.

### field `ReDefinition.Core.ForeignAssumptions.DeferredSsr`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L231)

Deferred's screen-space reflections, sized for the upscaler's cameras.

### field `ReDefinition.Core.ForeignAssumptions.DeferredSsrHold`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L247)

Deferred's screen-space reflections held while the raytraced ones take their
place (RtKspMods.HoldDeferredReflections). The component is switched off in Update,
outside any camera's render. That rests on its OnPreRender setting
useSSROnCurrentCamera to 1 and adding its command buffers, and its OnPostRender
taking those off and setting it back to 0. So a component off leaves 0 and no
pass. Its result, ssrOutput, is the global Scatterer's ocean reads, and the raytraced
reflections are handed to it under (RtCamera.OceanReflections). Deferred 1.3.5,
decompiled.

### field `ReDefinition.Core.ForeignAssumptions.TufxPostProcessing`

[line 264](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L264)

TUFX's post-processing split around the upscaler: PostProcessing v2 as TUFX
carries it (TufxPostProcessing, PostProcessing v2 in TUFX 1.1.1, decompiled).
What the split rests on beyond names is three things. PostProcessManager.UpdateSettings
blends a layer's settings anew from the defaults every frame (ReplaceData), after which
the postfix switches effects off for that frame. PostProcessLayer's
BuildCommandBuffers has a setup the layer after the upscaler repeats
(SetupContext, UpdateVolumeSystem, Render). The prefix sets the texture and
coordinates of Dithering.Render in its place.

### constant `ReDefinition.Core.ForeignAssumptions.TufxLoader`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L287)

TUFX's antialiasing off while the upscaler runs (HostStack.Tufx): the loader's
current profile, its Antialiasing and SecondaryCameraAntialiasing (structs with
a Mode), the cameras' PostProcessLayer.antialiasingMode, and RefreshCameras to
hand them theirs back (TUFX 1.1.1, decompiled).

### constant `ReDefinition.Core.ForeignAssumptions.PostProcessAntialiasing`

[line 288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L288)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumptions.TufxAntialiasing`

[line 289](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L289)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.TufxConfiguration`

[line 311](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L311)

TUFX's scene profiles in ReDefinition's window (TufxBehaviour). A choice in TUFX's
window comes through ChangeProfileForScene, hooked. A choice here is applied through
ApplyProfile. It is saved where TUFX saves its own: the configuration (defaultConfiguration's
MainMenuProfile, written to defaultConfigUrl's file) or the save's TUFXGameSettings
(SetProfileName). TUFX 1.1.1, decompiled.

### field `ReDefinition.Core.ForeignAssumptions.TufxProfiles`

[line 312](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L312)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumptions.ParallaxTessellation`

[line 335](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L335)

Parallax's tessellation edge length, scaled for the upscaler's render
height: it counts pixels of the target it renders into (ParallaxUtils
.cginc, Parallax Continued 1.0.0) -- shader code, which only the version
can tell. Its save writes the setting as it stands, and a prefix and a
postfix hand it the player's value for that (ParallaxSettings.SaveSettings,
decompiled; ParallaxTessellation).

### constant `ReDefinition.Core.ForeignAssumptions.ScatterRenderer`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L350)

Parallax's scatters in the raytraced scene and on the space centre's lawns
(Scenery.ParallaxScatterFields, KscGrass). It reads the active renderers and, of
each, the planet, the scatter name, the range and whether it is culled about the vessel.
It reads the three levels' meshes, materials and output buffers, which the lift and
the rays read as 64-byte clumps. It reads \_InstanceData too,
the buffer Parallax's materials draw them from (ScatterRenderer, Scatter,
DistributionParams, TransformData; Parallax Continued 1.0.0, decompiled).

### field `ReDefinition.Core.ForeignAssumptions.ParallaxScatters`

[line 351](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L351)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.DistantSkybox`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L375)

Distant Object's sky dimming, without the sun's term where the sun is
hidden: DarkenSky.Update as decompiled, and CalculatePlanetsBrightness
called with its arguments by position, on SolarSystemEngine.Instance with
the settings' SkyboxBrightness values (DistantObjectBehaviour).

### field `ReDefinition.Core.ForeignAssumptions.DistantObjectSky`

[line 376](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L376)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumptions.DistantObjectSettings`

[line 396](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L396)

Distant Object's settings in ReDefinition's window (DistantObjectBehaviour):
It names Settings.Instance, its Load and Commit, and its window. The window is
SettingsGui's buffer, held by SettingsGuiOnMainMenu and SettingsGuiOnGameScenes, and
ApplySettings, hooked so that a change made there reaches ReDefinition's window
(Distant Object 2.2.1.7, decompiled).

### field `ReDefinition.Core.ForeignAssumptions.FourkSp`

[line 414](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L414)

Other mods' UI scaling, turned off so ReDefinition's applies alone. ReDefinition
skips whole methods of 4kSP, reroutes writes of Maneuver Node Evolved
(OtherScalers) and moves Better Time Warp's button (TimeWarpButton).

The entries for 4kSP and Maneuver Node Evolved are named here without fingerprints: no
build of them was installed to take one from.

### field `ReDefinition.Core.ForeignAssumptions.FourkSpRnD`

[line 423](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L423)

4kSP Expanded's R&D part: its bootstrap's Start, which patches the R&D part list,
and RDSceneScaler.Start, which hooks the R&D screen's opening, both skipped.

### field `ReDefinition.Core.ForeignAssumptions.FourkSpWindows`

[line 432](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L432)

4kSP Expanded's window part: its bootstrap's Start, which patches the IMGUI window
methods, skipped.

### field `ReDefinition.Core.ForeignAssumptions.BetterTimeWarp`

[line 443](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L443)

Better Time Warp's button copied into the time panel (TimeWarpButton,
TimeWarpBar). ReDefinition routes its OnGUI's two GUI.Toggle calls, shows its
buttonContent on the copy, switches its UIOpen by a press on it, and keeps its toolbar
button by the namespace it registers with ToolbarControl
(BetterTimeWarp.MODID). Better Time Warp 2.3.14.2, decompiled.

### field `ReDefinition.Core.ForeignAssumptions.ManeuverNodeEvolved`

[line 456](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L456)

Maneuver Node Evolved's gizmo scaling turned off (Scaling.OtherScalers): a transpiler on LateUpdate and
gizmoSpawn reroutes their writes to the gizmo's screenSize, so ReDefinition's UI scale is the only one.

### constant `ReDefinition.Core.ForeignAssumptions.KopernicusConfig`

[line 467](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L467)

Kopernicus's shader settings, read for KSP's terrain shader quality
(KspBehaviour.KopernicusShaderLevel): RuntimeUtility.KopernicusConfig, its
EnforceShaders, WarnShaders and EnforcedShaderLevel (Kopernicus 1.12.249,
decompiled).

### field `ReDefinition.Core.ForeignAssumptions.KopernicusShaders`

[line 468](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L468)

(with the comment of the run above)

### constant `ReDefinition.Core.ForeignAssumptions.KopernicusStar`

[line 481](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L481)

Kopernicus's star in the raytracing (RtKspMods): KopernicusStar.Current, the star
nearest the focus, whose light lights the scene, and its shifter's sunlightColor,
the colour Kopernicus gives that light (KopernicusStar, LightShifter; Kopernicus
1.12.249, decompiled).

### field `ReDefinition.Core.ForeignAssumptions.KopernicusStarLight`

[line 482](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L482)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumptions.FireflyIdle`

[line 496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L496)

Firefly (FireflyIdle): its AtmoFxModule's fxVessel with the command buffer it
keeps on the flight camera, its airstream camera and its effect material, whose
\_EntryStrength it sets each physics frame (UpdateMaterialProperties); its
PopulateCommandBuffer fills the buffer again. Its shader draws nothing below a
strength of 50 in its main pass and of 1000 in its bow shock, and next to nothing
in its glow below 1 (FireflyShader, GlowPass.cginc of the Firefly repository).

### constant `ReDefinition.Core.ForeignAssumptions.EveVolume`

[line 513](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L513)

EVE's cloud layer in the raytracing (RtEveClouds): the loaded bodies' cloud objects,
their volumetric and 2D layers, the volume's material, switch, maps, radii,
rotation and fades, the 2D layer's shadow material.

### field `ReDefinition.Core.ForeignAssumptions.EveRtClouds`

[line 514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L514)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumptions.ScattererSettings`

[line 539](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L539)

Scatterer's main settings in ReDefinition's window (ScattererBehaviour):
Scatterer.Instance, its mainSettings and isActive, the Scatterer\_config node they
load from, and pluginData with its savePluginData for the window's keys
(Scatterer 0.908, decompiled).

### field `ReDefinition.Core.ForeignAssumptions.KerbalFrameGenerator`

[line 554](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L554)

Kerbal Frame Generator's frame blend off while the upscaler runs (HostStack.Kfg):
its global switch, KFG\_Settings.effectEnabled, a public static bool it reads every
frame. Named from its source without a fingerprint: no build of it was installed
to take one from.

### field `ReDefinition.Core.ForeignAssumptions.ToolbarLoadingScreen`

[line 564](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L564)

The Toolbar's buttons and MechJeb's menu kept off KSP's loading screen
(Window.LoadingScreenWindows). Their OnGUI is skipped while its camera is on, by a
prefix whose effect does not depend on what OnGUI draws (Toolbar 1.8.1.2,
MechJeb 2.15.3, decompiled).

### field `ReDefinition.Core.ForeignAssumptions.MechJebLoadingScreen`

[line 571](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L571)

The same for MechJeb's menu: MechJebCore's OnGUI skipped while the loading screen's camera is on.

### field `ReDefinition.Core.ForeignAssumptions.ToolbarControlButtons`

[line 580](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L580)

Other mods' buttons in KSP's toolbar hidden or kept by the namespace they register
with ToolbarControl (Window.ToolbarTakeover): its static tcList, each one's
nameSpace and stockButton (ToolbarControl 0.1.9.14, decompiled).

### field `ReDefinition.Core.ForeignAssumptions.PersistentRotationButton`

[line 592](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L592)

Persistent Rotation's toolbar button hidden for good (Window.ToolbarHides). It
registers with ToolbarControl as "PersistentRotation" (Interface.MODID). Its
OnClick only shows and hides its window, which a row of ReDefinition's window
does (Persistent Rotation 1.9.2.1, decompiled).

### constant `ReDefinition.Core.ForeignAssumptions.SkyNode`

[line 608](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L608)

The light of EVE's clouds where Scatterer integrates them (EveCloudMoonlight). After
SkyNode.UpdateEVECloudMaterials has set a body's cloud materials for the frame, it sets the
sun's direction and colour on its raymarched ones (\_Sun\_WorldSunDir, \_sunColor). It sets
a second light on its 2D ones (PLANETSHINE\_ON, planetShineSources,
cloudPlanetShineRGB, as Scatterer sets a secondary sun's). Those names are what the
shaders Scatterer puts in for EVE's read (Scatterer-EVE/RaymarchCloud and
Scatterer-EVE/Cloud, scatterershaders-directx of 0.908): their use only the
version can tell.

### constant `ReDefinition.Core.ForeignAssumptions.CloudLayer`

[line 609](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L609)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumptions.ScattererCloudLight`

[line 610](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L610)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumptions.EveCloudRelight`

[line 639](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L639)

The moon's light on EVE's raymarched clouds per pixel (EveCloudRelight). Right after
DeferredRaymarchedVolumetricCloudsRenderer.OnPreRender has added its command buffer
for a camera, the history it reconstructs into this frame (historyRT and
historyDistanceRT at [useFlipUpscalingBuffer, eye, face], HistoryManager's indexer)
is copied with the moon's light added. The copy is bound in its place (colorBuffer,
scattererReconstructedCloud). Before its OnPostRender the copy's command buffer
comes off again. The layout of those buffers (premultiplied light and the
transmittance, the distance in hundreds of metres) and the lighting it repeats
are Scatterer's shaders' (ScattererCloudReconstruction, scatterer-cloud-light).

### field `ReDefinition.Core.ForeignAssumptions.ScattererCloudAtmosphere`

[line 666](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L666)

The other half of it: Scatterer's atmosphere on EVE's raymarched cloud materials
(SkyNode.InitPostprocessMaterialUniforms). That is the transmittance table's place and size in
the atlas, the radii, scale heights and extinction. The atlas itself is read from
SkyNode.atmosphereAtlas, as the shader does not declare it. It also covers the way its raymarching
shader lights the clouds with them, which EveCloudRelight repeats for the moon
(Scatterer-EVE/RaymarchCloud, scatterershaders-directx of 0.908, disassembled). Only
its version can tell the latter.

### field `ReDefinition.Core.ForeignAssumptions.All`

[line 678](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L678)

The whole catalogue, in the order the report lists it.

### method `ReDefinition.Core.ForeignAssumptions.Installed`

[line 692](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs#L692)

The installed mods' assumptions, in the catalogue's order.

