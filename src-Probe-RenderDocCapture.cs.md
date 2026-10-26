# src/Probe/RenderDocCapture.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs)

### class `ReDefinition.Probe.RenderDocCapture`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L17)

RenderDoc's in-application API, where KSP was started under RenderDoc
(tools/renderdoc\_probe.ps1): the scene probe takes a frame capture in the middle
of its camera move, to look at Unity's motion vector pass draw by draw. Nothing
where renderdoc.dll is not in the process.

renderdoc\_app.h (RenderDoc 1.x): RENDERDOC\_GetAPI(eRENDERDOC\_API\_Version\_1\_1\_2,
&api) hands out a table of function pointers, of which SetCaptureFilePathTemplate
is the twelfth, TriggerCapture the sixteenth and TriggerMultiFrameCapture the
twenty-third.

### constant `ReDefinition.Probe.RenderDocCapture.Version112`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L20)

eRENDERDOC\_API\_Version\_1\_1\_2, and the entries' places in the table it hands out (counted from 0).

### constant `ReDefinition.Probe.RenderDocCapture.SetCaptureFilePathTemplateIndex`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L21)

(with the comment of the run above)

### constant `ReDefinition.Probe.RenderDocCapture.TriggerCaptureIndex`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L22)

(with the comment of the run above)

### constant `ReDefinition.Probe.RenderDocCapture.TriggerMultiFrameCaptureIndex`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L23)

(with the comment of the run above)

### delegate `ReDefinition.Probe.RenderDocCapture.GetApi`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L26)

RENDERDOC\_GetAPI: 1 where the version is served, with the table in api.

### delegate `ReDefinition.Probe.RenderDocCapture.SetPathTemplate`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L28)

SetCaptureFilePathTemplate: where the captures go, the path and file name's start.

### delegate `ReDefinition.Probe.RenderDocCapture.Trigger`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L30)

TriggerCapture: the next frame captured.

### delegate `ReDefinition.Probe.RenderDocCapture.TriggerMulti`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L32)

TriggerMultiFrameCapture: the next frames captured, this many.

### field `ReDefinition.Probe.RenderDocCapture.trigger`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L35)

The two capture entries, null where RenderDoc is not in the process; and whether Look has run.

### field `ReDefinition.Probe.RenderDocCapture.triggerMulti`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Probe.RenderDocCapture.looked`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L37)

(with the comment of the run above)

### property `ReDefinition.Probe.RenderDocCapture.Available`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L40)

Whether RenderDoc is in the process and serves the API.

### method `ReDefinition.Probe.RenderDocCapture.Look`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L51)

Finds renderdoc.dll in the process once, takes the capture entries from its API and points its captures
into the run's capture folder.

### method `ReDefinition.Probe.RenderDocCapture.Capture(string)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L74)

The next frame, captured whole.

### method `ReDefinition.Probe.RenderDocCapture.CaptureFrames(uint,string)`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L84)

The next frames, each captured whole: which frame a single trigger takes is
the next one RenderDoc starts, one either side of the caller's.

### method `ReDefinition.Probe.RenderDocCapture.GetModuleHandle(string)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L93)

The handle of a DLL already loaded into the process, zero where it is not.

### method `ReDefinition.Probe.RenderDocCapture.GetProcAddress(IntPtr,string)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/RenderDocCapture.cs#L97)

The address of a DLL's exported function.

