# src/Window/SettingsWindow/SettingsWindow.Axes.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs)

## class `ReDefinition.Window.SettingsWindow`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L16)

The Axes tab: KSP's joystick and gamepad axes (KspAxes), each with its
primary and its secondary binding.
A binding holds the axis bound, set by moving it
(AxisCapture), whether it is inverted, its sensitivity and its deadzone,
as KSP's own input screen shows them (SettingsInputAxis). The rows edit
copies; Apply writes them into KSP's bindings and KSP saves its settings.

### constant `ReDefinition.Window.SettingsWindow.AxisSideWidth`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L19)

The widths of an axis row's columns: the Primary/Secondary label, the bind button, a slider and its value.

### constant `ReDefinition.Window.SettingsWindow.AxisButtonWidth`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L20)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.AxisSliderWidth`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L21)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.AxisValueWidth`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L22)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.axisPending`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L25)

The copies edited, by axis name, until Apply.

### method `ReDefinition.Window.SettingsWindow.AxisRows`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L28)

The tab's rows: a hint, then the axes in folds by their group, each with its two sides under column captions.

### method `ReDefinition.Window.SettingsWindow.AxisChanged(KspAxes.Axis)`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L68)

Whether the axis's copy differs from KSP's binding.

### method `ReDefinition.Window.SettingsWindow.GroupAxisTitles(string)`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L75)

The column captions stand wherever an axis of their group is found.

### method `ReDefinition.Window.SettingsWindow.ShownSide(KspAxes.Axis,bool)`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L84)

What the row shows: the copy edited, or KSP's binding as it stands.

### method `ReDefinition.Window.SettingsWindow.EditedSide(KspAxes.Axis,bool)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L93)

The copy to change, made on the first change.

### constant `ReDefinition.Window.SettingsWindow.AxisListeningText`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L106)

What the bind button shows while it listens.

### method `ReDefinition.Window.SettingsWindow.AxisSide(KspAxes.Axis,bool)`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L109)

One side of an axis: the bind button and its clear, invert, sensitivity and deadzone, each over the copy.

### method `ReDefinition.Window.SettingsWindow.SensitivityShown(AxisBinding_Single)`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L195)

The sensitivity as the slider shows it, from 0 (KSP's least) to 1 (its most).

### method `ReDefinition.Window.SettingsWindow.Number(float)`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L202)

A slider's value with two decimals.

### method `ReDefinition.Window.SettingsWindow.ApplyAxes`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L209)

The copies that differ from KSP's bindings, written into them; true where
one was, for KSP's save at the end of Apply.

### method `ReDefinition.Window.SettingsWindow.ResetAxes`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Axes.cs#L236)

Reset to defaults: every axis to what KSP ships. Filled in only.

