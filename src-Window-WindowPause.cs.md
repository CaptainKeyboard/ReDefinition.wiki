# src/Window/WindowPause.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs)

### class `ReDefinition.Window.WindowPause`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L40)

The pause button at the top of the settings window: while it is on and the
window is open, game time stands still.

In flight, map view included, the pause is KSP's own (FlightDriver.SetPause,
as Parallax pauses while it rebuilds its scatter). In the space centre and
the tracking station game time runs as well: Planetarium advances it in
FixedUpdate, by the fixed step times TimeWarp's rate (decompiled), and there
is no FlightDriver. There Unity's time scale goes to 0, which stops the fixed
steps, and comes back through TimeWarp.SetRate with its current rate, as
FlightDriver does when it unpauses.

Closing the window lets the game run again, and opening it holds it anew --
unless KSP's own pause menu stands in flight, which is a pause of the
player's own and stays.

The button sits in the window's title row. The title is a child object of
the dialog's window named Title (PopupDialog.SetPopupData, decompiled), so
the button is moved there once the dialog stands: in the row where it
belongs, and out of the window's vertical layout, which would give it a
row of its own.

Not in the main menu and the editors, where no game time runs. The choice
is one of ReDefinition's own settings, so it is there again at the next
opening.

The button carries a symbol rather than a word: two bars while the flight
runs, a triangle while this window holds it. Both are drawn here into a
texture, which needs no file and no glyph the game's font may not have.
The symbol is an image on top of a plain button of the window's skin, not
the button's own sprite: DialogGUIButton.Create puts a sprite in place of
the button's background and swaps it for the skin's on hover, press and
disable (SpriteState, decompiled), which hid the symbol on hover.

### constant `ReDefinition.Window.WindowPause.IconSize`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L43)

The symbol's texture size, the button's size, both in pixels.

### constant `ReDefinition.Window.WindowPause.ButtonSize`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L44)

(with the comment of the run above)

### constant `ReDefinition.Window.WindowPause.TitleInset`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L46)

From the right edge of the title row.

### field `ReDefinition.Window.WindowPause.Glyph`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L49)

The symbol's colour, a light grey.

### field `ReDefinition.Window.WindowPause.pauseSymbol`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L52)

The two symbols, drawn on first use.

### field `ReDefinition.Window.WindowPause.playSymbol`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Window.WindowPause.button`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L56)

What was last built, for the move into the title row.

### field `ReDefinition.Window.WindowPause.symbol`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Window.WindowPause.holding`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L61)

Whether this window is holding the game, and whether through the
time scale rather than FlightDriver.

### field `ReDefinition.Window.WindowPause.byTimeScale`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L62)

(with the comment of the run above)

### property `ReDefinition.Window.WindowPause.Wanted`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L65)

Whether the player's setting asks for the pause while the window is open.

### property `ReDefinition.Window.WindowPause.Possible`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L76)

Where game time runs: in flight, and in the space centre and the
tracking station.

### property `ReDefinition.Window.WindowPause.FlightRunsBehind`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L88)

A flight runs behind the window and is not held: the window is drawn
see-through only then (WindowBackdrop).

### method `ReDefinition.Window.WindowPause.Refresh`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L94)

The window opened, or the switch was flipped while it stands.

### method `ReDefinition.Window.WindowPause.Release`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L109)

The window closed, the scene changed, or the switch went off.

### property `ReDefinition.Window.WindowPause.PauseMenuStands`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L129)

Whether KSP's own pause menu is open.

### method `ReDefinition.Window.WindowPause.Hold`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L145)

Holds game time: KSP's pause in flight, Unity's time scale at 0 elsewhere.

### method `ReDefinition.Window.WindowPause.Button`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L155)

The pause button for the window's content, with the symbol for what a click does.

### method `ReDefinition.Window.WindowPause.PlaceInTitleRow(PopupDialog)`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L168)

Into the title row, once the dialog's objects stand. Anchored to the
right of the title itself, so it keeps the row whatever the window's
width and the UI's scale are.

### method `ReDefinition.Window.WindowPause.CenterSymbol`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L202)

In the middle of the button, and not in the way of its clicks.

### method `ReDefinition.Window.WindowPause.Symbol`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L227)

The symbol is drawn with the window, so the button shows what a click
does: the bars where the window does not hold the flight, the triangle
where it does. Read from the choice, not from `holding`: the button is
built before the window takes hold.

### method `ReDefinition.Window.WindowPause.Toggle`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L233)

Flips the player's setting, holds or releases at once, and shows the new symbol.

### method `ReDefinition.Window.WindowPause.Pause`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L256)

The two bars, drawn once.

### method `ReDefinition.Window.WindowPause.Play`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L274)

The triangle, drawn once.

### method `ReDefinition.Window.WindowPause.Blank`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L292)

A transparent texture of the symbol's size.

### method `ReDefinition.Window.WindowPause.Finished(Texture2D,string)`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowPause.cs#L303)

Names the texture and has it filtered bilinearly.

