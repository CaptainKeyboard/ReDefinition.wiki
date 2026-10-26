# src/Hud/Panel/FlightPanelEditor.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs)

## class `ReDefinition.Hud.Panel.FlightPanelEditor`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L19)

The window the flight panel's pencil opens. It shows the profile of the tab shown,
with its name, its readouts in order (each up, down or out) and every other
readout to add, by group. It also offers a new profile, removing one, and the defaults. Made
of KSP's dialog parts (PopupDialog, MultiOptionDialog), so that a UI theme
themes it as it themes KSP's. A change takes effect at once in the tabs and
is saved (FlightProfiles.Save). The window is made anew after each, above
the panel. A new profile's tab opens (FlightPanel.Refresh). While it is open, the
keyboard does not steer the vessel (a control lock), so that typing a name
does not stage it.

### constant `ReDefinition.Hud.Panel.FlightPanelEditor.Width`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L22)

The window's width and a row's height; the window shown, null while closed; the profile it edits, by its index.

### constant `ReDefinition.Hud.Panel.FlightPanelEditor.RowHeight`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L23)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightPanelEditor.shown`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightPanelEditor.editing`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightPanelEditor.Place`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L27)

Above the flight panel, at the bottom left.

### constant `ReDefinition.Hud.Panel.FlightPanelEditor.Lock`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L30)

Keys typed into its name field go to the field, not to the vessel's
controls: staging is on the space bar.

### method `ReDefinition.Hud.Panel.FlightPanelEditor.Open(int)`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L33)

Opens the window on that profile.

### field `ReDefinition.Hud.Panel.FlightPanelEditor.renamed`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L40)

A name typed but not yet saved.

### method `ReDefinition.Hud.Panel.FlightPanelEditor.Close`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L43)

Closes the window, saving a name typed, and lets go of the keyboard.

### method `ReDefinition.Hud.Panel.FlightPanelEditor.Tick`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L54)

The lock let go where the window went another way than its Close: KSP
dismisses popups as a scene ends.

### method `ReDefinition.Hud.Panel.FlightPanelEditor.Show`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L62)

Makes the window anew for the profile edited, where it stood and scrolled as far, and holds the keyboard.

### method `ReDefinition.Hud.Panel.FlightPanelEditor.Title(Readout)`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L162)

As the panel titles it.

### method `ReDefinition.Hud.Panel.FlightPanelEditor.Move(FlightProfile,int,int)`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L168)

Moves the readout `by` places up or down the profile.

### method `ReDefinition.Hud.Panel.FlightPanelEditor.Remove(FlightProfile,int)`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L179)

Takes the readout out of the profile.

### method `ReDefinition.Hud.Panel.FlightPanelEditor.Add(FlightProfile,string)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L187)

Adds the readout at the profile's end.

### method `ReDefinition.Hud.Panel.FlightPanelEditor.NewProfile`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L194)

A new profile of the player's own, numbered after the others, and opened in the window.

### method `ReDefinition.Hud.Panel.FlightPanelEditor.Deletable(DialogGUIButton,FlightProfile)`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L203)

Only a profile of the player's own can go: the six shipped ones, one per
situation, stay.

### method `ReDefinition.Hud.Panel.FlightPanelEditor.Delete(FlightProfile)`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L211)

Deletes a profile of the player's own; the built-in ones stay.

### method `ReDefinition.Hud.Panel.FlightPanelEditor.Defaults`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L220)

The built-in profiles as shipped.

### method `ReDefinition.Hud.Panel.FlightPanelEditor.Changed`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanelEditor.cs#L236)

Saved, the tabs built anew, and the window made again.

