# src/Hud/TimeWarpButton.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs)

## class `ReDefinition.Hud.TimeWarpButton`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L26)

Better Time Warp Continued's drop-down button as part of KSP's time panel.
The mod draws it with IMGUI at a place worked out from KSP's stock panel
(BetterTimeWarp.OnGUI: `GUI.Toggle(new Rect(scale \* y, x, ...), windowOpen,
buttonContent, skin.button)`; its source read). A UI theme's panel does
not keep that place. The mod draws it in every scene its OnGUI runs in, the loading
between scenes too. Here a copy of the panel's MET button (its sprites, states and theme;
the panel read with UnityPy from sharedassets7), square, stands at the end of
the warp row. It is as high as the row, as wide as the warp-to-sunrise button below
it (UIWarpToNextMorning.button) and right above it, showing the mod's arrow
and opening the mod's window (BetterTimeWarp.UIOpen). TimeWarpBar keeps it in
its place. The mod's own IMGUI button is not drawn while the copy stands
(Toggle), nor where there is no time panel. Where the mod's own settings switch
the mod or its drop-down button off, no copy stands either (ModDrawsButton).

### constant `ReDefinition.Hud.TimeWarpButton.ModType`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L30)

Better Time Warp's main class, by its full name.

### constant `ReDefinition.Hud.TimeWarpButton.Gap`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L32)

Between the label and the button, in KSP's UI units.

### field `ReDefinition.Hud.TimeWarpButton.Replaced`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L35)

The copy in the time panel stands: the mod's own button is not drawn.

### field `ReDefinition.Hud.TimeWarpButton.Coming`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L38)

The copy is being made in this scene (TimeWarpBar.Start): the mod's toolbar
button is hidden from then on, not only once it stands.

### field `ReDefinition.Hud.TimeWarpButton.label`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Hud.TimeWarpButton.lookedAt`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L41)

The warp row's label once found, when it was last looked for, and how many of the mod's two calls Route routed.

### field `ReDefinition.Hud.TimeWarpButton.routed`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L42)

(with the comment of the run above)

### property `ReDefinition.Hud.TimeWarpButton.Routed`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L46)

Whether the mod's own button is drawn through Toggle, which hides it while
the copy stands: without that, a copy would stand beside it.

### property `ReDefinition.Hud.TimeWarpButton.Installed`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L52)

Whether Better Time Warp is loaded.

### constant `ReDefinition.Hud.TimeWarpButton.ToolbarNamespace`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L59)

The namespace the mod registers its toolbar button with in ToolbarControl
(BetterTimeWarp.MODID; its source read).

### method `ReDefinition.Hud.TimeWarpButton.Awake`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L63)

Where Better Time Warp is loaded: its toolbar button hidden while the copy stands, and its OnGUI routed through
Toggle and Place.

### method `ReDefinition.Hud.TimeWarpButton.Route(IEnumerable<CodeInstruction>)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L89)

The mod's GUI.Toggle through Toggle, and the Rect built right before it
through Place -- both or neither: the toggle routed without its Rect would
draw the button where the mod put it, hidden only where the copy stands.

### method `ReDefinition.Hud.TimeWarpButton.Toggle(Rect,bool,GUIContent,GUIStyle)`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L121)

The mod's GUI.Toggle, which a transpiler routes here. The button is not drawn while the copy
stands, nor while loading or where there is no time panel. Elsewhere it stays, right of the
WARP label (Place), and is drawn as the mod draws it.

### method `ReDefinition.Hud.TimeWarpButton.Place(float,float,float,float)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L133)

Right of the label's text, centred on it, in screen pixels from the top left
as IMGUI counts them; the mod's own place where it is not found.

### method `ReDefinition.Hud.TimeWarpButton.ModDrawsButton`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L151)

Whether the mod draws its drop-down button in this game. Its OnGUI returns at
once where its "Mod Enabled?" is off. It draws no button where "Hide the
dropdown button in the flight scene?" is on, at the space centre too
(BTWCustomParams.enabled, hideDropdownButtonInFlight, read in OnGUI from
HighLogic.CurrentGame.Parameters; its source read). Where they cannot be read,
it returns true, as the mod draws by default.

### constant `ReDefinition.Hud.TimeWarpButton.ParamsType`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L183)

The mod's settings class, by its full name; that type and its two switches once looked up; whether they were.

### field `ReDefinition.Hud.TimeWarpButton.paramsType`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L184)

(with the comment of the run above)

### field `ReDefinition.Hud.TimeWarpButton.paramEnabled, paramHidden`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L185)

(with the comment of the run above)

### field `ReDefinition.Hud.TimeWarpButton.paramsResolved`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L186)

(with the comment of the run above)

### method `ReDefinition.Hud.TimeWarpButton.Label`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L189)

The warp row's label, looked for again a second after it was not found.

