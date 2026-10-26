# src/Hud/NavballDrag.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs)

## class `ReDefinition.Hud.NavballDrag`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L33)

The navball moved sideways by dragging its show/hide button
(docs/player/navball.md). A click on the button still shows and hides it.
A drag moves the whole navball frame: the SAS and RCS switches, the
autopilot modes, the throttle and G gauges and the delta-v gauge go with it.
All of them are one group, NavballFrame, in the flight UI (sharedassets7,
read with UnityPy).

KSP shows and hides the navball through a UIPanelTransitionToggle
(NavBallToggle.panel, decompiled). It sets its RectTransform's
anchoredPosition to one of two stored states, and animates from a position
it keeps privately. A move therefore shifts the panel, both states and that
kept position by the same amount, so that showing and hiding keep the new
place, in the map view too. The offset is saved in ReDefinition's settings
(OwnSettings.NavballOffset) and applied again in every flight scene. On a
screen of another size it goes back to the centre (ReDefinitionAddon.
NavballOffset). KSP places the navball itself too (Placed), and the room
around it decides how far it may move (Settle).

### field `ReDefinition.Hud.NavballDrag.KeptPosition`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L37)

The position KSP's transition animates from, kept privately (UIPanelTransition.panelPosition).

### field `ReDefinition.Hud.NavballDrag.current`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L42)

The scene's navball drag, for the postfix; whether the postfix is installed, once per game.

### field `ReDefinition.Hud.NavballDrag.hooked`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Hud.NavballDrag.panel`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L46)

KSP's show/hide transition of the navball, and the frame it moves.

### field `ReDefinition.Hud.NavballDrag.frame`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Hud.NavballDrag.applied`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L49)

The offset the navball stands at now, in the canvas's units.

### method `ReDefinition.Hud.NavballDrag.Start`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L53)

Waits for KSP's navball toggle, then draws the navball on top, puts the drag handle on its button and hooks
KSP's placing of the navball.

### method `ReDefinition.Hud.NavballDrag.DrawOnTop`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L101)

The navball over the rest of the flight UI, the stage stack above all,
which reaches beside it with its details open. The ball is a mesh
(NavBall, material queue 2995), drawn before the UI's canvas at the same
sorting order, so everything in the canvas covered it. Now the canvas
with the flight UI comes first, then the ball and the navball's other
meshes, then the navball's frame in a canvas of its own.

### method `ReDefinition.Hud.NavballDrag.OnDestroy`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L121)

The postfix no longer finds this scene's navball.

### method `ReDefinition.Hud.NavballDrag.Placed`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L133)

KSP set the navball where its own setting has it: the offset from there.
KSP places the navball itself, where its own setting has it
(FlightUIModeController.SetNavBallHPos, GameSettings.UI\_POS\_NAVBALL). It sets
the panel, its states and the transform anew at every change of the flight
UI's mode (the map, docking, maneuvers), a few frames after the flight
starts and when the crew portraits change; decompiled. After each, this
postfix lays the offset on KSP's place again.

### method `ReDefinition.Hud.NavballDrag.Update`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L147)

A few times a second: the navball settled again where the offset asked for or the room around it changed.

### field `ReDefinition.Hud.NavballDrag.lookAgain`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L171)

When Update looks next; the room and the navball's drawn width it settled for last.

### field `ReDefinition.Hud.NavballDrag.roomLeft, roomRight, drawnWidth`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L172)

(with the comment of the run above)

### method `ReDefinition.Hud.NavballDrag.Same(float,float)`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L175)

Within half a unit, or both unknown.

### method `ReDefinition.Hud.NavballDrag.Settle`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L186)

To the offset asked for, as far as the room allows. The navball keeps clear
of the flight UI's mode buttons on its left (FlightUIModeController.uiModeFrame)
and of the crew portraits on its right (UIFrameCrewPortaits), as they stand
now, and of the screen's edges. Where either grows (another mode chosen, a
portrait slot added), the navball moves aside, and back towards where it was
put once there is room.

### method `ReDefinition.Hud.NavballDrag.Root`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L193)

The root canvas the navball stands in; null where it has none.

### method `ReDefinition.Hud.NavballDrag.Room(float,float)`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L203)

The room between the mode buttons and the crew portraits, in the root
canvas's units: the screen's edges where either draws nothing beside the
navball. Only what stands at the navball's height counts; the stage
stack, which the navball is drawn over (DrawOnTop), does not.

### method `ReDefinition.Hud.NavballDrag.Drawn(float,float)`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L235)

What the navball draws now, sideways, in the root canvas's units. The mode buttons,
the crew portraits and the navball are all measured by what they draw now (Extent).
Their holders reach beyond it, and the navball's frame holds parts shown only at
times, such as the maneuver's delta-v gauge right of the navball (DeltaVGauge,
sharedassets7), which moves the navball aside only while it shows.

### field `ReDefinition.Hud.NavballDrag.Corners`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L248)

The four corners of a graphic's rectangle, filled anew for each.

### field `ReDefinition.Hud.NavballDrag.Graphics`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L250)

Filled anew at each look, a few times a second for the whole flight.

### method `ReDefinition.Hud.NavballDrag.Extent(Transform,RectTransform,Transform,float,float,Rect)`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L260)

Finds where the pictures and texts under `under` stand that are drawn now, in
the root canvas's units. They are shown, not see-through, not a mask's shape, on
the screen, reaching into the height from `low` to `high`, and not under
`skip`. A text counts by its letters, a picture that keeps its aspect by
the part of its rectangle it fills. The throttle and G gauges are square
rectangles (219 wide) around narrow arcs (sprites 92 by 244;
sharedassets7), which reach far beyond the navball's rim. Empty holders
do not count.

### method `ReDefinition.Hud.NavballDrag.Filled(Graphic,Rect)`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L305)

The part of a graphic's rectangle it draws in, in its own units, as
Unity's Image places a simple picture that keeps its aspect
(Image.PreserveSpriteAspectRatio: shrunk along one side, towards the
pivot); a text by its letters.

### field `ReDefinition.Hud.NavballDrag.logged`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L339)

Whether the room and the navball's reach went to the log since the last change.

### method `ReDefinition.Hud.NavballDrag.Unit(Transform)`

[line 342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L342)

One unit of the frame's offset in the root canvas's units.

### field `ReDefinition.Hud.NavballDrag.requested`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L350)

The offset last asked for in the settings.

### method `ReDefinition.Hud.NavballDrag.Drag(float)`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L354)

By the drag, in screen pixels: into the canvas's units, kept on screen,
and saved.

### method `ReDefinition.Hud.NavballDrag.Shift(float)`

[line 367](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L367)

Moves the frame, both its states and KSP's kept position by `dx`.

### method `ReDefinition.Hud.NavballDrag.Clamp(float)`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L384)

At most as far as keeps what the navball draws within its room (Room),
each side on its own. The SAS modes stand out on its left (AutopilotModes,
sharedassets7) and the speeds on its right (NavballSpeeds), so the frame's
own width is not enough.
With nothing drawn (the navball hidden) it returns the offset as asked.

## class `ReDefinition.Hud.NavballDragHandle`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L413)

On KSP's show/hide button: a drag moves the navball, a click still shows
and hides it.

### field `ReDefinition.Hud.NavballDragHandle.Owner`

[line 416](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L416)

The navball drag it moves.

### method `ReDefinition.Hud.NavballDragHandle.OnBeginDrag(PointerEventData)`

[line 420](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L420)

The press and the drag are on one object, so the input module would
still click the button when the drag ends.

### method `ReDefinition.Hud.NavballDragHandle.OnDrag(PointerEventData)`

[line 428](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L428)

The left button only: the input module drags with every button, and a
right drag from here turns the camera.

### method `ReDefinition.Hud.NavballDragHandle.OnEndDrag(PointerEventData)`

[line 437](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L437)

The button took the selection as the drag's press went down (KSP's
own navigation on it), and the drag cancelled only the click: left
selected, the staging key would press it and hide the navball.

