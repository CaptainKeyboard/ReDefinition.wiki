# tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs)

### class `ReDefinition.RaytracingPlayer.RtUnitySource`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L12)

Every renderer of the scene, as the rays' scene.

### method `ReDefinition.RaytracingPlayer.RtUnitySource.Collect(List<RtItem>)`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L15)

Every enabled mesh renderer's submeshes, with their materials and placement, every ray mask set.

### class `ReDefinition.RaytracingPlayer.RtGpuBoxes`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L38)

Instances only the GPU knows, as Parallax's scatter: an append buffer of
transforms with a count, no renderer.

### field `ReDefinition.RaytracingPlayer.RtGpuBoxes.Transforms`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L41)

The transforms with their count, the mesh drawn at each, and its material.

### field `ReDefinition.RaytracingPlayer.RtGpuBoxes.Mesh`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L42)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtGpuBoxes.Material`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L43)

(with the comment of the run above)

### method `ReDefinition.RaytracingPlayer.RtGpuBoxes.CollectGpu(List<RtGpuItem>)`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L46)

Hands the boxes over as one GPU instance list, every ray mask set.

### class `ReDefinition.RaytracingPlayer.RtPlayerRunner`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L64)

The raytracing test player's run (docs/development/raytracing.md, "Testing
without the game"). It builds a scene, renders it without raytracing and with
it, and checks the images: a shadow the shadow maps do not reach, one they do,
light that does not change. Its lines start with RTPLAYER in the player's log;
the images go to -out.

RaytracingPlayer.exe -logFile player.log -out &lt;folder&gt; [-deferred &lt;folder with
Deferred's "deferredshaders" bundle&gt;] [-builtinDeferred 1] [-budget 1]

With -budget it measures instead: a scene of the size KSP's flight holds near the
ground, every signal on, against the GPU time budget. With -turn it records a
camera turn instead (RtTurnRunner).

### field `ReDefinition.RaytracingPlayer.RtPlayerRunner.towardsSun`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L68)

The direction towards the sun, the output folder, whether the camera renders deferred and with
Deferred's own shaders, the checks failed, the camera, its raytracing and the reflection probe.

### field `ReDefinition.RaytracingPlayer.RtPlayerRunner.output`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L69)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtPlayerRunner.deferred`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L70)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtPlayerRunner.deferredMod`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L71)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtPlayerRunner.failures`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L72)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtPlayerRunner.cam`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L73)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtPlayerRunner.raytracing`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L74)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtPlayerRunner.probe`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L75)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtPlayerRunner.gpuBox`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L77)

A box only the rays see, from the GPU's instances.

### field `ReDefinition.RaytracingPlayer.RtPlayerRunner.gpuTransforms`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L78)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtPlayerRunner.budget`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L81)

Whether -budget asked for the measurement instead of the checks.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Start`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L85)

Hands over to RtTurnRunner for -turn; else reads the arguments, loads Deferred where asked, builds the
scene and starts the run.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Argument(string)`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L105)

The value after the named command-line argument, or null without one.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Log(string)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L108)

A line in the player's log, prefixed RTPLAYER for the tools that read it.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Check(bool,string,string)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L114)

Logs a check as PASS or FAIL with what it saw, counting the failures.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.LoadDeferred(string)`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L122)

Deferred's own lighting shaders, set as Deferred sets them (Deferred.cs,
Deferred 1.3.5), with the globals its reflections pass reads.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.BuildScene`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L165)

The scene: the ground, a near box within the shadow maps' 25 m and a far one beyond, the sun, a
reflection probe, the camera with the raytracing off, and boxes the GPU alone knows.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Box(Vector3,Vector3,Material)`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L246)

A cube of the size at the centre in the material.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Run`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L257)

The run: without raytracing and with it, the images dumped and the shadows, the lit ground, the scene
and the GPU's instances checked, then the further checks -- with Deferred the ocean, the floating
origin and the night, without it the ambient light -- and the outcome; -only and -budget run one alone.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Moving(float)`

[line 379](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L379)

The camera gliding sideways while the world jumps as KSP's floating origin makes
it: everything moved by minus an offset, reported as the frame's shift. The far
box's shadow stays where it is, carried over the jump. before is the far
shadow's ratio without raytracing, taken where the camera stood for it.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.OceanReflections`

[line 415](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L415)

Scatterer's ocean as ReDefinition hands it the raytraced reflections (RtCamera,
the ocean's reflections): a stand-in for its G-buffer -- the drawn scene as calm
water, its depth the camera's, its normal straight up, its variance 0 -- a dark sky and a
full moon low ahead. The reflections handed on (ssrOutput) show the moon where
the water mirrors it, the boxes with the whole weight, and leave the sky to
the ocean.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Mean(RenderTexture)`

[line 577](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L577)

The texture's mean per channel as a log line, or none without one.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.MoonGlowCheck`

[line 600](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L600)

The moon's glow (MoonGlow.cs, ReDefinitionMoonGlow.shader) as the game draws it,
before the transparent pass, at fields of view of 30 and 70 degrees and with a
projection shifted off centre, as the upscaler's jitter and a render size other
than the screen's leave it: the brightened disc where the camera's own
projection puts a moon of that angular radius, as wide, the glow round it, the
box in front of the sky untouched.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Pixels(RenderTexture)`

[line 696](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L696)

A texture's pixels by kind: not numbers, all zero, the rest; and the largest w.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.UnchartedLight(float)`

[line 710](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L710)

Scatterer's ocean turning a screen colour back into its light with Uncharted's
tonemapper (Scatterer 0.0908, OceanWhiteCapsDeferred, its main lighting pass).

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Census(RenderTexture)`

[line 719](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L719)

Counts the texture's pixels that are not numbers, zero or anything else, and the largest w, as a log line.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Night`

[line 743](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L743)

The sun under the horizon: the ground gets no sun and a dark sky. With the
raytraced light and all of KSP's night light kept it must be as bright as KSP's
own night light keeps it.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Uncovered(Vector3,Vector3,float,float)`

[line 776](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L776)

A point the raytraced frame before did not see: from the sun's side the near box
hides its own shadow; turned back, the first frame finds no raytraced texel of
that ground and takes Unity's shadow maps, not the box's lit top in front of it.
The first frame after the camera turned from the sun's side, where the raytraced
frame before did not see the near box's shadow: the sun's shadow from the shadow
maps, not carried from the box's top it saw there (which left the shadow at 100 %);
the indirect light from the raytraced light beside it where the fill finds it,
else Unity's. Between what the shadow maps and the raytracing give, settled.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.CutoutCoverage`

[line 803](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L803)

Two cut-out cards in the sun, both covering a quarter: one in stripes 4 of 16
texels wide, which the small texture keeps as they are, one in stripes 1 of 4,
finer than its texels. The small texture keeps the share the cut-out covers,
not the averaged alpha (RtScene.ReadTexture), so both shade the ground alike.
Point-filtered, so that the cut-out covers exactly a quarter, and within the
shadow maps' 25 m, beyond which Unity's forward and deferred lighting show no
shadow at all.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.SmallTextureRows`

[line 845](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L845)

A material's small texture as the scene reads it back (RtScene.ReadTexture,
AsyncGPUReadback) and packs it for the proxy: the first row the texture's top,
and a world-mapped one its average colour. The texture is red below, blue above.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.AmbientReplaced(Vector3)`

[line 890](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L890)

Without Deferred: the raytraced light added to the frame takes the place of
Unity's ambient light. Where only indirect light reaches, in the near box's
shadow, a dim flat ambient light and a bright gradient one, as KSP's editors
have, differ without raytracing, and hardly with it.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.ShadowOf(Vector3)`

[line 959](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L959)

Where a box's shadow falls on the ground: its centre along the sun's ray.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.OnDestroy`

[line 965](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L965)

Releases the GPU's transform buffers.

### field `ReDefinition.RaytracingPlayer.RtPlayerRunner.budgetTransforms`

[line 972](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L972)

The budget scene's rocks from the GPU: their transforms, released with the runner.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Budget`

[line 980](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L980)

The budget (docs/development/raytracing.md, "Plan"): on the RTX 4090 at 2560 by
1440 with DLSS Quality, which renders 1707 by 960, everything together within
4 ms of GPU time. The scene: 400 m of rolling ground in 131 072 triangles as
terrain quads come near the camera, 400 boxes as a vessel's parts and the
buildings, 20 000 rocks from the GPU as Parallax's scatter; all four signals,
two bounces, the denoiser.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Number(string,string)`

[line 1081](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L1081)

The number after key in the service's status line, as its text gives it.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Finish`

[line 1094](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L1094)

Logs the outcome and quits, with exit code 1 where a check failed.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Capture(Action<Texture2D>,string)`

[line 1102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L1102)

At the frame's end, the screen as a texture, written to -out as a PNG named after the rendering path and
the label (with or without raytracing where none is given), and handed to done.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Dump(RenderTexture,string,float)`

[line 1113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L1113)

A render texture as a PNG, its values times scale; the first row of the texture
at the image's top.

### method `ReDefinition.RaytracingPlayer.RtPlayerRunner.Brightness(Texture2D,Vector3,int)`

[line 1136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtPlayerRunner.cs#L1136)

The mean brightness of a 5x5 pixel patch where a world point shows.

