# src/Bridges/ScreenRecordingBridge.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ScreenRecordingBridge.cs)

### class `ReDefinition.Bridges.ScreenRecordingBridge`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ScreenRecordingBridge.cs#L10)

The proxy's screen recording (ScreenRecorder.h): what the monitor shows, frame by
frame, the frames frame generation makes included, into ReDefinitionCaptures beside
KSP\_x64.exe. A proxy without the exports makes both calls report that.

### constant `ReDefinition.Bridges.ScreenRecordingBridge.Proxy`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ScreenRecordingBridge.cs#L13)

The proxy's file name, as the DllImports below resolve it in this process.

### method `ReDefinition.Bridges.ScreenRecordingBridge.KspRecordScreen(int,int)`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ScreenRecordingBridge.cs#L16)

Starts a recording of that many frames, with dumps not 0 the input dump too; 0 where one already runs.

### method `ReDefinition.Bridges.ScreenRecordingBridge.KspRecordScreenState(StringBuilder,int)`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ScreenRecordingBridge.cs#L20)

The recording's state as text; its length.

### method `ReDefinition.Bridges.ScreenRecordingBridge.Start(int,bool)`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ScreenRecordingBridge.cs#L25)

False where a recording runs or the proxy has none. With dumps, frame
generation's input dump beside it.

### method `ReDefinition.Bridges.ScreenRecordingBridge.State`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ScreenRecordingBridge.cs#L38)

What the recording is doing, as the proxy says, or that the proxy has no recording.

