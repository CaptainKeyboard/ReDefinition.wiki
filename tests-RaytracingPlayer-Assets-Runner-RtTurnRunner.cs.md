# tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs)

## class `ReDefinition.RaytracingPlayer.RtTurnRunner`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L39)

The camera turning around a rocket on its pad, as in the game's recordings, for
tools/analyze\_rt\_turn.py. It writes each frame of the turn as it comes out, and the same
poses after the camera stood still, as references.

Option -upscale renders at the render size with the upscaler's jitter and keeps the
upscaled frame (RtTurnUpscale.cs). Its references are rendered at twice the display
size without jitter, for tools/analyze\_upscale\_turn.py. The value native renders at the
display size without jitter or upscaler. Option -scale takes the render scale, 0.5 for
half the display's width.

Option -jitter offsets the projection each frame as the upscaler does. Option
-deferred takes the folder with Deferred's "deferredshaders" bundle and renders with
Deferred's lighting shaders, as KSP with Deferred does.

Mode rr is raytraced, through DLSS Ray Reconstruction. Mode denoiser is raytraced,
with ReDefinition's denoiser and no upscaler. Mode plain is Unity's lighting alone. Each
frame writes its colour (RGBA half), its depth (Direct3D's z, float) and its camera
into the folder; meta.txt lists them.

Usage:

RaytracingPlayer.exe -turn &lt;rr|denoiser|plain&gt; -out &lt;folder&gt; [-jitter 1] [-deferred &lt;folder&gt;]

RaytracingPlayer.exe -turn plain -upscale &lt;fsr3|dlss|amd|native&gt; -scale &lt;render scale&gt;
-out &lt;folder&gt; [-bundle &lt;shader bundle&gt;]

### constant `ReDefinition.RaytracingPlayer.RtTurnRunner.Width`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L43)

The display size, the circle the camera turns on and its eye height, the point it looks at, and the
direction towards the sun.

### constant `ReDefinition.RaytracingPlayer.RtTurnRunner.Height`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L44)

(with the comment of the run above)

### constant `ReDefinition.RaytracingPlayer.RtTurnRunner.Radius`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L45)

(with the comment of the run above)

### constant `ReDefinition.RaytracingPlayer.RtTurnRunner.EyeHeight`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L46)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.Target`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L47)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.towardsSun`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L48)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.output`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L52)

The output folder, the -turn mode, jitter, whether Deferred is loaded, the upscaler and its render size;
the camera, its raytracing, the reflection probe, the camera's target and the turn's pass.

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.mode`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L53)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.jitter`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L54)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.deferredMod`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L55)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.upscaler`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L56)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.renderSize`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L57)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.cam`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L58)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.raytracing`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L59)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.probe`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L60)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.target`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L61)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.pass`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L62)

(with the comment of the run above)

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.Argument(string)`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L65)

The value after the named command-line argument, or null without one.

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.Log(string)`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L75)

A line in the player's log, prefixed RTPLAYER for the tools that read it.

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.Start`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L81)

Reads the arguments, builds the scene and starts the run.

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.Checker(Color,Color,int)`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L100)

A checkerboard texture of the two colours, cells squares a side, mipmapped and repeating.

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.BuildScene`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L116)

The scene: grass and a concrete pad in squares, a banded rocket with boosters, a pole and buildings, the
sun and a reflection probe, and the camera on its target with the raytracing and the turn's pass.

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.tilt`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L229)

-tilt: the camera stands and tilts up from the rocket into the sky instead.

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.Pose(float)`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L233)

On the circle around the rocket at angle degrees; with -tilt, at angle 0 and
looking that many degrees above the rocket.

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.Run`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L249)

The run: renders the probe, checks Ray Reconstruction where asked, settles, flies the turn capturing
each frame, then the references at each pose and the poses halfway, writes meta.txt and path.txt, logs
the result and quits.

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.Finish`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L338)

Quits the player once the run is over.

### property `ReDefinition.RaytracingPlayer.RtTurnRunner.Output`

[line 344](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L344)

The folder the turn is written to.

## class `ReDefinition.RaytracingPlayer.RtTurnShow`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L348)

Shows the camera's target in the window.

### field `ReDefinition.RaytracingPlayer.RtTurnShow.Source`

[line 351](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L351)

The camera's target to show.

### method `ReDefinition.RaytracingPlayer.RtTurnShow.OnRenderImage(RenderTexture,RenderTexture)`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L354)

Draws the target into the window.

## class `ReDefinition.RaytracingPlayer.RtTurnPass`

[line 363](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L363)

After the raytracing (RtCamera, the component before it): DLSS Ray
Reconstruction of the finished frame as UpscalerRig.Reconstruction.cs sends it,
and the frames to keep read back.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.cam`

[line 368](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L368)

The camera and its raytracing, the capture material, the frame's copies and their native handles, the
command buffer, Ray Reconstruction's packet ring and packet, the last frame's view projection and number,
and the output folder.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.raytracing`

[line 369](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L369)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.capture`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L370)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.colour, depth, motion, result`

[line 371](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L371)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.colourHandle, depthHandle, motionHandle, resultHandle`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L372)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.command`

[line 373](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L373)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.ring`

[line 374](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L374)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.packet`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L375)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.lastViewProjection`

[line 376](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L376)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.lastFrame`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L377)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.folder`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L378)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.previousViewProjection`

[line 380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L380)

The frame before's, for frame generation's camera in meta.txt.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.havePrevious`

[line 381](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L381)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.fgCamera`

[line 382](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L382)

(with the comment of the run above)

### property `ReDefinition.RaytracingPlayer.RtTurnPass.WantsReconstruction`

[line 385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L385)

Whether Ray Reconstruction is asked for (-turn rr).

### field `ReDefinition.RaytracingPlayer.RtTurnPass.Reset`

[line 389](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L389)

A reset of the history asked for the next frame, the capture's name asked for it, why Ray
Reconstruction is not available, the read-backs pending and written, the frames reconstructed, and
meta.txt's lines.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.Capture`

[line 390](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L390)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.Why`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L391)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.Pending`

[line 392](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L392)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.Written`

[line 393](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L393)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.Reconstructed`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L394)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.Meta`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L395)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.jitter`

[line 399](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L399)

The upscaler's jitter (CameraRedirect, UpscalerRig: FSR's Halton sequence, 8 phases at the render size):
the offset in pixels as the upscalers take it, the projection without it and the one rendered with it.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.JitterPixels`

[line 400](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L400)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.UnjitteredProjection`

[line 401](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L401)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.RenderedProjection`

[line 402](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L402)

(with the comment of the run above)

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Init(Camera,RtCamera,bool,bool)`

[line 408](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L408)

Sets the pass up for the camera and the raytracing: with or without Ray Reconstruction and jitter, the
output folder, the capture material, the command buffer, the packet ring and meta.txt's header. Ray
Reconstruction runs as the game's upscaler sends it (UpscalerRig.Reconstruction.cs), at the render size
(DLAA).

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Failure`

[line 427](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L427)

Why the run does not count, or null: nothing written, or Ray Reconstruction or
the upscaler asked for and not running.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.ReconstructionReady`

[line 435](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L435)

Whether the proxy can run Ray Reconstruction with this packet's size, keeping its reason in Why.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Make(int,int,RenderTextureFormat,bool)`

[line 445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L445)

A point-filtered linear texture of the size and format, writable by compute where random is set.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Update`

[line 454](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L454)

Each frame, with Ray Reconstruction wanted, renews the raytracing's lease on its guide buffers.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Halton(int,int)`

[line 460](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L460)

The radical inverse of the index in the radix: Halton's sequence, from 0 to 1.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.OnPreCull`

[line 473](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L473)

Before the frame is culled: the unjittered projection, and with jitter on the frame's Halton offset
applied to it, as the upscaler jitters.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.OnPostRender`

[line 493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L493)

Puts the unjittered projection back once the frame is rendered.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.referenceCopy`

[line 499](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L499)

The upscaled turn's reference frame, copied at its own size to be read back.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.OnRenderImage(RenderTexture,RenderTexture)`

[line 504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L504)

Copies the frame's colour, depth and motion, reconstructs or upscales it, and shows it. Where a capture
is asked for, it writes the frame with its camera to meta.txt and reads its images back. References at
twice the display size are kept as rendered.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.AppendMatrix(Matrix4x4)`

[line 587](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L587)

Appends the matrix to meta.txt's line, Unity's [row, column] row by row.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Read(RenderTexture,string)`

[line 596](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L596)

Reads the texture back without waiting and writes its bytes to the file in the output folder, counting
it as pending until then and as written after.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Fill(int,int)`

[line 611](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L611)

As UpscalerRig.FillReconstruction: unjittered matrices as Streamline takes them,
Unity's motion vectors scaled to Streamline's units, DLAA.

