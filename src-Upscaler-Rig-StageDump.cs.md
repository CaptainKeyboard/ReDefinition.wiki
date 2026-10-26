# src/Upscaler/Rig/StageDump.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs)

## class `ReDefinition.Upscaler.StageDump`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L31)

The diagnostics window's screen recording also writes the frame's stages, for following a
fault through the pipeline away from the game. For a few consecutive frames from
the first one in which the camera turns by more than a degree, it writes the
image the upscaler or Ray Reconstruction takes and the image it gives. It also writes the
raytracing's signals traced in that frame (RtCamera: the sun's visibility with the kept view
depth in w, the diffuse light, the reflections, the light added without Deferred).
It also writes EVE's clouds where it draws them.
Written into ReDefinitionCaptures\\&lt;time&gt;-stages beside the other dumps; meta.txt
describes them.

The frames dumped are the ones the recording is about, so they cost no more than a
copy on the GPU each. The textures the copies go into are made while the dump waits
for the turn, and read back one a frame after the last copy, through one buffer
kept for all. A thread of its own writes that buffer out before the next is read. Read
back and copied into a new array each, seven textures a frame (some hundred
megabytes) went with frames slowing from 17 to 138 ms (input dump of 2026-10-01
22:03).

### constant `ReDefinition.Upscaler.StageDump.Frames`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L34)

How many consecutive frames are dumped.

### constant `ReDefinition.Upscaler.StageDump.TurnDegrees`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L36)

How far the camera must turn from one frame to the next, in degrees, for the dump to begin.

### constant `ReDefinition.Upscaler.StageDump.WaitFrames`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L38)

Frames waited for a turn before the dump begins without one.

### field `ReDefinition.Upscaler.StageDump.Copy.Path`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L44)

The .bin file's path, then the GPU copy, released once read back.

### field `ReDefinition.Upscaler.StageDump.Copy.Texture`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Upscaler.StageDump.folder`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L49)

The dump's folder while it is armed or taking frames; null otherwise.

### field `ReDefinition.Upscaler.StageDump.taken`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L51)

Frames taken so far, and frames waited for the turn.

### field `ReDefinition.Upscaler.StageDump.waited`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Upscaler.StageDump.haveForward`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L54)

The camera's direction in the frame before, once there is one.

### field `ReDefinition.Upscaler.StageDump.lastForward`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Upscaler.StageDump.meta`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L57)

meta.txt as it is being written, one line per frame taken.

### field `ReDefinition.Upscaler.StageDump.prepared`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L60)

Per frame to take and stage, the texture its copy goes into; made while waiting.

### field `ReDefinition.Upscaler.StageDump.toRead`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Upscaler.StageDump.buffer`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Upscaler.StageDump.busy`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L68)

1 while a read-back is in flight or its bytes are not yet written.

### field `ReDefinition.Upscaler.StageDump.metaPath`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Upscaler.StageDump.metaText`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Upscaler.StageDump.CloudsId`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L77)

EVE's volumetric clouds as its reconstruction left them this frame, where EVE
draws them: the layer the halo and trail around the rocket may come from. EVE
binds them only while the scene camera renders and puts a white one back after
(CloudMotionVectors), so while a dump is armed a buffer on the scene camera
copies them at AfterForwardAlpha into cloudsNow, which the dump takes from.

### field `ReDefinition.Upscaler.StageDump.CloudsSource`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Upscaler.StageDump.cloudsNow`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Upscaler.StageDump.cloudsCopy`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L80)

(with the comment of the run above)

### field `ReDefinition.Upscaler.StageDump.cloudsCamera`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L81)

(with the comment of the run above)

### method `ReDefinition.Upscaler.StageDump.Clouds`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L84)

This frame's copy of EVE's clouds, or null while no copy is recorded.

### method `ReDefinition.Upscaler.StageDump.FollowClouds(Camera,RenderTexture)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L91)

The copy at the scene camera's size, while the dump is armed and EVE has bound
clouds at all.

### method `ReDefinition.Upscaler.StageDump.DetachClouds`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L111)

Takes the clouds' copy buffer off its camera and releases it.

### method `ReDefinition.Upscaler.StageDump.DropClouds`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L121)

The clouds' copy buffer and its texture, both gone.

### method `ReDefinition.Upscaler.StageDump.Arm`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L128)

Starts a dump as a screen recording with dumps starts: a new folder, waiting for the camera to turn.

### method `ReDefinition.Upscaler.StageDump.AfterDispatch(Camera,Matrix4x4,Vector2,bool,RenderTexture,RenderTexture)`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L143)

After the upscaler's dispatch: input the image it took, output the image it gave.

### method `ReDefinition.Upscaler.StageDump.Prepare(RenderTexture,RenderTexture,RtCamera)`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L197)

While waiting: the copy textures for every frame to take and every stage there is now.

### method `ReDefinition.Upscaler.StageDump.Fits(RenderTexture,RenderTexture)`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L214)

Whether a prepared copy is created and has the source's size and format.

### method `ReDefinition.Upscaler.StageDump.Prepare(int,string,RenderTexture)`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L222)

One stage's copy texture for frame n, made anew where the source's size or format changed, and the read-back
buffer grown to hold it.

### method `ReDefinition.Upscaler.StageDump.Take(int,string,RenderTexture)`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L243)

Copies one stage of frame n on the GPU into its prepared texture, notes it in meta.txt and queues it to be read.

### method `ReDefinition.Upscaler.StageDump.ReadNext`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L267)

One copy read back at a time, once the one before is written; meta.txt last.

### method `ReDefinition.Upscaler.StageDump.TryWrite(string,byte[],int)`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L306)

Writes the first length bytes into a file, on the writing thread; a failure only leaves the file missing.

### method `ReDefinition.Upscaler.StageDump.Append(Matrix4x4)`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L320)

A matrix's sixteen values into meta.txt, row by row, round-trip exact.

### method `ReDefinition.Upscaler.StageDump.ReleasePrepared`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L328)

Releases the copy textures that were prepared and not taken.

## class `ReDefinition.Upscaler.StageDump.Copy`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/StageDump.cs#L41)

A copy waiting to be read back, and the file it goes into.

