# src/Vendor/NvidiaFiles.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs)

## class `ReDefinition.Vendor.NvidiaFiles`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L23)

NVIDIA's DLLs DLSS and DLSS frame generation need, as they lie in NVIDIA's
own release of the Streamline SDK 2.14.16 on GitHub, and what the player's
GPU gets of them. The player downloads them from NVIDIA's release after
accepting NVIDIA's licences (NvidiaDownloader).

Every figure below was read from that release. The entry's offset, sizes and
name come from the archive's central directory and local headers (general purpose
flags 0, so no data descriptor, and no extra field in any of them). The
checksums come from the files of the same release, whose DLLs carry NVIDIA's valid
signatures. Only the entries' bytes are fetched, not the 276 MB archive; a
file that does not come out as the checksum says is not placed.

Everything here is free of Unity, for the tests (NvidiaFilesTests).

### constant `ReDefinition.Vendor.NvidiaFiles.ArchiveUrl`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L26)

NVIDIA's archive of the release, whose entries' bytes are fetched by range.

### constant `ReDefinition.Vendor.NvidiaFiles.RtxLicenceUrl`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L31)

The licences, in the repository at the release's tag; the same texts as
the notices the download puts next to the files.

### constant `ReDefinition.Vendor.NvidiaFiles.ReflexLicenceUrl`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.Vendor.NvidiaFiles.StreamlineLicenceUrl`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L35)

(with the comment of the run above)

### constant `ReDefinition.Vendor.NvidiaFiles.ThirdPartyLicencesUrl`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Vendor.NvidiaFiles.Turing`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L44)

NV\_GPU\_ARCHITECTURE\_ID and NV\_GPU\_ARCH\_IMPLEMENTATION\_ID (nvapi.h). What NGX
asks of the GPU, as it logged it: "minHW 0x160" for DLSS, "minHW 0x190" for
DLSS frame generation. Of Turing, TU102, TU104 and TU106 are the RTX 20
series; TU116 and TU117, the GTX 16 series, have no DLSS. Architecture ids
from 0xE0000000 on are Tegra's.

### constant `ReDefinition.Vendor.NvidiaFiles.Ada`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L45)

(with the comment of the run above)

### constant `ReDefinition.Vendor.NvidiaFiles.TegraFrom`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Vendor.NvidiaFiles.RtxTuring`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L47)

(with the comment of the run above)

### enum member `ReDefinition.Vendor.NvidiaFiles.Use.Dlss`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L53)

nvngx\_dlss.dll: DLSS itself.

### enum member `ReDefinition.Vendor.NvidiaFiles.Use.Streamline`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L56)

Streamline's core with sl.dlss\_d.dll and nvngx\_dlssd.dll: DLSS Ray
Reconstruction for the raytracing, on every GPU that runs DLSS.

### enum member `ReDefinition.Vendor.NvidiaFiles.Use.FrameGeneration`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L59)

sl.dlss\_g.dll, sl.reflex.dll and nvngx\_dlssg.dll on top: DLSS frame
generation.

### enum member `ReDefinition.Vendor.NvidiaFiles.Use.Both`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L61)

A licence text for both.

### field `ReDefinition.Vendor.NvidiaFiles.Entry.Name`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L67)

its path in the archive

### field `ReDefinition.Vendor.NvidiaFiles.Entry.FileName`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L68)

its name on the player's disk

### field `ReDefinition.Vendor.NvidiaFiles.Entry.Offset`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L69)

of its local header

### field `ReDefinition.Vendor.NvidiaFiles.Entry.CompressedSize`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Vendor.NvidiaFiles.Entry.Size`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Vendor.NvidiaFiles.Entry.Sha256`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Vendor.NvidiaFiles.Entry.Use`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Vendor.NvidiaFiles.Entry.Notice`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L75)

A licence text, fetched with a DLL of a use it covers.

### field `ReDefinition.Vendor.NvidiaFiles.Entry.ExactVersion`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L79)

Only Streamline 2.14.16 runs (Streamline.h): a file of another version
or content counts as missing. NGX's DLLs the player brought, whatever
their version, stay.

### field `ReDefinition.Vendor.NvidiaFiles.Entry.Release`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L82)

Whose release it comes from, for the messages: Extract and PlaceAll
serve Intel's XeSS files as well (IntelFiles).

### property `ReDefinition.Vendor.NvidiaFiles.Entry.RangeStart`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L85)

The bytes of the archive that hold it: local header, name, data.

### property `ReDefinition.Vendor.NvidiaFiles.Entry.RangeEnd`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L87)

The range's last byte: 30 bytes of local header, the name, then the compressed data.

### property `ReDefinition.Vendor.NvidiaFiles.Entry.RangeLength`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L89)

The size of that range in bytes.

### field `ReDefinition.Vendor.NvidiaFiles.All`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L93)

Every file NVIDIA's release gives, with the figures read from it.

### method `ReDefinition.Vendor.NvidiaFiles.DlssRuns(uint,uint)`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L178)

Whether the GPU runs DLSS: an RTX GPU from Turing on, and no Tegra.

### method `ReDefinition.Vendor.NvidiaFiles.FrameGenerationRuns(uint)`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L185)

Whether the GPU runs DLSS frame generation by itself: Ada or later, and no Tegra.

### method `ReDefinition.Vendor.NvidiaFiles.For(uint,uint,bool)`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L195)

What a GPU can use: DLSS and Ray Reconstruction on an RTX GPU from Turing on,
frame generation from Ada on. An RTX 30 or 20 with the dlssg\_for\_sm86 package in
place (ampereFrameGeneration) gets frame generation too, and its DLSS-G also needs Streamline's frame
generation plugins. The result adds the licence texts of what it gets. Nothing for another GPU, or an
unknown one (0).

### field `ReDefinition.Vendor.NvidiaFiles.Folders.Dlss`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L217)

nvngx\_dlss.dll's folder; the second one NGX searches for it, or none; the folder of Streamline's files.

### field `ReDefinition.Vendor.NvidiaFiles.Folders.DlssAlso`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L218)

(with the comment of the run above)

### field `ReDefinition.Vendor.NvidiaFiles.Folders.FrameGeneration`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L219)

(with the comment of the run above)

### method `ReDefinition.Vendor.NvidiaFiles.FolderOf(Entry,Folders,bool)`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L224)

The folder of an entry. A licence text for both goes with DLSS where
nvngx\_dlss.dll is fetched too, with frame generation otherwise.

### method `ReDefinition.Vendor.NvidiaFiles.Missing(Folders,IList<Entry>)`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L235)

Of the entries, those not on disk as needed: absent, or for an exact
version not NVIDIA's release. A licence text counts only with a DLL of a
use it covers missing, so that DLLs in place are not offered a download
for a text alone.

### field `ReDefinition.Vendor.NvidiaFiles.checkedFiles`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L262)

An exact version's checksum, known per file as it was when read: the
settings window asks each time it opens.

### method `ReDefinition.Vendor.NvidiaFiles.Present(string,Entry)`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L267)

Whether the entry's file is in the folder as needed: there, and for an exact version of NVIDIA's size
and checksum, the checksum cached by size and time of writing.

### method `ReDefinition.Vendor.NvidiaFiles.DownloadSize(IEnumerable<Entry>)`

[line 288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L288)

The bytes the entries' ranges fetch together, for the download's size.

### method `ReDefinition.Vendor.NvidiaFiles.Extract(Entry,Stream,Stream)`

[line 300](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L300)

The file out of the archive's bytes RangeStart to RangeEnd, read from range
and written to output: the local header as the release has it, the data
inflated, its size and checksum as they have to be. Throws
InvalidDataException with the reason otherwise; output then holds
something that must not be used.

### field `ReDefinition.Vendor.NvidiaFiles.Placement.Entry`

[line 362](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L362)

The entry, the checked file waiting beside its target, and where it goes.

### field `ReDefinition.Vendor.NvidiaFiles.Placement.Partial`

[line 363](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L363)

(with the comment of the run above)

### field `ReDefinition.Vendor.NvidiaFiles.Placement.Target`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L364)

(with the comment of the run above)

### field `ReDefinition.Vendor.NvidiaFiles.Placement.Backup`

[line 367](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L367)

Set while placing: where a different file already there was moved, and
whether this file went in.

### field `ReDefinition.Vendor.NvidiaFiles.Placement.Placed`

[line 368](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L368)

(with the comment of the run above)

### method `ReDefinition.Vendor.NvidiaFiles.PartialPath(string)`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L372)

Where a file is written while it downloads, beside its target, until PlaceAll moves it there.

### method `ReDefinition.Vendor.NvidiaFiles.PlaceAll(IList<Placement>)`

[line 382](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L382)

Every file into place, or none. A different file already there is kept,
renamed to name.old (then .old2 and on); one that is the same stays as it
is. Should any step fail, every file placed so far is
taken out again, every renamed one goes back under its name, and the
exception says so. Returns the backups' names.

### method `ReDefinition.Vendor.NvidiaFiles.Sha256(Stream)`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L441)

The SHA-256 of the stream from its position to its end, in upper-case hex.

### method `ReDefinition.Vendor.NvidiaFiles.Sha256(byte[])`

[line 447](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L447)

The SHA-256 of the bytes, in upper-case hex.

### method `ReDefinition.Vendor.NvidiaFiles.Hex(byte[])`

[line 453](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L453)

The hash as upper-case hex, as the entries' checksums are written.

### method `ReDefinition.Vendor.NvidiaFiles.ReadFully(Stream,byte[])`

[line 461](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L461)

Reads until the buffer is full or the stream ends; how many bytes were read.

### method `ReDefinition.Vendor.NvidiaFiles.ReadUInt16(byte[],int)`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L474)

A little-endian unsigned 16-bit number at that offset, as zip headers hold it.

### method `ReDefinition.Vendor.NvidiaFiles.ReadUInt32(byte[],int)`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L480)

A little-endian unsigned 32-bit number at that offset, as zip headers hold it.

### field `ReDefinition.Vendor.NvidiaFiles.LimitedStream.inner`

[line 490](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L490)

The stream beneath, and how many of its bytes may still be read.

### field `ReDefinition.Vendor.NvidiaFiles.LimitedStream.left`

[line 491](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L491)

(with the comment of the run above)

### constructor `ReDefinition.Vendor.NvidiaFiles.LimitedStream.LimitedStream(Stream,long)`

[line 494](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L494)

The length bytes from the stream's position on.

### method `ReDefinition.Vendor.NvidiaFiles.LimitedStream.Read(byte[],int,int)`

[line 501](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L501)

At most what is left of the length, from the stream beneath; 0 once it is used up.

### property `ReDefinition.Vendor.NvidiaFiles.LimitedStream.CanRead`

[line 510](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L510)

True: the stream reads from the one beneath it.

### property `ReDefinition.Vendor.NvidiaFiles.LimitedStream.CanSeek`

[line 512](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L512)

False: inflating reads it forwards only.

### property `ReDefinition.Vendor.NvidiaFiles.LimitedStream.CanWrite`

[line 514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L514)

False: the stream only reads.

### property `ReDefinition.Vendor.NvidiaFiles.LimitedStream.Length`

[line 516](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L516)

Not supported: what is left is known, the whole length is not.

### property `ReDefinition.Vendor.NvidiaFiles.LimitedStream.Position`

[line 518](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L518)

Not supported: the stream reads forwards only.

### method `ReDefinition.Vendor.NvidiaFiles.LimitedStream.Flush`

[line 520](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L520)

Nothing to flush in a stream that only reads.

### method `ReDefinition.Vendor.NvidiaFiles.LimitedStream.Seek(long,SeekOrigin)`

[line 522](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L522)

Not supported: the stream reads forwards only.

### method `ReDefinition.Vendor.NvidiaFiles.LimitedStream.SetLength(long)`

[line 524](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L524)

Not supported: the stream cannot change its length.

### method `ReDefinition.Vendor.NvidiaFiles.LimitedStream.Write(byte[],int,int)`

[line 526](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L526)

Not supported: the stream only reads.

## enum `ReDefinition.Vendor.NvidiaFiles.Use`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L50)

What a file is fetched for.

## class `ReDefinition.Vendor.NvidiaFiles.Entry`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L65)

A file of the release: where it lies in the archive, how it comes out, what it is for.

## struct `ReDefinition.Vendor.NvidiaFiles.Folders`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L214)

Where each use's files lie: where the proxy loads them from, and where the
download puts them. NGX searches a second folder for nvngx\_dlss.dll after
the first, the one next to KSP\_x64.exe (Dlss.cpp), where one found counts
too.

## class `ReDefinition.Vendor.NvidiaFiles.Placement`

[line 359](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L359)

A file checked by Extract into Partial, to go to Target.

## class `ReDefinition.Vendor.NvidiaFiles.LimitedStream`

[line 487](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs#L487)

At most length bytes of a stream, left open: the compressed data, so that
inflating cannot read past it.

