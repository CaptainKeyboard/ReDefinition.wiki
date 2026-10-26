# tests/ReDefinition.Tests/IntelFilesTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs)

### class `ReDefinition.Tests.IntelFilesTests`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L14)

Intel's DLLs as the download finds, checks and places them (IntelFiles),
without the network: the table's figures, what counts as missing, the ini's
folders, and an archive entry laid out as Intel's release has it (streamed:
a data descriptor, no sizes in the local header).

### field `ReDefinition.Tests.IntelFilesTests.folder`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L18)

The test's folder, and IntelFiles' version reader as it was before a test replaced it.

### field `ReDefinition.Tests.IntelFilesTests.readVersion`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L19)

(with the comment of the run above)

### method `ReDefinition.Tests.IntelFilesTests.MakeFolder`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L22)

A fresh folder of the test's own, and the version reader kept for the clean-up.

### method `ReDefinition.Tests.IntelFilesTests.RemoveFolder`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L31)

Puts the version reader back and deletes the test's folder.

### method `ReDefinition.Tests.IntelFilesTests.Here`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L39)

Folders for both uses pointing at the test's folder.

### method `ReDefinition.Tests.IntelFilesTests.Names(IEnumerable<IntelFiles.Item>)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L45)

The file names of the items.

### method `ReDefinition.Tests.IntelFilesTests.Put(string)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L51)

Puts a ten-byte stand-in of the file into the test's folder.

### method `ReDefinition.Tests.IntelFilesTests.TheTableHoldsTheFilesOfTheXessSdkRelease`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L58)

The table holds the XeSS SDK release's four files at their places in its archive, each with a SHA-256
in upper case and its use.

### method `ReDefinition.Tests.IntelFilesTests.TheReleaseIsAboutSeventyThreeMegabytes`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L87)

The whole download is about 73 MB, super resolution about 60 and frame generation about 13, the licence
text counted with both.

### method `ReDefinition.Tests.IntelFilesTests.OnlyWhatIsNeededCountsAsMissing`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L102)

An empty folder lacks every file; with all DLLs in place nothing is missing, the licence text alone
being no reason to download.

### method `ReDefinition.Tests.IntelFilesTests.AFrameGenerationDllOlderThanTheProxyRunsCountsAsMissing`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L121)

A libxess\_fg.dll older than 1.2.2, the oldest the proxy takes, counts as missing, with the licence
text; a version that cannot be read is let through.

### method `ReDefinition.Tests.IntelFilesTests.EachUseIsLookedForInItsOwnFolder`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L155)

Each use's files are looked for in that use's folder, and the licence text goes with super resolution
where that is downloaded too, else with frame generation.

### method `ReDefinition.Tests.IntelFilesTests.TheInisFoldersCountAsTheProxyReadsThem`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L176)

The ini's folders are read as the proxy reads them, from [Proxy], the key's case and quotes not counting;
an empty folder is next to KSP\_x64.exe, a relative one KSP's.

### method `ReDefinition.Tests.IntelFilesTests.TheFilesInPlaceAreNamedWithTheirVersions`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L206)

The files in place are named in the window with their versions where those can be read; none in place
is nothing to name.

### method `ReDefinition.Tests.IntelFilesTests.TheUsesDecideWhatAnAcceptanceCovers`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L218)

The uses of the files chosen decide what an acceptance covers: all of them both, the frame generation
files alone frame generation alone.

### method `ReDefinition.Tests.IntelFilesTests.Extracted(NvidiaFiles.Entry,byte[])`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L234)

The entry extracted from the bytes of its range.

### method `ReDefinition.Tests.IntelFilesTests.AStreamedEntryComesOutAsItWent`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L245)

A streamed entry, flagged with a data descriptor and without sizes in its local header, is fetched as
its range and extracts to what went in.

### method `ReDefinition.Tests.IntelFilesTests.AStreamedEntryOfAnotherSizeOrFlagIsRefused`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L262)

A streamed entry is refused where its local header names other sizes than the central directory, where
its flags are neither 0 nor 8, or where its data or checksum do not match; the refusal names Intel's release.

### method `ReDefinition.Tests.IntelFilesTests.NvidiasMessagesStillNameNvidia`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/IntelFilesTests.cs#L294)

An NVIDIA entry's refusal still names NVIDIA's release: the release named is the entry's own.

