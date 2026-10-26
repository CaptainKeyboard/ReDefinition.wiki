# src/ReDefinitionAddon.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs)

## class `ReDefinition.ReDefinitionAddon`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L27)

User interface and lifecycle of the upscaler.

Everything goes through the windows -- the settings
window the toolbar button opens (SettingsWindow), and the diagnostics
window this add-on draws -- so that no further key combination has to be
claimed for each setting.

Here the rig's lifecycle: attached, rebuilt and detached as the scene, the
camera and the settings ask. The settings, the diagnostics window and the
frame rates are in ReDefinitionAddon.\*.cs.

### field `ReDefinition.ReDefinitionAddon.CameraPreference`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L33)

Camera the rig attaches to. It finds the remaining ones itself.

### field `ReDefinition.ReDefinitionAddon.rig`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L36)

The rig running, null while none is, and the camera it is attached to.

### field `ReDefinition.ReDefinitionAddon.attachedTo`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L37)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.lastScene`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L41)

The scene the last Update saw, which a new one detaches from; the player's upscaler switch; why the upscaler
does not run, for the windows; when TryAttach may try next; and the camera mode last seen (RebuildOnCameraModeChange).

### field `ReDefinition.ReDefinitionAddon.wantEnabled`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L42)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.problem`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L43)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.nextAttachAttempt`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L44)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.lastCameraMode`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L45)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.cameraModeKnown`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L46)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.fallbackReason`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L50)

Why the chosen technique cannot run and FSR 3 runs instead, as TryAttach
last found; the reason last logged.

### field `ReDefinition.ReDefinitionAddon.loggedFallback`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L51)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.reattachPending`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L54)

A new rig asked for (Reattach), built by the next Update.

### field `ReDefinition.ReDefinitionAddon.nativeFailures`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L60)

Techniques the proxy could not run, and why, at the output size they
failed at. FSR 3 runs in their place until something that decides it
changes (the technique, its mode or preset, the output size, the
scene) or the player asks for another try.

### field `ReDefinition.ReDefinitionAddon.nativeFailureOutput`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L61)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.stableFailures`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L64)

Those the proxy called standing -- no RTX GPU, no DLL, no D3D12 path:
only a new choice of technique or the player's retry forgets them.

### field `ReDefinition.ReDefinitionAddon.loggedSetupProblem`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L72)

What setting up the rig (the upscaler's, or frame generation's capture
alone) last failed with, logged once, and how often each failed. After
three failures it is not tried again before the next scene or a switch of frame generation or
the upscaler. The upscaler is tried once more after a change of its settings.
The player's settings stay as they are; an upscaler that gave up leaves
frame generation its capture alone.

### constant `ReDefinition.ReDefinitionAddon.SetupAttempts`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L73)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.setupFailures`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L74)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.captureFailures`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L75)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.enforceProfileStep`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L79)

Update's steps into other mods, made once: a method group makes a new
delegate each time.

### field `ReDefinition.ReDefinitionAddon.syncHostStackStep`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L80)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.ReassertHostStackStep`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L81)

(with the comment of the run above)

### constant `ReDefinition.ReDefinitionAddon.RebuildAttachRetries`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L85)

Setup attempts that may fail without switching the upscaler off: a rig
the old one asked for can meet a device that is not back yet.

### field `ReDefinition.ReDefinitionAddon.attachRetries`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L86)

(with the comment of the run above)

### constant `ReDefinition.ReDefinitionAddon.DlssSizeWaitFrames`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L90)

DLSS's render sizes, asked of the proxy before the first rig at an output
size (TryAttach), and how many frames the rig has waited for them.

### field `ReDefinition.ReDefinitionAddon.dlssSizesAskedFor`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L91)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.dlssSizeWaits`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L92)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.toolbarButton`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L95)

The toolbar button that opens the settings window and shows whether it is open.

### property `ReDefinition.ReDefinitionAddon.Instance`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L99)

The one instance, for KSP's settings dialog (KspSettingsSection),
which reads and changes the same settings as the diagnostics window.

### method `ReDefinition.ReDefinitionAddon.Awake`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L103)

Set up once at startup: the settings, the hooks into KSP and other mods, the toolbar button, and both shader
sets of the bundle, whose check the log reports.

### field `ReDefinition.ReDefinitionAddon.recordingAt`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L164)

When the diagnostics window's screen recording starts; 0 when none is waiting. With
dumps, the stages', frame generation's inputs' and the vessel shadow's dumps of
the same turn beside it; without, a recording nothing else slows.

### field `ReDefinition.ReDefinitionAddon.recordingDumps`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L165)

(with the comment of the run above)

### method `ReDefinition.ReDefinitionAddon.Update`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L169)

Each frame: a recording that is due, a new scene's reset, the hotkeys, the steps into other mods, the saving,
the frame-rate meters, and the rig attached, rebuilt or detached as the settings and the cameras ask.

### method `ReDefinition.ReDefinitionAddon.Guarded(string,Action)`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L268)

Runs one step of Update; an exception is a warning in the log, a few per kind, and the frame goes on.

### method `ReDefinition.ReDefinitionAddon.RebuildOnCameraModeChange`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L290)

A change of camera mode changes which cameras render. Entering IVA,
KSP disables every game camera, enables the flight cameras again and
then InternalCamera (CameraManager.SetCameraIVA, decompiled). The rig
therefore stays on Camera 00, while InternalCamera, which it never
redirected, draws past the upscaler -- and, with frame generation, after the
HUD-less snapshot. So the rig is rebuilt for the new set of cameras,
and a new rig starts without history, which is the reset the cut
needs anyway. Only on an actual change: KSP also calls
SetCameraFlight when the view stays in flight.

### field `ReDefinition.ReDefinitionAddon.duplicatesNow`

[line 312](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L312)

Set where a camera's antialiasing changes at once: the map view entered or left.

### method `ReDefinition.ReDefinitionAddon.OnMapToggled`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L315)

Entering or leaving the map view: the next SyncHostStack re-takes the mods' antialiasing at once.

### method `ReDefinition.ReDefinitionAddon.SyncHostStack`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L329)

The other mods' antialiasing, and what Scatterer's TAA leaves behind, are
taken while the upscaler runs and handed back when it stops (HostStack). It also
runs with frame generation alone, as antialiasing at the screen's size
(NativeForFrameGeneration). Without either, the mods' own antialiasing is the
only one there is, one per camera (HostStack.Duplicates). Taken where the
cameras it configures exist: once a rig runs, or in flight and the editors.
Taken earlier, at the main menu say, HostStack would record Scatterer's state
before Scatterer has set itself up. A later scene's new parts are taken
each second, with their own record (HostStack.Reassert).

### method `ReDefinition.ReDefinitionAddon.KeepToolbarButtonFirst`

[line 344](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L344)

The toolbar's front, asked for again whenever the launcher is looked at
(ModWindowsAddon).

### method `ReDefinition.ReDefinitionAddon.HandleHotkeys`

[line 351](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L351)

The hotkeys as the player set them (OwnSettings, the Keys tab).
While a row is listening for a key, none of them fires.

### field `ReDefinition.ReDefinitionAddon.hotkeys`

[line 366](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L366)

Parsed once per text: asked every frame, and parsing allocates.

### method `ReDefinition.ReDefinitionAddon.Hotkey(string)`

[line 369](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L369)

The combination for a hotkey's text, parsed on its first ask.

### field `ReDefinition.ReDefinitionAddon.settingsShown`

[line 381](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L381)

The toolbar button shows whether the settings window is open, which
closes by its own buttons as well.

### method `ReDefinition.ReDefinitionAddon.ReflectSettingsWindow`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L384)

Lights the toolbar button where the settings window opened or closed since the last frame.

### method `ReDefinition.ReDefinitionAddon.WantsRig`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L394)

A rig runs for the upscaler, and with the upscaler off for frame
generation where the proxy can generate.

### property `ReDefinition.ReDefinitionAddon.PassThroughWanted`

[line 406](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L406)

The rig for frame generation's capture alone: with the upscaler off, and
with an upscaler that could not be set up.

### property `ReDefinition.ReDefinitionAddon.NativeForFrameGeneration`

[line 418](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L418)

With the upscaler off and frame generation on, the upscaler runs all the same, at
the screen's size (NativeAA: DLAA, FSR's and XeSS's native AA). It is then the one
antialiasing there is, as while it upscales, with the mods' own taken
(HostStack) and with a jitter frame generation is told of. Measured without
ReDefinition, 2026-10-23: in the space centre and in flight Scatterer's TAA and
SMAA and TUFX's TAA all ran on the scene camera at once. Where the upscaler
cannot be set up, frame generation's capture alone, the mods' antialiasing theirs.

### property `ReDefinition.ReDefinitionAddon.EffectiveQuality`

[line 425](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L425)

The quality the rig is built with: the player's, or NativeAA for frame
generation alone.

### method `ReDefinition.ReDefinitionAddon.ForgetNativeFailures(bool)`

[line 432](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L432)

What changes the outcome of a failure that need not stand forgets it;
stableToo for a new choice of technique and the player's retry.

### method `ReDefinition.ReDefinitionAddon.OnSceneLoaded(UnityEngine.SceneManagement.Scene,UnityEngine.SceneManagement.LoadSceneMode)`

[line 459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L459)

Every scene load Unity reports, additive ones included -- a revert, a
quickload, the editors' switch between VAB and SPH. The rig's sweep of
skinned renderers counts these.

### method `ReDefinition.ReDefinitionAddon.OnGameSettingsApplied`

[line 468](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L468)

KSP's own settings screens write the quality level and MSAA into
QualitySettings when the player applies them, over what the rig set
there. Both fire this event once they are done.

### method `ReDefinition.ReDefinitionAddon.Reattach`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L478)

A new rig for settings built into it -- by the next Update, or at the end
of Apply. Built from a control inside the window, it would change the rows
after that control within the same IMGUI event, against what the layout
pass counted; and however many settings change in one step, it is built
once.

### method `ReDefinition.ReDefinitionAddon.RebuildRig`

[line 485](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L485)

Builds the rig asked for by Reattach: detaches the old one and attaches a new one at once, or leaves frame
generation's capture alone to Update.

### field `ReDefinition.ReDefinitionAddon.problemIsCamera`

[line 514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L514)

In the main menu and its settings screen the mod only takes settings:
they take effect in flight and in the editors, and the window is
there to change them before a game is loaded (ToolbarButton).
The settings screen has a "Main Camera" of its own, which the
upscaler would attach to for nothing.
So nothing is attempted in either, and a camera problem left over
from an earlier scene is dropped rather than shown.

### method `ReDefinition.ReDefinitionAddon.OnlySettingsHere`

[line 517](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L517)

Whether the scene is the main menu or its settings screen, where no rig is attached.

### method `ReDefinition.ReDefinitionAddon.TryAttach`

[line 525](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L525)

Attaches a rig to the scene's camera with the settings as they stand: the technique, or FSR 3 where it cannot
run; for DLSS, its render size waited for first. A failure leaves the reason in problem and retries later.

### method `ReDefinition.ReDefinitionAddon.Detach`

[line 696](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L696)

Tears the rig down and removes it at once, and asks the other mods to be sized anew.

### field `ReDefinition.ReDefinitionAddon.followUpPending`

[line 722](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L722)

Other mods size some of their buffers once, by the camera or the
screen (EveCompatibility, ScattererCompatibility,
DeferredCompatibility). Whenever the rig changes the texture the
cameras render into they are sized anew, at
the end of the frame, once however many changes the frame made -- a
mode change detaches and attaches -- and with the rig then in place.
Not while the addon itself goes: a coroutine would not run.

### field `ReDefinition.ReDefinitionAddon.followUpReason`

[line 723](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L723)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.destroying`

[line 724](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L724)

(with the comment of the run above)

### method `ReDefinition.ReDefinitionAddon.RequestRenderSizeFollowUp(string)`

[line 728](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L728)

Asks for the other mods' resize at the end of this frame, once however often it is asked; nothing where none of
them is installed or the add-on goes.

### field `ReDefinition.ReDefinitionAddon.followedAttached`

[line 744](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L744)

What the other mods were last sized for. EVE's volumetric clouds are
rebuilt only when that changed: a rebuild throws their history away,
and every Flight and IVA toggle detaches and attaches at the same
size. EVE's cloud shadows are checked every time and sized only where
they differ -- EVE makes the IVA camera's shadow renderer as the view
changes to IVA, before the rig has redirected that camera.

### field `ReDefinition.ReDefinitionAddon.followedSize`

[line 745](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L745)

(with the comment of the run above)

### method `ReDefinition.ReDefinitionAddon.FollowRenderSizeAtEndOfFrame`

[line 748](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L748)

At the end of the frame: EVE, Scatterer and Deferred sized for the rig now in place, each on its own.

### field `ReDefinition.ReDefinitionAddon.pickBuffer`

[line 771](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L771)

Asked every frame: the cameras into a buffer kept, as Camera.allCameras is a
new array on every read.

### method `ReDefinition.ReDefinitionAddon.PickCamera`

[line 774](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L774)

The first active camera by CameraPreference's names; null where there is none.

### method `ReDefinition.ReDefinitionAddon.OnDestroy`

[line 791](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L791)

Takes everything back as the add-on goes: the raytracing, the event handlers, the toolbar button, the other
mods' state, the settings saved, the rig, the frame's state for other mods and the shader bundle.

