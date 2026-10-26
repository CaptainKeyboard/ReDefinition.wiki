# src/DxgiProxy/Raytracing/RaytracingBuild.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h)

## struct `redefinition::RtPoolRange`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L21)

A range of an RtBufferPool's chunk.

### field `redefinition::RtPoolRange::chunk`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L25)

The chunk's index (UINT32\_MAX for none), the range's start in it, and its size, a
multiple of the pool's granularity.

### field `redefinition::RtPoolRange::offset`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L26)

(with the comment of the run above)

### field `redefinition::RtPoolRange::size`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L27)

(with the comment of the run above)

### function `redefinition::RtPoolRange::Valid`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L29)

Whether the range was handed out and not freed.

## class `redefinition::RtBufferPool`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L36)

Default-heap buffers of one kind (their flags and the state they are made in) in
chunks. Ranges of a fixed granularity are handed out, first fit. A range freed is
free again once the queue is past the fence value it was freed with (Reclaim). A
chunk that has been wholly free for kIdleMs is let go of, but the last (Reclaim).

### function `redefinition::RtBufferPool::Setup(D3D12_RESOURCE_FLAGS flags ,D3D12_RESOURCE_STATES state ,UINT64 granularity ,UINT64 chunkSize ,const wchar_t * name)`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L41)

The kind of its buffers, the granularity of its ranges, the least size of a chunk,
and the name its buffers carry; before the first Allocate.

### function `redefinition::RtBufferPool::Allocate(ID3D12Device * device ,UINT64 size ,RtPoolRange & range)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L45)

A range of at least size bytes, the first free one that fits, else from a new chunk;
false where the chunk could not be made.

### function `redefinition::RtBufferPool::Free(RtPoolRange & range ,UINT64 fenceValue)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L47)

The range free once the queue is past fenceValue; 0 frees it at once.

### function `redefinition::RtBufferPool::Reclaim(UINT64 completed)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L50)

The ranges freed with a fence value the queue is past (completed) free again, and
the chunks idle for kIdleMs let go of.

### field `redefinition::RtBufferPool::kIdleMs`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L53)

How long a chunk stays wholly free before it goes: a few seconds of frames, so
that a vessel's parts built, let go of and built again keep the memory between.

### function `redefinition::RtBufferPool::Reset`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L55)

Everything let go of: the device's lists are done with it.

### function `redefinition::RtBufferPool::Resource(const RtPoolRange & range)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L57)

The buffer a range lies in.

### function `redefinition::RtBufferPool::Address(const RtPoolRange & range)`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L59)

A range's address on the GPU.

### function `redefinition::RtBufferPool::Reserved`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L64)

The bytes in the chunks it holds.

### function `redefinition::RtBufferPool::Used`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L66)

The bytes of them handed out, freed ranges not yet reclaimed among them.

### field `redefinition::RtBufferPool::Chunk::resource`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L73)

The buffer (null for a chunk let go of), its address and its size.

### field `redefinition::RtBufferPool::Chunk::address`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L74)

(with the comment of the run above)

### field `redefinition::RtBufferPool::Chunk::size`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L75)

(with the comment of the run above)

### field `redefinition::RtBufferPool::Chunk::free`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L77)

Free ranges by their start, coalesced.

### field `redefinition::RtBufferPool::Chunk::idleSince`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L79)

When it was first seen wholly free, 0 while it is not.

### function `redefinition::RtBufferPool::Release(const RtPoolRange & range)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L82)

The range back into its chunk's free ranges at once, joined with its neighbours.

### function `redefinition::RtBufferPool::ReleaseIdle(ULONGLONG now)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L85)

The chunks wholly free for kIdleMs let go of, the last one kept. A chunk's index
is in the ranges handed out, so it stays in chunks, empty, for a new one to take.

### field `redefinition::RtBufferPool::flags`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L89)

Setup's values; the chunks; the ranges freed with their fence values, waiting for
Reclaim; the bytes reserved and used (Reserved, Used).

### field `redefinition::RtBufferPool::state`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L90)

(with the comment of the run above)

### field `redefinition::RtBufferPool::granularity`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L91)

(with the comment of the run above)

### field `redefinition::RtBufferPool::chunkSize`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L92)

(with the comment of the run above)

### field `redefinition::RtBufferPool::name`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L93)

(with the comment of the run above)

### field `redefinition::RtBufferPool::chunks`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L94)

(with the comment of the run above)

### field `redefinition::RtBufferPool::retired`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L95)

(with the comment of the run above)

### field `redefinition::RtBufferPool::reserved`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L96)

(with the comment of the run above)

### field `redefinition::RtBufferPool::used`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L97)

(with the comment of the run above)

## struct `redefinition::RtBufferPool::Chunk`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L70)

One buffer of the pool and its free ranges.

## class `redefinition::RtLinearArena`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L103)

Buffers a slot's list takes ranges of one after the other, all free again once its
list is done (Rewind): the uploads of a frame's meshes (an upload heap, mapped
throughout) and their builds' scratch memory (UNORDERED\_ACCESS).

### function `redefinition::RtLinearArena::Setup(D3D12_HEAP_TYPE heap ,D3D12_RESOURCE_FLAGS flags ,UINT64 blockSize ,const wchar_t * name)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L108)

The heap and flags of its blocks, the least size of a block, and the name its blocks
carry; before the first Allocate.

### function `redefinition::RtLinearArena::Allocate(ID3D12Device * device ,UINT64 size ,UINT64 alignment ,ID3D12Resource * & resource ,UINT64 & offset ,D3D12_GPU_VIRTUAL_ADDRESS & address ,uint8_t * & cpu)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L110)

A range of size bytes at the alignment; cpu is its mapped address for an upload heap.

### function `redefinition::RtLinearArena::Rewind`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L113)

The slot's list is done: its ranges are free. Blocks past the first few go.

### function `redefinition::RtLinearArena::Reset`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L115)

All blocks let go of: the device's lists are done with them.

### function `redefinition::RtLinearArena::Reserved`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L117)

The bytes of all its blocks.

### field `redefinition::RtLinearArena::Block::resource`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L124)

The buffer, its mapped address (upload heap only), its size, the bytes taken.

### field `redefinition::RtLinearArena::Block::mapped`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L125)

(with the comment of the run above)

### field `redefinition::RtLinearArena::Block::size`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L126)

(with the comment of the run above)

### field `redefinition::RtLinearArena::Block::used`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L127)

(with the comment of the run above)

### field `redefinition::RtLinearArena::heap`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L130)

Setup's values, and the blocks, taken in order.

### field `redefinition::RtLinearArena::flags`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L131)

(with the comment of the run above)

### field `redefinition::RtLinearArena::blockSize`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L132)

(with the comment of the run above)

### field `redefinition::RtLinearArena::name`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L133)

(with the comment of the run above)

### field `redefinition::RtLinearArena::blocks`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L134)

(with the comment of the run above)

## struct `redefinition::RtLinearArena::Block`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L121)

One buffer of the arena.

## struct `redefinition::RtStoredBuffer`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L138)

A buffer one of the two ways: a resource of its own, or a range of a pool.

### field `redefinition::RtStoredBuffer::committed`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L141)

The resource of its own or the pool's range, whichever it is; its address and size.

### field `redefinition::RtStoredBuffer::range`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L142)

(with the comment of the run above)

### field `redefinition::RtStoredBuffer::address`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L143)

(with the comment of the run above)

### field `redefinition::RtStoredBuffer::size`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L144)

(with the comment of the run above)

### function `redefinition::RtStoredBuffer::Valid`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.h#L146)

Whether it holds memory either way.

