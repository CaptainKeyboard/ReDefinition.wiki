# src/Modules/ReDefinitionAddon.Settings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs)

## class `ReDefinition.ReDefinitionAddon`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L13)

The add-on's part for its settings: what they are, how a change takes effect,
and how they are loaded, saved and applied from a settings view.

### field `ReDefinition.ReDefinitionAddon.quality`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L21)

NativeAA: on the development machine, the 3D scene rendered with 89 %
fewer pixels made the frame longer. The pixel shading costs under 0.2 ms
of a 10.3 ms frame. The GPU at 90-97 % and the CPU at 30-40 % work on
what does not scale with output resolution: shadow cascades, cloud
volumes, reflection probes (docs/development/flow-frame.md). At NativeAA the
upscaler is the temporal antialiasing.

### field `ReDefinition.ReDefinitionAddon.sharpness`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L24)

RCAS maps sharpness to 2^(-2\*(1-s)): 1.0 is the full effect, 0.4 about
0.44 of it.

### field `ReDefinition.ReDefinitionAddon.mipmapBias`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L25)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.bypass`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L26)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.jitter`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L27)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.compensateLodBias`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L28)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.disableMsaa`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L29)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.pauseWhileOpen`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L33)

The settings window's own: it holds the flight while it is open
(WindowPause). Not a graphics setting, so nothing is rebuilt for it.

### field `ReDefinition.ReDefinitionAddon.replaceKspSettings`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L36)

KSP's Settings buttons open ReDefinition's window (OwnSettings).

### property `ReDefinition.ReDefinitionAddon.DebugMode`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L40)

The diagnostic measurements (OwnSettings.DebugMode), read by the instruments
wherever they run.

### field `ReDefinition.ReDefinitionAddon.forceAnisotropic`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L42)

Anisotropic filtering forced on every texture while the upscaler runs (UpscalerRig.ForceAnisotropic).

### field `ReDefinition.ReDefinitionAddon.autoExposure`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L45)

FSR's own exposure for its internal tonemapping, as AMD recommends
(UpscalerRig.AutoExposure).

### field `ReDefinition.ReDefinitionAddon.tufxAfterUpscaling`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L48)

TUFX's bloom, tonemapping and the rest of its image effects after the
upscaler rather than before it (TufxPostProcessing); a switch to compare the two.

### field `ReDefinition.ReDefinitionAddon.transparencyMask`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L51)

The masks FSR 3 takes beside colour, depth and motion vectors
(UpscalerMasks); off by default.

### field `ReDefinition.ReDefinitionAddon.reactiveMask`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L52)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.recordFastTurns`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L58)

Not saved, off at every start: the motion vector check on fast turns
(UpscalerRig.RecordFastTurns).

### field `ReDefinition.ReDefinitionAddon.frameGeneration`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L59)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.frameGenerationMultiplier`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L61)

2x to 6x or Dynamic (FrameGenerationChoice): the proxy is told it live (SetFrameGenerationMultiplier).

### field `ReDefinition.ReDefinitionAddon.backend`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L63)

The upscaler technique: FSR 3, DLSS, AMD's upscaler or XeSS (UpscalerBackend).

### field `ReDefinition.ReDefinitionAddon.dlssModel`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L65)

DLSS's model in every mode (DlssModel).

### field `ReDefinition.ReDefinitionAddon.skinnedMotionVectors`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L68)

Skinned meshes made to write motion vectors (UpscalerRig.ForceSkinnedMotionVectors).

### field `ReDefinition.ReDefinitionAddon.settings`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L72)

The settings object the add-on saves and the views copy: the live settings are read from it directly, the rest
written into it by Collect.

### field `ReDefinition.ReDefinitionAddon.raytracing`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L75)

The raytracing (src/Raytracing/Ksp/RtKsp.cs), which the add-on keeps on the
scene camera.

### field `ReDefinition.ReDefinitionAddon.raytracingBounces`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L76)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.savedSnapshot`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L77)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.nextSettingsCheck`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L78)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.saveFailureLogged`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L79)

(with the comment of the run above)

### method `ReDefinition.ReDefinitionAddon.LoadSettings`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L82)

Takes the settings file's values into the add-on, with Auto resolved and everything off without a profile.

### method `ReDefinition.ReDefinitionAddon.ProfileChosen`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L131)

Whether a graphics profile is chosen: only then is ReDefinition active.

### method `ReDefinition.ReDefinitionAddon.EnforceProfile`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L140)

Without a graphics profile chosen ReDefinition is not active: the upscaler
and frame generation go off whichever way the profile went -- the reset,
Restore, the bundling switched off. Also for a view about to read the
settings back, which must not see them still on.

### method `ReDefinition.ReDefinitionAddon.CopyLiveSettings(OwnSettings)`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L150)

The hotkeys and the settings read live -- the flight interface's, the
raytraced moonlight and reflections -- as the player set them, into the settings
object the add-on reads and saves.

### method `ReDefinition.ReDefinitionAddon.ChangeLiveSettings(OwnSettings,OwnSettings)`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L158)

What a view changed of those (CopyLiveSettings), and nothing else: KSP's
settings dialog holds a copy from when it opened, and its Apply must not bring
back a value this window set meanwhile.

### property `ReDefinition.ReDefinitionAddon.NavballOffset`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L167)

Where the navball stands; NavballDrag moves it there and writes it as
the navball is dragged. Saved at the next check, as every change is. On
a screen of another size than the one it was put on, the centre, and
that is kept.

### field `ReDefinition.ReDefinitionAddon.screenWidth, screenHeight`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L188)

Asked for with the navball's place a few times a second: made anew only
when the screen's size changes.

### field `ReDefinition.ReDefinitionAddon.screenSize`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L189)

(with the comment of the run above)

### property `ReDefinition.ReDefinitionAddon.ScreenSize`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L192)

The screen's size as "WxH", the key the navball's place is kept under.

### property `ReDefinition.ReDefinitionAddon.Live`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L208)

The settings as they stand, for what reads them every frame without a
copy -- the UI scaling. Not to be written through.

### field `ReDefinition.ReDefinitionAddon.resolvedFor`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L214)

What Auto was last resolved for (AutoSettings.Inputs); null asks for it again.

### field `ReDefinition.ReDefinitionAddon.frameGenerationTechniqueWritten`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L218)

The technique frame generation's choice stands for -- Auto resolved for the card and the files
in place -- into the proxy's ini, for its next start; again whenever that changes (a download).

### method `ReDefinition.ReDefinitionAddon.WriteFrameGenerationTechnique(string)`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L221)

Writes the technique the choice stands for into the proxy's ini, where it differs from the one last written.

### method `ReDefinition.ReDefinitionAddon.ResolveAutoOnNewScreen`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L233)

Auto depends on the card, the screen and the DLLs the proxy offers: settled again when one
changes (a new resolution, a window resized, the proxy attached late) or after a hand pick,
through Apply as every change.

### method `ReDefinition.ReDefinitionAddon.Collect`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L244)

Writes the add-on's own fields into the settings object, which is then what is saved or copied.

### method `ReDefinition.ReDefinitionAddon.SaveSettingsIfChanged(bool,bool)`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L273)

Compared with what was saved last, so no setter has to mark the settings
dirty.

### property `ReDefinition.ReDefinitionAddon.ReplaceKspSettings`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L302)

Whether KSP's Settings buttons open ReDefinition's window.

### method `ReDefinition.ReDefinitionAddon.SaveSettingsNow`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L309)

Before KSP quits for a restart: the settings on disk now, not at the
next check.

### method `ReDefinition.ReDefinitionAddon.SaveSettingsForProbeProfile`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L315)

The probe's profile start: the settings the profile left, on disk for the next start.

### method `ReDefinition.ReDefinitionAddon.TakeKspSettings`

[line 323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L323)

The first start's answer to take control: KSP's Settings buttons open
ReDefinition's window from the next menu on. Saved at once, since the
main menu is loaded again right after.

### property `ReDefinition.ReDefinitionAddon.PauseWhileOpen`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L332)

Whether the settings window holds the flight while it is open (WindowPause).

### method `ReDefinition.ReDefinitionAddon.Current`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L340)

The settings as they are now, as a copy: KSP's settings dialog edits
it and hands it back through Apply only on Apply or Accept.

### method `ReDefinition.ReDefinitionAddon.Apply(OwnSettings,OwnSettings)`

[line 355](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L355)

What a settings view changed between the copy it was given and the
one it hands back, through the same setters the diagnostics window uses,
so the two agree about what a change does. Only the differences are
applied: what the diagnostics window changed while the dialog was open
stays as that window left it.

Off first and on last; however many of the changes need a new rig, it is
built once, before Apply returns: the settings views read back what came
of it -- a rig that cannot start switches the upscaler off. They are
uGUI dialogs, not the IMGUI window Reattach waits for.

### method `ReDefinition.ReDefinitionAddon.ApplyChanges(OwnSettings,OwnSettings)`

[line 380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Settings.cs#L380)

The setters of what differs between the two, off before on, the upscaler's own switch last on.

