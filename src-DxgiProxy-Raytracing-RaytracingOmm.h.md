# src/DxgiProxy/Raytracing/RaytracingOmm.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h)

## struct `redefinition::nvomm::UsageCount`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L88)

How many micromaps of one subdivision level and format an array holds, or a
geometry's triangles use.

### field `redefinition::nvomm::UsageCount::count`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L91)

The count, the level and the format (kFormat\*).

### field `redefinition::nvomm::UsageCount::subdivisionLevel`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L92)

(with the comment of the run above)

### field `redefinition::nvomm::UsageCount::format`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L93)

(with the comment of the run above)

## struct `redefinition::nvomm::Desc`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L98)

One micromap of an array: where its states start in the array's input data, its
subdivision level and format.

### field `redefinition::nvomm::Desc::byteOffset`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L101)

In the order the comment above names them.

### field `redefinition::nvomm::Desc::subdivisionLevel`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L102)

(with the comment of the run above)

### field `redefinition::nvomm::Desc::format`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L103)

(with the comment of the run above)

## struct `redefinition::nvomm::ArrayInputs`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L107)

What a micromap array is built from.

### field `redefinition::nvomm::ArrayInputs::flags`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L111)

The build flags (kArray\*); the usage counts of the micromaps in it; the GPU
address of their states; the address and stride of their descriptions (Desc).

### field `redefinition::nvomm::ArrayInputs::numOMMUsageCounts`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L112)

(with the comment of the run above)

### field `redefinition::nvomm::ArrayInputs::pOMMUsageCounts`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L113)

(with the comment of the run above)

### field `redefinition::nvomm::ArrayInputs::inputBuffer`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L114)

(with the comment of the run above)

### field `redefinition::nvomm::ArrayInputs::perOMMDescs`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L115)

(with the comment of the run above)

## struct `redefinition::nvomm::ArrayPrebuildInfo`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L119)

The memory a micromap array's build needs, as the driver gives it.

### field `redefinition::nvomm::ArrayPrebuildInfo::resultDataMaxSizeInBytes`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L122)

The most the array takes, and the build's scratch, in bytes.

### field `redefinition::nvomm::ArrayPrebuildInfo::scratchDataSizeInBytes`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L123)

(with the comment of the run above)

## struct `redefinition::nvomm::ArrayPrebuildParams`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L127)

What the function of the id kGetArrayPrebuildInfo takes.

### field `redefinition::nvomm::ArrayPrebuildParams::version`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L130)

Version(sizeof, 1); the inputs asked about; where the driver writes the sizes.

### field `redefinition::nvomm::ArrayPrebuildParams::pDesc`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L131)

(with the comment of the run above)

### field `redefinition::nvomm::ArrayPrebuildParams::pInfo`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L132)

(with the comment of the run above)

## struct `redefinition::nvomm::ArrayBuildDesc`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L136)

A micromap array's build: where it goes, what it is built from, its scratch.

### field `redefinition::nvomm::ArrayBuildDesc::destOpacityMicromapArrayData`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L139)

In the order the comment above names them, GPU addresses.

### field `redefinition::nvomm::ArrayBuildDesc::inputs`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L140)

(with the comment of the run above)

### field `redefinition::nvomm::ArrayBuildDesc::scratchOpacityMicromapArrayData`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L141)

(with the comment of the run above)

## struct `redefinition::nvomm::ArrayPostbuildInfoDesc`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L145)

Information an array's build writes after it; the service asks for none.

### field `redefinition::nvomm::ArrayPostbuildInfoDesc::destBuffer`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L148)

Where it is written, and which information it is.

### field `redefinition::nvomm::ArrayPostbuildInfoDesc::infoType`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L149)

(with the comment of the run above)

## struct `redefinition::nvomm::ArrayBuildParams`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L153)

What the function of the id kBuildArray takes.

### field `redefinition::nvomm::ArrayBuildParams::version`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L156)

Version(sizeof, 1); the build; the information to write after it, here none.

### field `redefinition::nvomm::ArrayBuildParams::pDesc`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L157)

(with the comment of the run above)

### field `redefinition::nvomm::ArrayBuildParams::numPostbuildInfoDescs`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L158)

(with the comment of the run above)

### field `redefinition::nvomm::ArrayBuildParams::pPostbuildInfoDescs`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L159)

(with the comment of the run above)

## struct `redefinition::nvomm::Attachment`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L163)

How a geometry's triangles find their micromaps in an array.

### field `redefinition::nvomm::Attachment::opacityMicromapIndexBuffer`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L168)

Per triangle the index of its micromap or a kIndexFully\* state, with its format;
what is added to each index; the array; the usage counts of the micromaps the
triangles use.

### field `redefinition::nvomm::Attachment::opacityMicromapIndexFormat`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L169)

(with the comment of the run above)

### field `redefinition::nvomm::Attachment::opacityMicromapBaseLocation`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L170)

(with the comment of the run above)

### field `redefinition::nvomm::Attachment::opacityMicromapArray`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L171)

(with the comment of the run above)

### field `redefinition::nvomm::Attachment::numOMMUsageCounts`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L172)

(with the comment of the run above)

### field `redefinition::nvomm::Attachment::pOMMUsageCounts`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L173)

(with the comment of the run above)

## struct `redefinition::nvomm::OmmTriangles`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L177)

Triangles with micromaps: D3D12's own description of them and the attachment.

### field `redefinition::nvomm::OmmTriangles::triangles`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L180)

The two parts the comment above names.

### field `redefinition::nvomm::OmmTriangles::ommAttachment`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L181)

(with the comment of the run above)

## struct `redefinition::nvomm::GeometryDescEx`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L187)

NVAPI\_D3D12\_RAYTRACING\_GEOMETRY\_DESC\_EX: the type, the flags and a union of which
this uses the triangles and the triangles with an OMM, padded to the union's size
(its displacement micromap, sphere and linear swept sphere members).

### field `redefinition::nvomm::GeometryDescEx::type`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L190)

kGeometryType\*, and D3D12\_RAYTRACING\_GEOMETRY\_FLAGS.

### field `redefinition::nvomm::GeometryDescEx::flags`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L191)

(with the comment of the run above)

### field `redefinition::nvomm::GeometryDescEx::(unnamed)::triangles`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L196)

The plain triangles, the triangles with micromaps, and the union's full size.

### field `redefinition::nvomm::GeometryDescEx::(unnamed)::ommTriangles`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L197)

(with the comment of the run above)

### field `redefinition::nvomm::GeometryDescEx::(unnamed)::union_`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L198)

(with the comment of the run above)

## union `redefinition::nvomm::GeometryDescEx::(unnamed)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L193)

The description the type says, in NVAPI's union.

## struct `redefinition::nvomm::InputsEx`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L204)

A structure's inputs as D3D12\_BUILD\_RAYTRACING\_ACCELERATION\_STRUCTURE\_INPUTS has them,
with a stride for the geometries and the extended geometry descriptions.

### field `redefinition::nvomm::InputsEx::type`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L208)

Top or bottom level; the build flags (kBuild\*); how many descriptions and in which
layout; the bytes from one geometry's description to the next.

### field `redefinition::nvomm::InputsEx::flags`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L209)

(with the comment of the run above)

### field `redefinition::nvomm::InputsEx::numDescs`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L210)

(with the comment of the run above)

### field `redefinition::nvomm::InputsEx::descsLayout`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L211)

(with the comment of the run above)

### field `redefinition::nvomm::InputsEx::geometryDescStrideInBytes`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L212)

(with the comment of the run above)

### field `redefinition::nvomm::InputsEx::(unnamed)::instanceDescs`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L218)

A top level's instances on the GPU; a bottom level's geometries as an array, or
as an array of pointers.

### field `redefinition::nvomm::InputsEx::(unnamed)::pGeometryDescs`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L219)

(with the comment of the run above)

### field `redefinition::nvomm::InputsEx::(unnamed)::ppGeometryDescs`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L220)

(with the comment of the run above)

## union `redefinition::nvomm::InputsEx::(unnamed)`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L214)

The descriptions, by the type and the layout.

## struct `redefinition::nvomm::PrebuildExParams`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L225)

What the function of the id kGetPrebuildInfoEx takes.

### field `redefinition::nvomm::PrebuildExParams::version`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L228)

Version(sizeof, 1); the inputs asked about; where the driver writes the sizes.

### field `redefinition::nvomm::PrebuildExParams::pDesc`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L229)

(with the comment of the run above)

### field `redefinition::nvomm::PrebuildExParams::pInfo`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L230)

(with the comment of the run above)

## struct `redefinition::nvomm::BuildDescEx`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L235)

A structure's build as D3D12\_BUILD\_RAYTRACING\_ACCELERATION\_STRUCTURE\_DESC has it, with
the extended inputs.

### field `redefinition::nvomm::BuildDescEx::destAccelerationStructureData`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L239)

Where it goes; its inputs; the structure an update starts from (0 for a build);
its scratch.

### field `redefinition::nvomm::BuildDescEx::inputs`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L240)

(with the comment of the run above)

### field `redefinition::nvomm::BuildDescEx::sourceAccelerationStructureData`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L241)

(with the comment of the run above)

### field `redefinition::nvomm::BuildDescEx::scratchAccelerationStructureData`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L242)

(with the comment of the run above)

## struct `redefinition::nvomm::BuildExParams`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L246)

What the function of the id kBuildStructureEx takes.

### field `redefinition::nvomm::BuildExParams::version`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L249)

Version(sizeof, 1); the build; the information to write after it.

### field `redefinition::nvomm::BuildExParams::pDesc`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L250)

(with the comment of the run above)

### field `redefinition::nvomm::BuildExParams::numPostbuildInfoDescs`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L251)

(with the comment of the run above)

### field `redefinition::nvomm::BuildExParams::pPostbuildInfoDescs`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L252)

(with the comment of the run above)

## struct `redefinition::nvomm::PipelineOptionsParams`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L256)

What the function of the id kSetCreatePipelineStateOptions takes.

### field `redefinition::nvomm::PipelineOptionsParams::version`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L259)

Version(sizeof, 1), and the flags for the pipelines created after (kPipeline\*).

### field `redefinition::nvomm::PipelineOptionsParams::flags`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L260)

(with the comment of the run above)

### variable `redefinition::nvomm::kGetRaytracingCaps`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L30)

The functions' ids for nvapi\_QueryInterface (nvapi\_interface.h), each NVAPI name beside it.

### variable `redefinition::nvomm::kSetCreatePipelineStateOptions`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L31)

NvAPI\_D3D12\_SetCreatePipelineStateOptions

### variable `redefinition::nvomm::kGetArrayPrebuildInfo`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L33)

NvAPI\_D3D12\_GetRaytracingOpacityMicromapArrayPrebuildInfo

### variable `redefinition::nvomm::kBuildArray`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L34)

NvAPI\_D3D12\_BuildRaytracingOpacityMicromapArray

### variable `redefinition::nvomm::kGetPrebuildInfoEx`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L36)

NvAPI\_D3D12\_GetRaytracingAccelerationStructurePrebuildInfoEx

### variable `redefinition::nvomm::kBuildStructureEx`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L37)

NvAPI\_D3D12\_BuildRaytracingAccelerationStructureEx

### variable `redefinition::nvomm::kCapsOpacityMicromap`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L39)

NVAPI\_D3D12\_RAYTRACING\_CAPS\_TYPE\_OPACITY\_MICROMAP

### variable `redefinition::nvomm::kCapStandard`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L40)

NVAPI\_D3D12\_RAYTRACING\_OPACITY\_MICROMAP\_CAP\_STANDARD

### variable `redefinition::nvomm::kPipelineEnableOmm`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L42)

NVAPI\_D3D12\_PIPELINE\_CREATION\_STATE\_FLAGS\_ENABLE\_OMM\_SUPPORT

### variable `redefinition::nvomm::kArrayPreferFastTrace`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L45)

NVAPI\_D3D12\_RAYTRACING\_OPACITY\_MICROMAP\_ARRAY\_BUILD\_FLAGS

### variable `redefinition::nvomm::kArrayPreferFastBuild`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L46)

(with the comment of the run above)

### variable `redefinition::nvomm::kFormat2State`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L48)

NVAPI\_D3D12\_RAYTRACING\_OPACITY\_MICROMAP\_FORMAT

### variable `redefinition::nvomm::kFormat4State`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L49)

...\_OC1\_4\_STATE

### variable `redefinition::nvomm::kMaxSubdivisionLevel`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L51)

NVAPI\_D3D12\_RAYTRACING\_OPACITY\_MICROMAP\_OC1\_MAX\_SUBDIVISION\_LEVEL

### variable `redefinition::nvomm::kArrayAlignment`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L53)

NVAPI\_D3D12\_RAYTRACING\_OPACITY\_MICROMAP\_ARRAY\_BYTE\_ALIGNMENT

### variable `redefinition::nvomm::kIndexFullyTransparent`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L58)

NVAPI\_D3D12\_RAYTRACING\_OPACITY\_MICROMAP\_SPECIAL\_INDEX: "If a triangle has a uniform
OMM state in a BLAS build, it is preferable to signal this explicitly rather than
attaching a single state OMM."

### variable `redefinition::nvomm::kIndexFullyOpaque`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L59)

(with the comment of the run above)

### variable `redefinition::nvomm::kIndexFullyUnknownTransparent`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L60)

(with the comment of the run above)

### variable `redefinition::nvomm::kIndexFullyUnknownOpaque`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L61)

(with the comment of the run above)

### variable `redefinition::nvomm::kBuildAllowUpdate`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L65)

NVAPI\_D3D12\_RAYTRACING\_ACCELERATION\_STRUCTURE\_BUILD\_FLAGS\_EX (the first six are
D3D12\_RAYTRACING\_ACCELERATION\_STRUCTURE\_BUILD\_FLAGS at other places).

### variable `redefinition::nvomm::kBuildAllowCompaction`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L66)

(with the comment of the run above)

### variable `redefinition::nvomm::kBuildPreferFastTrace`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L67)

(with the comment of the run above)

### variable `redefinition::nvomm::kBuildPreferFastBuild`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L68)

(with the comment of the run above)

### variable `redefinition::nvomm::kBuildPerformUpdate`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L69)

(with the comment of the run above)

### variable `redefinition::nvomm::kBuildAllowDisableOmms`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L72)

"Only applicable for BLAS builds. If enabled, any instances referencing this BLAS are
allowed to disable the OMM test through the ...\_INSTANCE\_FLAG\_DISABLE\_OMMS\_EX flag."

### variable `redefinition::nvomm::kGeometryTypeTriangles`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L75)

NVAPI\_D3D12\_RAYTRACING\_GEOMETRY\_TYPE\_EX

### variable `redefinition::nvomm::kGeometryTypeOmmTriangles`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L76)

(with the comment of the run above)

### variable `redefinition::nvomm::kInstanceForceOmm2State`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L83)

NVAPI\_D3D12\_RAYTRACING\_INSTANCE\_FLAGS\_EX beyond D3D12's own four.
FORCE\_OMM\_2\_STATE: "Ignore the Unknown state and only consider the Transparent/Opaque
bit for all 4-state OMMs". DISABLE\_OMMS: "Disable OMMs for all triangles, and revert
to using geometry opaque/non-opaque state instead (legacy behavior). ... only valid
if the referenced BLAS was built with the ...\_ALLOW\_DISABLE\_OMMS\_EX flag".

### variable `redefinition::nvomm::kInstanceDisableOmms`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L84)

(with the comment of the run above)

### function `redefinition::nvomm::Version(size_t size ,uint32_t version)`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L269)

MAKE\_NVAPI\_VERSION: the structure's size, the version number in the high word.

### type `redefinition::nvomm::GetRaytracingCapsFn`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L275)

NVAPI\_INTERFACE: extern "C" NvAPI\_Status \_\_cdecl.

### type `redefinition::nvomm::SetCreatePipelineStateOptionsFn`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L276)

(with the comment of the run above)

### type `redefinition::nvomm::GetArrayPrebuildInfoFn`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L277)

(with the comment of the run above)

### type `redefinition::nvomm::BuildArrayFn`

[line 278](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L278)

(with the comment of the run above)

### type `redefinition::nvomm::GetPrebuildInfoExFn`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L279)

(with the comment of the run above)

### type `redefinition::nvomm::BuildStructureExFn`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.h#L280)

(with the comment of the run above)

