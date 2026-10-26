# src/Probe/ScreenCheck.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs)

## class `ReDefinition.Probe.ScreenCheck`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L23)

-redefinitionProbeScreenCheck, with the scene probe's flight: whether the screen's
pixels hold for the cameras the upscaler draws into its texture
(Upscaler/ScreenCoordinates), then KSP quits.
Check 1 compares each part's screen point with its viewport point times the screen's size.
It also takes the ray back through it and the world point back from it.
Check 2 puts the cursor onto the middle of each part, up to twelve, and compares
the part KSP finds under it (Mouse.HoveredPart) with the part a ray
through the viewport point meets.
Check 3 compares, in the map view, KSP's map markers and the map camera's screen points
with their viewport points times the screen's size.
A last check reads Camera.current in Update, LateUpdate, OnGUI and at the end of the frame,
with the parts' screen points measured in OnGUI.
Each logs a line "Probe: screen check".

### constant `ReDefinition.Probe.ScreenCheck.Argument`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L27)

The command-line switch that runs the check.

### method `ReDefinition.Probe.ScreenCheck.GetActiveWindow`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L30)

The window that has the keyboard focus: KSP's, for its client area's place on the desktop.

### method `ReDefinition.Probe.ScreenCheck.ClientToScreen(IntPtr,Point)`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L32)

A point in a window's client area turned into desktop coordinates.

### method `ReDefinition.Probe.ScreenCheck.SetCursorPos(int,int)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L34)

Puts the cursor onto a desktop point.

### field `ReDefinition.Probe.ScreenCheck.Point.X, Y`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L41)

The point's coordinates in pixels.

### field `ReDefinition.Probe.ScreenCheck.current`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L46)

Camera.current where scripts run outside the drawing, by where; and the parts'
screen points measured in OnGUI, where IMGUI markers are drawn.

### field `ReDefinition.Probe.ScreenCheck.worstInGui`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Probe.ScreenCheck.measureInGui`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L49)

(with the comment of the run above)

### method `ReDefinition.Probe.ScreenCheck.Note(string)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L52)

Notes which camera is Camera.current at this place in the frame.

### method `ReDefinition.Probe.ScreenCheck.Start`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L61)

Off without the switch; with it, the check and the end-of-frame notes started.

### method `ReDefinition.Probe.ScreenCheck.Update`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L73)

Camera.current while the scripts' Update runs.

### method `ReDefinition.Probe.ScreenCheck.LateUpdate`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L79)

Camera.current while the scripts' LateUpdate runs.

### method `ReDefinition.Probe.ScreenCheck.EndOfFrames`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L85)

Camera.current at the end of each frame.

### method `ReDefinition.Probe.ScreenCheck.OnGUI`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L97)

Camera.current in OnGUI's repaint, and once measuring has begun the parts' screen points there against
their viewport points times the screen's size.

### method `ReDefinition.Probe.ScreenCheck.Report(string)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L114)

One result line into the log.

### method `ReDefinition.Probe.ScreenCheck.F(float)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L120)

A number with two decimals, for the log.

### method `ReDefinition.Probe.ScreenCheck.Run`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L126)

The check: 25 s into the flight the Camera.current notes, then the three tests in turn, then KSP quits.

## struct `ReDefinition.Probe.ScreenCheck.Point`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L37)

Windows' POINT, which ClientToScreen fills.

