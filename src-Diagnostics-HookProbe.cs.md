# src/Diagnostics/HookProbe.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs)

## class `ReDefinition.Diagnostics.HookProbe`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L24)

Registers a handler on each of the three hooks and writes down, once per
scene and hook, that it was called and with what. It draws nothing.

The hooks are the way another mod adds motion vectors, draws on the
upscaled image or puts an overlay on top (docs/modders/shared-foundation.md).
Nothing in ReDefinition uses them -- its own work reaches the rig directly --
so without this the path is only exercised by the example mod, outside a
normal game. Switched on in the diagnostics window under Capture & log, it says in
KSP.log whether each hook fires, at which size and on which camera, which is
what a mod author's handler would see.

Never saved: it costs a registration and a line per scene, and it is for
finding out, not for playing with. The overlay hook makes a camera of its
own while a handler is registered, so switching this on is a test of that
as well.

### field `ReDefinition.Diagnostics.HookProbe.on`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L27)

Whether the handlers are registered.

### constant `ReDefinition.Diagnostics.HookProbe.SettledAfter`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L33)

Twice per scene: the first call, and one about two seconds later. The
first is the frame the rig was built in, where the jitter is zero by
design; a mod's handler sees the settled frame, which the second line
is.

### field `ReDefinition.Diagnostics.HookProbe.motionVectorsSaid`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L37)

Per hook: the scene it last wrote its first line in (-1 for none yet), and the frame of that first line, 0
once the settled line is written too.

### field `ReDefinition.Diagnostics.HookProbe.afterUpscalingSaid`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.HookProbe.overlaySaid`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.HookProbe.motionVectorsFirst`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.HookProbe.afterUpscalingFirst`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.HookProbe.overlayFirst`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L42)

(with the comment of the run above)

### property `ReDefinition.Diagnostics.HookProbe.On`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L45)

Whether the probe is on, for the diagnostics window's switch.

### method `ReDefinition.Diagnostics.HookProbe.Set(bool)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L51)

Registers the three handlers, with every hook's lines due again, or takes them back out.

### method `ReDefinition.Diagnostics.HookProbe.Frames`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L79)

The frame's state as a mod's handler reads it, which is what tells a
handler what it is looking at.

### method `ReDefinition.Diagnostics.HookProbe.Size(Vector2Int)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L89)

A size as width x height.

### method `ReDefinition.Diagnostics.HookProbe.Of(RenderTexture)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L95)

A texture's size and format; "none" where there is none.

### method `ReDefinition.Diagnostics.HookProbe.Say(int,int)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L103)

The first call in a scene, and one once the frame has settled: a line
every frame would fill the log, and one line alone would say nothing
about the frames that follow it.

### method `ReDefinition.Diagnostics.HookProbe.At`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L120)

The frame number every probe line begins with.

### method `ReDefinition.Diagnostics.HookProbe.MotionVectors(CommandBuffer,RenderTexture,RenderTexture,Camera)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L126)

The motion-vector hook's handler: logs the camera, the command buffer, the two textures and the frame's state.

### method `ReDefinition.Diagnostics.HookProbe.AfterUpscaling(CommandBuffer,RenderTexture,Camera)`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L141)

The after-upscaling hook's handler: logs the camera, the upscaled image and the frame's state.

### method `ReDefinition.Diagnostics.HookProbe.Overlay(CommandBuffer,Camera)`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/HookProbe.cs#L150)

The overlay hook's handler: logs the camera and the frame's state.

