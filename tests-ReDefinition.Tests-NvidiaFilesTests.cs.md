# tests/ReDefinition.Tests/NvidiaFilesTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs)

### class `ReDefinition.Tests.NvidiaFilesTests`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L13)

NVIDIA's DLLs as the download finds, checks and places them (NvidiaFiles),
without the network: an archive made here the way NVIDIA's is laid out.

### constant `ReDefinition.Tests.NvidiaFilesTests.RtxTuring`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L17)

NVAPI's implementation ids: a Turing chip with DLSS, one without (a GTX 16), and an Ada chip.

### constant `ReDefinition.Tests.NvidiaFilesTests.GtxTuring`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L18)

TU116, a GTX 16: Turing without DLSS

### constant `ReDefinition.Tests.NvidiaFilesTests.Ada102`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Tests.NvidiaFilesTests.folder`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L22)

The folder the test's files are placed in.

### method `ReDefinition.Tests.NvidiaFilesTests.MakeFolder`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L25)

A fresh folder of the test's own in the temporary folder.

### method `ReDefinition.Tests.NvidiaFilesTests.RemoveFolder`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L33)

Deletes the test's folder and everything in it.

### method `ReDefinition.Tests.NvidiaFilesTests.Here`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L40)

Folders for both uses pointing at the test's folder.

### method `ReDefinition.Tests.NvidiaFilesTests.TheGpuDecidesWhatIsOffered`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L47)

The GPU decides what is offered: nothing before Turing, on a GTX 16 or a Tegra; DLSS and Ray
Reconstruction from Turing on; frame generation's files from Ada on, or on Ampere with the package.

### method `ReDefinition.Tests.NvidiaFilesTests.TheReleaseIsAboutFiftySevenMegabytesForAnAdaGpu`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L72)

The download for an Ada GPU, with DLSS, frame generation and Ray Reconstruction, is about 57 MB.

### method `ReDefinition.Tests.NvidiaFilesTests.OnlyWhatIsNeededCountsAsMissing`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L82)

An empty folder lacks everything; NGX's DLLs the player brought count whatever their version, while
Streamline of another size or content counts as missing.

### method `ReDefinition.Tests.NvidiaFilesTests.EachUseIsLookedForInItsOwnFolder`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L107)

Each use's files are looked for in that use's folder, and DLSS's also where NGX looks second, next to
KSP\_x64.exe; the licence text goes with DLSS where that is fetched too.

### method `ReDefinition.Tests.NvidiaFilesTests.ALicenceTextAloneAsksForNoDownload`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L141)

A licence text missing alone asks for no download; a DLL missing brings the licence texts of its use.

### method `ReDefinition.Tests.NvidiaFilesTests.Archived(string,byte[],byte[],bool)`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L177)

An archive entry as NVIDIA's are: deflated, no data descriptor, no extra
field. .NET's ZipArchive writes it; the local header is made the way
NVIDIA's are around its data.

### method `ReDefinition.Tests.NvidiaFilesTests.FindCentralDirectory(byte[])`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L227)

Where the archive's central directory entry starts, found by its signature from the end.

### method `ReDefinition.Tests.NvidiaFilesTests.Content(string)`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L237)

A file's content of 5000 lines, large enough to be deflated, telling what it stands for.

### method `ReDefinition.Tests.NvidiaFilesTests.Extracted(NvidiaFiles.Entry,byte[])`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L245)

The entry extracted from the bytes of its range.

### method `ReDefinition.Tests.NvidiaFilesTests.AnEntryComesOutAsItWent`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L255)

An entry fetched as its range extracts to what went in.

### method `ReDefinition.Tests.NvidiaFilesTests.ADamagedOrForeignEntryIsRefused`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L266)

An entry cut short, under another name, with another checksum or with damaged data is refused.

### method `ReDefinition.Tests.NvidiaFilesTests.Planned(NvidiaFiles.Entry,byte[])`

[line 291](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L291)

A placement of the entry in the test's folder, its content already written to the partial file.

### method `ReDefinition.Tests.NvidiaFilesTests.AFileAlreadyThereIsKeptNotReplaced`

[line 300](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L300)

A file already in place is kept as .old, then .old2, and replaced; the same file again is left alone.

### method `ReDefinition.Tests.NvidiaFilesTests.AFailurePartWayPutsEverythingBack`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NvidiaFilesTests.cs#L324)

Where a file cannot be placed part way, every file placed before goes back to what the player had, and
neither .old nor partial files are left.

