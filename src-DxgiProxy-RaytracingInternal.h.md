# src/DxgiProxy/RaytracingInternal.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h)

### variable `redefinition::kAttributeFloats`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L13)

Per vertex: normal (three floats), texture coordinate (two), colour (four bytes).

### variable `redefinition::kUnusedMs`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L16)

A shared copy of a Unity texture not used for this long is released.

### variable `redefinition::kTimestampTraceEnd`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L20)

Start, after the build, after each pass.
The frame's start, the end of its scene build, each pass's end; then, past them,
the build's parts: the meshes built, the material textures uploaded.

### variable `redefinition::kTimestampMeshesBuilt`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L21)

(with the comment of the run above)

### variable `redefinition::kTimestampMaterialsUploaded`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L22)

(with the comment of the run above)

### variable `redefinition::kTimestampRrStart`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L24)

Ray Reconstruction's list: its start, the end of its guide pass, its end.

### variable `redefinition::kTimestampRrGuides`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L25)

(with the comment of the run above)

### variable `redefinition::kTimestampRrEnd`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L26)

(with the comment of the run above)

### variable `redefinition::kTimestampGuidesEnd`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L28)

The end of the frame's guide pass for Ray Reconstruction, which follows the last pass.

### variable `redefinition::kTimestampsPerSlot`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L29)

(with the comment of the run above)

### struct `redefinition::RtPassEntry`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L33)

The passes, by the signal bit that asks for them, and the entry point each is
compiled from (CMakeLists.txt embeds them as RT\_&lt;entry&gt;).

### field `redefinition::RtPassEntry::signal`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L36)

The signal bit (kRtSignal\*), and the resource name its compiled shader is under.

### field `redefinition::RtPassEntry::resource`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L37)

(with the comment of the run above)

### variable `redefinition::kRtPasses`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L40)

Every pass the frame may run, one per signal.

### variable `redefinition::kRtPassTimings`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L51)

The passes in the order they run, each by its place in PassTimings: the signals
first, then the denoiser, then what reads the denoised signals.

### variable `redefinition::kRtDenoiseEntries`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L56)

The entry points of the passes after the trace (RaytracingShaders/Denoise.hlsl and
the others beside it), and of the radiance cache's (RadianceCache.hlsl) and of the
diffuse light's and the reflections' passes with it (Raytracing.hlsl).

### function `redefinition::RtBufferDesc(UINT64 size ,D3D12_RESOURCE_FLAGS flags)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingInternal.h#L64)

A buffer's description: at least 256 bytes, row major.

