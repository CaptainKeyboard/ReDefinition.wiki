# src/Flight/KscButtons.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs)

### class `ReDefinition.Flight.KscButtons`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs#L18)

The space centre's facility buttons (Buttons\_VAB, Buttons\_SPH, ... in
sharedassets5, the space centre scene's assets), so that the buttons over the
buildings and in the editors are KSP's own: each a texture of four sprites,
Buttons\_&lt;name&gt;\_0 to \_3 (normal top left, highlighted top right, pressed
bottom left, disabled bottom right; their rects, read with UnityPy). Taken by
name from the loaded sprites wherever they are loaded -- the space centre, and
a flight or an editor while they still are -- and held: Unity keeps an asset
where something reaches it, static fields included
(Resources.UnloadUnusedAssets). A UI theme replaces their texture in place
(HUDReplacer: Texture2D.LoadImage on KSP's own texture), so the sprites held
show the theme.

### class `ReDefinition.Flight.KscButtons.Look`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs#L22)

One facility button's four sprites.

### field `ReDefinition.Flight.KscButtons.Look.Normal, Highlighted, Pressed, Disabled`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs#L25)

Its normal, highlighted, pressed and disabled sprites; the normal one stands in for a missing one.

### field `ReDefinition.Flight.KscButtons.Wanted`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs#L29)

The facility buttons taken, by their names.

### field `ReDefinition.Flight.KscButtons.looks`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs#L35)

The buttons held so far, by name.

### method `ReDefinition.Flight.KscButtons.Get(string)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs#L38)

The button of that name with its states; null where it is not held.

### field `ReDefinition.Flight.KscButtons.next`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs#L49)

Looked for a second into the scene, through every loaded sprite. In the
space centre, whose scene loads them, again at growing intervals until
all are there, for ten seconds (at 3, 7 and 11 s); in a flight or an editor
once only: there they are what the space centre left loaded, and none
comes later.

### field `ReDefinition.Flight.KscButtons.until`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Flight.KscButtons.every`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs#L51)

(with the comment of the run above)

### method `ReDefinition.Flight.KscButtons.Awake`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs#L54)

The first look a second into the scene, and in the space centre ten seconds more to look again.

### method `ReDefinition.Flight.KscButtons.Update`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs#L61)

Looks for the buttons not held yet until all are or the time is over, then writes what it holds to the log.

### method `ReDefinition.Flight.KscButtons.Capture`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs#L84)

Takes every wanted button not held yet from the loaded sprites; how many are held after.

### method `ReDefinition.Flight.KscButtons.Held`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs#L113)

How many of the wanted buttons are held.

### method `ReDefinition.Flight.KscButtons.Missing`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/KscButtons.cs#L122)

The wanted buttons not held, for the log.

