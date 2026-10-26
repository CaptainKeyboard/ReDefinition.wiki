# src/Bridges/AmperePackage.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs)

### class `ReDefinition.Bridges.AmperePackage`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L26)

dlssg\_for\_sm86, sdli1995's community project (MIT; NVIDIA's DLSS frame generation
runtime and kernels rebuilt from it inside), which runs DLSS frame generation on
GeForce RTX 30 and RTX 20: its release zip, which the player downloads from the
project's page and puts into KSP's folder, and what is taken out of it next to
KSP\_x64.exe (AmpereFrameGeneration). Its version.dll is loaded there by KSP and by
ReDefinition's dxgi.dll alike; it answers Streamline with a newer GPU and has
NVIDIA's runtime run on its own kernels.

Taken: version.dll, dlssg\_sm86.ini and the dlssg\_sm86 folder without its
super-resolution files (sr, for DLSS Super Resolution, off in its ini), the licence
and notices into that folder. The super-resolution files, about 180 MB, come out
on their own (Part.SuperResolution) when the player asks for them
(AmpereOptions.SuperResolution). Its layout changes between releases, so no file
is pinned: what has to be there is, and every file comes out with the size and
CRC-32 the zip gives it.

Everything here is free of Unity, for the tests (AmperePackageTests).

### constant `ReDefinition.Bridges.AmperePackage.ProjectUrl`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L30)

The project's page and its latest release; the release zip's name as the player saves it; the package's
folder, proxy DLL and ini next to KSP\_x64.exe.

### constant `ReDefinition.Bridges.AmperePackage.ReleasesUrl`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L31)

(with the comment of the run above)

### constant `ReDefinition.Bridges.AmperePackage.ZipPattern`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L32)

(with the comment of the run above)

### constant `ReDefinition.Bridges.AmperePackage.FolderName`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.Bridges.AmperePackage.Proxy`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L34)

(with the comment of the run above)

### constant `ReDefinition.Bridges.AmperePackage.Ini`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L35)

(with the comment of the run above)

### constant `ReDefinition.Bridges.AmperePackage.Runtime`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L40)

Paths within the zip and KSP's folder alike: NVIDIA's runtime the package rebuilt, its backend and
kernels folders, the super-resolution folder with the two files that have to be in it, and its logs,
which are not taken.

### constant `ReDefinition.Bridges.AmperePackage.Backend`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L41)

(with the comment of the run above)

### constant `ReDefinition.Bridges.AmperePackage.Kernels`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L42)

(with the comment of the run above)

### constant `ReDefinition.Bridges.AmperePackage.SuperResolution`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L43)

(with the comment of the run above)

### constant `ReDefinition.Bridges.AmperePackage.SuperResolutionRuntime`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L44)

(with the comment of the run above)

### constant `ReDefinition.Bridges.AmperePackage.SuperResolutionKernels`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L45)

(with the comment of the run above)

### constant `ReDefinition.Bridges.AmperePackage.Logs`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmperePackage.Notices`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L48)

The licence and notices at the zip's top, into the folder.

### enum `ReDefinition.Bridges.AmperePackage.Part`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L52)

What an install takes: the package without the super-resolution files, or those
alone.

### enum member `ReDefinition.Bridges.AmperePackage.Part.Package`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L55)

The package without the super-resolution files.

### enum member `ReDefinition.Bridges.AmperePackage.Part.SuperResolution`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L57)

The super-resolution files alone.

### class `ReDefinition.Bridges.AmperePackage.Item`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L62)

One file of the zip, as its central directory gives it, and where it goes,
relative to KSP's folder with '/' between folders.

### field `ReDefinition.Bridges.AmperePackage.Item.Name`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L66)

Its path in the zip with '/' between folders, and where it goes (TargetOf); then its central
directory entry's flags, method (0 stored, 8 deflated), CRC-32, sizes and local header's offset.

### field `ReDefinition.Bridges.AmperePackage.Item.Target`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmperePackage.Item.Flags`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmperePackage.Item.Method`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmperePackage.Item.Crc`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmperePackage.Item.CompressedSize`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmperePackage.Item.Size`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmperePackage.Item.LocalOffset`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L73)

(with the comment of the run above)

### method `ReDefinition.Bridges.AmperePackage.Installed(string)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L77)

Whether the package lies next to KSP\_x64.exe.

### method `ReDefinition.Bridges.AmperePackage.SuperResolutionInstalled(string)`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L84)

Whether the super-resolution files lie where the package's ini wants them.

### method `ReDefinition.Bridges.AmperePackage.FindZip(string)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L91)

The newest release zip in KSP's folder, or null.

### method `ReDefinition.Bridges.AmperePackage.TargetOf(string,Part)`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L106)

Where a file of the zip goes, or null for one not taken.

### method `ReDefinition.Bridges.AmperePackage.Read(Stream,Part)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L123)

The zip's files that are taken. Throws InvalidDataException with the reason for
a zip that is none, or lacks what has to be there.

### method `ReDefinition.Bridges.AmperePackage.Extract(Stream,Item,Stream)`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L213)

One file out of the zip into output, with the size and CRC-32 the zip's
directory gives it. Throws InvalidDataException with the reason otherwise;
output then holds something that must not be used.

### method `ReDefinition.Bridges.AmperePackage.Install(string,string,Part)`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L252)

The taken files out of the zip next to KSP\_x64.exe, all or none: each first into
a partial file beside its target, then placed. A file already there is kept,
renamed to name.old (then .old2 and on) -- which Windows allows for a DLL the
running game has loaded. Should any step fail, every file placed is taken out
again, every renamed one goes back, and the exception says so. Returns how many
files were placed.

### method `ReDefinition.Bridges.AmperePackage.Delete(string)`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L325)

Deletes the file where it is there; false where that failed.

### field `ReDefinition.Bridges.AmperePackage.CrcTable`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L339)

The CRC-32 table of the zip's polynomial, 0xEDB88320, made once.

### method `ReDefinition.Bridges.AmperePackage.MakeCrcTable`

[line 342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L342)

Each byte's CRC-32 remainder, for CrcTable.

### method `ReDefinition.Bridges.AmperePackage.Crc32(uint,byte[],int)`

[line 355](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmperePackage.cs#L355)

The CRC-32 carried on over length bytes of data; the caller starts at 0xFFFFFFFF and inverts the result.

