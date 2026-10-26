# src/Window/AxisCapture.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs)

### class `ReDefinition.Window.AxisCapture`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L16)

Taking an axis from the player, as KSP's own input screen does it
(SettingsInputBinding.SetupAxis and Update, decompiled): KSP's input
manager defines the axes "joy&lt;device&gt;.&lt;axis&gt;" for 11 devices and 20 axes
each; their values are noted when listening starts, and the first axis that
moves more than half its range away from where it stood is taken. Escape
cancels.

While it listens, KSP's controls are locked, so that the stick moved does
not fly the vessel on the way.

### constant `ReDefinition.Window.AxisCapture.LockId`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L20)

The control lock's id, the devices and axes per device KSP's input manager defines, and how far an axis must
move to be taken.

### constant `ReDefinition.Window.AxisCapture.Devices`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L21)

(with the comment of the run above)

### constant `ReDefinition.Window.AxisCapture.AxesPerDevice`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L22)

(with the comment of the run above)

### constant `ReDefinition.Window.AxisCapture.Threshold`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L23)

(with the comment of the run above)

### struct `ReDefinition.Window.AxisCapture.Taken`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L26)

The axis taken, as KSP's binding holds it.

### field `ReDefinition.Window.AxisCapture.Taken.IdTag`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L29)

"joy&lt;device&gt;.&lt;axis&gt;", the controller's name, and the device's and the axis's index.

### field `ReDefinition.Window.AxisCapture.Taken.Device`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Window.AxisCapture.Taken.DeviceIndex`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Window.AxisCapture.Taken.AxisIndex`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Window.AxisCapture.listening`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L37)

The row listening (null for none), what it does with the axis taken, whether it can still be seen, every axis's
value as listening started, and whether the lock is set.

### field `ReDefinition.Window.AxisCapture.take`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Window.AxisCapture.shown`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Window.AxisCapture.start`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Window.AxisCapture.locked`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L41)

(with the comment of the run above)

### method `ReDefinition.Window.AxisCapture.Listening(string)`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L44)

Whether that row is listening.

### method `ReDefinition.Window.AxisCapture.Start(string,Action<Taken>,Func<bool>)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L51)

`shown`: whether the row can still be seen; it stops listening where it
cannot, or where a text field takes the keyboard (as KeyCapture).

### method `ReDefinition.Window.AxisCapture.Stop`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L68)

Stops listening and lets go of KSP's controls.

### method `ReDefinition.Window.AxisCapture.Poll`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L77)

From the add-on's Update, every frame.

### method `ReDefinition.Window.AxisCapture.Read(int,int)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L126)

An axis KSP's input manager does not define reads as still.

### method `ReDefinition.Window.AxisCapture.DeviceName(int)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L139)

As KSP names it: the controller's name trimmed, or "Joystick &lt;n&gt;".

### method `ReDefinition.Window.AxisCapture.Lock`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L157)

Set again where KSP cleared every lock meanwhile (the flight UI's
docking mode, the pause menus: InputLockManager.ClearControlLocks).

### method `ReDefinition.Window.AxisCapture.Unlock`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AxisCapture.cs#L165)

Takes the control lock back where it is set.

