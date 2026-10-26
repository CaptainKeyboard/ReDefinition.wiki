# src/Window/Controls/KspAxes.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs)

## class `ReDefinition.Window.KspAxes`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L20)

KSP's joystick and gamepad axes, as its input screen lists them
(InputSettings.xml in sharedassets3.assets): the flight controls, the four
custom axes, the wheels, EVA and the camera. The mouse wheel is the one
static AxisBinding left out: its scale is a setting of its own (KSP.cfg,
mouseWheelSensitivity), as in KSP's own screen.

An AxisBinding holds a primary and a secondary AxisBinding\_Single: the axis
bound (idTag "joy&lt;device&gt;.&lt;axis&gt;", the controller's name, device and axis
index), whether it is inverted, its sensitivity and its deadzone. The window
edits copies, made and written the way KSP's own screen does it -- through
the binding's ConfigNode (SettingsInputBinding.SetupAxis and OnAccept).

### field `ReDefinition.Window.KspAxes.Axis.Name`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L26)

The GameSettings field (or AXIS\_CUSTOM[i].axisBinding), the title in the game's language, and the group.

### field `ReDefinition.Window.KspAxes.Axis.Title`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Window.KspAxes.Axis.Group`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Window.KspAxes.Axis.Get`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L30)

The AxisBinding as GameSettings holds it now.

### field `ReDefinition.Window.KspAxes.axes`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L34)

The axes once listed.

### method `ReDefinition.Window.KspAxes.All`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L37)

In the order and groups of KSP's input screen, with its titles.

### method `ReDefinition.Window.KspAxes.Add(string,int,string)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L74)

Adds a static AxisBinding of GameSettings by its field name; one KSP lacks is warned about and left out.

### method `ReDefinition.Window.KspAxes.Title(int,string)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L93)

KSP's text of that number, in the game's language; the fallback where it has none.

### method `ReDefinition.Window.KspAxes.Copy(AxisBinding)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L108)

A copy, as KSP's own screen makes one.

### method `ReDefinition.Window.KspAxes.Write(AxisBinding,AxisBinding)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L119)

The copy written into the binding KSP holds, as KSP's screen does it.

### method `ReDefinition.Window.KspAxes.Same(AxisBinding,AxisBinding)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L128)

Whether two bindings hold the same, as their config nodes say.

### field `ReDefinition.Window.KspAxes.defaults`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L139)

The shipped bindings by axis name, read once.

### method `ReDefinition.Window.KspAxes.Default(Axis)`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L142)

What KSP ships for every axis (KspShipped), copied.

## class `ReDefinition.Window.KspAxes.Axis`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspAxes.cs#L23)

One of KSP's axes: its field, its title and its group in the Axes tab.

