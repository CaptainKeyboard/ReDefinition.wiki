# src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h)

## struct `redefinition::nvmg::ClasDesc`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L44)

A build of BLAS from CLAS: the most CLAS in all and in one BLAS.

### field `redefinition::nvmg::ClasDesc::maxTotalClasCount`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L47)

In the order the comment above names them.

### field `redefinition::nvmg::ClasDesc::maxClasCountPerArg`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L48)

(with the comment of the run above)

## struct `redefinition::nvmg::TrianglesDesc`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L52)

A build of CLAS from triangles: the bounds the driver sizes the operation by.

### field `redefinition::nvmg::TrianglesDesc::vertexFormat`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L57)

The vertices' DXGI\_FORMAT; the highest geometry index and the most geometries in
one cluster; the most triangles and vertices in one cluster and in all; the least
bits a cluster's positions are truncated by.

### field `redefinition::nvmg::TrianglesDesc::maxGeometryIndexValue`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L58)

(with the comment of the run above)

### field `redefinition::nvmg::TrianglesDesc::maxUniqueGeometryCountPerArg`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L59)

(with the comment of the run above)

### field `redefinition::nvmg::TrianglesDesc::maxTriangleCountPerArg`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L60)

(with the comment of the run above)

### field `redefinition::nvmg::TrianglesDesc::maxVertexCountPerArg`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L61)

(with the comment of the run above)

### field `redefinition::nvmg::TrianglesDesc::maxTotalTriangleCount`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L62)

(with the comment of the run above)

### field `redefinition::nvmg::TrianglesDesc::maxTotalVertexCount`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L63)

(with the comment of the run above)

### field `redefinition::nvmg::TrianglesDesc::minPositionTruncateBitCount`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L64)

(with the comment of the run above)

## struct `redefinition::nvmg::MovesDesc`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L69)

A move of cluster structures, which the service does not use: what is moved, and the
most bytes.

### field `redefinition::nvmg::MovesDesc::type`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L72)

In the order the comment above names them.

### field `redefinition::nvmg::MovesDesc::maxBytesMoved`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L73)

(with the comment of the run above)

## struct `redefinition::nvmg::Inputs`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L77)

One cluster operation's inputs, for its sizes and its execution alike.

### field `redefinition::nvmg::Inputs::maxArgCount`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L80)

The most arguments (structures to make); kFlag\*; kType\*; kMode\*.

### field `redefinition::nvmg::Inputs::flags`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L81)

(with the comment of the run above)

### field `redefinition::nvmg::Inputs::type`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L82)

(with the comment of the run above)

### field `redefinition::nvmg::Inputs::mode`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L83)

(with the comment of the run above)

### field `redefinition::nvmg::Inputs::(unnamed)::clasDesc`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L88)

For kTypeBuildBlasFromClas, kTypeBuildClasFromTriangles, and a move.

### field `redefinition::nvmg::Inputs::(unnamed)::trianglesDesc`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L89)

(with the comment of the run above)

### field `redefinition::nvmg::Inputs::(unnamed)::movesDesc`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L90)

(with the comment of the run above)

## union `redefinition::nvmg::Inputs::(unnamed)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L85)

The description the type takes.

## struct `redefinition::nvmg::RequirementsInfo`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L95)

The memory a cluster operation needs, as the driver gives it.

### field `redefinition::nvmg::RequirementsInfo::resultDataMaxSizeInBytes`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L98)

The most its results take, and its scratch, in bytes.

### field `redefinition::nvmg::RequirementsInfo::scratchDataSizeInBytes`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L99)

(with the comment of the run above)

## struct `redefinition::nvmg::RequirementsParams`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L103)

What the function of the id kGetRequirements takes.

### field `redefinition::nvmg::RequirementsParams::version`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L106)

Version(sizeof, 1); the inputs asked about; where the driver writes the sizes.

### field `redefinition::nvmg::RequirementsParams::pInput`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L107)

(with the comment of the run above)

### field `redefinition::nvmg::RequirementsParams::pInfo`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L108)

(with the comment of the run above)

## struct `redefinition::nvmg::TriangleClusterArgs`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L112)

NVAPI\_D3D12\_RAYTRACING\_ACCELERATION\_STRUCTURE\_MULTI\_INDIRECT\_TRIANGLE\_CLUSTER\_ARGS

### field `redefinition::nvmg::TriangleClusterArgs::clusterId`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L120)

One CLAS from triangles, read by the GPU. The first fields are its id and flags.
Then come its triangles' and vertices' count, the bits its positions are truncated
by, and the index formats. Then come its triangles' geometry index and flags (here
the cluster's number in the mesh, opaque). The last fields are the strides and
addresses of its indices, vertices, per-triangle geometry indices and micromaps,
0 for none.

### field `redefinition::nvmg::TriangleClusterArgs::clusterFlags`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L121)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::triangleCount`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L122)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::vertexCount`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L123)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::positionTruncateBitCount`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L124)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::indexFormat`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L125)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::opacityMicromapIndexFormat`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L126)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::baseGeometryIndexAndFlags`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L127)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::indexBufferStride`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L128)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::vertexBufferStride`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L129)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::geometryIndexAndFlagsBufferStride`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L130)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::opacityMicromapIndexBufferStride`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L131)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::indexBuffer`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L132)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::vertexBuffer`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L133)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::geometryIndexAndFlagsBuffer`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L134)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::opacityMicromapArray`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L135)

(with the comment of the run above)

### field `redefinition::nvmg::TriangleClusterArgs::opacityMicromapIndexBuffer`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L136)

(with the comment of the run above)

## struct `redefinition::nvmg::ClusterArgs`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L140)

One cluster BLAS from CLAS, read by the GPU.

### field `redefinition::nvmg::ClusterArgs::clusterCount`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L143)

How many CLAS, padding, and the GPU address of their addresses.

### field `redefinition::nvmg::ClusterArgs::reserved`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L144)

(with the comment of the run above)

### field `redefinition::nvmg::ClusterArgs::clusterVAs`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L145)

(with the comment of the run above)

## struct `redefinition::nvmg::OperationDesc`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L149)

One execution of a cluster operation.

### field `redefinition::nvmg::OperationDesc::inputs`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L159)

Its inputs, as asked about for its memory. The address resolution flags are 0 here:
every address below points at its data itself, none at an address of it. With
implicit destinations the batch result data is the range the results go into,
otherwise ignored. The scratch is at least the asked size. The results' addresses
are written with implicit destinations and read with explicit ones, and their sizes
are written. The arguments are one structure of the operation's type each. The
address of their count is 0 here: inputs.maxArgCount of them
(nvapi.h, NVAPI\_D3D12\_RAYTRACING\_MULTI\_INDIRECT\_CLUSTER\_OPERATION\_DESC).

### field `redefinition::nvmg::OperationDesc::addressResolutionFlags`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L160)

(with the comment of the run above)

### field `redefinition::nvmg::OperationDesc::batchResultData`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L161)

(with the comment of the run above)

### field `redefinition::nvmg::OperationDesc::batchScratchData`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L162)

(with the comment of the run above)

### field `redefinition::nvmg::OperationDesc::destinationAddressArray`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L163)

(with the comment of the run above)

### field `redefinition::nvmg::OperationDesc::resultSizeArray`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L164)

(with the comment of the run above)

### field `redefinition::nvmg::OperationDesc::indirectArgArray`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L165)

(with the comment of the run above)

### field `redefinition::nvmg::OperationDesc::indirectArgCount`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L166)

(with the comment of the run above)

## struct `redefinition::nvmg::ExecuteParams`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L170)

What the function of the id kExecute takes.

### field `redefinition::nvmg::ExecuteParams::version`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L173)

Version(sizeof, 1), and the operation.

### field `redefinition::nvmg::ExecuteParams::pDesc`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L174)

(with the comment of the run above)

### variable `redefinition::nvmg::kGetRaytracingCaps`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L21)

The functions' ids for nvapi\_QueryInterface (nvapi\_interface.h), each NVAPI name beside it.

### variable `redefinition::nvmg::kGetRequirements`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L23)

NvAPI\_D3D12\_GetRaytracingMultiIndirectClusterOperationRequirementsInfo

### variable `redefinition::nvmg::kExecute`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L25)

NvAPI\_D3D12\_RaytracingExecuteMultiIndirectClusterOperation

### variable `redefinition::nvmg::kCapsClusterOperations`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L27)

NVAPI\_D3D12\_RAYTRACING\_CAPS\_TYPE\_CLUSTER\_OPERATIONS

### variable `redefinition::nvmg::kCapStandard`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L28)

NVAPI\_D3D12\_RAYTRACING\_CLUSTER\_OPERATIONS\_CAP\_STANDARD

### variable `redefinition::nvmg::kFlagFastTrace`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L30)

...\_CLUSTER\_OPERATION\_FLAG\_FAST\_TRACE

### variable `redefinition::nvmg::kTypeBuildBlasFromClas`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L31)

...\_CLUSTER\_OPERATION\_TYPE\_BUILD\_BLAS\_FROM\_CLAS

### variable `redefinition::nvmg::kTypeBuildClasFromTriangles`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L32)

...\_CLUSTER\_OPERATION\_TYPE\_BUILD\_CLAS\_FROM\_TRIANGLES

### variable `redefinition::nvmg::kModeImplicitDestinations`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L33)

...\_CLUSTER\_OPERATION\_MODE\_IMPLICIT\_DESTINATIONS

### variable `redefinition::nvmg::kModeExplicitDestinations`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L34)

...\_CLUSTER\_OPERATION\_MODE\_EXPLICIT\_DESTINATIONS

### variable `redefinition::nvmg::kIndexFormat8Bit`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L35)

...\_CLUSTER\_OPERATION\_INDEX\_FORMAT\_8BIT

### variable `redefinition::nvmg::kGeometryFlagOpaque`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L36)

...\_CLUSTER\_OPERATION\_GEOMETRY\_FLAG\_OPAQUE

### variable `redefinition::nvmg::kClasAlignment`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L39)

NVAPI\_D3D12\_RAYTRACING\_CLAS\_BYTE\_ALIGNMENT; "Maximum supported value is 256" for
a cluster's triangles and vertices (...\_INPUT\_TRIANGLES\_DESC).

### variable `redefinition::nvmg::kMaxClusterTriangles`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L40)

(with the comment of the run above)

### variable `redefinition::nvmg::kMaxClusterVertices`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L41)

(with the comment of the run above)

### function `redefinition::nvmg::Version(size_t size ,uint32_t version)`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L184)

MAKE\_NVAPI\_VERSION: the structure's size, the version number in the high word.

### type `redefinition::nvmg::GetRaytracingCapsFn`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L190)

NVAPI\_INTERFACE: extern "C" NvAPI\_Status \_\_cdecl.

### type `redefinition::nvmg::GetRequirementsFn`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L191)

(with the comment of the run above)

### type `redefinition::nvmg::ExecuteFn`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.h#L192)

(with the comment of the run above)

