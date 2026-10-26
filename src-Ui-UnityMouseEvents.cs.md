# src/Ui/UnityMouseEvents.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs)

## class `ReDefinition.Ui.UnityMouseEvents`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L29)

Unity's mouse events (OnMouseDown, OnMouseEnter and the rest, sent to
the collider under the cursor) skip every camera that renders into a texture.
That is in SendMouseEvents.DoSendMouseEvents (decompiled from KSP's
UnityEngine.InputLegacyModule: "if (camera == null || (skipRTCameras !=
0 && camera.targetTexture != null)) continue;").
Every camera the rig redirects is one.
KSP takes the space centre's buildings
(SpaceCenterBuilding.OnMouseDown) and the IVA switches
(InternalButton.OnMouseDown) only that way, and so do FreeIva's hatches
(ClickWatcher.OnMouseDown). With the upscaler on, none of them would react.

So each redirected camera gets its own target back, the screen, for
the length of Unity's mouse event pass, and the rig's texture straight
after (Install).

The same two systems keep clicks on ReDefinition's windows from reaching
what lies behind them (Shield, Lock, MaskCameras).

### field `ReDefinition.Ui.UnityMouseEvents.lent`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L37)

The cameras lent the screen for this pass, and the rig they belong to.

### field `ReDefinition.Ui.UnityMouseEvents.lentFor`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Ui.UnityMouseEvents.currentHits`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L42)

For the one line per rig that shows it working. Unity's hit array is
private and never replaced (static readonly).

### field `ReDefinition.Ui.UnityMouseEvents.hitTarget`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Ui.UnityMouseEvents.hitCamera`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Ui.UnityMouseEvents.loggedFor`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Ui.UnityMouseEvents.shielded`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L48)

ReDefinition's windows, and the cameras masked for the pass with their own masks.

### field `ReDefinition.Ui.UnityMouseEvents.masked`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Ui.UnityMouseEvents.cameras`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L50)

(with the comment of the run above)

### constant `ReDefinition.Ui.UnityMouseEvents.LockName`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Ui.UnityMouseEvents.locked`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Ui.UnityMouseEvents.ImguiWindow`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L56)

The mod's IMGUI window where it is open, in GUI coordinates; empty while
it is closed. Clicks on it stay on it too.

### field `ReDefinition.Ui.UnityMouseEvents.screens`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L61)

Dialogs that hold the whole screen: a question over the settings window,
with the screen behind it darkened (DialogOverWindow). A click on the
dark goes nowhere, Unity's mouse events included.

### method `ReDefinition.Ui.UnityMouseEvents.ShieldScreen(PopupDialog)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L64)

A dialog that holds the whole screen: while it stands, no click reaches anything behind it.

### method `ReDefinition.Ui.UnityMouseEvents.ScreenShielded`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L71)

Whether a screen-holding dialog stands; those gone are forgotten.

### method `ReDefinition.Ui.UnityMouseEvents.Shield(PopupDialog)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L89)

A window of this mod: clicks on it stay on it. Forgotten once it is
gone.
Unity's mouse events know nothing of KSP's UI, and
KSP guards its objects each its own way.
The buildings have the KSC\_FACILITIES lock, the main menu's entries MAIN\_MENU, and parts in flight
EventSystem.IsPointerOverGameObject. The IVA switches have no guard at all.
A dialog, modal or not, locks none of those (PopupDialog, UIMasterController:
a modal one locks UI\_DIALOGS only).

### method `ReDefinition.Ui.UnityMouseEvents.Install`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L104)

From the addon's Awake.
It puts two systems into Unity's player loop, right before and right after PreUpdate.SendMouseEvents.
The pass runs once a frame before any Update, long before a camera renders,
and the handlers it calls see each camera
unredirected: pixelRect and ScreenPointToRay in the screen's pixels, which
the mouse position is given in.
Public API (UnityEngine.LowLevel.PlayerLoop); what other mods put into the loop stays.

### method `ReDefinition.Ui.UnityMouseEvents.Contains(PlayerLoopSystem,Type)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L132)

Whether the loop or any of its subsystems is of that type.

### method `ReDefinition.Ui.UnityMouseEvents.InsertAround(PlayerLoopSystem,Type)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L144)

The two systems as the anchor's neighbours, wherever in the loop it is.

### method `ReDefinition.Ui.UnityMouseEvents.LendScreens`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L174)

Both run inside Unity's player loop: nothing may escape.

### method `ReDefinition.Ui.UnityMouseEvents.TakeBackScreens`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L216)

After Unity's mouse events: every camera's event mask back, each lent camera on the rig's texture again, and
the first hit noted.

### method `ReDefinition.Ui.UnityMouseEvents.OverDiagnostics`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L252)

Whether the cursor is over the diagnostics window (ImguiWindow), drawn by
IMGUI: GUI coordinates run down from the top of the screen.

### method `ReDefinition.Ui.UnityMouseEvents.OverShieldedWindow`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L261)

Whether the cursor is over one of ReDefinition's windows: a screen-holding dialog, the diagnostics window, or a
shielded dialog on a canvas that shows.

### field `ReDefinition.Ui.UnityMouseEvents.passing`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L302)

A bundled mod's own window over one of ReDefinition's: IMGUI draws on top,
but uGUI's raycasts still find ReDefinition's window below it, and a click
on the mod's window would press the control there too. While the cursor is
over such a window, ReDefinition's windows let raycasts through -- by a
canvas group of their own on the window's frame. The dialog's own group is
the one KSP takes raycasts from the other dialogs by while a modal one is
open (UIMasterController.FocusModalDialog), and a group below it can only
narrow what that lets through.

### method `ReDefinition.Ui.UnityMouseEvents.PassThroughOurWindows(bool)`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L305)

Lets raycasts through all of ReDefinition's dialogs, or blocks them again, on a change only.

### method `ReDefinition.Ui.UnityMouseEvents.PassThrough(PopupDialog,bool)`

[line 313](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L313)

Lets raycasts through one dialog's window, or blocks them, by a canvas group on its frame.

### method `ReDefinition.Ui.UnityMouseEvents.Lock(bool)`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L329)

Set and removed only as the cursor comes and goes: every change fires
GameEvents.onInputLocksModified. In the editors the editor's own lock,
as ClickThroughBlocker takes it there (FocusLock: EditorLogic.Lock) --
all but cameras also locks part handling, gizmos and undo there.
EditorLogic.Unlock only removes the lock by name.
ClickThroughBlocker keeps clicks from IMGUI windows by locking ALLBUTCAMERAS while the cursor is over one
(FocusLock, decompiled), which keeps out what asks for locks.
So while the cursor is over one of ReDefinition's windows that lock is set.

### method `ReDefinition.Ui.UnityMouseEvents.MaskCameras`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L345)

Sets every camera's event mask to nothing for the pass, their own masks kept.
That keeps out what asks for no lock: DoSendMouseEvents skips a camera whose eventMask is 0,
and what was hovered gets its OnMouseExit.
Each camera gets its own mask straight after the pass (UnmaskCameras).

### method `ReDefinition.Ui.UnityMouseEvents.UnmaskCameras`

[line 359](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L359)

One at a time: a camera left masked would take no clicks at all.

### method `ReDefinition.Ui.UnityMouseEvents.NoteFirstHit`

[line 380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L380)

Once per rig: the first object Unity's mouse events found through a
camera that had lent its screen -- the log line that shows clicks reach
the space centre's buildings and the cockpit's switches.

### method `ReDefinition.Ui.UnityMouseEvents.WasLent(Camera)`

[line 404](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L404)

Whether the camera is one lent the screen in this pass.

### method `ReDefinition.Ui.UnityMouseEvents.ResolveHits`

[line 414](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L414)

Finds Unity's private hit array and its fields, for NoteFirstHit; nothing where Unity's shape differs.

## struct `ReDefinition.Ui.UnityMouseEvents.ReDefinitionLendScreens`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L32)

The loop tells systems apart by type; Unity's profiler shows the names.

## struct `ReDefinition.Ui.UnityMouseEvents.ReDefinitionTakeBackScreens`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/UnityMouseEvents.cs#L34)

The system after Unity's mouse events, which takes the screens back.

