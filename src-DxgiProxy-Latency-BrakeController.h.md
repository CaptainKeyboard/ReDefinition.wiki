# src/DxgiProxy/Latency/BrakeController.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/BrakeController.h)

## struct `redefinition::BrakeController`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/BrakeController.h#L20)

The latency brake's controller (LowLatency::Brake), free of the GPU and of the clock so
that the harness can run it (ProxyHarness.cpp, "brake controller").

Per frame it takes the frame's wall time, the waits the frame met in the proxy and the
target for them. It gives the sleep before the next frame's simulation. It is an integrating
controller, a fifth of the difference a frame. The frame's own work is the wall time less
the sleep taken, so that the clamp below does not grow with the sleep.

A hitch must count as a frame's worth at most. A hitch is one frame far longer than the
others, such as a level load or a shader compile. So the frame time that bounds a sample, and
the waits counted, is the smoothed one from before the sample. The frame time smoothed with
the hitch in it would lift the bound with the hitch (a 500 ms frame lifts a 16 ms average to
64 ms). A sample is taken into the average at no more than twice that average.

### field `redefinition::BrakeController::sleepMs`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/BrakeController.h#L23)

The sleep before the next frame, the smoothed work and waits of a frame, in ms.

### field `redefinition::BrakeController::frameMs`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/BrakeController.h#L24)

(with the comment of the run above)

### field `redefinition::BrakeController::waitMs`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/BrakeController.h#L25)

(with the comment of the run above)

### field `redefinition::BrakeController::kGain`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/BrakeController.h#L27)

(with the comment of the run above)

### field `redefinition::BrakeController::kSmoothing`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/BrakeController.h#L28)

(with the comment of the run above)

### field `redefinition::BrakeController::kSampleCeiling`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/BrakeController.h#L30)

A sample of a frame's work enters the average at twice the average at most.

### field `redefinition::BrakeController::kSleepShare`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/BrakeController.h#L32)

The sleep is at most this share of a frame's work.

### function `redefinition::BrakeController::Reset`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/BrakeController.h#L35)

Back to the start: no sleep, nothing smoothed yet.

### function `redefinition::BrakeController::Update(double wallMs ,double waitedMs ,double targetMs)`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/BrakeController.h#L42)

wallMs: the time since the last frame's start; waitedMs: the waits in the proxy in
that time; targetMs: the waiting left. Returns the sleep for the next frame.

