# src/Probe/DownloadProbe.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs)

### class `ReDefinition.Probe.DownloadProbe`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs#L19)

-redefinitionProbeDownloads: choosing a technique whose files are missing, as the player does -- the
dialog it opens (shot), its button clicked, the technique taken once the files are in place, and
left as it was where the dialog is cancelled -- for XeSS frame generation (cancelled), DLSS as the
upscaler (NVIDIA's files), XeSS as the upscaler (Intel's) and DLSS frame generation on an RTX 30
(the package from the zip in KSP's folder). The click on "Accept and download" is the player's
acceptance of the vendors' licences: the probe runs only where its caller asked for it.

### constant `ReDefinition.Probe.DownloadProbe.Timeout`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs#L22)

The longest wait for one download or install to end, in seconds.

### method `ReDefinition.Probe.DownloadProbe.Run(string,string)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs#L26)

The run: the Display page shot before, each technique chosen in turn with its dialogs' buttons clicked, and
the buttons' states and the page shot after.

### method `ReDefinition.Probe.DownloadProbe.LogButtons(string,ModuleSetting[])`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs#L48)

Each button of the two technique rows: greyed out and why, waiting for files, or ready.

### method `ReDefinition.Probe.DownloadProbe.Choose(string,string,string,ModuleSetting,string,string[])`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs#L70)

Chooses the value as the window's button does: the way to its files, then the continuation. The
clicks are the dialogs' buttons in the order they come.

### method `ReDefinition.Probe.DownloadProbe.WindowShots(string,string)`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs#L107)

The Display page, top and bottom.

### method `ReDefinition.Probe.DownloadProbe.ClickButton(string)`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs#L122)

Clicks the first active button whose label holds the text; false where there is none.

