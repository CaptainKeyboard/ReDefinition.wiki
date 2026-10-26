# src/Flight/NavballDrag.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs)

### class `ReDefinition.Flight.NavballDrag`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L49)

The navball moved sideways by dragging its show/hide button
(docs/player/navball.md). A click on the button still shows and hides it;
a drag moves the whole navball frame, the SAS and RCS switches, the
autopilot modes, the throttle and G gauges and the delta-v gauge with it --
all of them are one group, NavballFrame, in the flight UI (sharedassets7,
read with UnityPy).

KSP shows and hides the navball through a UIPanelTransitionToggle
(NavBallToggle.panel, decompiled): it sets its RectTransform's
anchoredPosition to one of two stored states, and animates from a position
it keeps privately. A move therefore shifts the panel, both states and that
kept position by the same amount, so that showing and hiding keep the new
place, in the map view too. The offset is saved in ReDefinition's settings
(OwnSettings.NavballOffset) and applied again in every flight scene; on a
screen of another size it goes back to the centre (ReDefinitionAddon.
NavballOffset).

KSP places the navball itself, where its own setting has it
(FlightUIModeController.SetNavBallHPos, GameSettings.UI\_POS\_NAVBALL): the
panel, its states and the transform set anew, at every change of the flight
UI's mode (the map, docking, maneuvers), a few frames after the flight
starts and when the crew portraits change; decompiled. After each, the
offset is laid on KSP's place again (a postfix, Placed).

The navball keeps clear of the flight UI's mode buttons on its left
(FlightUIModeController.uiModeFrame) and of the crew portraits on its right
(UIFrameCrewPortaits), as they stand now, and of the screen's edges: where
either grows (another mode chosen, a portrait slot added), the navball moves
aside, and back towards where it was put once there is room. All three are
measured by what they draw now (Extent): their holders reach beyond it, and
the navball's frame holds parts shown only at times, such as the maneuver's
delta-v gauge right of the navball (DeltaVGauge, sharedassets7), which moves
the navball aside only while it shows.

### field `ReDefinition.Flight.NavballDrag.KeptPosition`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L53)

The position KSP's transition animates from, kept privately (UIPanelTransition.panelPosition).

### field `ReDefinition.Flight.NavballDrag.current`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L58)

The scene's navball drag, for the postfix; whether the postfix is installed, once per game.

### field `ReDefinition.Flight.NavballDrag.hooked`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Flight.NavballDrag.panel`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L62)

KSP's show/hide transition of the navball, and the frame it moves.

### field `ReDefinition.Flight.NavballDrag.frame`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Flight.NavballDrag.applied`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L65)

The offset the navball stands at now, in the canvas's units.

### method `ReDefinition.Flight.NavballDrag.Start`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L69)

Waits for KSP's navball toggle, then draws the navball on top, puts the drag handle on its button and hooks
KSP's placing of the navball.

### method `ReDefinition.Flight.NavballDrag.DrawOnTop`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L117)

The navball over the rest of the flight UI, the stage stack above all,
which reaches beside it with its details open. The ball is a mesh
(NavBall, material queue 2995), drawn before the UI's canvas at the same
sorting order, so everything in the canvas covered it. Now the canvas
with the flight UI comes first, then the ball and the navball's other
meshes, then the navball's frame in a canvas of its own.

### method `ReDefinition.Flight.NavballDrag.OnDestroy`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L137)

The postfix no longer finds this scene's navball.

### method `ReDefinition.Flight.NavballDrag.Placed`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L143)

KSP set the navball where its own setting has it: the offset from there.

### method `ReDefinition.Flight.NavballDrag.Update`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L157)

A few times a second: the navball settled again where the offset asked for or the room around it changed.

### field `ReDefinition.Flight.NavballDrag.lookAgain`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L181)

When Update looks next; the room and the navball's drawn width it settled for last.

### field `ReDefinition.Flight.NavballDrag.roomLeft, roomRight, drawnWidth`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L182)

(with the comment of the run above)

### method `ReDefinition.Flight.NavballDrag.Same(float,float)`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L185)

Within half a unit, or both unknown.

### method `ReDefinition.Flight.NavballDrag.Settle`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L191)

To the offset asked for, as far as the room allows.

### method `ReDefinition.Flight.NavballDrag.Root`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L198)

The root canvas the navball stands in; null where it has none.

### method `ReDefinition.Flight.NavballDrag.Room(float,float)`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L208)

The room between the mode buttons and the crew portraits, in the root
canvas's units: the screen's edges where either draws nothing beside the
navball. Only what stands at the navball's height counts; the stage
stack, which the navball is drawn over (DrawOnTop), does not.

### method `ReDefinition.Flight.NavballDrag.Drawn(float,float)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L236)

What the navball draws now, sideways, in the root canvas's units.

### field `ReDefinition.Flight.NavballDrag.Corners`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L249)

The four corners of a graphic's rectangle, filled anew for each.

### field `ReDefinition.Flight.NavballDrag.Graphics`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L251)

Filled anew at each look, a few times a second for the whole flight.

### method `ReDefinition.Flight.NavballDrag.Extent(Transform,RectTransform,Transform,float,float,Rect)`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L261)

Where the pictures and texts under `under` stand that are drawn now, in
the root canvas's units: shown, not see-through, not a mask's shape, on
the screen, reaching into the height from `low` to `high`, and not under
`skip`. A text counts by its letters, a picture that keeps its aspect by
the part of its rectangle it fills: the throttle and G gauges are square
rectangles (219 wide) around narrow arcs (sprites 92 by 244;
sharedassets7), which reach far beyond the navball's rim. Empty holders
do not count.

### method `ReDefinition.Flight.NavballDrag.Filled(Graphic,Rect)`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L306)

The part of a graphic's rectangle it draws in, in its own units, as
Unity's Image places a simple picture that keeps its aspect
(Image.PreserveSpriteAspectRatio: shrunk along one side, towards the
pivot); a text by its letters.

### field `ReDefinition.Flight.NavballDrag.logged`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L340)

Whether the room and the navball's reach went to the log since the last change.

### method `ReDefinition.Flight.NavballDrag.Unit(Transform)`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L343)

One unit of the frame's offset in the root canvas's units.

### field `ReDefinition.Flight.NavballDrag.requested`

[line 351](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L351)

The offset last asked for in the settings.

### method `ReDefinition.Flight.NavballDrag.Drag(float)`

[line 355](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L355)

By the drag, in screen pixels: into the canvas's units, kept on screen,
and saved.

### method `ReDefinition.Flight.NavballDrag.Shift(float)`

[line 368](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L368)

Moves the frame, both its states and KSP's kept position by `dx`.

### method `ReDefinition.Flight.NavballDrag.Clamp(float)`

[line 385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L385)

At most as far as keeps what the navball draws within its room (Room),
each side on its own: the SAS modes stand out on its left (AutopilotModes,
sharedassets7) and the speeds on its right (NavballSpeeds), so the frame's
own width is not enough.
Nothing drawn (the navball hidden): the offset as asked.

### class `ReDefinition.Flight.NavballDragHandle`

[line 414](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L414)

On KSP's show/hide button: a drag moves the navball, a click still shows
and hides it.

### field `ReDefinition.Flight.NavballDragHandle.Owner`

[line 417](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L417)

The navball drag it moves.

### method `ReDefinition.Flight.NavballDragHandle.OnBeginDrag(PointerEventData)`

[line 421](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L421)

The press and the drag are on one object, so the input module would
still click the button when the drag ends.

### method `ReDefinition.Flight.NavballDragHandle.OnDrag(PointerEventData)`

[line 429](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L429)

The left button only: the input module drags with every button, and a
right drag from here turns the camera.

### method `ReDefinition.Flight.NavballDragHandle.OnEndDrag(PointerEventData)`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDrag.cs#L438)

The button took the selection as the drag's press went down (KSP's
own navigation on it), and the drag cancelled only the click: left
selected, the staging key would press it and hide the navball.

