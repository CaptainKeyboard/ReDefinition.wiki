# src/Core/CaptureFolder.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CaptureFolder.cs)

### class `ReDefinition.Core.CaptureFolder`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CaptureFolder.cs#L8)

Where the probes, tests and dumps write their files: ReDefinitionCaptures beside
KSP\_x64.exe, and in it a folder of their own, never the folder itself.

### property `ReDefinition.Core.CaptureFolder.Root`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CaptureFolder.cs#L11)

ReDefinitionCaptures beside KSP\_x64.exe, the folder every capture folder lies in.

### field `ReDefinition.Core.CaptureFolder.run`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CaptureFolder.cs#L17)

This session's folder once Run has named it; null until the first file asks for it.

### property `ReDefinition.Core.CaptureFolder.Run`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CaptureFolder.cs#L21)

This KSP session's folder, &lt;time&gt;-run, made at the first file: the files that
belong to no measurement of their own folder go here.

