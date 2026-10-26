# src/DxgiProxy/Latency/WaitStats.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/WaitStats.h)

## enum `redefinition::WaitKind`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/WaitStats.h#L15)

The waits told apart, each with its own sum; Count is their number.

### enum member `redefinition::WaitKind::PresentFrame`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/WaitStats.h#L17)

a frame's allocator still in flight (SwapChainProxy::WaitForFrame)

### enum member `redefinition::WaitKind::RaytracingSlot`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/WaitStats.h#L18)

a raytracing slot's earlier list still on the GPU (Raytracing::WaitForSlotLocked)

### enum member `redefinition::WaitKind::FrameGenerationInputs`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/WaitStats.h#L19)

DLSS-G still reading the inputs D3D11 is about to write

### enum member `redefinition::WaitKind::Count`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/WaitStats.h#L20)

(with the comment of the run above)

## class `redefinition::WaitTimer`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/WaitStats.h#L33)

Times the scope it is made in as a wait of its kind.

### function `redefinition::WaitTimer::WaitTimer(WaitKind kind)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/WaitStats.h#L37)

Starts timing the wait now.

### function `redefinition::WaitTimer::~WaitTimer`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/WaitStats.h#L39)

Adds the time since it was made to its kind's sum and count and to the total.

### field `redefinition::WaitTimer::kind`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/WaitStats.h#L50)

The kind it counts as, and the counter when it was made.

### field `redefinition::WaitTimer::start`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/WaitStats.h#L51)

(with the comment of the run above)

### variable `redefinition::Count`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/WaitStats.h#L24)

Per kind: the ticks waited and the waits counted since the last report, which takes and clears them.

### variable `redefinition::Count(#2)`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/WaitStats.h#L25)

(with the comment of the run above)

