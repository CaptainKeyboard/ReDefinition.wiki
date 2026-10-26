# src/Flight/Panel/FlightPanelEditor.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs)

### class `ReDefinition.Flight.Panel.FlightPanelEditor`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L18)

The window the flight panel's pencil opens: the profile of the tab shown,
with its name, its readouts in order (each up, down or out) and every other
readout to add, by group; a new profile, removing one, and the defaults. Made
of KSP's dialog parts (PopupDialog, MultiOptionDialog), so that a UI theme
themes it as it themes KSP's. A change takes effect at once in the tabs and
is saved (FlightProfiles.Save); the window is made anew after each, above
the panel; a new profile's tab opens (FlightPanel.Refresh). While it is open, the
keyboard does not steer the vessel (a control lock), so that typing a name
does not stage it.

### constant `ReDefinition.Flight.Panel.FlightPanelEditor.Width`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L21)

The window's width and a row's height; the window shown, null while closed; the profile it edits, by its index.

### constant `ReDefinition.Flight.Panel.FlightPanelEditor.RowHeight`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L22)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightPanelEditor.shown`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L23)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightPanelEditor.editing`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightPanelEditor.Place`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L26)

Above the flight panel, at the bottom left.

### constant `ReDefinition.Flight.Panel.FlightPanelEditor.Lock`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L29)

Keys typed into its name field go to the field, not to the vessel's
controls: staging is on the space bar.

### method `ReDefinition.Flight.Panel.FlightPanelEditor.Open(int)`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L32)

Opens the window on that profile.

### field `ReDefinition.Flight.Panel.FlightPanelEditor.renamed`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L39)

A name typed but not yet saved.

### method `ReDefinition.Flight.Panel.FlightPanelEditor.Close`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L42)

Closes the window, saving a name typed, and lets go of the keyboard.

### method `ReDefinition.Flight.Panel.FlightPanelEditor.Tick`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L53)

The lock let go where the window went another way than its Close: KSP
dismisses popups as a scene ends.

### method `ReDefinition.Flight.Panel.FlightPanelEditor.Show`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L61)

Makes the window anew for the profile edited, where it stood and scrolled as far, and holds the keyboard.

### method `ReDefinition.Flight.Panel.FlightPanelEditor.Title(Readout)`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L161)

As the panel titles it.

### method `ReDefinition.Flight.Panel.FlightPanelEditor.Move(FlightProfile,int,int)`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L167)

Moves the readout `by` places up or down the profile.

### method `ReDefinition.Flight.Panel.FlightPanelEditor.Remove(FlightProfile,int)`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L178)

Takes the readout out of the profile.

### method `ReDefinition.Flight.Panel.FlightPanelEditor.Add(FlightProfile,string)`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L186)

Adds the readout at the profile's end.

### method `ReDefinition.Flight.Panel.FlightPanelEditor.NewProfile`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L193)

A new profile of the player's own, numbered after the others, and opened in the window.

### method `ReDefinition.Flight.Panel.FlightPanelEditor.Deletable(DialogGUIButton,FlightProfile)`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L202)

Only a profile of the player's own can go: the six shipped ones, one per
situation, stay.

### method `ReDefinition.Flight.Panel.FlightPanelEditor.Delete(FlightProfile)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L210)

Deletes a profile of the player's own; the built-in ones stay.

### method `ReDefinition.Flight.Panel.FlightPanelEditor.Defaults`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L219)

The built-in profiles as shipped.

### method `ReDefinition.Flight.Panel.FlightPanelEditor.Changed`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanelEditor.cs#L235)

Saved, the tabs built anew, and the window made again.

