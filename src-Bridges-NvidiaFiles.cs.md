# src/Bridges/NvidiaFiles.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs)

### class `ReDefinition.Bridges.NvidiaFiles`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L23)

NVIDIA's DLLs DLSS and DLSS frame generation need, as they lie in NVIDIA's
own release of the Streamline SDK 2.14.16 on GitHub, and what the player's
GPU gets of them. The player downloads them from NVIDIA's release after
accepting NVIDIA's licences (NvidiaDownloader).

Every figure below was read from that release: the entry's offset, sizes and
name from the archive's central directory and local headers (general purpose
flags 0 -- no data descriptor -- and no extra field in any of them), the
checksums from the files of the same release, whose DLLs carry NVIDIA's valid
signatures. Only the entries' bytes are fetched, not the 276 MB archive; a
file that does not come out as the checksum says is not placed.

Everything here is free of Unity, for the tests (NvidiaFilesTests).

### constant `ReDefinition.Bridges.NvidiaFiles.ArchiveUrl`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L26)

NVIDIA's archive of the release, whose entries' bytes are fetched by range.

### constant `ReDefinition.Bridges.NvidiaFiles.RtxLicenceUrl`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L31)

The licences, in the repository at the release's tag; the same texts as
the notices the download puts next to the files.

### constant `ReDefinition.Bridges.NvidiaFiles.ReflexLicenceUrl`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.Bridges.NvidiaFiles.StreamlineLicenceUrl`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L35)

(with the comment of the run above)

### constant `ReDefinition.Bridges.NvidiaFiles.ThirdPartyLicencesUrl`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Bridges.NvidiaFiles.Turing`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L44)

NV\_GPU\_ARCHITECTURE\_ID and NV\_GPU\_ARCH\_IMPLEMENTATION\_ID (nvapi.h). What NGX
asks of the GPU, as it logged it: "minHW 0x160" for DLSS, "minHW 0x190" for
DLSS frame generation. Of Turing, TU102, TU104 and TU106 are the RTX 20
series; TU116 and TU117, the GTX 16 series, have no DLSS. Architecture ids
from 0xE0000000 on are Tegra's.

### constant `ReDefinition.Bridges.NvidiaFiles.Ada`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L45)

(with the comment of the run above)

### constant `ReDefinition.Bridges.NvidiaFiles.TegraFrom`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Bridges.NvidiaFiles.RtxTuring`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L47)

(with the comment of the run above)

### enum `ReDefinition.Bridges.NvidiaFiles.Use`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L50)

What a file is fetched for.

### enum member `ReDefinition.Bridges.NvidiaFiles.Use.Dlss`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L53)

nvngx\_dlss.dll: DLSS itself.

### enum member `ReDefinition.Bridges.NvidiaFiles.Use.Streamline`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L56)

Streamline's core with sl.dlss\_d.dll and nvngx\_dlssd.dll: DLSS Ray
Reconstruction for the raytracing, on every GPU that runs DLSS.

### enum member `ReDefinition.Bridges.NvidiaFiles.Use.FrameGeneration`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L59)

sl.dlss\_g.dll, sl.reflex.dll and nvngx\_dlssg.dll on top: DLSS frame
generation.

### enum member `ReDefinition.Bridges.NvidiaFiles.Use.Both`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L61)

A licence text for both.

### class `ReDefinition.Bridges.NvidiaFiles.Entry`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L65)

A file of the release: where it lies in the archive, how it comes out, what it is for.

### field `ReDefinition.Bridges.NvidiaFiles.Entry.Name`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L67)

its path in the archive

### field `ReDefinition.Bridges.NvidiaFiles.Entry.FileName`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L68)

its name on the player's disk

### field `ReDefinition.Bridges.NvidiaFiles.Entry.Offset`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L69)

of its local header

### field `ReDefinition.Bridges.NvidiaFiles.Entry.CompressedSize`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Bridges.NvidiaFiles.Entry.Size`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Bridges.NvidiaFiles.Entry.Sha256`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Bridges.NvidiaFiles.Entry.Use`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Bridges.NvidiaFiles.Entry.Notice`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L75)

A licence text, fetched with a DLL of a use it covers.

### field `ReDefinition.Bridges.NvidiaFiles.Entry.ExactVersion`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L79)

Only Streamline 2.14.16 runs (Streamline.h): a file of another version
or content counts as missing. NGX's DLLs the player brought, whatever
their version, stay.

### field `ReDefinition.Bridges.NvidiaFiles.Entry.Release`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L82)

Whose release it comes from, for the messages: Extract and PlaceAll
serve Intel's XeSS files as well (IntelFiles).

### property `ReDefinition.Bridges.NvidiaFiles.Entry.RangeStart`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L85)

The bytes of the archive that hold it: local header, name, data.

### property `ReDefinition.Bridges.NvidiaFiles.Entry.RangeEnd`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L87)

The range's last byte: 30 bytes of local header, the name, then the compressed data.

### property `ReDefinition.Bridges.NvidiaFiles.Entry.RangeLength`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L89)

The size of that range in bytes.

### field `ReDefinition.Bridges.NvidiaFiles.All`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L93)

Every file NVIDIA's release gives, with the figures read from it.

### method `ReDefinition.Bridges.NvidiaFiles.DlssRuns(uint,uint)`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L178)

Whether the GPU runs DLSS: an RTX GPU from Turing on, and no Tegra.

### method `ReDefinition.Bridges.NvidiaFiles.FrameGenerationRuns(uint)`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L185)

Whether the GPU runs DLSS frame generation by itself: Ada or later, and no Tegra.

### method `ReDefinition.Bridges.NvidiaFiles.For(uint,uint,bool)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L194)

What a GPU can use: DLSS and Ray Reconstruction on an RTX GPU from Turing on,
frame generation from Ada on -- and on an RTX 30 or 20 with the dlssg\_for\_sm86 package in
place (ampereFrameGeneration), whose DLSS-G needs Streamline's frame generation plugins
too -- and the licence texts of what it gets. Nothing for another GPU, or an unknown one (0).

### struct `ReDefinition.Bridges.NvidiaFiles.Folders`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L213)

Where each use's files lie: where the proxy loads them from, and where the
download puts them. NGX searches a second folder for nvngx\_dlss.dll after
the first, the one next to KSP\_x64.exe (Dlss.cpp), where one found counts
too.

### field `ReDefinition.Bridges.NvidiaFiles.Folders.Dlss`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L216)

nvngx\_dlss.dll's folder; the second one NGX searches for it, or none; the folder of Streamline's files.

### field `ReDefinition.Bridges.NvidiaFiles.Folders.DlssAlso`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L217)

(with the comment of the run above)

### field `ReDefinition.Bridges.NvidiaFiles.Folders.FrameGeneration`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L218)

(with the comment of the run above)

### method `ReDefinition.Bridges.NvidiaFiles.FolderOf(Entry,Folders,bool)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L223)

The folder of an entry. A licence text for both goes with DLSS where
nvngx\_dlss.dll is fetched too, with frame generation otherwise.

### method `ReDefinition.Bridges.NvidiaFiles.Missing(Folders,IList<Entry>)`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L234)

Of the entries, those not on disk as needed: absent, or for an exact
version not NVIDIA's release. A licence text counts only with a DLL of a
use it covers missing, so that DLLs in place are not offered a download
for a text alone.

### field `ReDefinition.Bridges.NvidiaFiles.checkedFiles`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L261)

An exact version's checksum, known per file as it was when read: the
settings window asks each time it opens.

### method `ReDefinition.Bridges.NvidiaFiles.Present(string,Entry)`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L266)

Whether the entry's file is in the folder as needed: there, and for an exact version of NVIDIA's size
and checksum, the checksum cached by size and time of writing.

### method `ReDefinition.Bridges.NvidiaFiles.DownloadSize(IEnumerable<Entry>)`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L287)

The bytes the entries' ranges fetch together, for the download's size.

### method `ReDefinition.Bridges.NvidiaFiles.Extract(Entry,Stream,Stream)`

[line 299](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L299)

The file out of the archive's bytes RangeStart to RangeEnd, read from range
and written to output: the local header as the release has it, the data
inflated, its size and checksum as they have to be. Throws
InvalidDataException with the reason otherwise; output then holds
something that must not be used.

### class `ReDefinition.Bridges.NvidiaFiles.Placement`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L358)

A file checked by Extract into Partial, to go to Target.

### field `ReDefinition.Bridges.NvidiaFiles.Placement.Entry`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L361)

The entry, the checked file waiting beside its target, and where it goes.

### field `ReDefinition.Bridges.NvidiaFiles.Placement.Partial`

[line 362](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L362)

(with the comment of the run above)

### field `ReDefinition.Bridges.NvidiaFiles.Placement.Target`

[line 363](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L363)

(with the comment of the run above)

### field `ReDefinition.Bridges.NvidiaFiles.Placement.Backup`

[line 366](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L366)

Set while placing: where a different file already there was moved, and
whether this file went in.

### field `ReDefinition.Bridges.NvidiaFiles.Placement.Placed`

[line 367](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L367)

(with the comment of the run above)

### method `ReDefinition.Bridges.NvidiaFiles.PartialPath(string)`

[line 371](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L371)

Where a file is written while it downloads, beside its target, until PlaceAll moves it there.

### method `ReDefinition.Bridges.NvidiaFiles.PlaceAll(IList<Placement>)`

[line 381](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L381)

Every file into place, or none. A different file already there is kept,
renamed to name.old (then .old2 and on); one that is the same stays as it
is. Should any step fail, every file placed so far is
taken out again, every renamed one goes back under its name, and the
exception says so. Returns the backups' names.

### method `ReDefinition.Bridges.NvidiaFiles.Sha256(Stream)`

[line 440](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L440)

The SHA-256 of the stream from its position to its end, in upper-case hex.

### method `ReDefinition.Bridges.NvidiaFiles.Sha256(byte[])`

[line 446](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L446)

The SHA-256 of the bytes, in upper-case hex.

### method `ReDefinition.Bridges.NvidiaFiles.Hex(byte[])`

[line 452](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L452)

The hash as upper-case hex, as the entries' checksums are written.

### method `ReDefinition.Bridges.NvidiaFiles.ReadFully(Stream,byte[])`

[line 460](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L460)

Reads until the buffer is full or the stream ends; how many bytes were read.

### method `ReDefinition.Bridges.NvidiaFiles.ReadUInt16(byte[],int)`

[line 473](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L473)

A little-endian unsigned 16-bit number at that offset, as zip headers hold it.

### method `ReDefinition.Bridges.NvidiaFiles.ReadUInt32(byte[],int)`

[line 479](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L479)

A little-endian unsigned 32-bit number at that offset, as zip headers hold it.

### class `ReDefinition.Bridges.NvidiaFiles.LimitedStream`

[line 486](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L486)

At most length bytes of a stream, left open: the compressed data, so that
inflating cannot read past it.

### field `ReDefinition.Bridges.NvidiaFiles.LimitedStream.inner`

[line 489](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L489)

The stream beneath, and how many of its bytes may still be read.

### field `ReDefinition.Bridges.NvidiaFiles.LimitedStream.left`

[line 490](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L490)

(with the comment of the run above)

### constructor `ReDefinition.Bridges.NvidiaFiles.LimitedStream.LimitedStream(Stream,long)`

[line 493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L493)

The length bytes from the stream's position on.

### method `ReDefinition.Bridges.NvidiaFiles.LimitedStream.Read(byte[],int,int)`

[line 500](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L500)

At most what is left of the length, from the stream beneath; 0 once it is used up.

### property `ReDefinition.Bridges.NvidiaFiles.LimitedStream.CanRead`

[line 509](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L509)

True: the stream reads from the one beneath it.

### property `ReDefinition.Bridges.NvidiaFiles.LimitedStream.CanSeek`

[line 511](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L511)

False: inflating reads it forwards only.

### property `ReDefinition.Bridges.NvidiaFiles.LimitedStream.CanWrite`

[line 513](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L513)

False: the stream only reads.

### property `ReDefinition.Bridges.NvidiaFiles.LimitedStream.Length`

[line 515](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L515)

Not supported: what is left is known, the whole length is not.

### property `ReDefinition.Bridges.NvidiaFiles.LimitedStream.Position`

[line 517](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L517)

Not supported: the stream reads forwards only.

### method `ReDefinition.Bridges.NvidiaFiles.LimitedStream.Flush`

[line 519](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L519)

Nothing to flush in a stream that only reads.

### method `ReDefinition.Bridges.NvidiaFiles.LimitedStream.Seek(long,SeekOrigin)`

[line 521](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L521)

Not supported: the stream reads forwards only.

### method `ReDefinition.Bridges.NvidiaFiles.LimitedStream.SetLength(long)`

[line 523](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L523)

Not supported: the stream cannot change its length.

### method `ReDefinition.Bridges.NvidiaFiles.LimitedStream.Write(byte[],int,int)`

[line 525](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NvidiaFiles.cs#L525)

Not supported: the stream only reads.

