# src/Window/NvidiaDownloader.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs)

### class `ReDefinition.Window.NvidiaDownloader`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L26)

The player's download of NVIDIA's DLLs (NvidiaFiles) from NVIDIA's own
release on GitHub: offered in the settings window where the GPU can use them
and they are missing, and started once the player has accepted NVIDIA's
licences in the dialog below.

First every file's bytes of the archive, by range, each into a file of its
own in the system's temporary folder; then, on a thread of its own, every
file inflated and checked into a partial file beside its target; only when
all of them are right are they placed, all or none (NvidiaFiles.PlaceAll). DLSS
takes them at once; Streamline is loaded as KSP starts, so frame generation
after a restart.

### property `ReDefinition.Window.NvidiaDownloader.Running`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L29)

Whether a download, its check or its placing is under way: a second one is not started meanwhile.

### property `ReDefinition.Window.NvidiaDownloader.Installed`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L33)

Placed this session: until KSP is restarted, DLSS frame generation does not
run from them.

### field `ReDefinition.Window.NvidiaDownloader.status`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L37)

The outcome for the row; whether bytes are coming in; the bytes received (from the download's thread) and those
expected; and the progress text with the tenth of a megabyte it was made for.

### field `ReDefinition.Window.NvidiaDownloader.downloading`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Window.NvidiaDownloader.received`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Window.NvidiaDownloader.total`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Window.NvidiaDownloader.shownTenths`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Window.NvidiaDownloader.shownProgress`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L42)

(with the comment of the run above)

### property `ReDefinition.Window.NvidiaDownloader.Status`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L47)

What the settings row says: the download's progress or outcome, null
before one. The progress text is made anew only when its figure changes:
the row asks every frame.

### property `ReDefinition.Window.NvidiaDownloader.GameFolder`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L64)

KSP's folder, beside KSP\_x64.exe.

### method `ReDefinition.Window.NvidiaDownloader.Folders`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L71)

Where the proxy loads each use's files from: its ini's folders, or next to
KSP\_x64.exe -- where NGX looks for nvngx\_dlss.dll in any case.

### method `ReDefinition.Window.NvidiaDownloader.Uses(IEnumerable<NvidiaFiles.Entry>,bool,bool,bool)`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L87)

Which uses the entries serve: DLSS, Streamline (Ray Reconstruction, and frame
generation's base) and frame generation.

### method `ReDefinition.Window.NvidiaDownloader.Purpose(bool,bool,bool)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L103)

What the files are for, in the dialog's and the row's words.

### method `ReDefinition.Window.NvidiaDownloader.WhenUsed(bool,bool,bool)`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L118)

When they are used: nvngx\_dlss.dll at once (ReDefinitionAddon.NvidiaFilesPlaced),
Streamline only by a swapchain made after it is there -- KSP makes one as
it starts. Ray Reconstruction without frame generation only with
frameGeneration=0 in ReDefinitionProxy.ini.

### method `ReDefinition.Window.NvidiaDownloader.Needed`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L130)

What this GPU can use and its folders lack.

### method `ReDefinition.Window.NvidiaDownloader.Megabytes(long)`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L149)

A byte count in megabytes, to one decimal.

### method `ReDefinition.Window.NvidiaDownloader.Confirm(List<NvidiaFiles.Entry>,Action)`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L157)

The question before anything is fetched: what, from where, under which of
NVIDIA's licences -- each one a click away -- and that downloading accepts
them.

### field `ReDefinition.Window.NvidiaDownloader.onInstalled`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L245)

What waits for the files: called when they are in place, dropped where the player cancels.

### method `ReDefinition.Window.NvidiaDownloader.Start(List<NvidiaFiles.Entry>)`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L248)

Starts the download as a coroutine on the add-on, unless one runs already.

### field `ReDefinition.Window.NvidiaDownloader.activeRangeFiles`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L256)

The download's range files, for Guarded's clean-up.

### method `ReDefinition.Window.NvidiaDownloader.Guarded(IEnumerator)`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L261)

The download, ended with Finish whatever it throws: Unity stops a
coroutine that throws without running anything after it, and the button
would stay greyed out until KSP restarts.

### method `ReDefinition.Window.NvidiaDownloader.Run(List<NvidiaFiles.Entry>)`

[line 282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L282)

Fetches every file's range from the archive, then inflates, checks and places them on a thread; any failure
ends it through Finish with nothing changed.

### method `ReDefinition.Window.NvidiaDownloader.Finish(string,List<string>)`

[line 431](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L431)

Ends the download: the range files deleted, the outcome logged, put on the screen and kept for the row, and the
continuation called where the files are in place.

### class `ReDefinition.Window.NvidiaDownloader.RangeHandler`

[line 457](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L457)

The part of the archive for one file, into a temporary file: a server that
sends more than asked for -- the whole archive, having ignored the range --
is stopped at once. IntelDownloader fetches the same way.

### field `ReDefinition.Window.NvidiaDownloader.RangeHandler.expected`

[line 460](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L460)

The bytes asked for, what each piece is reported to, and the temporary file, closed once the request is done.

### field `ReDefinition.Window.NvidiaDownloader.RangeHandler.onData`

[line 461](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L461)

(with the comment of the run above)

### field `ReDefinition.Window.NvidiaDownloader.RangeHandler.file`

[line 462](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L462)

(with the comment of the run above)

### constructor `ReDefinition.Window.NvidiaDownloader.RangeHandler.RangeHandler(string,long,Action<int>)`

[line 465](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L465)

onData is told how many bytes each piece held, for the download's progress.

### property `ReDefinition.Window.NvidiaDownloader.RangeHandler.Length`

[line 473](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L473)

The bytes written so far.

### property `ReDefinition.Window.NvidiaDownloader.RangeHandler.Overflow`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L475)

Whether the server sent more than asked for.

### property `ReDefinition.Window.NvidiaDownloader.RangeHandler.WriteError`

[line 477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L477)

Why writing the file failed; null where it did not.

### method `ReDefinition.Window.NvidiaDownloader.RangeHandler.Close`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L480)

Closes the temporary file, once.

### method `ReDefinition.Window.NvidiaDownloader.RangeHandler.ReceiveData(byte[],int)`

[line 488](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/NvidiaDownloader.cs#L488)

Writes a piece; false stops the request where it would go past the range or the write fails.

