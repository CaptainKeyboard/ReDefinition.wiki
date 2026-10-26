# src/Probe/DownloadProbe.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs)

## class `ReDefinition.Probe.DownloadProbe`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs#L22)

-redefinitionProbeDownloads chooses a technique whose files are missing, as the player does. The probe
shoots the dialog it opens and clicks its button. It takes the technique once the files are in place, and
leaves it as it was where the dialog is cancelled. It runs for XeSS frame generation (cancelled), DLSS as the
upscaler (NVIDIA's files), XeSS as the upscaler (Intel's) and DLSS frame generation on an RTX 30
(the package from the zip in KSP's folder). The click on "Accept and download" is the player's
acceptance of the vendors' licences: the probe runs only where its caller asked for it.

### constant `ReDefinition.Probe.DownloadProbe.Timeout`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs#L25)

The longest wait for one download or install to end, in seconds.

### method `ReDefinition.Probe.DownloadProbe.Run(string,string)`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs#L29)

The run: the Display page shot before, each technique chosen in turn with its dialogs' buttons clicked, and
the buttons' states and the page shot after.

### method `ReDefinition.Probe.DownloadProbe.LogButtons(string,ModuleSetting[])`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs#L51)

Each button of the two technique rows: greyed out and why, waiting for files, or ready.

### method `ReDefinition.Probe.DownloadProbe.Choose(string,string,string,ModuleSetting,string,string[])`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs#L73)

Chooses the value as the window's button does: the way to its files, then the continuation. The
clicks are the dialogs' buttons in the order they come.

### method `ReDefinition.Probe.DownloadProbe.WindowShots(string,string)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs#L110)

The Display page, top and bottom.

### method `ReDefinition.Probe.DownloadProbe.ClickButton(string)`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/DownloadProbe.cs#L125)

Clicks the first active button whose label holds the text; false where there is none.

