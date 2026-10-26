# src/Probe/VendorProbe.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs)

### class `ReDefinition.Probe.VendorProbe`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L23)

The vendors' own checks of the inputs, driven by the scene probe
(-redefinitionProbeVendor): their debug visualizations answer hotkeys, and
draw into the frames that go to the screen, which the proxy's desktop
recording takes. Needs NVIDIA's development DLLs in the proxy's
streamlineDirectory and dlssDirectory, and vendorDiagnostics=1.

DLSS frame generation's visualization: ctrl+shift+v on and off, F5 to the next
mode -- application inputs, motion vector resampling, clip to previous clip
matrix, depth and motion vector alignment, UI hints (DLSS-FG Programming Guide,
Debug Visualization). DLSS's and Ray Reconstruction's overlay of their inputs:
ctrl+alt+F12 through its layers (DLSS Programming Guide 8.2, DLSS-RR
Integration Guide 8.1). Streamline's buffer visualizer: ctrl+shift+Insert on and
off, ctrl+shift+End to the next view (Debugging - SL ImGUI).

### constant `ReDefinition.Probe.VendorProbe.Argument`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L26)

The command-line switch that starts these checks in the scene probe.

### constant `ReDefinition.Probe.VendorProbe.Control`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L29)

Windows virtual-key codes of the keys the checks press.

### constant `ReDefinition.Probe.VendorProbe.Shift`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L30)

(with the comment of the run above)

### constant `ReDefinition.Probe.VendorProbe.Alt`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L31)

(with the comment of the run above)

### constant `ReDefinition.Probe.VendorProbe.KeyV`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L32)

(with the comment of the run above)

### constant `ReDefinition.Probe.VendorProbe.F5`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.Probe.VendorProbe.F12`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L34)

(with the comment of the run above)

### constant `ReDefinition.Probe.VendorProbe.Insert`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L35)

(with the comment of the run above)

### constant `ReDefinition.Probe.VendorProbe.End`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Probe.VendorProbe.FrameGenerationModes`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L39)

Modes cycled, with room for more than each guide lists.

### constant `ReDefinition.Probe.VendorProbe.OverlayLayers`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L40)

(with the comment of the run above)

### constant `ReDefinition.Probe.VendorProbe.StreamlineViews`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L41)

(with the comment of the run above)

### constant `ReDefinition.Probe.VendorProbe.RecordedFrames`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L42)

(with the comment of the run above)

### property `ReDefinition.Probe.VendorProbe.Requested`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L45)

Whether KSP was started with the switch.

### method `ReDefinition.Probe.VendorProbe.Run(Func<string,IEnumerator>)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L57)

Each state shown: recorded while the camera moves (the motion vector and
matrix tests need motion), then the next.

### method `ReDefinition.Probe.VendorProbe.Checks(Func<string,IEnumerator>)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L77)

The run itself: a plain recording, then each DLSS-FG mode, each DLSS overlay layer and each Streamline view.

### method `ReDefinition.Probe.VendorProbe.Record(string,Func<string,IEnumerator>)`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L109)

One state recorded under its name: the desktop recording runs while the camera moves, then waits until it is saved.

### method `ReDefinition.Probe.VendorProbe.Press(ushort[])`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L132)

A key combination, pressed, held for a few frames and let go, through
Windows' input queue: the DLLs read it as the player's. A press let go
within the same frame goes unseen by them.

### method `ReDefinition.Probe.VendorProbe.KspInFront`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L159)

Whether the window in front belongs to this process.

### method `ReDefinition.Probe.VendorProbe.Key(ushort,bool)`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L169)

One keyboard INPUT for SendInput: the virtual key down, or up with KEYEVENTF\_KEYUP.

### struct `ReDefinition.Probe.VendorProbe.KeyboardInput`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L179)

KEYBDINPUT, laid out as Windows declares it.

### field `ReDefinition.Probe.VendorProbe.KeyboardInput.VirtualKey`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L183)

The virtual key, the unused scan code, the KEYEVENTF flags, the time stamp (0: the system sets it) and extra data.

### field `ReDefinition.Probe.VendorProbe.KeyboardInput.Scan`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L184)

(with the comment of the run above)

### field `ReDefinition.Probe.VendorProbe.KeyboardInput.Flags`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L185)

(with the comment of the run above)

### field `ReDefinition.Probe.VendorProbe.KeyboardInput.Time`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L186)

(with the comment of the run above)

### field `ReDefinition.Probe.VendorProbe.KeyboardInput.ExtraInfo`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L187)

(with the comment of the run above)

### struct `ReDefinition.Probe.VendorProbe.Input`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L191)

INPUT with the union as large as its largest member, MOUSEINPUT.

### field `ReDefinition.Probe.VendorProbe.Input.Type`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L195)

INPUT\_KEYBOARD (1), and the keyboard member at the union's offset on 64-bit Windows.

### field `ReDefinition.Probe.VendorProbe.Input.Keyboard`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L196)

(with the comment of the run above)

### method `ReDefinition.Probe.VendorProbe.SendInput(uint,Input[],int)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L200)

Puts key events into Windows' input queue, as if the player typed them.

### method `ReDefinition.Probe.VendorProbe.GetForegroundWindow`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L204)

The window that currently receives keyboard input.

### method `ReDefinition.Probe.VendorProbe.GetWindowThreadProcessId(IntPtr,uint)`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L208)

The process that owns a window, to tell whether the window in front is KSP's.

### method `ReDefinition.Probe.VendorProbe.SetForegroundWindow(IntPtr)`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L212)

Brings a window to the front, so that the sent keys reach it.

