# src/Window/Controls/AxisCapture.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs)

## class `ReDefinition.Window.AxisCapture`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L18)

Taking an axis from the player, as KSP's own input screen does it
(SettingsInputBinding.SetupAxis and Update, decompiled).
KSP's input manager defines the axes "joy&lt;device&gt;.&lt;axis&gt;" for 11 devices and 20 axes
each.
Their values are noted when listening starts, and the first axis that
moves more than half its range away from where it stood is taken. Escape
cancels.

While it listens, KSP's controls are locked, so that the stick moved does
not fly the vessel on the way.

### constant `ReDefinition.Window.AxisCapture.LockId`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L22)

The control lock's id, the devices and axes per device KSP's input manager defines, and how far an axis must
move to be taken.

### constant `ReDefinition.Window.AxisCapture.Devices`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L23)

(with the comment of the run above)

### constant `ReDefinition.Window.AxisCapture.AxesPerDevice`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L24)

(with the comment of the run above)

### constant `ReDefinition.Window.AxisCapture.Threshold`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Window.AxisCapture.Taken.IdTag`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L31)

"joy&lt;device&gt;.&lt;axis&gt;", the controller's name, and the device's and the axis's index.

### field `ReDefinition.Window.AxisCapture.Taken.Device`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Window.AxisCapture.Taken.DeviceIndex`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Window.AxisCapture.Taken.AxisIndex`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Window.AxisCapture.listening`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L39)

The row listening (null for none), what it does with the axis taken, whether it can still be seen, every axis's
value as listening started, and whether the lock is set.

### field `ReDefinition.Window.AxisCapture.take`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Window.AxisCapture.shown`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Window.AxisCapture.start`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Window.AxisCapture.locked`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L43)

(with the comment of the run above)

### method `ReDefinition.Window.AxisCapture.Listening(string)`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L46)

Whether that row is listening.

### method `ReDefinition.Window.AxisCapture.Start(string,Action<Taken>,Func<bool>)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L53)

`shown`: whether the row can still be seen; it stops listening where it
cannot, or where a text field takes the keyboard (as KeyCapture).

### method `ReDefinition.Window.AxisCapture.Stop`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L70)

Stops listening and lets go of KSP's controls.

### method `ReDefinition.Window.AxisCapture.Poll`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L79)

From the add-on's Update, every frame.

### method `ReDefinition.Window.AxisCapture.Read(int,int)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L128)

An axis KSP's input manager does not define reads as still.

### method `ReDefinition.Window.AxisCapture.DeviceName(int)`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L141)

As KSP names it: the controller's name trimmed, or "Joystick &lt;n&gt;".

### method `ReDefinition.Window.AxisCapture.Lock`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L159)

Set again where KSP cleared every lock meanwhile (the flight UI's
docking mode, the pause menus: InputLockManager.ClearControlLocks).

### method `ReDefinition.Window.AxisCapture.Unlock`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L167)

Takes the control lock back where it is set.

## struct `ReDefinition.Window.AxisCapture.Taken`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/AxisCapture.cs#L28)

The axis taken, as KSP's binding holds it.

