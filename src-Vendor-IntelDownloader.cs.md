# src/Vendor/IntelDownloader.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs)

## class `ReDefinition.Vendor.IntelDownloader`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L28)

The player's download of Intel's DLLs (IntelFiles) from Intel's own release
of the XeSS SDK on GitHub, as NvidiaDownloader does NVIDIA's. It is offered in the
settings window where they are missing, and started once the player has
accepted Intel's licence in the dialog below.

The download first fetches every file's bytes of the archive, by range, each into a file of its
own in the system's temporary folder. Then, on a thread of its own, it inflates and
checks every file into a partial file beside its target. It places them only when
all of them are right, all or none (NvidiaFiles.PlaceAll).
Once placed, libxess.dll takes effect at once (the proxy looks for it again as it
changes), XeSS frame generation after a restart: its DLLs are loaded as KSP
makes its swapchain.

### property `ReDefinition.Vendor.IntelDownloader.Running`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L31)

Whether a download, its check or its placing is under way: a second one is not started meanwhile.

### property `ReDefinition.Vendor.IntelDownloader.Installed`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L34)

Placed this session: the row then offers nothing more.

### field `ReDefinition.Vendor.IntelDownloader.status`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L38)

The outcome for the row; whether bytes are coming in; the bytes received (from the download's thread) and those
expected; and the progress text with the tenth of a megabyte it was made for.

### field `ReDefinition.Vendor.IntelDownloader.downloading`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Vendor.IntelDownloader.received`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Vendor.IntelDownloader.total`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Vendor.IntelDownloader.shownTenths`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Vendor.IntelDownloader.shownProgress`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L43)

(with the comment of the run above)

### property `ReDefinition.Vendor.IntelDownloader.Status`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L49)

What the settings row says below its button: the download's progress or
outcome, else the DLLs in place with their versions, null for neither. The
progress text is made anew only when its figure changes: the row asks
every frame.

### field `ReDefinition.Vendor.IntelDownloader.installedLine`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L67)

What is in place, looked at when the settings window builds its rows and
when a download ends: not each frame, which would ask the file system.

### method `ReDefinition.Vendor.IntelDownloader.Refresh`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L70)

Looks at what of Intel's files is in place, for the row's line.

### method `ReDefinition.Vendor.IntelDownloader.Folders`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L86)

Where the proxy loads each use's files from: its ini's xessDirectory and
xessFgDirectory, or next to KSP\_x64.exe.

### method `ReDefinition.Vendor.IntelDownloader.Needed`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L95)

What of Intel's files the folders lack.

### method `ReDefinition.Vendor.IntelDownloader.Purpose(bool,bool)`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L109)

What the files are for, in the dialog's and the row's words.

### method `ReDefinition.Vendor.IntelDownloader.WhenUsed(bool,bool)`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L118)

When they are used: libxess.dll at once (XessUpscaler looks for it again as
it changes), XeSS frame generation by a swapchain made after they are there.

### method `ReDefinition.Vendor.IntelDownloader.Confirm(List<IntelFiles.Item>,Action)`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L130)

The question before anything is fetched: what, from where, under which
licence -- a click away -- and that downloading accepts it.

### field `ReDefinition.Vendor.IntelDownloader.onInstalled`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L207)

What waits for the files: called when they are in place, dropped where the player cancels.

### method `ReDefinition.Vendor.IntelDownloader.Start(List<IntelFiles.Item>)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L210)

Starts the download as a coroutine on the add-on, unless one runs already.

### field `ReDefinition.Vendor.IntelDownloader.activeRangeFiles`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L218)

The download's range files, for Guarded's clean-up.

### method `ReDefinition.Vendor.IntelDownloader.Guarded(IEnumerator)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L223)

The download, ended with Finish whatever it throws: Unity stops a
coroutine that throws without running anything after it, and the button
would stay greyed out until KSP restarts.

### method `ReDefinition.Vendor.IntelDownloader.Run(List<IntelFiles.Item>)`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L244)

Fetches every file's range from the archive, then inflates, checks and places them on a thread; any failure
ends it through Finish with nothing changed.

### method `ReDefinition.Vendor.IntelDownloader.Finish(string,List<string>)`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelDownloader.cs#L395)

Ends the download: the range files deleted, the outcome logged, put on the screen and kept for the row, what is
in place looked at again, and the continuation called where the files are in place.

