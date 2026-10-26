# src/Vendor/IntelFiles.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs)

## class `ReDefinition.Vendor.IntelFiles`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L28)

Intel's DLLs XeSS needs, as they lie in Intel's own release of the XeSS SDK
3.0.2 on GitHub: libxess.dll for XeSS super resolution, libxess\_fg.dll and
libxell.dll for XeSS frame generation and XeLL. The player downloads them
from Intel's release after accepting Intel's licence (IntelDownloader); they
are not part of the package.

Every figure below was read from that release's central directory and local
headers by byte range. The general purpose flags are 8 (a data descriptor follows the
data, so the local headers carry no sizes: NvidiaFiles.Extract takes the
sizes from here), and none of the entries has an extra field. The checksums are those of
the inflated files, which carry Intel's valid signatures; the versions are
libxess.dll 2.0.2.68, libxess\_fg.dll 1.3.1.78 and libxell.dll 1.3.2.10. Only
the entries' bytes are fetched, not the 77 MB archive; a file that does not
come out as the checksum says is not placed.

The checking, extracting and placing are NvidiaFiles' (Entry, Extract,
PlaceAll): the same zip layout and the same rules.

Everything here is free of Unity, for the tests (IntelFilesTests).

### constant `ReDefinition.Vendor.IntelFiles.SdkVersion`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L31)

The XeSS SDK release the files below were read from.

### constant `ReDefinition.Vendor.IntelFiles.ArchiveUrl`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L34)

Intel's archive of the release, whose entries' bytes are fetched by range.

### constant `ReDefinition.Vendor.IntelFiles.ReleaseUrl`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L38)

The release's page and its licence, in the repository at the release's tag;
the same text as the notice the download puts next to the files.

### constant `ReDefinition.Vendor.IntelFiles.LicenceUrl`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L39)

(with the comment of the run above)

### constant `ReDefinition.Vendor.IntelFiles.LicenceName`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L40)

(with the comment of the run above)

### constant `ReDefinition.Vendor.IntelFiles.FrameGenerationFloor`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L44)

libxess\_fg.dll older than this is refused by the proxy (XessFg.cpp, kOldest\*):
XeSS SDK 2.1.1 ships 1.2.2.

### enum member `ReDefinition.Vendor.IntelFiles.Use.SuperResolution`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L50)

libxess.dll: XeSS super resolution.

### enum member `ReDefinition.Vendor.IntelFiles.Use.FrameGeneration`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L52)

libxess\_fg.dll and libxell.dll: XeSS frame generation, which brings XeLL.

### enum member `ReDefinition.Vendor.IntelFiles.Use.Notice`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L54)

The licence text, fetched with a DLL.

### field `ReDefinition.Vendor.IntelFiles.Item.Entry`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L61)

The archive's figures for the file, Use.Both to NvidiaFiles, and its use here.

### field `ReDefinition.Vendor.IntelFiles.Item.Use`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Vendor.IntelFiles.Item.MinimumVersion`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L64)

A file older than this does not run (a version, major.minor.build).

### method `ReDefinition.Vendor.IntelFiles.Make(string,string,long,long,long,string,Use,string)`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L68)

An item with its entry: Intel's release, a notice for the licence text.

### field `ReDefinition.Vendor.IntelFiles.All`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L85)

Every file of Intel's release the mod uses, with the figures read from it.

### field `ReDefinition.Vendor.IntelFiles.Folders.SuperResolution`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L104)

libxess.dll's folder, and that of libxess\_fg.dll and libxell.dll.

### field `ReDefinition.Vendor.IntelFiles.Folders.FrameGeneration`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L105)

(with the comment of the run above)

### method `ReDefinition.Vendor.IntelFiles.FoldersOf(string,string,string)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L110)

The folders from KSP's folder and the ini's xessDirectory and xessFgDirectory, either relative to KSP's
folder or rooted.

### method `ReDefinition.Vendor.IntelFiles.Rooted(string,string)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L120)

The folder as it stands where rooted, else under KSP's folder.

### method `ReDefinition.Vendor.IntelFiles.FolderOf(Item,Folders,bool)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L127)

The licence text goes with libxess.dll where that is fetched too, with frame
generation otherwise.

### method `ReDefinition.Vendor.IntelFiles.IniValue(string[],string)`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L138)

A key's value in the ini's [Proxy] section, as GetPrivateProfileString reads
it (the proxy's own reading): the first "key=value" of the section, the value
trimmed, lines starting with ; or # skipped. Empty where the key, the section
or the file is not there.

### method `ReDefinition.Vendor.IntelFiles.IniValue(string,string)`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L163)

The key's value in the ini file's [Proxy] section; empty where the file cannot be read.

### field `ReDefinition.Vendor.IntelFiles.ReadVersion`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L177)

The file version of a DLL, such as 2.0.2.68; null where it has none or the
file cannot be read. Replaced in the tests, which have no DLLs.

### method `ReDefinition.Vendor.IntelFiles.Short(Version)`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L191)

Major.minor.build of a version, whose missing parts read as 0.

### method `ReDefinition.Vendor.IntelFiles.Present(string,Item)`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L197)

Whether the item's file is in the folder, and where it has a minimum version, of that version or later.

### method `ReDefinition.Vendor.IntelFiles.Missing(Folders,IList<Item>)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L210)

Of the items, those not on disk as needed: absent, or older than they run.
A DLL of any other version stays. The licence text counts only with a DLL
missing, so that DLLs in place are not offered a download for a text alone.

### method `ReDefinition.Vendor.IntelFiles.Uses(IEnumerable<Item>,bool,bool)`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L230)

What the items serve: the licence text goes with the DLLs, so it is never the
only one.

### method `ReDefinition.Vendor.IntelFiles.Only(IEnumerable<Item>,Use)`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L242)

The items of one use with the licence text, as a download of that use alone.

### method `ReDefinition.Vendor.IntelFiles.Entries(IEnumerable<Item>)`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L253)

The items' archive entries, for NvidiaFiles.

### method `ReDefinition.Vendor.IntelFiles.DownloadSize(IEnumerable<Item>)`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L261)

The bytes the items' ranges fetch together, for the download's size.

### method `ReDefinition.Vendor.IntelFiles.InstalledText(Folders)`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L269)

The DLLs that lie in the folders, with their versions, for the settings row:
"libxess.dll 2.0.2.68, libxess\_fg.dll 1.3.1.78, libxell.dll 1.3.2.10"; null
where there is none.

### method `ReDefinition.Vendor.IntelFiles.Describe(Item)`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L284)

A file with its download size, as the dialog lists it: "libxell.dll (0.1 MB)".

## enum `ReDefinition.Vendor.IntelFiles.Use`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L47)

What a file is fetched for.

## class `ReDefinition.Vendor.IntelFiles.Item`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L58)

A file of the release: NvidiaFiles' entry for it, what it is for, and the oldest version that runs.

## struct `ReDefinition.Vendor.IntelFiles.Folders`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/IntelFiles.cs#L101)

Where each use's files lie: where the proxy loads them from -- xessDirectory
and xessFgDirectory of its ini, else next to KSP\_x64.exe -- and where the
download puts them.

