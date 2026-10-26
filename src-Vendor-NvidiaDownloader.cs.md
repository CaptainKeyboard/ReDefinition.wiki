# src/Vendor/NvidiaDownloader.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs)

## class `ReDefinition.Vendor.NvidiaDownloader`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L28)

The player's download of NVIDIA's DLLs (NvidiaFiles) from NVIDIA's own
release on GitHub. It is offered in the settings window where the GPU can use them
and they are missing, and started once the player has accepted NVIDIA's
licences in the dialog below.

The download first fetches every file's bytes of the archive, by range, each into a file of its
own in the system's temporary folder. Then, on a thread of its own, it inflates and
checks every file into a partial file beside its target. It places them only when
all of them are right, all or none (NvidiaFiles.PlaceAll). DLSS
takes them at once; Streamline is loaded as KSP starts, so frame generation
after a restart.

### property `ReDefinition.Vendor.NvidiaDownloader.Running`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L31)

Whether a download, its check or its placing is under way: a second one is not started meanwhile.

### property `ReDefinition.Vendor.NvidiaDownloader.Installed`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L35)

Placed this session: until KSP is restarted, DLSS frame generation does not
run from them.

### field `ReDefinition.Vendor.NvidiaDownloader.status`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L39)

The outcome for the row; whether bytes are coming in; the bytes received (from the download's thread) and those
expected; and the progress text with the tenth of a megabyte it was made for.

### field `ReDefinition.Vendor.NvidiaDownloader.downloading`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Vendor.NvidiaDownloader.received`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Vendor.NvidiaDownloader.total`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Vendor.NvidiaDownloader.shownTenths`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Vendor.NvidiaDownloader.shownProgress`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L44)

(with the comment of the run above)

### property `ReDefinition.Vendor.NvidiaDownloader.Status`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L49)

What the settings row says: the download's progress or outcome, null
before one. The progress text is made anew only when its figure changes:
the row asks every frame.

### property `ReDefinition.Vendor.NvidiaDownloader.GameFolder`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L66)

KSP's folder, beside KSP\_x64.exe.

### method `ReDefinition.Vendor.NvidiaDownloader.Folders`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L73)

Where the proxy loads each use's files from: its ini's folders, or next to
KSP\_x64.exe -- where NGX looks for nvngx\_dlss.dll in any case.

### method `ReDefinition.Vendor.NvidiaDownloader.Uses(IEnumerable<NvidiaFiles.Entry>,bool,bool,bool)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L89)

Which uses the entries serve: DLSS, Streamline (Ray Reconstruction, and frame
generation's base) and frame generation.

### method `ReDefinition.Vendor.NvidiaDownloader.Purpose(bool,bool,bool)`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L105)

What the files are for, in the dialog's and the row's words.

### method `ReDefinition.Vendor.NvidiaDownloader.WhenUsed(bool,bool,bool)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L120)

When they are used: nvngx\_dlss.dll at once (ReDefinitionAddon.NvidiaFilesPlaced),
Streamline only by a swapchain made after it is there -- KSP makes one as
it starts. Ray Reconstruction without frame generation only with
frameGeneration=0 in ReDefinitionProxy.ini.

### method `ReDefinition.Vendor.NvidiaDownloader.Needed`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L132)

What this GPU can use and its folders lack.

### method `ReDefinition.Vendor.NvidiaDownloader.Megabytes(long)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L151)

A byte count in megabytes, to one decimal.

### method `ReDefinition.Vendor.NvidiaDownloader.Confirm(List<NvidiaFiles.Entry>,Action)`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L159)

The question before anything is fetched: what, from where, under which of
NVIDIA's licences -- each one a click away -- and that downloading accepts
them.

### field `ReDefinition.Vendor.NvidiaDownloader.onInstalled`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L247)

What waits for the files: called when they are in place, dropped where the player cancels.

### method `ReDefinition.Vendor.NvidiaDownloader.Start(List<NvidiaFiles.Entry>)`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L250)

Starts the download as a coroutine on the add-on, unless one runs already.

### field `ReDefinition.Vendor.NvidiaDownloader.activeRangeFiles`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L258)

The download's range files, for Guarded's clean-up.

### method `ReDefinition.Vendor.NvidiaDownloader.Guarded(IEnumerator)`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L263)

The download, ended with Finish whatever it throws: Unity stops a
coroutine that throws without running anything after it, and the button
would stay greyed out until KSP restarts.

### method `ReDefinition.Vendor.NvidiaDownloader.Run(List<NvidiaFiles.Entry>)`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L284)

Fetches every file's range from the archive, then inflates, checks and places them on a thread; any failure
ends it through Finish with nothing changed.

### method `ReDefinition.Vendor.NvidiaDownloader.Finish(string,List<string>)`

[line 433](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L433)

Ends the download: the range files deleted, the outcome logged, put on the screen and kept for the row, and the
continuation called where the files are in place.

### field `ReDefinition.Vendor.NvidiaDownloader.RangeHandler.expected`

[line 462](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L462)

The bytes asked for, what each piece is reported to, and the temporary file, closed once the request is done.

### field `ReDefinition.Vendor.NvidiaDownloader.RangeHandler.onData`

[line 463](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L463)

(with the comment of the run above)

### field `ReDefinition.Vendor.NvidiaDownloader.RangeHandler.file`

[line 464](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L464)

(with the comment of the run above)

### constructor `ReDefinition.Vendor.NvidiaDownloader.RangeHandler.RangeHandler(string,long,Action<int>)`

[line 467](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L467)

onData is told how many bytes each piece held, for the download's progress.

### property `ReDefinition.Vendor.NvidiaDownloader.RangeHandler.Length`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L475)

The bytes written so far.

### property `ReDefinition.Vendor.NvidiaDownloader.RangeHandler.Overflow`

[line 477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L477)

Whether the server sent more than asked for.

### property `ReDefinition.Vendor.NvidiaDownloader.RangeHandler.WriteError`

[line 479](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L479)

Why writing the file failed; null where it did not.

### method `ReDefinition.Vendor.NvidiaDownloader.RangeHandler.Close`

[line 482](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L482)

Closes the temporary file, once.

### method `ReDefinition.Vendor.NvidiaDownloader.RangeHandler.ReceiveData(byte[],int)`

[line 490](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L490)

Writes a piece; false stops the request where it would go past the range or the write fails.

## class `ReDefinition.Vendor.NvidiaDownloader.RangeHandler`

[line 459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs#L459)

The part of the archive for one file, into a temporary file: a server that
sends more than asked for -- the whole archive, having ignored the range --
is stopped at once. IntelDownloader fetches the same way.

