# unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader)

### shader `Hidden/ReDefinition/RtCapture`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L10)

The raytracing's inputs, copied in the scene camera's OnRenderImage
(src/Raytracing/RtCamera.cs): depth as Direct3D's clip-space z, the G-buffer as
Unity's deferred path left it, the motion vectors, and the sky's cube map as a
latitude-longitude image. Each pass writes one; the source of the blit is only
there for its orientation. Pass 6 makes a material's small texture
(src/Raytracing/RtScene.cs, ReadTexture) from its full-size one. Passes 7 to 10:
Scatterer's ocean as a surface for the raytraced reflections, and their result as
the reflections Scatterer's ocean reads (RtCamera, the ocean's reflections); pass 11
the sun's and the moons' discs the waves mirror, added to the ocean Scatterer drew.

### pass `Pass 0`

[line 424](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L424)

Pass 0: the camera's depth.

### pass `Pass 1`

[line 429](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L429)

Pass 1: the G-buffer's diffuse colour and occlusion (G-buffer 0).

### pass `Pass 2`

[line 434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L434)

Pass 2: the G-buffer's specular colour and smoothness (G-buffer 1).

### pass `Pass 3`

[line 439](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L439)

Pass 3: the G-buffer's world normal (G-buffer 2).

### pass `Pass 4`

[line 444](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L444)

Pass 4: Unity's motion vectors.

### pass `Pass 5`

[line 449](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L449)

Pass 5: the sky's cube map as a latitude-longitude image.

### pass `Pass 6`

[line 454](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L454)

Pass 6: a material's small texture from its full-size one (RtScene, MaterialTexturePass).

### pass `Pass 7`

[line 460](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L460)

Pass 7: Scatterer's ocean depth.

### pass `Pass 8`

[line 465](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L465)

Pass 8: the ocean's specular colour and smoothness as Unity's G-buffer 1.

### pass `Pass 9`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L470)

Pass 9: the ocean's normal as Unity's G-buffer 2.

### pass `Pass 10`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L475)

Pass 10: the traced reflections as the ocean reads them in place of Deferred's ssrOutput.

### pass `Pass 11`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L480)

Pass 11: the mirrored discs added to the ocean Scatterer drew (OceanDiscsPass).

### pass `Pass 12`

[line 486](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L486)

Pass 12: the surfaces' specular colour and smoothness into the G-buffer (SurfacePass).

### pass `Pass 13`

[line 491](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L491)

Pass 13: the surfaces' overlay, blended over the finished picture (SurfaceViewPass).

### pass `Pass 14`

[line 498](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L498)

Pass 14: KSP's flat ambient light taken out of a copy of the light buffer (UnbakeAmbientPass).

### pass `Pass 15`

[line 503](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L503)

Pass 15: Unity's shadow fade for forward rendering, into two texels (ShadowFadePass).

### pass `Pass 16`

[line 509](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L509)

Pass 16: the meadow's shade into the G-buffer's albedo, the lawn's occlusion into its alpha:
each times twice the output, so that the factor may lift the albedo too (the space centre's lawn).

### variable `_CameraDepthTexture`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L22)

The scene camera's depth, G-buffer and motion vectors; the sky's cube map and its HDR decoding; the blit's
source; and the alpha below which a cut-out material drops a texel, 0 for none.

### variable `_CameraGBufferTexture0`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L23)

(with the comment of the run above)

### variable `_CameraGBufferTexture1`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L24)

(with the comment of the run above)

### variable `_CameraGBufferTexture2`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L25)

(with the comment of the run above)

### variable `_CameraMotionVectorsTexture`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L26)

(with the comment of the run above)

### variable `_ReDefinitionRtCube`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L27)

(with the comment of the run above)

### variable `_ReDefinitionRtCube_HDR`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L28)

(with the comment of the run above)

### variable `_MainTex`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L29)

(with the comment of the run above)

### variable `_ReDefinitionRtCutoff`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L30)

(with the comment of the run above)

### variable `oceanGbufferDepth`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L37)

Scatterer's ocean G-buffer (OceanCommandBuffer, Scatterer 0.0908; read as
Deferred's screen-space reflections read it, ScreenSpaceReflections.shader,
CombineGbufferAndOcean): the depth as the camera's, the clear value where there is
no ocean; the normal's x and y, its variance over \_VarianceMax.x and the sign of
its z.

### variable `oceanGbufferNormalsAndSigma`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L38)

(with the comment of the run above)

### variable `_VarianceMax`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L39)

(with the comment of the run above)

### variable `_ReDefinitionRtOcean`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L42)

The raytraced reflections of the ocean (the proxy's specular signal): the light
arriving, linear, and the hit distance, FP16\_MAX where the ray met nothing.

### variable `TONEMAPPING_MODE`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L44)

Scatterer's tonemapper (Utils.SetToneMapping: 0 none, 1 Bruneton's, 2 Uncharted's).

### function `NoOcean(float depth)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L47)

Whether Scatterer's ocean depth holds the clear value: no ocean at the pixel.

### struct `v2f`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L57)

What vert hands the fragment functions.

### field `v2f::pos`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L59)

the blit quad's clip position

### field `v2f::uv`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L60)

the blit's texture coordinates

### function `vert(appdata_img v)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L64)

The blit's quad, its texture coordinates as they are.

### function `fragDepth(v2f i)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L73)

The camera's depth as Direct3D's clip-space z.

### function `fragGBuffer0(v2f i)`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L79)

The G-buffer's diffuse colour and occlusion.

### function `fragGBuffer1(v2f i)`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L81)

The G-buffer's specular colour and smoothness.

### function `fragGBuffer2(v2f i)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L83)

The G-buffer's world normal, times a half plus a half.

### function `fragOceanDepth(v2f i)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L86)

Scatterer's ocean depth, the clear value where no ocean is drawn.

### function `fragOceanSurface1(v2f i)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L93)

As Unity's G-buffer 1: the specular colour, water's 0.02, and the smoothness from
the ocean's variance as Deferred converts it (its "purely empirical conversion").

### function `fragOceanSurface2(v2f i)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L103)

As Unity's G-buffer 2: the world normal times a half plus a half.

### function `ScattererLight(float3 v)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L119)

Scatterer's ocean reads its reflections as a screen colour and turns it back into
its own light (Scatterer 0.0908, OceanWhiteCapsDeferred, its main lighting pass,
per tonemapper): ScattererLight is that inverse as it computes it, ScattererScreen
its tonemapper, which ScattererLight undoes.

### function `ScattererScreen(float3 x)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L140)

Scatterer's tonemapper per mode, from its light to a screen colour; ScattererLight's inverse.

### function `fragOceanCompose(v2f i)`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L168)

The reflections as Deferred's ssrOutput gives them to the ocean, which moves its own
reflection of the sky towards them by their weight (alpha) and its Fresnel term:
where a ray met the scene (w its distance, below 60000), what it met, as the frame's
colour, and the whole weight; where it met nothing the weight 0, and the ocean keeps
its own reflection of the sky. The sun's and the moons' discs the waves mirror there
are added to the ocean once Scatterer has drawn it (fragOceanDiscs): Scatterer
weighs what it reads here down from 1 km of the camera's height over the sea and to
nothing from 2 km (its OceanWhiteCapsDeferred, disassembled: 1 - saturate((height -
1000) / 1000) on the weight), where the discs would vanish from the sea.

### variable `_ReDefinitionOceanScreenToWorld`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L186)

The scene camera's screen position (-1 to 1, y up) to a world direction, without the
upscaler's jitter (RtCamera, AttachOceanDiscs).

### variable `_ReDefinitionOceanFrame`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L188)

The frame as Scatterer's ocean left it, copied (RtCamera, AttachOceanDiscs).

### struct `v2fQuad`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L191)

What vertQuad hands the fragment functions.

### field `v2fQuad::pos`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L193)

the quad corner's clip position

### field `v2fQuad::screen`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L194)

the screen position, divided by w where it is read

### function `vertQuad(float4 vertex POSITION)`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L199)

The camera's full-screen quad (RtCamera, screenQuad): the screen's textures at the
pixel's place as the camera's projection has it.

### function `fragOceanDiscs(v2fQuad i)`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L220)

The sun's and the moons' discs the waves mirror (RtCommon.hlsli, BodiesMirroredAt;
the traced reflections where a ray met nothing, w 60000 and more), added to the
ocean Scatterer drew, before its atmosphere draws over it: its pixel turned back
into Scatterer's light (ScattererLight), the discs' light added in its light as the
frame's colour gives it, and the sum through its tonemapper again. Water's Fresnel
term over the waves' variance as Scatterer takes it for its sky, 0.02 + 0.98 times
Bruneton's MeanFresnel ((1 - N.V) to the power 5 exp(-2.69 sigma), over 1 + 22.7
sigma^1.5): what it reads from ssrOutput it weighs by MeanFresnel alone (its
OceanWhiteCapsDeferred, disassembled), near 0 looking steeply down, where water
reflects 2 %. The discs' light as Scatterer's
light by its luminance as the frame's colour, its own colour kept in proportion:
Scatterer's inverse taken per channel would tint a faint light towards its strongest
channel.

### function `fragMotion(v2f i)`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L265)

Unity's motion vectors at the texel.

### function `fragEnvironment(v2f i)`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L274)

x the angle around the vertical from the +z axis, y from straight up; as
RaytracingShaders/RtCommon.hlsli reads it (Sky). The first row in memory, where
the proxy starts, is Unity's top of a render texture: straight up (measured in
the raytracing test player).

### function `fragMaterialTexture(v2f i)`

[line 289](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L289)

A texel of a material's small texture from the full-size texture's texels under
it, read at full size in 8 x 8 points: a mip level's averaged alpha would blur a
cut-out's edge into the threshold. For a cut-out material (\_ReDefinitionRtCutoff
above 0) the alpha is the share of points the cut-out keeps and the colour that of
those points alone, as only they are ever seen; otherwise both are the average.

### variable `_ReDefinitionRtSurface`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L318)

The surfaces as their materials mean them (RtCommon.hlsli, SurfaceIntent), into the
G-buffer's specular colour and smoothness (RtCamera, the surfaces written back).

### function `fragSurface(v2fQuad i)`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L321)

The surfaces' specular colour and smoothness at the pixel, for the G-buffer.

### variable `_ReDefinitionRtSurfaceMode`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L328)

The proxy's surface mode per pixel (RtCamera, surfaceMode): r which way its shine was found, in eighths;
g the meadow's shade; a the occlusion, below a half where the raytracing found no surface.

### function `fragMeadow(v2fQuad i)`

[line 335](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L335)

The terrain past Parallax's grass in a meadow's shade, and the space centre's lawn as bright as the
terrain beside it (RtCommon.hlsli, MeadowShade, in the surface mode's y), multiplied into the
G-buffer's albedo: a distant meadow's darker colour, for the sun's light and the sky's alike; and the
lawn's occlusion as the terrain's (RtCommon.hlsli, LawnOcclusion, in w) into the G-buffer's. 1 where
the raytracing found no surface. Half the factors, which pass 16 blends in twice, up to 2.

### function `fragSurfaceView(v2fQuad i)`

[line 349](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L349)

The surfaces' overlay (RtCamera.SurfaceView), over the finished picture: each surface's
shine as its material means it. Dark grey matt; blue to green to yellow to red from
rough to smooth, brighter the stronger it reflects; striped where the G-buffer's own
shine was kept (Unity's physically based or an unknown shader), striped across for the
space centre's ground, striped down with magenta where no material was found at the
pixel, each by the shine it gets; cyan KSP's sea; the sky as it is.

### variable `_ReDefinitionFlatAmbient`

[line 392](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L392)

Pass 14, after the G-buffer, from a copy of the light buffer: KSP's flat ambient
light taken out where a surface's own G-buffer pass put it there, its albedo times
RenderSettings.ambientLight -- Unity's for the shaders Deferred does not replace;
the space centre's flag (a SkinnedMeshRenderer) and the launch pad's grate at night
held 0.19 there, 0.24 times their albedo, every other surface none (measured
2026-10-19). The raytraced diffuse light comes in its place in the reflections pass
(ReDefinitionDeferredReflections.shader), as for every other surface. Only where the
light buffer holds that and nothing else, within a tenth: an emissive surface keeps
its light.

### function `fragUnbakeAmbient(v2f i)`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L395)

The light buffer's texel less the albedo times the flat ambient light, where it holds that alone.

### variable `_ReDefinitionRtOn`

[line 408](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L408)

Pass 15, after the sun's screen-space shadows, into two texels: how Unity fades its
shadow out towards the shadow distance in forward rendering, as it set it for them
(UnityShadowLibrary.cginc, UnityComputeShadowFade): \_LightShadowData, whose z and w
are the fade's scale and bias, and unity\_ShadowFadeCenterAndType. Only for the
raytraced camera: the sun's other cameras leave what it wrote.

### function `fragShadowFade(v2f i)`

[line 411](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L411)

The two texels of pass 15: Unity's fade data on the left, its fade centre and type on the right.

