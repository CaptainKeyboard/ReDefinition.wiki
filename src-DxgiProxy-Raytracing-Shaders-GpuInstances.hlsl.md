# src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl)

## struct `Group`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L11)

A run of the GPU's instances as AddGpuInstancesLocked writes it (GpuGroup,
RaytracingScene.cpp): one mesh and material for all of them.

## struct `InstanceDesc`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L28)

D3D12\_RAYTRACING\_INSTANCE\_DESC: the transform's rows, InstanceID (24 bits) and
InstanceMask (8), InstanceContributionToHitGroupIndex (24) and Flags (8), the
bottom-level structure's address.

## struct `InstanceData`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L38)

RtCommon.hlsli's InstanceData.

### field `Group::blas`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L16)

The mesh's structure's address, low half first, and its descriptor slot. Then come the
material's index among the frame's, where the run starts in t7 and how long it is, and
its first instance's place among the GPU's instances.

### field `Group::meshSlot`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L17)

(with the comment of the run above)

### field `Group::material`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L18)

(with the comment of the run above)

### field `Group::first`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L19)

(with the comment of the run above)

### field `Group::count`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L20)

(with the comment of the run above)

### field `Group::start`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L21)

(with the comment of the run above)

### field `Group::maskFlags`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L22)

the ray mask in the low byte, the instance's flags above

### field `InstanceDesc::rows`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L31)

The fields in the order the comment above gives them.

### field `InstanceDesc::idMask`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L32)

(with the comment of the run above)

### field `InstanceDesc::contributionFlags`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L33)

(with the comment of the run above)

### field `InstanceDesc::blas`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L34)

(with the comment of the run above)

### field `InstanceData::meshSlot`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L42)

The mesh's descriptor slot, the material's index, the instance's flags, padding, and the
normals' matrix in three padded rows.

### field `InstanceData::material`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L43)

(with the comment of the run above)

### field `InstanceData::flags`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L44)

(with the comment of the run above)

### field `InstanceData::pad`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L45)

(with the comment of the run above)

### field `InstanceData::normalRows`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L46)

(with the comment of the run above)

### variable `groups`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L51)

The groups, t7's transforms, and the scene's descriptions and data, written past the CPU's
instances.

### variable `transforms`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L52)

(with the comment of the run above)

### variable `descs`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L53)

(with the comment of the run above)

### variable `data`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L54)

(with the comment of the run above)

### cbuffer `Step`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L57)

The dispatch's root constants (AddGpuInstancesLocked).

### field `Step::groupCount`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L60)

How many groups and GPU instances there are, and how many of the CPU's come before them.

### field `Step::gpuCount`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L61)

(with the comment of the run above)

### field `Step::cpuCount`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L62)

(with the comment of the run above)

### field `Step::unused`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L63)

(with the comment of the run above)

### variable `kPerRow`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L67)

The instances to a row of t7, and the instance flags the descriptions take.

### variable `kCullDisable`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L68)

D3D12\_RAYTRACING\_INSTANCE\_FLAG\_TRIANGLE\_CULL\_DISABLE

### variable `kNonOpaque`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L69)

D3D12\_RAYTRACING\_INSTANCE\_FLAG\_FORCE\_NON\_OPAQUE

### variable `kDisableOmms`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L70)

NVAPI\_D3D12\_RAYTRACING\_INSTANCE\_FLAG\_DISABLE\_OMMS\_EX

### variable `kTerrain`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L71)

(with the comment of the run above)

### variable `kCutout`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L72)

(with the comment of the run above)

### function `GpuInstances(uint3 id SV_DispatchThreadID)`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/GpuInstances.hlsl#L76)

One GPU instance a thread: its group found, its transform read, its description and data
written at its place after the CPU's.

