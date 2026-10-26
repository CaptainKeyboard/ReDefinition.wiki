# src/Upscaler/Compatibility/HostStack.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs)

## class `ReDefinition.Upscaler.HostStack`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L39)

Reads and configures the temporal and spatial filters of other mods.

An upscaler is itself a temporal filter. Another one in front of it
averages an already time-averaged image a second time, while both jitter
the same projection matrix; with TUFX's Default-Flight profile and
Scatterer both running TAA the image smears.

Switching Scatterer's TAA off is not enough on its own: three of its
effects outlive the component, and two of them the scene:

The replacement motion vector shader. Scatterer installs it globally for
BuiltinShaderType.MotionVectors and never reverts it, so it survives
a scene change and a config change alike -- only a restart clears it.
It then keeps reading globals nobody feeds any more.
TAA\_UseFloatingOriginCameraMotion and TAA\_PreviousFrameTransform. Set via
Shader.SetGlobal, so likewise process-wide, and frozen at their last
value once the component stops updating them.
motionVectorGenerationMode per vessel renderer. Scatterer sets them all
to ForceNoMotion on load and corrects that every frame; disabled, they
freeze there and stop writing object motion while still moving in
the image, and smear.

All three are cleaned up here, so taking Scatterer's TAA in the middle of a
session needs no restart (docs/development/flow-frame.md).

Everything goes through reflection: ReDefinition loads without TUFX and
Scatterer.

### field `ReDefinition.Upscaler.HostStack.Line.Label`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L45)

What is reported on, and its state as text.

### field `ReDefinition.Upscaler.HostStack.Line.Value`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.Line.Ok`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L47)

is this state suitable for FSR?

### field `ReDefinition.Upscaler.HostStack.Line.Present`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L48)

false: mod not installed at all

### constant `ReDefinition.Upscaler.HostStack.ScattererTaaTypeName`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L52)

Scatterer's TAA and SMAA components, by full type name.

### constant `ReDefinition.Upscaler.HostStack.ScattererSmaaTypeName`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L53)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.HostStack.DeferredSmaaTypeName`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L60)

Deferred brings an SMAA of its own, added only in the editors, to the
editor's Main Camera, when useSmaaInEditors is set -- which the
shipped Deferred.cfg does (EditorLighting.HandleSMAA). In the VAB and
the SPH the rig sits on that camera. Deferred adds a fresh copy on every
editor scene load, so Reassert's once-a-second pass keeps it off.

### constant `ReDefinition.Upscaler.HostStack.TufxLoaderTypeName`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L61)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.HostStack.KfgSettingsTypeName`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L73)

Kerbal Frame Generator (MangoTechKSP, MIT) blends each frame with the
one before in OnRenderImage (InterpolationEffect.cs). In flight it sits on
the camera KSP's GalaxyCameraControl belongs to, elsewhere on
Camera.main (KFG\_UI\_Controller.LateUpdate), the camera tagged
MainCamera, which in the editors the scene decides. On top of the
upscaler the blend is ghosting the upscaler cannot take out: it has no
motion vectors. The switch is global, a
public static field it reads every frame and never saves
(KSR2\_Settings.cs), so what is set here lasts for this run only,
whichever camera the effect sits on.

### constant `ReDefinition.Upscaler.HostStack.KfgSwitchField`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.kfgFound`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L75)

as first found, or on once found on; null: untouched

### constant `ReDefinition.Upscaler.HostStack.ScattererMotionVectorShader`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L76)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.UseFloatingOriginId`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L80)

Globals that Scatterer's TemporalAntiAliasing feeds to its replacement
motion vector shader every frame.

### field `ReDefinition.Upscaler.HostStack.PreviousFrameTransformId`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L82)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.HostStack.Any`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L86)

Public and non-public, instance and static: what the reflection lookups here search.

### field `ReDefinition.Upscaler.HostStack.TaaBackup.Component`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L93)

The component and whether it was enabled when found.

### field `ReDefinition.Upscaler.HostStack.TaaBackup.Enabled`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L94)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.TufxBackup.Primary`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L101)

The modes of the profile's primary camera and of its other cameras, as TUFX names them.

### field `ReDefinition.Upscaler.HostStack.TufxBackup.Secondary`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.TufxBackup.Applied`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L106)

The value written here. Restore compares against it: a profile that
holds another value has been edited since, and that choice stands.

### field `ReDefinition.Upscaler.HostStack.taaBackups`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L110)

Every Scatterer TAA component switched off here, with its state as found.

### field `ReDefinition.Upscaler.HostStack.tufxBackups`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L115)

Keyed by profile object rather than by name: TUFX keeps its profiles
alive in a dictionary, so the reference stays valid. And a different
profile can be active per scene.

### field `ReDefinition.Upscaler.HostStack.liveAntialiasing`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L120)

What each PostProcessLayer's antialiasing was before ApplyTufx first set
None on it, for the layers TUFX does not hand theirs out to again.

### field `ReDefinition.Upscaler.HostStack.destroyedLayers`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.disabledComponents`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L124)

Components switched off here, so they can be switched back on.

### field `ReDefinition.Upscaler.HostStack.savedShaderMode`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L128)

The motion vector shader's mode and custom shader before RestoreBuiltinMotionVectorShader set Unity's own; null
while nothing is saved.

### field `ReDefinition.Upscaler.HostStack.savedCustomShader`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L129)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.nextReassert`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L132)

When Reassert next runs, in unscaled time.

### property `ReDefinition.Upscaler.HostStack.Applied`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L135)

Whether Apply has configured the other mods' filters and Restore has not handed them back yet.

### property `ReDefinition.Upscaler.HostStack.LastMessage`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L138)

The report of the last Apply or Restore, for the diagnostics window.

### constant `ReDefinition.Upscaler.HostStack.RefreshInterval`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L148)

The report is cached: FindObjectsOfType walks the whole scene, and OnGUI
runs several times per frame.
A snapshot also keeps the number of controls the same between the Layout
and Repaint events, as IMGUI requires.

### constant `ReDefinition.Upscaler.HostStack.ReassertInterval`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L149)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.cachedLines`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L152)

The rows of the last Build, when the next one is due and whether there was one at all.

### field `ReDefinition.Upscaler.HostStack.nextRefresh`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L153)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.everBuilt`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L154)

(with the comment of the run above)

### property `ReDefinition.Upscaler.HostStack.Lines`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L157)

The cached report rows, as Refresh last built them.

### method `ReDefinition.Upscaler.HostStack.Refresh(bool)`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L160)

Rebuilds the report rows, at most every RefreshInterval unless forced.

### method `ReDefinition.Upscaler.HostStack.ActiveVessel`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L172)

FlightGlobals' getter throws while the flight scene is torn down -- when
Restore runs from the add-on's OnDestroy (KSP.log).

### method `ReDefinition.Upscaler.HostStack.Build(List<Line>)`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L179)

Reads the state of TUFX, Scatterer's TAA and SMAA, Deferred's SMAA, Kerbal Frame Generator, the active vessel's
motion vector modes and the motion vector shader into report rows.

### method `ReDefinition.Upscaler.HostStack.AaLine(object,Type,string,string)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L290)

The row for one of a TUFX profile's antialiasing modes: suitable only when it is None.

### method `ReDefinition.Upscaler.HostStack.MotionVectorLine(bool)`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L306)

Judged by the state, not by whether Apply has run. Unity's own shader is
right wherever Scatterer's TAA does not run: Scatterer's replacement
depends on globals only that component feeds, and a frozen correction
adds error. Scatterer's replacement is right only while its TAA
runs and feeds it.

### method `ReDefinition.Upscaler.HostStack.Apply`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L340)

Switches off every filter of another mod that runs in front of the upscaler, and what Scatterer's TAA leaves
behind; remembers what it found for Restore. Returns the report.

### method `ReDefinition.Upscaler.HostStack.Step(StringBuilder,string,Action)`

[line 400](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L400)

Runs one mod's part of Apply or Restore; an exception costs that part only and is noted in the report.

### method `ReDefinition.Upscaler.HostStack.Restore`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L413)

Hands back everything Apply changed, where it still holds what was set here. Returns the report.

### method `ReDefinition.Upscaler.HostStack.RestoreScattererTaa(StringBuilder)`

[line 431](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L431)

Switches the Scatterer TAA components back on that were on when found, and puts back its floating origin
switch and motion vector shader.

### method `ReDefinition.Upscaler.HostStack.RestoreTufxProfiles(StringBuilder)`

[line 453](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L453)

Puts back each TUFX profile's antialiasing modes where they still hold None, then its layers' and cameras'.

### method `ReDefinition.Upscaler.HostStack.ReEnableComponents(StringBuilder)`

[line 497](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L497)

Switches the components in disabledComponents back on.

### method `ReDefinition.Upscaler.HostStack.HandBackSmaa(StringBuilder)`

[line 514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L514)

Hands every SMAA switched off here back to its owner (smaaStates).

### method `ReDefinition.Upscaler.HostStack.ReassertNow`

[line 564](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L564)

At once rather than at the next interval: TUFX has just applied a
profile whose antialiasing is not taken yet (TufxBehaviour).

### field `ReDefinition.Upscaler.HostStack.searchedScene`

[line 576](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L576)

The components of a type that the antialiasing passes of Scatterer and Deferred
put on cameras (Scatterer.cs: AddComponent on the near, far, scaled space and
internal cameras). The whole scene is searched in the first ten seconds of a
scene, while they are being set up. After that the enabled cameras are asked:
FindObjectsOfType walks every object, and once a second it held a frame for
3 to 7 ms (measured 2026-10-06).

### field `ReDefinition.Upscaler.HostStack.sceneSeenAt`

[line 577](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L577)

(with the comment of the run above)

### method `ReDefinition.Upscaler.HostStack.OnCameras(Type)`

[line 581](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L581)

The components of `type` on the cameras: the whole scene searched in the first ten seconds, then the enabled
cameras asked.

### method `ReDefinition.Upscaler.HostStack.Reassert`

[line 607](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L607)

Scatterer rebuilds its TAA components in Init on every scene change,
fresh on JitterAndResolve with spread 0.8. TUFX creates new
PostProcessLayers. Without reasserting, the setting would be gone after a
scene change, and the stored backups would point at destroyed objects.

### method `ReDefinition.Upscaler.HostStack.TryGet(object,Type,string,object)`

[line 646](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L646)

Reads a field or readable property by name; false when the type has neither.

### method `ReDefinition.Upscaler.HostStack.TrySet(object,Type,string,object)`

[line 657](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L657)

Writes a field or writable property by name; false when the type has neither.

### method `ReDefinition.Upscaler.HostStack.TryGetStatic(Type,string,object)`

[line 668](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L668)

Static fields only: a lookup that could also find an instance member
would throw on the null target. The type is checked before writing.

### method `ReDefinition.Upscaler.HostStack.TrySetStatic(Type,string,object)`

[line 677](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L677)

Writes a static field by name, only with a value of the field's type.

### method `ReDefinition.Upscaler.HostStack.Info(string,string)`

[line 686](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L686)

A report row that is fine as it is.

### method `ReDefinition.Upscaler.HostStack.Missing(string)`

[line 692](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L692)

A report row for a mod that is not installed.

## struct `ReDefinition.Upscaler.HostStack.Line`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L42)

One row of the report the diagnostics window shows: a mod's filter and its state.

## class `ReDefinition.Upscaler.HostStack.TaaBackup`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L90)

The state found is remembered, so a restore puts back that state rather
than defaults.

## class `ReDefinition.Upscaler.HostStack.TufxBackup`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs#L98)

A TUFX profile's antialiasing modes before Apply set them to None.

