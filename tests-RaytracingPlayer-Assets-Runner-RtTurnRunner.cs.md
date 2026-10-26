# tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs)

### class `ReDefinition.RaytracingPlayer.RtTurnRunner`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L38)

The camera turning around a rocket on its pad, as in the game's recordings, for
tools/analyze\_rt\_turn.py: each frame of the turn as it comes out, and the same
poses after the camera stood still, as references.

RaytracingPlayer.exe -turn &lt;rr|denoiser|plain&gt; -out &lt;folder&gt; [-jitter 1]
[-deferred &lt;folder with Deferred's "deferredshaders" bundle&gt;]

RaytracingPlayer.exe -turn plain -upscale &lt;fsr3|dlss|amd|native&gt; -scale &lt;render
scale, 0.5 for half the display's width&gt; -out &lt;folder&gt; [-bundle &lt;shader bundle&gt;]

-upscale renders at the render size with the upscaler's jitter and keeps the
upscaled frame (RtTurnUpscale.cs); its references are rendered at twice the display
size without jitter, for tools/analyze\_upscale\_turn.py. native renders at the
display size without jitter or upscaler.

-jitter offsets the projection each frame as the upscaler does (CameraRedirect,
UpscalerRig: FSR's Halton sequence, 8 phases at the render size); -deferred renders
with Deferred's lighting shaders, as KSP with Deferred does.

rr: raytraced, through DLSS Ray Reconstruction as the game's upscaler sends it
(UpscalerRig.Reconstruction.cs), at the render size (DLAA); denoiser: raytraced,
ReDefinition's denoiser, no upscaler; plain: Unity's lighting alone. Each frame
writes its colour (RGBA half), its depth (Direct3D's z, float) and its camera
into the folder; meta.txt lists them.

### constant `ReDefinition.RaytracingPlayer.RtTurnRunner.Width`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L42)

The display size, the circle the camera turns on and its eye height, the point it looks at, and the
direction towards the sun.

### constant `ReDefinition.RaytracingPlayer.RtTurnRunner.Height`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L43)

(with the comment of the run above)

### constant `ReDefinition.RaytracingPlayer.RtTurnRunner.Radius`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L44)

(with the comment of the run above)

### constant `ReDefinition.RaytracingPlayer.RtTurnRunner.EyeHeight`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L45)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.Target`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L46)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.towardsSun`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L47)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.output`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L51)

The output folder, the -turn mode, jitter, whether Deferred is loaded, the upscaler and its render size;
the camera, its raytracing, the reflection probe, the camera's target and the turn's pass.

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.mode`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L52)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.jitter`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L53)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.deferredMod`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L54)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.upscaler`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L55)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.renderSize`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L56)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.cam`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L57)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.raytracing`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L58)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.probe`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L59)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.target`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L60)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.pass`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L61)

(with the comment of the run above)

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.Argument(string)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L64)

The value after the named command-line argument, or null without one.

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.Log(string)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L74)

A line in the player's log, prefixed RTPLAYER for the tools that read it.

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.Start`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L80)

Reads the arguments, builds the scene and starts the run.

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.Checker(Color,Color,int)`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L99)

A checkerboard texture of the two colours, cells squares a side, mipmapped and repeating.

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.BuildScene`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L115)

The scene: grass and a concrete pad in squares, a banded rocket with boosters, a pole and buildings, the
sun and a reflection probe, and the camera on its target with the raytracing and the turn's pass.

### field `ReDefinition.RaytracingPlayer.RtTurnRunner.tilt`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L228)

-tilt: the camera stands and tilts up from the rocket into the sky instead.

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.Pose(float)`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L232)

On the circle around the rocket at angle degrees; with -tilt, at angle 0 and
looking that many degrees above the rocket.

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.Run`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L248)

The run: renders the probe, checks Ray Reconstruction where asked, settles, flies the turn capturing
each frame, then the references at each pose and the poses halfway, writes meta.txt and path.txt, logs
the result and quits.

### method `ReDefinition.RaytracingPlayer.RtTurnRunner.Finish`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L337)

Quits the player once the run is over.

### property `ReDefinition.RaytracingPlayer.RtTurnRunner.Output`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L343)

The folder the turn is written to.

### class `ReDefinition.RaytracingPlayer.RtTurnShow`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L347)

Shows the camera's target in the window.

### field `ReDefinition.RaytracingPlayer.RtTurnShow.Source`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L350)

The camera's target to show.

### method `ReDefinition.RaytracingPlayer.RtTurnShow.OnRenderImage(RenderTexture,RenderTexture)`

[line 353](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L353)

Draws the target into the window.

### class `ReDefinition.RaytracingPlayer.RtTurnPass`

[line 362](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L362)

After the raytracing (RtCamera, the component before it): DLSS Ray
Reconstruction of the finished frame as UpscalerRig.Reconstruction.cs sends it,
and the frames to keep read back.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.cam`

[line 367](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L367)

The camera and its raytracing, the capture material, the frame's copies and their native handles, the
command buffer, Ray Reconstruction's packet ring and packet, the last frame's view projection and number,
and the output folder.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.raytracing`

[line 368](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L368)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.capture`

[line 369](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L369)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.colour, depth, motion, result`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L370)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.colourHandle, depthHandle, motionHandle, resultHandle`

[line 371](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L371)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.command`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L372)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.ring`

[line 373](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L373)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.packet`

[line 374](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L374)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.lastViewProjection`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L375)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.lastFrame`

[line 376](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L376)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.folder`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L377)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.previousViewProjection`

[line 379](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L379)

The frame before's, for frame generation's camera in meta.txt.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.havePrevious`

[line 380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L380)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.fgCamera`

[line 381](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L381)

(with the comment of the run above)

### property `ReDefinition.RaytracingPlayer.RtTurnPass.WantsReconstruction`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L384)

Whether Ray Reconstruction is asked for (-turn rr).

### field `ReDefinition.RaytracingPlayer.RtTurnPass.Reset`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L388)

A reset of the history asked for the next frame, the capture's name asked for it, why Ray
Reconstruction is not available, the read-backs pending and written, the frames reconstructed, and
meta.txt's lines.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.Capture`

[line 389](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L389)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.Why`

[line 390](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L390)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.Pending`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L391)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.Written`

[line 392](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L392)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.Reconstructed`

[line 393](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L393)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.Meta`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L394)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.jitter`

[line 398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L398)

The upscaler's jitter (CameraRedirect, UpscalerRig): the offset in pixels as the
upscalers take it, the projection without it and the one rendered with it.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.JitterPixels`

[line 399](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L399)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.UnjitteredProjection`

[line 400](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L400)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.RenderedProjection`

[line 401](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L401)

(with the comment of the run above)

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Init(Camera,RtCamera,bool,bool)`

[line 405](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L405)

Sets the pass up for the camera and the raytracing: with or without Ray Reconstruction and jitter, the
output folder, the capture material, the command buffer, the packet ring and meta.txt's header.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Failure`

[line 424](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L424)

Why the run does not count, or null: nothing written, or Ray Reconstruction or
the upscaler asked for and not running.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.ReconstructionReady`

[line 432](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L432)

Whether the proxy can run Ray Reconstruction with this packet's size, keeping its reason in Why.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Make(int,int,RenderTextureFormat,bool)`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L442)

A point-filtered linear texture of the size and format, writable by compute where random is set.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Update`

[line 451](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L451)

Each frame, with Ray Reconstruction wanted, renews the raytracing's lease on its guide buffers.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Halton(int,int)`

[line 457](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L457)

The radical inverse of the index in the radix: Halton's sequence, from 0 to 1.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.OnPreCull`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L470)

Before the frame is culled: the unjittered projection, and with jitter on the frame's Halton offset
applied to it, as the upscaler jitters.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.OnPostRender`

[line 490](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L490)

Puts the unjittered projection back once the frame is rendered.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.referenceCopy`

[line 496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L496)

The upscaled turn's reference frame, copied at its own size to be read back.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.OnRenderImage(RenderTexture,RenderTexture)`

[line 501](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L501)

Copies the frame's colour, depth and motion, reconstructs or upscales it, shows it, and where a capture
is asked for writes it with its camera to meta.txt and reads its images back; references at twice the
display size are kept as rendered.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.AppendMatrix(Matrix4x4)`

[line 584](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L584)

Appends the matrix to meta.txt's line, Unity's [row, column] row by row.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Read(RenderTexture,string)`

[line 593](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L593)

Reads the texture back without waiting and writes its bytes to the file in the output folder, counting
it as pending until then and as written after.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Fill(int,int)`

[line 608](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnRunner.cs#L608)

As UpscalerRig.FillReconstruction: unjittered matrices as Streamline takes them,
Unity's motion vectors scaled to Streamline's units, DLAA.

