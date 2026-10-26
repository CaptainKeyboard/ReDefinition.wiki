# src/Window/UnityMouseEvents.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs)

### class `ReDefinition.Window.UnityMouseEvents`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L43)

Unity's mouse events -- OnMouseDown, OnMouseEnter and the rest, sent to
the collider under the cursor -- skip every camera that renders into a
texture (SendMouseEvents.DoSendMouseEvents, decompiled from KSP's
UnityEngine.InputLegacyModule: "if (camera == null || (skipRTCameras !=
0 && camera.targetTexture != null)) continue;"), and every camera the rig
redirects is one. KSP takes the space centre's buildings
(SpaceCenterBuilding.OnMouseDown) and the IVA switches
(InternalButton.OnMouseDown) only that way, and so do FreeIva's hatches
(ClickWatcher.OnMouseDown): with the upscaler on, none of them would react.

So each redirected camera gets its own target back -- the screen -- for
the length of Unity's mouse event pass, and the rig's texture straight
after: two systems in Unity's player loop, right before and right after
PreUpdate.SendMouseEvents. The pass runs once a frame before any Update,
long before a camera renders, and the handlers it calls see each camera
unredirected: pixelRect and ScreenPointToRay in the screen's pixels, which
the mouse position is given in. Public API (UnityEngine.LowLevel.PlayerLoop);
what other mods put into the loop stays.

The same two systems keep clicks on ReDefinition's windows from reaching
what lies behind them. Unity's mouse events know nothing of KSP's UI, and
KSP guards its objects each its own way: the buildings by the
KSC\_FACILITIES lock, the main menu's entries by MAIN\_MENU, parts in flight by
EventSystem.IsPointerOverGameObject, the IVA switches not at all -- and a
dialog, modal or not, locks none of those (PopupDialog, UIMasterController:
a modal one locks UI\_DIALOGS only). ClickThroughBlocker keeps clicks from
IMGUI windows by locking ALLBUTCAMERAS while the cursor is over one
(FocusLock, decompiled), which keeps out what asks for locks. So while the
cursor is over one of ReDefinition's windows that lock is set, and for what
asks for none every camera's event mask is nothing for the length of Unity's
pass -- DoSendMouseEvents skips a camera whose eventMask is 0, and what was
hovered gets its OnMouseExit -- and its own straight after.

### struct `ReDefinition.Window.UnityMouseEvents.ReDefinitionLendScreens`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L46)

The loop tells systems apart by type; Unity's profiler shows the names.

### struct `ReDefinition.Window.UnityMouseEvents.ReDefinitionTakeBackScreens`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L48)

The system after Unity's mouse events, which takes the screens back.

### field `ReDefinition.Window.UnityMouseEvents.lent`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L51)

The cameras lent the screen for this pass, and the rig they belong to.

### field `ReDefinition.Window.UnityMouseEvents.lentFor`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Window.UnityMouseEvents.currentHits`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L56)

For the one line per rig that shows it working. Unity's hit array is
private and never replaced (static readonly).

### field `ReDefinition.Window.UnityMouseEvents.hitTarget`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Window.UnityMouseEvents.hitCamera`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Window.UnityMouseEvents.loggedFor`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Window.UnityMouseEvents.shielded`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L62)

ReDefinition's windows, and the cameras masked for the pass with their own masks.

### field `ReDefinition.Window.UnityMouseEvents.masked`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Window.UnityMouseEvents.cameras`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L64)

(with the comment of the run above)

### constant `ReDefinition.Window.UnityMouseEvents.LockName`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Window.UnityMouseEvents.locked`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Window.UnityMouseEvents.ImguiWindow`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L70)

The mod's IMGUI window where it is open, in GUI coordinates; empty while
it is closed. Clicks on it stay on it too.

### field `ReDefinition.Window.UnityMouseEvents.screens`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L75)

Dialogs that hold the whole screen: a question over the settings window,
with the screen behind it darkened (DialogOverWindow). A click on the
dark goes nowhere, Unity's mouse events included.

### method `ReDefinition.Window.UnityMouseEvents.ShieldScreen(PopupDialog)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L78)

A dialog that holds the whole screen: while it stands, no click reaches anything behind it.

### method `ReDefinition.Window.UnityMouseEvents.ScreenShielded`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L85)

Whether a screen-holding dialog stands; those gone are forgotten.

### method `ReDefinition.Window.UnityMouseEvents.Shield(PopupDialog)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L97)

A window of this mod: clicks on it stay on it. Forgotten once it is
gone.

### method `ReDefinition.Window.UnityMouseEvents.Install`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L106)

From the addon's Awake.

### method `ReDefinition.Window.UnityMouseEvents.Contains(PlayerLoopSystem,Type)`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L134)

Whether the loop or any of its subsystems is of that type.

### method `ReDefinition.Window.UnityMouseEvents.InsertAround(PlayerLoopSystem,Type)`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L146)

The two systems as the anchor's neighbours, wherever in the loop it is.

### method `ReDefinition.Window.UnityMouseEvents.LendScreens`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L176)

Both run inside Unity's player loop: nothing may escape.

### method `ReDefinition.Window.UnityMouseEvents.TakeBackScreens`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L218)

After Unity's mouse events: every camera's event mask back, each lent camera on the rig's texture again, and
the first hit noted.

### method `ReDefinition.Window.UnityMouseEvents.OverDiagnostics`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L254)

Whether the cursor is over the diagnostics window (ImguiWindow), drawn by
IMGUI: GUI coordinates run down from the top of the screen.

### method `ReDefinition.Window.UnityMouseEvents.OverShieldedWindow`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L263)

Whether the cursor is over one of ReDefinition's windows: a screen-holding dialog, the diagnostics window, or a
shielded dialog on a canvas that shows.

### field `ReDefinition.Window.UnityMouseEvents.passing`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L304)

A bundled mod's own window over one of ReDefinition's: IMGUI draws on top,
but uGUI's raycasts still find ReDefinition's window below it, and a click
on the mod's window would press the control there too. While the cursor is
over such a window, ReDefinition's windows let raycasts through -- by a
canvas group of their own on the window's frame. The dialog's own group is
the one KSP takes raycasts from the other dialogs by while a modal one is
open (UIMasterController.FocusModalDialog), and a group below it can only
narrow what that lets through.

### method `ReDefinition.Window.UnityMouseEvents.PassThroughOurWindows(bool)`

[line 307](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L307)

Lets raycasts through all of ReDefinition's dialogs, or blocks them again, on a change only.

### method `ReDefinition.Window.UnityMouseEvents.PassThrough(PopupDialog,bool)`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L315)

Lets raycasts through one dialog's window, or blocks them, by a canvas group on its frame.

### method `ReDefinition.Window.UnityMouseEvents.Lock(bool)`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L328)

Set and removed only as the cursor comes and goes: every change fires
GameEvents.onInputLocksModified. In the editors the editor's own lock,
as ClickThroughBlocker takes it there (FocusLock: EditorLogic.Lock) --
all but cameras also locks part handling, gizmos and undo there.
EditorLogic.Unlock only removes the lock by name.

### method `ReDefinition.Window.UnityMouseEvents.MaskCameras`

[line 341](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L341)

Sets every camera's event mask to nothing for the pass, their own masks kept.

### method `ReDefinition.Window.UnityMouseEvents.UnmaskCameras`

[line 355](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L355)

One at a time: a camera left masked would take no clicks at all.

### method `ReDefinition.Window.UnityMouseEvents.NoteFirstHit`

[line 376](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L376)

Once per rig: the first object Unity's mouse events found through a
camera that had lent its screen -- the log line that shows clicks reach
the space centre's buildings and the cockpit's switches.

### method `ReDefinition.Window.UnityMouseEvents.WasLent(Camera)`

[line 400](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L400)

Whether the camera is one lent the screen in this pass.

### method `ReDefinition.Window.UnityMouseEvents.ResolveHits`

[line 410](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UnityMouseEvents.cs#L410)

Finds Unity's private hit array and its fields, for NoteFirstHit; nothing where Unity's shape differs.

