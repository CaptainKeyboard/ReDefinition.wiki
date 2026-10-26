# src/Window/SettingsWindow.Axes.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs)

### class `ReDefinition.Window.SettingsWindow`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L15)

The Axes tab: KSP's joystick and gamepad axes (KspAxes), each with its
primary and its secondary binding -- the axis bound, set by moving it
(AxisCapture), whether it is inverted, its sensitivity and its deadzone,
as KSP's own input screen shows them (SettingsInputAxis). The rows edit
copies; Apply writes them into KSP's bindings and KSP saves its settings.

### constant `ReDefinition.Window.SettingsWindow.AxisSideWidth`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L18)

The widths of an axis row's columns: the Primary/Secondary label, the bind button, a slider and its value.

### constant `ReDefinition.Window.SettingsWindow.AxisButtonWidth`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L19)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.AxisSliderWidth`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L20)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.AxisValueWidth`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.axisPending`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L24)

The copies edited, by axis name, until Apply.

### method `ReDefinition.Window.SettingsWindow.AxisRows`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L27)

The tab's rows: a hint, then the axes in folds by their group, each with its two sides under column captions.

### method `ReDefinition.Window.SettingsWindow.AxisChanged(KspAxes.Axis)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L67)

Whether the axis's copy differs from KSP's binding.

### method `ReDefinition.Window.SettingsWindow.GroupAxisTitles(string)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L74)

The column captions stand wherever an axis of their group is found.

### method `ReDefinition.Window.SettingsWindow.ShownSide(KspAxes.Axis,bool)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L83)

What the row shows: the copy edited, or KSP's binding as it stands.

### method `ReDefinition.Window.SettingsWindow.EditedSide(KspAxes.Axis,bool)`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L92)

The copy to change, made on the first change.

### constant `ReDefinition.Window.SettingsWindow.AxisListeningText`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L105)

What the bind button shows while it listens.

### method `ReDefinition.Window.SettingsWindow.AxisSide(KspAxes.Axis,bool)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L108)

One side of an axis: the bind button and its clear, invert, sensitivity and deadzone, each over the copy.

### method `ReDefinition.Window.SettingsWindow.SensitivityShown(AxisBinding_Single)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L194)

The sensitivity as the slider shows it, from 0 (KSP's least) to 1 (its most).

### method `ReDefinition.Window.SettingsWindow.Number(float)`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L201)

A slider's value with two decimals.

### method `ReDefinition.Window.SettingsWindow.ApplyAxes`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L208)

The copies that differ from KSP's bindings, written into them; true where
one was, for KSP's save at the end of Apply.

### method `ReDefinition.Window.SettingsWindow.ResetAxes`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Axes.cs#L235)

Reset to defaults: every axis to what KSP ships. Filled in only.

