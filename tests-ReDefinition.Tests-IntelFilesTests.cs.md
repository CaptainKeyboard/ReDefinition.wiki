# tests/ReDefinition.Tests/IntelFilesTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs)

## class `ReDefinition.Tests.IntelFilesTests`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L15)

Intel's DLLs as the download finds, checks and places them (IntelFiles),
without the network. The tests cover the table's figures, what counts as missing,
the ini's folders, and an archive entry laid out as Intel's release has it
(streamed: a data descriptor, no sizes in the local header).

### field `ReDefinition.Tests.IntelFilesTests.folder`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L19)

The test's folder, and IntelFiles' version reader as it was before a test replaced it.

### field `ReDefinition.Tests.IntelFilesTests.readVersion`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L20)

(with the comment of the run above)

### method `ReDefinition.Tests.IntelFilesTests.MakeFolder`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L23)

A fresh folder of the test's own, and the version reader kept for the clean-up.

### method `ReDefinition.Tests.IntelFilesTests.RemoveFolder`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L32)

Puts the version reader back and deletes the test's folder.

### method `ReDefinition.Tests.IntelFilesTests.Here`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L40)

Folders for both uses pointing at the test's folder.

### method `ReDefinition.Tests.IntelFilesTests.Names(IEnumerable<IntelFiles.Item>)`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L46)

The file name of each item's archive entry, in the order of the items.

### method `ReDefinition.Tests.IntelFilesTests.Put(string)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L52)

Puts a ten-byte stand-in of the file into the test's folder.

### method `ReDefinition.Tests.IntelFilesTests.TheTableHoldsTheFilesOfTheXessSdkRelease`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L59)

The table holds the XeSS SDK release's four files at their places in its archive, each with a SHA-256
in upper case and its use.

### method `ReDefinition.Tests.IntelFilesTests.TheReleaseIsAboutSeventyThreeMegabytes`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L88)

The whole download is about 73 MB, super resolution about 60 and frame generation about 13, the licence
text counted with both.

### method `ReDefinition.Tests.IntelFilesTests.OnlyWhatIsNeededCountsAsMissing`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L103)

An empty folder lacks every file; with all DLLs in place nothing is missing, the licence text alone
being no reason to download.

### method `ReDefinition.Tests.IntelFilesTests.AFrameGenerationDllOlderThanTheProxyRunsCountsAsMissing`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L122)

A libxess\_fg.dll older than 1.2.2, the oldest the proxy takes, counts as missing, with the licence
text; a version that cannot be read is let through.

### method `ReDefinition.Tests.IntelFilesTests.EachUseIsLookedForInItsOwnFolder`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L156)

Each use's files are looked for in that use's folder, and the licence text goes with super resolution
where that is downloaded too, else with frame generation.

### method `ReDefinition.Tests.IntelFilesTests.TheInisFoldersCountAsTheProxyReadsThem`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L177)

The ini's folders are read as the proxy reads them, from [Proxy], the key's case and quotes not counting;
an empty folder is next to KSP\_x64.exe, a relative one KSP's.

### method `ReDefinition.Tests.IntelFilesTests.TheFilesInPlaceAreNamedWithTheirVersions`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L207)

The files in place are named in the window with their versions where those can be read; none in place
is nothing to name.

### method `ReDefinition.Tests.IntelFilesTests.TheUsesDecideWhatAnAcceptanceCovers`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L219)

The uses of the files chosen decide what an acceptance covers: all of them both, the frame generation
files alone frame generation alone.

### method `ReDefinition.Tests.IntelFilesTests.Extracted(NvidiaFiles.Entry,byte[])`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L235)

Runs NvidiaFiles.Extract on the entry with the bytes of its range as the archive stream, and returns what it writes.

### method `ReDefinition.Tests.IntelFilesTests.AStreamedEntryComesOutAsItWent`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L246)

A streamed entry, flagged with a data descriptor and without sizes in its local header, is fetched as
its range and extracts to what went in.

### method `ReDefinition.Tests.IntelFilesTests.AStreamedEntryOfAnotherSizeOrFlagIsRefused`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L263)

A streamed entry is refused where its local header names other sizes than the central directory, where
its flags are neither 0 nor 8, or where its data or checksum do not match; the refusal names Intel's release.

### method `ReDefinition.Tests.IntelFilesTests.NvidiasMessagesStillNameNvidia`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L295)

An NVIDIA entry's refusal still names NVIDIA's release: the release named is the entry's own.

