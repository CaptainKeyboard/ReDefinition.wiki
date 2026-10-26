# src/Flight/TimeWarpButton.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs)

### class `ReDefinition.Flight.TimeWarpButton`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L31)

Better Time Warp Continued's drop-down button as part of KSP's time panel.
The mod draws it with IMGUI at a place worked out from KSP's stock panel
(BetterTimeWarp.OnGUI: `GUI.Toggle(new Rect(scale \* y, x, ...), windowOpen,
buttonContent, skin.button)`; its source read), which a UI theme's panel does
not keep, and in every scene its OnGUI runs in, the loading between scenes
too. Here a copy of the panel's MET button (its sprites, states and theme;
the panel read with UnityPy from sharedassets7), square, stands at the end of
the warp row: as high as the row, as wide as the warp-to-sunrise button below
it (UIWarpToNextMorning.button) and right above it, showing the mod's arrow
and opening the mod's window (BetterTimeWarp.UIOpen). It keeps one place on
the screen: at the end of the warp row while the panel is unfolded, at the
end of the MET row while it is folded, so that the sunrise extension, which
shows only while the panel is unfolded, slides out from under it; the
extension's top right corner is squared to join it. The mod's own IMGUI
button is not drawn while the copy stands (a transpiler routes its
GUI.Toggle through Toggle), nor where there is no time panel; elsewhere it
stays, right of the WARP label (Place). Where the mod's own settings switch the
mod or its drop-down button off, no copy stands either (ModDrawsButton).

### constant `ReDefinition.Flight.TimeWarpButton.ModType`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L35)

Better Time Warp's main class, by its full name.

### constant `ReDefinition.Flight.TimeWarpButton.Gap`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L37)

Between the label and the button, in KSP's UI units.

### field `ReDefinition.Flight.TimeWarpButton.Replaced`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L40)

The copy in the time panel stands: the mod's own button is not drawn.

### field `ReDefinition.Flight.TimeWarpButton.Coming`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L43)

The copy is being made in this scene (TimeWarpBar.Start): the mod's toolbar
button is hidden from then on, not only once it stands.

### field `ReDefinition.Flight.TimeWarpButton.label`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Flight.TimeWarpButton.lookedAt`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L46)

The warp row's label once found, when it was last looked for, and how many of the mod's two calls Route routed.

### field `ReDefinition.Flight.TimeWarpButton.routed`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L47)

(with the comment of the run above)

### property `ReDefinition.Flight.TimeWarpButton.Routed`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L51)

Whether the mod's own button is drawn through Toggle, which hides it while
the copy stands: without that, a copy would stand beside it.

### property `ReDefinition.Flight.TimeWarpButton.Installed`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L57)

Whether Better Time Warp is loaded.

### constant `ReDefinition.Flight.TimeWarpButton.ToolbarNamespace`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L64)

The namespace the mod registers its toolbar button with in ToolbarControl
(BetterTimeWarp.MODID; its source read).

### method `ReDefinition.Flight.TimeWarpButton.Awake`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L68)

Where Better Time Warp is loaded: its toolbar button hidden while the copy stands, and its OnGUI routed through
Toggle and Place.

### method `ReDefinition.Flight.TimeWarpButton.Route(IEnumerable<CodeInstruction>)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L94)

The mod's GUI.Toggle through Toggle, and the Rect built right before it
through Place -- both or neither: the toggle routed without its Rect would
draw the button where the mod put it, hidden only where the copy stands.

### method `ReDefinition.Flight.TimeWarpButton.Toggle(Rect,bool,GUIContent,GUIStyle)`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L125)

The mod's GUI.Toggle: not drawn while the copy stands, nor while loading or where there is no time panel; else
drawn as the mod draws it.

### method `ReDefinition.Flight.TimeWarpButton.Place(float,float,float,float)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L137)

Right of the label's text, centred on it, in screen pixels from the top left
as IMGUI counts them; the mod's own place where it is not found.

### method `ReDefinition.Flight.TimeWarpButton.ModDrawsButton`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L155)

Whether the mod draws its drop-down button in this game: its OnGUI returns at
once where its "Mod Enabled?" is off, and draws no button where "Hide the
dropdown button in the flight scene?" is on -- at the space centre too
(BTWCustomParams.enabled, hideDropdownButtonInFlight, read in OnGUI from
HighLogic.CurrentGame.Parameters; its source read). Where they cannot be read,
as it draws by default.

### constant `ReDefinition.Flight.TimeWarpButton.ParamsType`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L187)

The mod's settings class, by its full name; that type and its two switches once looked up; whether they were.

### field `ReDefinition.Flight.TimeWarpButton.paramsType`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L188)

(with the comment of the run above)

### field `ReDefinition.Flight.TimeWarpButton.paramEnabled, paramHidden`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L189)

(with the comment of the run above)

### field `ReDefinition.Flight.TimeWarpButton.paramsResolved`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L190)

(with the comment of the run above)

### method `ReDefinition.Flight.TimeWarpButton.Label`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpButton.cs#L193)

The warp row's label, looked for again a second after it was not found.

