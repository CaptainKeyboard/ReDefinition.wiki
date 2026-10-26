# src/Flight/DeltaVTools.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs)

### class `ReDefinition.Flight.DeltaVToolsEditor`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L42)

KSP's delta-v tools as part of the staging stack (docs/player/stage-details.md).
The tools' button no longer shows KSP's window (DeltaVApp.DisplayApp is
skipped): pressed, it opens every stage's details (StageManager.
ToggleInfoPanels) and, in the VAB and the SPH, a window under the lowest
stage, above the vessel's total delta-v; pressed again, it closes them. The
button counts as pressed while the launcher holds it as its pinned button
(ApplicationLauncher.lastPinnedButton): KSP turns its toggle off while the
pointer rests on another app's button and on again a frame after it leaves,
which is no press. The total delta-v's button, which opens and closes every
stage too (StageManager.DeltaVButtonClicked), presses the tools' button
instead. Every value is shown (DeltaVAppValues.InfoLine, set without writing
KSP's settings file), so the tools need no choice of values. A stage added
while the tools are open opens with the others, and so do the stages of a
craft loaded or started anew (GameEvents.onEditorStarted, which closes every
stage in KSP).

The window is KSP's own: its app frame (DeltaVApp.appFramePrefab, titled as
KSP titles the tools) holding its situation panel (situationPrefab), made
compact: without its "Vessel Situation" heading and its row labels, the body
list across the row, the pressure beside the altitude. It stands in the
stack's bottom group (the parent of StageManager.deltaVTotalSection, outside
the stage list's mask), so it does not scroll with the stages and the list
ends above it. Its box is as wide as the widest open stage at every moment of
the slide, and grows in height with it; the frame, at its final size, is
pinned to the box's corner on the stages' side, so it slides in sideways and
from below. The editor's keys wait while its altitude is typed, as for KSP's
own tools' field (a postfix on DeltaVApp.TextFieldHasFocus). In flight KSP
works the stages out for where the vessel is and has no situation to choose,
so there the button opens and closes the details only.

### class `ReDefinition.Flight.DeltaVToolsFlight`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L48)

The same in flight, where the button opens and closes the stages' details only.

### class `ReDefinition.Flight.DeltaVTools`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L54)

The tools as the comment above has them, in the editors and in flight.

### constant `ReDefinition.Flight.DeltaVTools.Private`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L57)

KSP's members the tools reach that are not public.

### constant `ReDefinition.Flight.DeltaVTools.FrameExtra`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L59)

The app frame's own height beyond its list (DeltaVApp: 27).

### field `ReDefinition.Flight.DeltaVTools.FramePrefabField`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L63)

KSP's own: the tools' frame and situation prefabs, the launcher's pinned button and its click, and an info line's
setter that does not save settings.cfg.

### field `ReDefinition.Flight.DeltaVTools.SituationPrefabField`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Flight.DeltaVTools.PinnedField`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Flight.DeltaVTools.ClickField`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Flight.DeltaVTools.InitEnabled`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Flight.DeltaVTools.typedIn`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L70)

The situation panel of the scene's tools, for the typing postfix.

### field `ReDefinition.Flight.DeltaVTools.seen`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L73)

The stages seen so far, for the one added while the tools are open; whether the tools are open.

### field `ReDefinition.Flight.DeltaVTools.open`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Flight.DeltaVTools.closing`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L76)

Closed, while the details still slide out.

### field `ReDefinition.Flight.DeltaVTools.failed`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L78)

Set where something failed: the tools stay as they are for the scene.

### field `ReDefinition.Flight.DeltaVTools.reopenAt`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L80)

A craft was loaded or started anew: every stage opens again a frame later.

### field `ReDefinition.Flight.DeltaVTools.box`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L83)

The box in the stack's bottom group and its layout; KSP's app frame in it and its situation panel; the frame's
height, once measured.

### field `ReDefinition.Flight.DeltaVTools.boxLayout`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L84)

(with the comment of the run above)

### field `ReDefinition.Flight.DeltaVTools.frame`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L85)

(with the comment of the run above)

### field `ReDefinition.Flight.DeltaVTools.situation`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L86)

(with the comment of the run above)

### field `ReDefinition.Flight.DeltaVTools.height`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L87)

(with the comment of the run above)

### method `ReDefinition.Flight.DeltaVTools.Install`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L92)

As the game starts (StageDetailsSetup): the button no longer shows KSP's
window, the total delta-v presses the button, and the altitude field holds
the editor's keys.

### field `ReDefinition.Flight.DeltaVTools.active`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L105)

The tools stand in the staging stack in this scene (OwnSettings.DeltaVTools);
KSP's own window and buttons otherwise.

### method `ReDefinition.Flight.DeltaVTools.SkipWindow`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L108)

Prefix on DeltaVApp.DisplayApp: KSP's window is skipped while the tools stand in the staging stack.

### method `ReDefinition.Flight.DeltaVTools.PressButton`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L117)

The total delta-v's button presses the tools' button, so that both open
and close the same. Runs inside KSP's StageManager.DeltaVButtonClicked:
nothing may escape; where it fails before the button is pressed, KSP's own
click runs.

### method `ReDefinition.Flight.DeltaVTools.AlsoTyped(bool)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L145)

Postfix on DeltaVApp.TextFieldHasFocus: the tools' altitude field counts as typed in, so that the editor's keys wait.

### method `ReDefinition.Flight.DeltaVTools.Start`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L151)

Off where the player switched the tools off; else listens for a craft started anew and for the stages' arrangement.

### method `ReDefinition.Flight.DeltaVTools.OnDestroy`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L164)

Lets go of the events and destroys the box.

### method `ReDefinition.Flight.DeltaVTools.EditorStarted`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L173)

KSP closed every stage for a craft loaded or started anew: they open again a frame later.

### method `ReDefinition.Flight.DeltaVTools.Update`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L179)

Every frame: every value shown, the stages' details opened or closed with the button, and a stage added opened too.

### method `ReDefinition.Flight.DeltaVTools.Follow`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L210)

Once the stages are arranged for the frame (StageInfoColumns, in its
LateUpdate): the box follows them in the same frame.

### method `ReDefinition.Flight.DeltaVTools.Fail(Exception)`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L227)

Turns the tools off for the scene and says why in the log.

### method `ReDefinition.Flight.DeltaVTools.Pinned(ApplicationLauncherButton)`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L237)

The launcher holds the tools' button as its pinned one; a stock app's
hover elsewhere turns its toggle off without changing that.

### method `ReDefinition.Flight.DeltaVTools.Stages(StageManager)`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L246)

A stage added while the tools are open opens as well.

### field `ReDefinition.Flight.DeltaVTools.IsGone`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L254)

Made once: a method group passed as is would be a new delegate every frame.

### method `ReDefinition.Flight.DeltaVTools.AllValues`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L258)

Every value KSP can show beside the stages, without writing its settings
file (InfoLine.InitEnabledValue; the Enabled setter saves settings.cfg).

### method `ReDefinition.Flight.DeltaVTools.Window(DeltaVApp,StageManager)`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L277)

The box as wide as the widest open stage and as tall as its share of the slide; shown only as the tools open,
stand open or close.

### method `ReDefinition.Flight.DeltaVTools.Build(DeltaVApp,StageManager)`

[line 310](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L310)

The box in the stack's bottom group, right before the total delta-v; the
frame in it, anchored to the stages' side and clipped by the box.

### method `ReDefinition.Flight.DeltaVTools.Compact(Transform)`

[line 360](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L360)

The situation panel in three rows and a slider (the prefab, read with
UnityPy): its heading and the labels of the body, the atmosphere, the
altitude and the pressure go, the body list takes the row, and the pressure
stands at the end of the altitude's row.

### method `ReDefinition.Flight.DeltaVTools.Hide(Transform,string)`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L388)

Switches off the panel's child at `path`, where it has one.

### method `ReDefinition.Flight.DeltaVTools.Height`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/DeltaVTools.cs#L395)

The frame's height for its list: the situation panel without its heading.

