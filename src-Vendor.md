# Vendor

What ReDefinition needs from the GPU makers: the class of the player's graphics card, and the
download and install of NVIDIA's, Intel's and the RTX 30 package's files.

## Start here

| File | Read it for |
|---|---|
| [`src/Vendor/TechniqueFiles.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/TechniqueFiles.cs) | What choosing a technique with missing files does, step by step |
| [`src/Vendor/GpuClass.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs) | `GpuClass`, the classes profile values differ by, and `GpuClass.Of` |
| [`src/Vendor/NvidiaFiles.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaFiles.cs) | The Streamline release's entries, checksums, `NvidiaFiles.Extract` and `NvidiaFiles.PlaceAll` |
| [`src/Vendor/NvidiaDownloader.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs) | The download: ranges from the archive, a thread for the check, the dialog |
| [`src/Vendor/AmperePackage.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmperePackage.cs) | The dlssg_for_sm86 zip and what comes out of it |

## What it does

- `GpuClass` sorts the adapter into RTX 20 to RTX 50, older NVIDIA, Radeon and Intel classes.
- `NvidiaFiles` and `IntelFiles` describe the vendors' releases. Each file has an offset, sizes
  and a checksum.
- `NvidiaDownloader` and `IntelDownloader` fetch only the needed entries of the vendor's archive,
  after the player accepts the vendor's licence in a dialog.
- `AmperePackage`, `AmpereFrameGeneration` and `AmpereOptions` install the community package
  that runs DLSS frame generation on RTX 30 and RTX 20, and edit its ini.
- `TechniqueFiles` chains the dialogs for the files a chosen technique lacks, and chooses the
  technique only once they are in place.
- ReDefinition ships none of these DLLs. The player downloads or places them.

## What it uses and what uses it

It uses Core, Modules, Proxy, Ui and Window. Modules, Probe, Settings and Window use it.

## Rules of the area

- A download places all files or none. Every file is checked against its checksum in a partial
  file beside its target, and `NvidiaFiles.PlaceAll` moves them only when all are right.
- `NvidiaFiles`, `IntelFiles`, `AmperePackage` and `AmpereOptions` stay free of Unity, for their
  tests in [`tests/ReDefinition.Tests`](https://github.com/CaptainKeyboard/ReDefinition/tree/main/tests/ReDefinition.Tests) (`NvidiaFilesTests.cs`, `IntelFilesTests.cs`,
  `AmperePackageTests.cs`, `AmpereOptionsTests.cs`).
- The check and the placing run on a thread of their own. The download's thread counts the
  received bytes, and the settings row reads them on the main thread
  ([`src/Vendor/NvidiaDownloader.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/NvidiaDownloader.cs)).
- A new release of a vendor's SDK changes the figures in `NvidiaFiles` or `IntelFiles`. Read
  them from the release again; do not guess them.
- `AmperePackage` pins no file, because the package's layout changes between releases. What has
  to be there is checked, and each file comes out with the size and CRC-32 the zip gives it.
- DLSS takes new files at once. Streamline and the Intel frame generation DLLs load when KSP
  starts, so frame generation runs after a restart.

300 elements in 9 files, 100.0 % documented.

**Uses:** [Core](src-Core), [Modules](src-Modules), [Proxy](src-Proxy), [Ui](src-Ui), [Window](src-Window)

**Used by:** [Modules](src-Modules), [Probe](src-Probe), [Settings](src-Settings), [Window](src-Window)

| File | What it is |
|---|---|
| [AmpereFrameGeneration.cs](src-Vendor-AmpereFrameGeneration.cs) | DLSS frame generation on GeForce RTX 30 and RTX 20 through sdli1995's dlssg\_for\_sm86 (AmperePackage), which ReDefinition neither ships nor downloads: offered in the settings window on those GPUs, as NvidiaDownloader offers NVIDIA's files. |
| [AmpereOptions.cs](src-Vendor-AmpereOptions.cs) | The choices of dlssg\_for\_sm86's dlssg\_sm86.ini (AmperePackage) the settings window offers, and the editing of that file in place: its comments, which are the project's own instructions, stay as they are. |
| [AmperePackage.cs](src-Vendor-AmperePackage.cs) | dlssg\_for\_sm86, sdli1995's community project (MIT; NVIDIA's DLSS frame generation runtime and kernels rebuilt from it inside), runs DLSS frame generation on GeForce RTX 30 and RTX 20. |
| [GpuClass.cs](src-Vendor-GpuClass.cs) | The classes of graphics card the profiles' values differ by: what the card can run, not a model. |
| [IntelDownloader.cs](src-Vendor-IntelDownloader.cs) | The player's download of Intel's DLLs (IntelFiles) from Intel's own release of the XeSS SDK on GitHub, as NvidiaDownloader does NVIDIA's. |
| [IntelFiles.cs](src-Vendor-IntelFiles.cs) | Intel's DLLs XeSS needs, as they lie in Intel's own release of the XeSS SDK 3.0.2 on GitHub: libxess.dll for XeSS super resolution, libxess\_fg.dll and libxell.dll for XeSS frame generation and XeLL. |
| [NvidiaDownloader.cs](src-Vendor-NvidiaDownloader.cs) | The player's download of NVIDIA's DLLs (NvidiaFiles) from NVIDIA's own release on GitHub. |
| [NvidiaFiles.cs](src-Vendor-NvidiaFiles.cs) | NVIDIA's DLLs DLSS and DLSS frame generation need, as they lie in NVIDIA's own release of the Streamline SDK 2.14.16 on GitHub, and what the player's GPU gets of them. |
| [TechniqueFiles.cs](src-Vendor-TechniqueFiles.cs) | What choosing a technique whose files are missing does. |
