# tools/fetch_amd_runtime.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/fetch_amd_runtime.py)

### module `tools/fetch_amd_runtime.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/fetch_amd_runtime.py#L1)

Fetches AMD's FidelityFX runtimes for the player package.

The package ships amd\_fidelityfx\_framegeneration\_dx12.dll, for frame generation, and
amd\_fidelityfx\_denoiser\_dx12.dll, AMD FSR Ray Regeneration for the raytracing, next to
KSP\_x64.exe, where the proxy (dxgi.dll) loads them (docs/development/packaging.md).
They are AMD's signed binaries, unmodified, redistributed under AMD's licence, which
the package reproduces next to them (licenses/AMD-FidelityFX-SDK-license.md). The DLLs
themselves are not kept in this repository: this script downloads exactly the pinned
files from AMD's FidelityFX SDK release and checks them byte for byte against the
SHA-256 in third\_party/amd/, which the package build checks as well.

Usage:  python tools/fetch\_amd\_runtime.py

### function `sha256`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/fetch_amd_runtime.py#L29)

The SHA-256 of the file, as lower-case hex.

### function `fetch`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/fetch_amd_runtime.py#L38)

Download one DLL into third\_party/amd unless it is there and matches its .sha256 pin; 1 if the download does not
    match (nothing is kept), else 0.

### function `main`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/fetch_amd_runtime.py#L64)

Fetch every file; 1 if any failed.

