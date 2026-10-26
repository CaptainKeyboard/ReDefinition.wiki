# src/DxgiProxy/Diagnostics/GpuProfiler.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h)

## class `redefinition::GpuProfiler`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L40)

The timestamp queries of the last few frames on Unity's device, and the last complete frame's result.

### function `redefinition::GpuProfiler::Get`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L44)

The one instance, never destroyed.

### function `redefinition::GpuProfiler::Attach(const void * owner ,ID3D11Device * device ,ID3D11DeviceContext * context)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L47)

Unity's device and immediate context from the swapchain proxy; the queries are made again for them.

### function `redefinition::GpuProfiler::Detach(const void * owner)`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L49)

Lets go of the device and its queries where owner is the one attached; otherwise nothing.

### function `redefinition::GpuProfiler::SetEnabled(bool enabled)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L52)

Switched on or off by the mod; logged where it changes.

### function `redefinition::GpuProfiler::Enabled`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L54)

Whether the mod has it on; markers and frames are only taken while it is.

### function `redefinition::GpuProfiler::OnMarker(int id)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L57)

On Unity's render thread, from the render event (eventId in the profiler's range).

### function `redefinition::GpuProfiler::OnPresent`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L61)

On the thread that presents, before the proxy's own work on Unity's context:
the frame's last marker (id 1), its disjoint query ended, the next begun with id 0.

### function `redefinition::GpuProfiler::SetLabel(int id ,const wchar_t * label)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L64)

The label a marker's annotation carries, set by the mod from any thread.

### function `redefinition::GpuProfiler::Read(int * ids ,float * ms ,int capacity ,int * frameNumber)`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L69)

The last complete frame: marker ids and their times in ms after the frame's
start (the Present before), at most capacity of them; the frame's number in
frameNumber. The count, or 0 before any frame completed.

### function `redefinition::GpuProfiler::GpuProfiler`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L73)

Only Get makes it.

### field `redefinition::GpuProfiler::kFrames`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L76)

Frames in flight before one is dropped unanswered, and the markers a frame holds at most.

### field `redefinition::GpuProfiler::kMarkersPerFrame`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L77)

(with the comment of the run above)

### field `redefinition::GpuProfiler::Frame::disjoint`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L84)

In the order of the comment above.

### field `redefinition::GpuProfiler::Frame::stamps`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L85)

(with the comment of the run above)

### field `redefinition::GpuProfiler::Frame::ids`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L86)

(with the comment of the run above)

### field `redefinition::GpuProfiler::Frame::used`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L87)

(with the comment of the run above)

### field `redefinition::GpuProfiler::Frame::pending`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L88)

(with the comment of the run above)

### field `redefinition::GpuProfiler::Frame::overflowed`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L89)

(with the comment of the run above)

### function `redefinition::GpuProfiler::EnsureQueries`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L93)

Every frame's queries made on the device once; a failure is logged and stands until the next Attach.

### function `redefinition::GpuProfiler::Collect`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L94)

(documented at its other declaration)

### function `redefinition::GpuProfiler::BeginFrame`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L96)

The next frame's disjoint query begun, with its first timestamp (id 0); one still unanswered is dropped.

### field `redefinition::GpuProfiler::mutex`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L102)

Under this mutex: the owner, Unity's device, context and annotation interface, the frames, whether their
queries were made or failed, the frame being recorded (-1 none), and the frames read so far.

### field `redefinition::GpuProfiler::owner`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L103)

(with the comment of the run above)

### field `redefinition::GpuProfiler::device`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L104)

(with the comment of the run above)

### field `redefinition::GpuProfiler::context`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L105)

(with the comment of the run above)

### field `redefinition::GpuProfiler::annotation`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L106)

(with the comment of the run above)

### field `redefinition::GpuProfiler::kFrames(#2)`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L107)

(with the comment of the run above)

### field `redefinition::GpuProfiler::queriesMade`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L108)

(with the comment of the run above)

### field `redefinition::GpuProfiler::queriesFailed`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L109)

(with the comment of the run above)

### field `redefinition::GpuProfiler::current`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L110)

(with the comment of the run above)

### field `redefinition::GpuProfiler::frameCounter`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L111)

(with the comment of the run above)

### field `redefinition::GpuProfiler::labelMutex`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L114)

The marker labels by id, set from any thread.

### field `redefinition::GpuProfiler::labels`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L115)

(with the comment of the run above)

### field `redefinition::GpuProfiler::resultMutex`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L119)

The last complete frame for Read: ids, milliseconds after its start, its number; and the overflow lines
logged, at most three.

### field `redefinition::GpuProfiler::resultIds`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L120)

(with the comment of the run above)

### field `redefinition::GpuProfiler::resultMs`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L121)

(with the comment of the run above)

### field `redefinition::GpuProfiler::resultFrame`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L122)

(with the comment of the run above)

### field `redefinition::GpuProfiler::overflowsLogged`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L123)

(with the comment of the run above)

## struct `redefinition::GpuProfiler::Frame`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L81)

One frame's queries: the disjoint query around it, a timestamp per marker with the marker's id, how
many are used, whether it waits to be read, and whether markers were dropped.

### variable `redefinition::kProfNativeBase`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L27)

The proxy's own markers inside the raytracing's and Ray Reconstruction's events,
named by the mod (GpuProfiler.cs, NativeLabels): each ends the segment of the
D3D11 work, or the wait for D3D12, before it.

### variable `redefinition::kProfRtWaitShared`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L28)

(with the comment of the run above)

### variable `redefinition::kProfRtInputs`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L29)

(with the comment of the run above)

### variable `redefinition::kProfRtTrace`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L30)

(with the comment of the run above)

### variable `redefinition::kProfRtOutputs`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L31)

(with the comment of the run above)

### variable `redefinition::kProfRrWaitShared`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L32)

(with the comment of the run above)

### variable `redefinition::kProfRrInputs`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L33)

(with the comment of the run above)

### variable `redefinition::kProfRrEvaluate`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L34)

(with the comment of the run above)

### variable `redefinition::kProfRrOutput`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L35)

(with the comment of the run above)

### variable `redefinition::kProfRtExtraOffset`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/GpuProfiler.h#L37)

The raytracing's markers of an extra frame (kRtFrameExtra, the ocean's), apart.

