# src/Raytracing/RtCamera.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs)

## struct `ReDefinition.Raytracing.RtSettings`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L12)

What the raytracing of a camera does, as the settings choose it.

### field `ReDefinition.Raytracing.RtSettings.Shadows`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L16)

The passes: the sun's raytraced shadow, the occlusion (set with Diffuse, read nowhere on its own), the
diffuse light and the reflections; the denoiser, where Ray Reconstruction does not denoise instead.

### field `ReDefinition.Raytracing.RtSettings.Occlusion`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtSettings.Diffuse`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtSettings.Reflections`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtSettings.Denoise`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtSettings.Bounces`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L23)

The diffuse light's bounces, the occlusion's reach in metres, and the luminance a single sample is clamped
to (RtCommon.hlsli, BOUNCES, AO\_DISTANCE, SAMPLE\_CLAMP; 0 for no clamp).

### field `ReDefinition.Raytracing.RtSettings.OcclusionDistance`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtSettings.Clamp`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L25)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtSettings.Full`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L28)

Everything on, two bounces, the occlusion to 2 m, samples clamped at 20.

## class `ReDefinition.Raytracing.RtCamera`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L48)

The raytracing of one camera (docs/development/flow-raytracing.md, "How the frame
goes"). On the scene camera, OnPreCull hands over the scene's instances of this frame.
In the game (TraceBeforeLighting) the depth and G-buffer are copied in the camera's own
command stream before its lighting, and the raytracing starts on the proxy there.
This frame's lighting reads its results. The test players can trace after the
frame instead (RtLateTrace), its results carried over to the next frame's lighting.

What depends on KSP comes in through the fields below: the sources of the scene,
the sun, the sky, how far the world moved between two frames, and the projection
the frame was rendered with.

### field `ReDefinition.Raytracing.RtCamera.Scene`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L51)

The camera's raytracing scene, filled each frame from its sources, and the passes it runs.

### field `ReDefinition.Raytracing.RtCamera.Settings`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.ShaderSource`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L56)

The shaders: the capture, the screen-space shadows, the deferred reflections;
the compute shader that gathers the GPU's instances.

### field `ReDefinition.Raytracing.RtCamera.ComputeSource`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.Sun`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L59)

Towards the sun, and its angular radius in w; its colour; the sky's.

### field `ReDefinition.Raytracing.RtCamera.SunColor`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.SunLight`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L63)

The sun's light, whose screen-space mask alone takes the raytraced visibility;
null for every directional light's.

### field `ReDefinition.Raytracing.RtCamera.SkyColor`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.SkyNeutral`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L66)

How much of its colour the sky's light loses (RtCommon.hlsli, SkyLight): 0 keeps it.

### field `ReDefinition.Raytracing.RtCamera.CloudShadowCheck`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L69)

-redefinitionProbeCloudShadow: the sun's visibility is the cloud layer's transmittance
alone, to compare with EVE's own cloud shadow (the probe's shadow mask dump).

### field `ReDefinition.Raytracing.RtCamera.Clouds`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L73)

The main body's cloud layer: fills the packet's cloud constants (RtFramePacket.clouds)
and gives its map's native texture (RT\_INPUT\_CLOUDS); zero for none.

### field `ReDefinition.Raytracing.RtCamera.Environment`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L79)

The sky as a cube map, or null for the sky's colour.

### field `ReDefinition.Raytracing.RtCamera.WorldShift`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L83)

Where a point of this frame's world was in the previous frame's: previous = this +
shift, for what is near the camera, and for the bodies and what stands on them,
which KSP moves apart under Krakensbane.

### field `ReDefinition.Raytracing.RtCamera.WorldShiftFar`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L84)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.RenderedProjection`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L87)

The projection this frame was rendered with, jitter and all; the same without the
jitter, and the jitter in pixels.

### field `ReDefinition.Raytracing.RtCamera.UnjitteredProjection`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L88)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.Jitter`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L89)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.Body`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L92)

The main body's centre in the world and its radius, which the sun's rays test
as a sphere; radius 0 for none.

### field `ReDefinition.Raytracing.RtCamera.Sea`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L96)

The sea's frame fixed to the main body, for the waves (RtCommon.hlsli,
MakeSeaFrame). It gives a point on the sea relative to the camera, and its east and north,
world space. It returns false for none, where the waves take the plane under the camera.

### field `ReDefinition.Raytracing.RtCamera.WaterNormalsShown`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L106)

For the light probe's check that the waves stay on the water: the water's trace
gives its normals, the waves' time held, and the sea's frame left out (the plane
under the camera) where wanted.

### field `ReDefinition.Raytracing.RtCamera.WaveTimeHeld`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L107)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.SeaFrameLeftOut`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L108)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.DeferredSmoothness`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L111)

For the light probe: the G-buffer's smoothness as Deferred wrote it, without
LegacySmoothness, to compare.

### field `ReDefinition.Raytracing.RtCamera.SurfacesAsDeferred`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L114)

For the light probe: the surfaces' shine as Deferred's G-buffer gives it, to compare
with the shine their materials mean (SurfaceIntent).

### field `ReDefinition.Raytracing.RtCamera.SurfaceView`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L117)

The surfaces' shine as a coloured overlay (the diagnostics window, Capture & log):
ReDefinitionDeferredReflections.shader, \_ReDefinitionSurfaceView.

### field `ReDefinition.Raytracing.RtCamera.OceanDiscsHeldOff`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L120)

For the light probe: without the discs added to Scatterer's ocean, or without
the reflections handed to it through ssrOutput, to compare.

### field `ReDefinition.Raytracing.RtCamera.OceanHandoffHeldOff`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L121)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtCamera.ResetProbeSwitches`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L125)

The light probe's switches above off, as on a scene's start: a probe's coroutine
left by a scene change does not get to switch them back.

### field `ReDefinition.Raytracing.RtCamera.LegacySmoothness`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L138)

Whether the G-buffer's smoothness is Deferred's from KSP's legacy part shaders,
which the raytracing takes as their highlight (RtCommon.hlsli, LegacySmoothness):
the game's; a test's G-buffer is Unity's own.

### field `ReDefinition.Raytracing.RtCamera.Lights`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L143)

The bodies the sun lights, as lights (RtReflectors in the game): fills the
packet's lights -- towards each, its angular radius, its radiance linear and how
far its shadow ray goes, to the body's surface -- and says how many.
None by default.

### field `ReDefinition.Raytracing.RtCamera.NightLight`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L146)

How much of Unity's ambient light stays as the least light a raytraced point
gets, 0 to 1 (KSP's night light: the player's Night light). All by default.

### field `ReDefinition.Raytracing.RtCamera.PlanetAlbedo`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L149)

The main body's albedo, linear: rays that miss the scene and meet its sphere
(Body) take the sun's and the lights' light on it times this.

### field `ReDefinition.Raytracing.RtCamera.OceanReflections`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L153)

Whether Scatterer's ocean takes its reflections from the raytracing this frame:
where Deferred's screen-space reflections give way to the raytraced ones, the
ocean, which reads theirs (ssrOutput), would show whatever they last held.

### field `ReDefinition.Raytracing.RtCamera.SunMirror`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L155)

How strongly water mirrors the sun's disc, 1 as it is (RtCommon.hlsli, SUN\_MIRROR).

### field `ReDefinition.Raytracing.RtCamera.StockWater`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L158)

Whether the main body's sea is KSP's own, which the reflections take as water by
its level (RtCommon.hlsli, STOCK\_WATER; ReDefinitionDeferredReflections.shader).

### field `ReDefinition.Raytracing.RtCamera.AmbientProbe`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L162)

Unity's ambient light, which its shading adds by itself: the raytraced light
added to the frame is this much less. Handed over facing up, sideways and down.
The probe Unity shades with: RenderSettings.ambientProbe holds only a baked one.

### field `ReDefinition.Raytracing.RtCamera.AmbientDirections`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L168)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.ambientValues`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L169)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.ReconstructionLease`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L175)

Unity's frame count at which the upscaler last asked for DLSS Ray
Reconstruction's frames. Until the frame after it, they go undenoised, as Ray
Reconstruction denoises the finished frame, and make its guides from their
surfaces (UpscalerRig.Reconstruction.cs). It is a lease, so that nothing holds it on
once the upscaler stops asking.

### field `ReDefinition.Raytracing.RtCamera.reconstructedBefore`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L176)

(with the comment of the run above)

### property `ReDefinition.Raytracing.RtCamera.GuidesFrame`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L179)

The last frame that made the guides: Unity's frame count, the packet's index,
its camera-relative clip-to-world.

### property `ReDefinition.Raytracing.RtCamera.GuidesIndex`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L181)

The packet index of the frame that made the guides, which Ray Reconstruction's packet names.

### field `ReDefinition.Raytracing.RtCamera.GuidesClipToWorld`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L183)

That frame's camera-relative clip-to-world as its packet had it, for Ray Reconstruction's packet.

### property `ReDefinition.Raytracing.RtCamera.Current`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L185)

The raytraced camera, while one is on.

### property `ReDefinition.Raytracing.RtCamera.Camera`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L187)

The Unity camera this traces for, the component's own.

### field `ReDefinition.Raytracing.RtCamera.Cut`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L189)

Whether this frame is a cut: the camera jumped, the history is not its.

### field `ReDefinition.Raytracing.RtCamera.MotionVectors`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L191)

The camera's motion vectors, where they are rendered and correct.

### field `ReDefinition.Raytracing.RtCamera.TraceBeforeLighting`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L196)

Whether to trace each frame after its G-buffer (deferred) or depth texture (forward) and
before its lighting. Then the lighting reads this frame's signals: nothing is
carried from the frame before, and nothing is missing where the frame before did
not see. Otherwise the trace runs after the frame, for the next one (OnRenderImage).

### field `ReDefinition.Raytracing.RtCamera.BeforeTrace`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L200)

Called before the trace reads the camera's projection in OnPreRender: whatever
jitters it (the upscaler's CameraRedirect) applies its offset now, as Unity
orders the components' OnPreRender as it likes.

### field `ReDefinition.Raytracing.RtCamera.traceEvent`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L201)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.traceAttached`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L202)

(with the comment of the run above)

### property `ReDefinition.Raytracing.RtCamera.Problem`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L205)

Why the raytracing does not run on this camera (the proxy not ready, the shaders missing); null where it runs.

### property `ReDefinition.Raytracing.RtCamera.LastSignals`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L207)

The passes the last packet asked for, as RtNative's Signal constants.

### field `ReDefinition.Raytracing.RtCamera.PassTimings`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L210)

Each pass's GPU time in milliseconds as the proxy last measured it, filled by Status (sun, occlusion,
diffuse, reflections, ..., denoiser at 6).

### field `ReDefinition.Raytracing.RtCamera.cam`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L213)

The camera this component raytraces for.

### field `ReDefinition.Raytracing.RtCamera.capture`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L215)

The capture material with ReDefinitionRtCapture.shader's passes.

### field `ReDefinition.Raytracing.RtCamera.shadows`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L217)

The screen-space shadows and deferred reflections put in Unity's place (RtLighting).

### field `ReDefinition.Raytracing.RtCamera.reflections`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L218)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.command`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L220)

The trace's command buffer, the G-buffer's copy after it is filled, the forward light.

### field `ReDefinition.Raytracing.RtCamera.gbufferCopy`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L221)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.forwardLight`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L222)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.maskOn, maskOff`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L224)

The sun mask's flag on and off around the sun's screen-space mask, and the light they are on.

### field `ReDefinition.Raytracing.RtCamera.maskedLight`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L225)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtCamera.ShadowFadePass`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L230)

The pass of ReDefinitionRtCapture.shader (fragShadowFade) that writes how Unity fades the sun's shadow out
towards its shadow distance in forward rendering, which only the GPU knows. It runs after the sun's
screen-space shadows. The result is read back a frame or two later, and kept in the camera's own frame,
where Unity's fade does not move with it.

### constant `ReDefinition.Raytracing.RtCamera.MeadowShade`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L237)

The light a meadow's blades keep from its ground. Measured at the launch pad on the RTX A4500, 2026-10-25,
with the blades letting through half the sun (rtFoliageTransmission 0.5). The terrain past Parallax's grass
about the vessel is as bright as the terrain in it: 0.99 of it by day and 0.94 in the evening. Medians of
eleven views from 150 m to 4 km, single views 0.81 to 1.10. When the rays saw the grass's
shadow only near the camera (RtCommon.hlsli, RayOrigin), it was 0.77. It goes into the ground's
albedo for sun and sky alike.

### field `ReDefinition.Raytracing.RtCamera.MeadowShadeProbe`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L238)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.MeadowFrom`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L242)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.fadeGrab`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L246)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.fadeTexture`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L247)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.fadeDone`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L248)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.fadeGrabbed, fadeReading`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L249)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.fadeGrabbedView, fadeReadView`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L250)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.fadeCentre, fadeScale`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L251)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.drawnSunColour`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L255)

The sun's colour while this camera draws: Scatterer changes it for the local
cameras only, by the eclipse and the atmosphere's extinction, and sets it back
after them (SunlightModulator).

### field `ReDefinition.Raytracing.RtCamera.drawnSunFrame`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L256)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.forwardEvent`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L257)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.forwardMaterial`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L258)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.screenQuad`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L259)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.flagOn`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L260)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.flagOff`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L261)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.ring`

[line 264](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L264)

One for every camera raytracing attaches to, in turn: a ring is never freed
(PacketRing), so one per attach would be left behind with each.

### field `ReDefinition.Raytracing.RtCamera.packet`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L265)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.depth, gbuffer0, gbuffer1, gbuffer2, motion, environment`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L266)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.sun, diffuse, specular, forward, forwardRatio`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L267)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.surface, surfaceMode`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L269)

The surfaces as their materials mean them, and how each was found (SurfaceIntent).

### field `ReDefinition.Raytracing.RtCamera.surfaceHandle, surfaceModeHandle`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L270)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.oceanDepth, oceanSurface1, oceanSurface2, oceanTraced, oceanReflections`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L273)

Scatterer's ocean as a surface, its raytraced reflections, and those as the
ocean reads them.

### field `ReDefinition.Raytracing.RtCamera.oceanDepthHandle, oceanSurface1Handle, oceanSurface2Handle, oceanTracedHandle`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L274)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.oceanCommand`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L275)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.oceanAttached`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L276)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.oceanMode`

[line 278](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L278)

Whose sea takes the raytraced reflections: 0 none, 1 KSP's, 2 Scatterer's.

### field `ReDefinition.Raytracing.RtCamera.oceanDiscs`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L281)

The sun's and the moons' discs added to Scatterer's ocean once it is drawn
(OceanDiscsEvent; ReDefinitionRtCapture.shader, fragOceanDiscs).

### field `ReDefinition.Raytracing.RtCamera.oceanDiscsAttached`

[line 282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L282)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.oceanPacket`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L283)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.depthHandle, gbuffer0Handle, gbuffer1Handle, gbuffer2Handle, motionHandle, environmentHandle`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L286)

The targets' native textures, taken once as they are made: GetNativeTexturePtr
waits for the render thread.

### field `ReDefinition.Raytracing.RtCamera.sunHandle, diffuseHandle, specularHandle, forwardHandle, forwardRatioHandle`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L287)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.gather`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L290)

The GPU's instances gathered for the proxy (ReDefinitionRtScatter.compute), and
the append buffers' counts.

### field `ReDefinition.Raytracing.RtCamera.gatherKernel`

[line 291](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L291)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.gatherLooked`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L292)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.CountRead.Buffers`

[line 298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L298)

The buffers counted in their order, how many of them, and the callback that reads the counts (CountsRead).

### field `ReDefinition.Raytracing.RtCamera.CountRead.Count`

[line 299](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L299)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.CountRead.Done`

[line 300](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L300)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.countReads`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L304)

The read-backs in flight, and those done.

### field `ReDefinition.Raytracing.RtCamera.idleCountReads`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L305)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.gpuInstances`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L306)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.gpuInstancesHandle`

[line 307](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L307)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.gpuCounts`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L308)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.width, height`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L309)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.frameIndex`

[line 310](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L310)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.haveHistory`

[line 311](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L311)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.gbufferReady`

[line 312](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L312)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.previousWorldToClip`

[line 313](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L313)

camera-relative, of the previous frame

### field `ReDefinition.Raytracing.RtCamera.previousPosition`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L314)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.renderedProjection`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L315)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.position`

[line 316](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L316)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.statusText`

[line 317](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L317)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.generation`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L318)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.statusFrame`

[line 319](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L319)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.RtOn`

[line 323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L323)

The lighting shaders' flags: on around this camera's rendering, the sun's mask taking the raytraced
visibility, and which raytraced light to use (x diffuse, y reflections, z the night light kept).

### field `ReDefinition.Raytracing.RtCamera.RtSunMask`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L324)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.RtLight`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L325)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.AmbientColour`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L332)

The raytraced diffuse light's colour (ReDefinitionDeferredReflections.shader). At 0 it is its
own. Up to 1, it takes that much of Deferred's limit on its ambient light's tint (its
ambientTint). From 1 to 2, it is more and more in the colour of Deferred's own ambient
light, its strength kept. From 2 to 3, it is more and more grey.
-redefinitionProbeRtAmbientTint &lt;value&gt; sets it for a probe's run.
It is the player's choice (RtKsp, RaytracingLightColour).

### field `ReDefinition.Raytracing.RtCamera.probeAmbientTint`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L333)

(with the comment of the run above)

### property `ReDefinition.Raytracing.RtCamera.AmbientTintLimit`

[line 336](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L336)

The light colour in effect: the probe's where given, otherwise the player's, 0 to 3.

### method `ReDefinition.Raytracing.RtCamera.ProbeAmbientTint`

[line 342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L342)

-redefinitionProbeRtAmbientTint's value, clamped to 0 to 3; -1 where it is not given.

### field `ReDefinition.Raytracing.RtCamera.RtOcean`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L352)

The ocean's traced reflections for the deferred reflections, Scatterer's ocean's input of screen-space
reflections, and KSP's sea as a sphere (centre and radius; radius 0 where the sea is not KSP's).

### field `ReDefinition.Raytracing.RtCamera.SsrOutput`

[line 353](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L353)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.WaterSphereId`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L354)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtCamera.OceanEvent`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L358)

Scatterer's ocean draws its G-buffer after the forward opaque pass and is shaded
after the opaque image effects (OceanCommandBuffer); Deferred's screen-space
reflections read that G-buffer before them, where this goes too.

### constant `ReDefinition.Raytracing.RtCamera.OceanDiscsEvent`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L361)

Scatterer's ocean is shaded after the opaque image effects, its atmosphere over it
after the transparent pass (OceanRenderingHook): between the two.

### constant `ReDefinition.Raytracing.RtCamera.OceanDiscsPass`

[line 362](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L362)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtCamera.SurfacePass`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L364)

The surfaces written back into the G-buffer (ReDefinitionRtCapture.shader, fragSurface).

### constant `ReDefinition.Raytracing.RtCamera.MeadowPass`

[line 365](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L365)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtCamera.SurfaceViewPass`

[line 366](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L366)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtCamera.UnbakeAmbientPass`

[line 369](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L369)

KSP's flat ambient light taken out of the light buffer where a surface's own
G-buffer pass put it (ReDefinitionRtCapture.shader, fragUnbakeAmbient).

### field `ReDefinition.Raytracing.RtCamera.unbakeAmbient`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L370)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.FlatAmbientId`

[line 371](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L371)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.surfaceView`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L372)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.surfaceViewAttached`

[line 373](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L373)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.SurfaceId`

[line 374](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L374)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.SurfaceModeId`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L375)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.OceanFrameId`

[line 376](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L376)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.OceanScreenToWorldId`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L377)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.RtPrevViewProj`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L378)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.RtTexel`

[line 379](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L379)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.RtOffsetNear`

[line 380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L380)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.RtOffsetFar`

[line 381](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L381)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.RtSun`

[line 382](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L382)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.RtDiffuse`

[line 383](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L383)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.RtSpecular`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L384)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.RtCube`

[line 385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L385)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.RtForward`

[line 386](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L386)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.RtForwardRatio`

[line 387](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L387)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.RtFrameCopy`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L388)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtCamera.RelightPass`

[line 390](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L390)

ReDefinitionRtForwardLight.shader's pass that relights the frame by its own colour.

### field `ReDefinition.Raytracing.RtCamera.RtCubeHdr`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L391)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.GatherEye`

[line 393](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L393)

The gather pass of the GPU's instances (GatherGpuInstances).

### field `ReDefinition.Raytracing.RtCamera.GatherOut`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L394)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.GatherCounts`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L395)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.GatherSource`

[line 396](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L396)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.GatherCountIndex`

[line 397](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L397)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.GatherCapacity`

[line 398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L398)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.GatherFirst`

[line 399](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L399)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtCamera.Awake`

[line 402](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L402)

The camera and the frame packets; the packet ring, shared by every raytraced camera, made once.

### method `ReDefinition.Raytracing.RtCamera.OnEnable`

[line 414](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L414)

Makes the materials, command buffers and flags and attaches them to the camera; where the proxy is not ready
or the shaders are missing, says why (Problem) and turns itself off again.

### method `ReDefinition.Raytracing.RtCamera.OnDisable`

[line 493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L493)

Takes everything off the camera, sets Unity's lighting shaders, the sun's shadow and the reflections back,
and has the proxy let go of what it held for this camera.

### method `ReDefinition.Raytracing.RtCamera.OnPreCull`

[line 570](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L570)

Runs before the camera culls. It puts the lighting shaders and the sun's mask in place and hands over the
scene's instances of this frame. It sets up the forward light and the G-buffer's copy, and carries the
previous frame's results to this frame's world for the lighting.

### method `ReDefinition.Raytracing.RtCamera.OnPostRender`

[line 692](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L692)

Unity's reflections back for the cameras after this one.

### field `ReDefinition.Raytracing.RtCamera.probes`

[line 702](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L702)

Unity's own reflections are taken out while this camera draws, where the raytraced
reflections come into the frame without Deferred's reflections pass (the forward
light): the surfaces would shine with both. They are the reflection probes', KSP's on
the vessel among them, and the sky's. They are set back after this camera, for the
others. The probes are looked for once a second.

### field `ReDefinition.Raytracing.RtCamera.probeIntensities`

[line 703](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L703)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.probesFound`

[line 704](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L704)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtCamera.heldReflectionIntensity`

[line 705](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L705)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtCamera.HoldReflections(bool)`

[line 708](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L708)

Holds or gives back Unity's reflections as described above; a call that changes nothing does nothing.

### method `ReDefinition.Raytracing.RtCamera.OnPreRender`

[line 738](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L738)

The projection the frame renders with, after BeforeTrace jittered it, and the trace in the frame where it is
wanted; otherwise the trace taken off the camera.

### method `ReDefinition.Raytracing.RtCamera.DetachTrace`

[line 754](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L754)

Takes the trace in the frame, and the ocean's, off the camera.

### method `ReDefinition.Raytracing.RtCamera.TraceThisFrame`

[line 765](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L765)

The trace in the camera's own command stream, between its G-buffer or depth
texture and its lighting, with the jitter it renders with; the lighting shaders
then read its results where they are, for this frame.

### method `ReDefinition.Raytracing.RtCamera.TraceOcean(bool,bool,CommandBuffer)`

[line 859](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L859)

Scatterer's ocean's reflections from the rays, in this frame. Its surface goes from
its G-buffer into the shape of Unity's. It is traced as a second frame of the same
camera and scene with the reflections alone, and handed to the ocean where it
reads Deferred's screen-space reflections (ssrOutput). Where a reflected ray
meets nothing the weight is 0, and the ocean keeps its own reflection of Scatterer's sky.
KSP's own sea (`stockSea`) is traced the same way, as StockSeaTraced says.

### method `ReDefinition.Raytracing.RtCamera.ShowSurfaces(bool)`

[line 924](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L924)

The surfaces' overlay over the finished picture, after the image effects
(ReDefinitionRtCapture.shader, fragSurfaceView).

### method `ReDefinition.Raytracing.RtCamera.AttachOceanDiscs(bool)`

[line 941](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L941)

Scatterer's ocean weighs the reflections it reads (ssrOutput) down from 1 km of the
camera's height and to nothing from 2 km. The discs the waves mirror go onto it
once it is drawn instead, through its tonemapper (fragOceanDiscs).

### method `ReDefinition.Raytracing.RtCamera.EnsureOceanTargets`

[line 964](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L964)

The ocean's targets at the frame's size, made anew where the size changed or Unity lost them.

### method `ReDefinition.Raytracing.RtCamera.ReleaseOceanTargets`

[line 982](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L982)

Releases the ocean's targets and forgets their native textures.

### method `ReDefinition.Raytracing.RtCamera.OnRenderObject`

[line 996](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L996)

After this camera's scene, before its OnPostRender, where the sun's colour is
still the one it drew with.

### method `ReDefinition.Raytracing.RtCamera.MaskSun(Light)`

[line 1008](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1008)

The mask flag on the sun's light, moved when the sun is another light now.
While the raytraced visibility makes the sun's shadows, they take all of its light,
as a shadow does. The traced sky light fills them (KSP's sun keeps a quarter of its
light in its shadows otherwise, shadow strength 0.75). It is set back when the mask moves
or the raytracing goes.

### field `ReDefinition.Raytracing.RtCamera.maskedStrength`

[line 1034](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1034)

The masked light's own shadow strength, set back by UnmaskSun; -1 for none held.

### constant `ReDefinition.Raytracing.RtCamera.RaytracedCascades`

[line 1043](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1043)

While the rays make the sun's shadows, the shadow maps are used only where the
raytraced frame did not see a point (RtShadow, ReDefinitionScreenSpaceShadows).
Scatterer's godrays and caustics, EVE's cloud shadows and the vessel's
shadow for frame generation use them too. Two cascades in place of four took 1.4 ms of the
GPU's frame off at the pad, with the 3D scene unchanged against two shots
without a change (measured 2026-10-19). The distance and
the resolution stay Scatterer's.

### field `ReDefinition.Raytracing.RtCamera.heldCascades`

[line 1049](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1049)

The count the cascades had before they were held at RaytracedCascades; -1 for none held. They are set back
when the rays stop, where the value is still the one set here. A count set meanwhile, the player's shadow
quality in KSP's settings (KspBehaviour.ApplyQuality), is what comes back then: more
than two is held again, one stays as it is (two cannot be told from the count
set here).

### method `ReDefinition.Raytracing.RtCamera.KeepCascades(bool)`

[line 1052](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1052)

Holds the shadow cascades at RaytracedCascades while the rays make the sun's shadows, and sets them back after.

### method `ReDefinition.Raytracing.RtCamera.GrabShadowFade`

[line 1077](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1077)

Reads back Unity's shadow fade of the frame before, from the start of this one,
where the GPU has its texels after that frame. This frame's is written in forward
rendering, where Unity fades the screen-space shadows in the surfaces' own passes.
Unity's deferred lighting fades them itself, and the forward light there takes
the surface from the G-buffer.

### method `ReDefinition.Raytracing.RtCamera.ShadowFadeRead(AsyncGPUReadbackRequest)`

[line 1099](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1099)

\_LightShadowData's scale and bias, and unity\_ShadowFadeCenterAndType's centre in
the camera's frame as it was then (UnityShadowLibrary.cginc).

### method `ReDefinition.Raytracing.RtCamera.UnmaskSun`

[line 1112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1112)

Takes the mask's flags off the sun's light and gives it back its shadow strength and cascades.

### field `ReDefinition.Raytracing.RtCamera.lateTrace`

[line 1130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1130)

The trace after the frame, for the next one, through RtLateTrace's OnRenderImage.
It is a component of its own, as a camera with any OnRenderImage draws into a texture
of Unity's in between and copies it each frame, which the trace before the
lighting, the game's, does not need.

### method `ReDefinition.Raytracing.RtCamera.KeepLateTrace`

[line 1133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1133)

Adds RtLateTrace where the trace goes after the frame, and removes it where it goes in the frame.

### method `ReDefinition.Raytracing.RtCamera.RenderLate(RenderTexture,RenderTexture)`

[line 1151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1151)

The trace after the frame (RtLateTrace): copies the frame's depth, motion and sky, sends the packet, and keeps
this frame's view for the next one's lighting; the frame passes through unchanged.

### method `ReDefinition.Raytracing.RtCamera.GatherGpuInstances`

[line 1192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1192)

The GPU's instances of this frame into the texture the proxy reads them from,
relative to the camera; false where there are none.

### method `ReDefinition.Raytracing.RtCamera.NewCountRead`

[line 1269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1269)

A read-back with its own callback, made once and used again.

### method `ReDefinition.Raytracing.RtCamera.CountsRead(CountRead,AsyncGPUReadbackRequest)`

[line 1277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1277)

How many places each GPU buffer took, handed to the scene for the next reservations; the read-back then idle.

### method `ReDefinition.Raytracing.RtCamera.WorldToClipRelative`

[line 1293](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1293)

The projection as the GPU used it, into a render texture, times the camera's
rotation: camera-relative world to clip.

### method `ReDefinition.Raytracing.RtCamera.FillPacket(bool,bool,bool)`

[line 1305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1305)

The frame packet for this frame. It holds the view and the previous one, the inputs, the sun, sky, lights,
clouds, sea and settings, and which passes to run. The argument `deferred` is set where the G-buffer was
copied, the others where motion vectors and the sky's cube were.

### method `ReDefinition.Raytracing.RtCamera.SurfaceIntent(bool)`

[line 1540](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1540)

The surfaces as their materials mean them (RtMaterialIntent; RtCommon.hlsli,
SurfaceIntent): in the game, with a G-buffer and the sun's pass, which finds them.

### method `ReDefinition.Raytracing.RtCamera.Translation(double,double,double)`

[line 1546](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1546)

A translation by x, y, z, in single precision.

### method `ReDefinition.Raytracing.RtCamera.Write(Matrix4x4,float[])`

[line 1556](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1556)

Rows first, as the proxy takes them: Unity's [row, column].

### method `ReDefinition.Raytracing.RtCamera.EnsureTargets(int,int)`

[line 1565](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1565)

The frame's targets at the given size, with their native textures; made anew, and the history dropped, where
the size changed or Unity let one go.

### method `ReDefinition.Raytracing.RtCamera.WriteSurfaceImages(string,string,int,string[])`

[line 1619](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1619)

For the scene probe (-redefinitionProbeSurfaces). It writes this frame's G-buffer copies,
the surfaces as their materials mean them with their modes and what the camera's
ray met (RT\_REGION\_\*), the raytraced diffuse and reflected light, and the sun's
visibility. Each goes into &lt;prefix&gt;-&lt;name&gt;.bin in folder. A file holds the width and height as two
little-endian ints, then four floats a pixel, rows from the bottom. Argument `step` keeps every
step-th pixel of every step-th row. Argument `only` names the images to write, or all. It returns the names
written (tools/surface\_sheet.py reads them).

### method `ReDefinition.Raytracing.RtCamera.Target(RenderTextureFormat)`

[line 1669](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1669)

A linear, bilinear, clamped target of the frame's size, created.

### method `ReDefinition.Raytracing.RtCamera.ReleaseGpuInstances`

[line 1682](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1682)

Releases the GPU instances' texture and the counts' buffer.

### method `ReDefinition.Raytracing.RtCamera.ReleaseTargets`

[line 1696](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1696)

Releases the frame's targets and forgets their native textures.

### property `ReDefinition.Raytracing.RtCamera.DepthTexture`

[line 1713](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1713)

The textures of the last frame, for the test player's and the diagnostics' look.

### property `ReDefinition.Raytracing.RtCamera.SunTexture`

[line 1715](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1715)

The sun's raytraced visibility, its w the view depth.

### property `ReDefinition.Raytracing.RtCamera.DiffuseTexture`

[line 1717](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1717)

The raytraced diffuse light, denoised where the denoiser runs.

### property `ReDefinition.Raytracing.RtCamera.SpecularTexture`

[line 1719](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1719)

The raytraced reflections, the specular light.

### property `ReDefinition.Raytracing.RtCamera.NormalTexture`

[line 1721](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1721)

The G-buffer's copy of the normals (GBuffer2).

### property `ReDefinition.Raytracing.RtCamera.SpecularSmoothnessTexture`

[line 1723](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1723)

The G-buffer's copy of the specular colour and smoothness (GBuffer1).

### property `ReDefinition.Raytracing.RtCamera.SurfaceTexture`

[line 1725](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1725)

The surfaces as their materials mean them, and how each was found (SurfaceIntent).

### property `ReDefinition.Raytracing.RtCamera.SurfaceModeTexture`

[line 1727](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1727)

How each surface was found, beside SurfaceTexture (RT\_SURFACE\_\*, RT\_REGION\_\*).

### property `ReDefinition.Raytracing.RtCamera.EnvironmentTexture`

[line 1729](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1729)

The sky's cube map unwrapped into 256 by 128 texels, as the proxy reads it.

### property `ReDefinition.Raytracing.RtCamera.ForwardTexture`

[line 1731](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1731)

The raytraced light the forward light adds to the frame.

### property `ReDefinition.Raytracing.RtCamera.ForwardRatioTexture`

[line 1733](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1733)

Without a G-buffer: the ratio the forward light relights the frame's colour by.

### property `ReDefinition.Raytracing.RtCamera.SunLightNow`

[line 1735](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1735)

The light whose shadows the raytraced sun visibility replaces.

### property `ReDefinition.Raytracing.RtCamera.OceanReflectionsTexture`

[line 1737](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1737)

The ocean's raytraced reflections as Scatterer's ocean reads them (ssrOutput).

### property `ReDefinition.Raytracing.RtCamera.StockSeaTraced`

[line 1743](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1743)

Whether KSP's own sea took the raytraced reflections, with the sun's disc, in the
last frame (TraceOcean). The sea is traced from Unity's G-buffer as the frame's trace took it, its
reflections whole and undenoised for the reflections' shader (\_ReDefinitionRtOcean,
ReDefinitionDeferredReflections.shader). TraceOcean traces it in the frame's own command buffer (`into`),
right after the frame, before the reflections pass reads it.

### property `ReDefinition.Raytracing.RtCamera.TracedSunColour`

[line 1745](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1745)

The sun's colour the last frame's trace took (SunColor as the frame drew it).

### property `ReDefinition.Raytracing.RtCamera.OceanTracedTexture`

[line 1747](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1747)

The ocean's raytraced reflections as the trace wrote them.

### property `ReDefinition.Raytracing.RtCamera.OceanDepthTexture`

[line 1749](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1749)

Scatterer's ocean's depth, copied from its G-buffer.

### property `ReDefinition.Raytracing.RtCamera.OceanSurfaceTexture`

[line 1751](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1751)

The ocean's normals in the shape of Unity's G-buffer 2 (fragOceanSurface2).

### property `ReDefinition.Raytracing.RtCamera.OceanRoughnessTexture`

[line 1753](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1753)

The ocean's specular colour and smoothness in the shape of Unity's G-buffer 1 (fragOceanSurface1).

### method `ReDefinition.Raytracing.RtCamera.Status`

[line 1756](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1756)

The service's line and each pass's time, for the diagnostics.

## delegate `ReDefinition.Raytracing.RtCamera.SeaFrameSource`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L102)

The type of Sea: a delegate, as a Func cannot have out parameters.

## class `ReDefinition.Raytracing.RtCamera.CountRead`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L295)

A read-back of the counts: the buffers it counted, in their order. Kept and
used again, with its callback, so that a frame's request allocates nothing.

## class `ReDefinition.Raytracing.RtLateTrace`

[line 1766](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1766)

RtCamera's trace after the frame (RtCamera.RenderLate), on the same camera.

### field `ReDefinition.Raytracing.RtLateTrace.Owner`

[line 1769](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1769)

The camera's RtCamera, which traces.

### method `ReDefinition.Raytracing.RtLateTrace.OnRenderImage(RenderTexture,RenderTexture)`

[line 1772](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L1772)

Hands the frame to the owner's RenderLate; without an owner it passes through.

