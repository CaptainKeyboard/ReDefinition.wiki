# src/Window/IntelDownloader.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs)

### class `ReDefinition.Window.IntelDownloader`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L27)

The player's download of Intel's DLLs (IntelFiles) from Intel's own release
of the XeSS SDK on GitHub, as NvidiaDownloader does NVIDIA's: offered in the
settings window where they are missing, and started once the player has
accepted Intel's licence in the dialog below.

First every file's bytes of the archive, by range, each into a file of its
own in the system's temporary folder; then, on a thread of its own, every
file inflated and checked into a partial file beside its target; only when
all of them are right are they placed, all or none (NvidiaFiles.PlaceAll).
libxess.dll takes effect at once -- the proxy looks for it again as it
changes --, XeSS frame generation after a restart: its DLLs are loaded as KSP
makes its swapchain.

### property `ReDefinition.Window.IntelDownloader.Running`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L30)

Whether a download, its check or its placing is under way: a second one is not started meanwhile.

### property `ReDefinition.Window.IntelDownloader.Installed`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L33)

Placed this session: the row then offers nothing more.

### field `ReDefinition.Window.IntelDownloader.status`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L37)

The outcome for the row; whether bytes are coming in; the bytes received (from the download's thread) and those
expected; and the progress text with the tenth of a megabyte it was made for.

### field `ReDefinition.Window.IntelDownloader.downloading`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Window.IntelDownloader.received`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Window.IntelDownloader.total`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Window.IntelDownloader.shownTenths`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Window.IntelDownloader.shownProgress`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L42)

(with the comment of the run above)

### property `ReDefinition.Window.IntelDownloader.Status`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L48)

What the settings row says below its button: the download's progress or
outcome, else the DLLs in place with their versions, null for neither. The
progress text is made anew only when its figure changes: the row asks
every frame.

### field `ReDefinition.Window.IntelDownloader.installedLine`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L66)

What is in place, looked at when the settings window builds its rows and
when a download ends: not each frame, which would ask the file system.

### method `ReDefinition.Window.IntelDownloader.Refresh`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L69)

Looks at what of Intel's files is in place, for the row's line.

### method `ReDefinition.Window.IntelDownloader.Folders`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L85)

Where the proxy loads each use's files from: its ini's xessDirectory and
xessFgDirectory, or next to KSP\_x64.exe.

### method `ReDefinition.Window.IntelDownloader.Needed`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L94)

What of Intel's files the folders lack.

### method `ReDefinition.Window.IntelDownloader.Purpose(bool,bool)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L108)

What the files are for, in the dialog's and the row's words.

### method `ReDefinition.Window.IntelDownloader.WhenUsed(bool,bool)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L117)

When they are used: libxess.dll at once (XessUpscaler looks for it again as
it changes), XeSS frame generation by a swapchain made after they are there.

### method `ReDefinition.Window.IntelDownloader.Confirm(List<IntelFiles.Item>,Action)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L129)

The question before anything is fetched: what, from where, under which
licence -- a click away -- and that downloading accepts it.

### field `ReDefinition.Window.IntelDownloader.onInstalled`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L206)

What waits for the files: called when they are in place, dropped where the player cancels.

### method `ReDefinition.Window.IntelDownloader.Start(List<IntelFiles.Item>)`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L209)

Starts the download as a coroutine on the add-on, unless one runs already.

### field `ReDefinition.Window.IntelDownloader.activeRangeFiles`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L217)

The download's range files, for Guarded's clean-up.

### method `ReDefinition.Window.IntelDownloader.Guarded(IEnumerator)`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L222)

The download, ended with Finish whatever it throws: Unity stops a
coroutine that throws without running anything after it, and the button
would stay greyed out until KSP restarts.

### method `ReDefinition.Window.IntelDownloader.Run(List<IntelFiles.Item>)`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L243)

Fetches every file's range from the archive, then inflates, checks and places them on a thread; any failure
ends it through Finish with nothing changed.

### method `ReDefinition.Window.IntelDownloader.Finish(string,List<string>)`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/IntelDownloader.cs#L394)

Ends the download: the range files deleted, the outcome logged, put on the screen and kept for the row, what is
in place looked at again, and the continuation called where the files are in place.

