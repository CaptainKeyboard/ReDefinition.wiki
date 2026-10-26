# unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader)

## shader `Hidden/ReDefinition/RtCapture`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L10)

The raytracing's inputs, copied in the scene camera's OnRenderImage
(src/Raytracing/RtCamera.cs). They are depth as Direct3D's clip-space z, the G-buffer as
Unity's deferred path left it, the motion vectors, and the sky's cube map as a
latitude-longitude image. Each pass writes one; the source of the blit is only
there for its orientation. Pass 6 makes a material's small texture
(src/Raytracing/RtScene.cs, ReadTexture) from its full-size one. Passes 7 to 10 handle
Scatterer's ocean: it as a surface for the raytraced reflections, and their result as
the reflections Scatterer's ocean reads (RtCamera, the ocean's reflections). Pass 11 draws
the sun's and the moons' discs the waves mirror, added to the ocean Scatterer drew.

## struct `v2f`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L57)

What vert hands the fragment functions.

## struct `v2fQuad`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L193)

What vertQuad hands the fragment functions.

### pass `Pass 0`

[line 426](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L426)

Pass 0: the camera's depth.

### pass `Pass 1`

[line 431](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L431)

Pass 1: the G-buffer's diffuse colour and occlusion (G-buffer 0).

### pass `Pass 2`

[line 436](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L436)

Pass 2: the G-buffer's specular colour and smoothness (G-buffer 1).

### pass `Pass 3`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L441)

Pass 3: the G-buffer's world normal (G-buffer 2).

### pass `Pass 4`

[line 446](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L446)

Pass 4: Unity's motion vectors.

### pass `Pass 5`

[line 451](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L451)

Pass 5: the sky's cube map as a latitude-longitude image.

### pass `Pass 6`

[line 456](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L456)

Pass 6: a material's small texture from its full-size one (RtScene, MaterialTexturePass).

### pass `Pass 7`

[line 462](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L462)

Pass 7: Scatterer's ocean depth.

### pass `Pass 8`

[line 467](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L467)

Pass 8: the ocean's specular colour and smoothness as Unity's G-buffer 1.

### pass `Pass 9`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L472)

Pass 9: the ocean's normal as Unity's G-buffer 2.

### pass `Pass 10`

[line 477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L477)

Pass 10: the traced reflections as the ocean reads them in place of Deferred's ssrOutput.

### pass `Pass 11`

[line 482](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L482)

Pass 11: the mirrored discs added to the ocean Scatterer drew (OceanDiscsPass).

### pass `Pass 12`

[line 488](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L488)

Pass 12: the surfaces' specular colour and smoothness into the G-buffer (SurfacePass).

### pass `Pass 13`

[line 493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L493)

Pass 13: the surfaces' overlay, blended over the finished picture (SurfaceViewPass).

### pass `Pass 14`

[line 500](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L500)

Pass 14: KSP's flat ambient light taken out of a copy of the light buffer (UnbakeAmbientPass).

### pass `Pass 15`

[line 505](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L505)

Pass 15: Unity's shadow fade for forward rendering, into two texels (ShadowFadePass).

### pass `Pass 16`

[line 511](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L511)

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

Scatterer's ocean G-buffer (OceanCommandBuffer, Scatterer 0.0908). It is read as
Deferred's screen-space reflections read it (ScreenSpaceReflections.shader,
CombineGbufferAndOcean). The depth is the camera's, the clear value where there is
no ocean. The normals texture holds the normal's x and y, its variance over
\_VarianceMax.x and the sign of its z.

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
per tonemapper). ScattererLight is that inverse as it computes it. ScattererScreen
is its tonemapper, which ScattererLight undoes.

### function `ScattererScreen(float3 x)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L140)

Scatterer's tonemapper per mode, from its light to a screen colour; ScattererLight's inverse.

### function `fragOceanCompose(v2f i)`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L166)

The reflections as Deferred's ssrOutput gives them to the ocean, which moves its own
reflection of the sky towards them by their weight (alpha) and its Fresnel term.
Where a ray met the scene (w its distance, below 60000), the result is what it met,
as the frame's colour, and the whole weight. Where it met nothing the weight is 0,
and the ocean keeps its own reflection of the sky. The sun's and the moons' discs
the waves mirror there are added to the ocean once Scatterer has drawn it
(fragOceanDiscs).

### variable `_ReDefinitionOceanScreenToWorld`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L188)

The scene camera's screen position (-1 to 1, y up) to a world direction, without the
upscaler's jitter (RtCamera, AttachOceanDiscs).

### variable `_ReDefinitionOceanFrame`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L190)

The frame as Scatterer's ocean left it, copied (RtCamera, AttachOceanDiscs).

### field `v2fQuad::pos`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L195)

the quad corner's clip position

### field `v2fQuad::screen`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L196)

the screen position, divided by w where it is read

### function `vertQuad(float4 vertex POSITION)`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L201)

The camera's full-screen quad (RtCamera, screenQuad): the screen's textures at the
pixel's place as the camera's projection has it.

### function `fragOceanDiscs(v2fQuad i)`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L217)

The sun's and the moons' discs the waves mirror (RtCommon.hlsli, BodiesMirroredAt;
the traced reflections where a ray met nothing, w 60000 and more), added to the
ocean Scatterer drew, before its atmosphere draws over it. The pixel is turned back
into Scatterer's light (ScattererLight), the discs' light added in its light as the
frame's colour gives it, and the sum put through its tonemapper again.
The discs' light becomes Scatterer's light by its luminance as the frame's colour, its own
colour kept in proportion: Scatterer's inverse taken per channel would tint a faint light
towards its strongest channel.

### function `fragMotion(v2f i)`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L266)

Unity's motion vectors at the texel.

### function `fragEnvironment(v2f i)`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L275)

x the angle around the vertical from the +z axis, y from straight up; as
Raytracing/Shaders/RtCommon.hlsli reads it (Sky). The first row in memory, where
the proxy starts, is Unity's top of a render texture: straight up (measured in
the raytracing test player).

### function `fragMaterialTexture(v2f i)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L290)

A texel of a material's small texture from the full-size texture's texels under
it, read at full size in 8 x 8 points. A mip level's averaged alpha would blur a
cut-out's edge into the threshold. For a cut-out material (\_ReDefinitionRtCutoff
above 0) the alpha is the share of points the cut-out keeps and the colour that of
those points alone, as only they are ever seen; otherwise both are the average.

### variable `_ReDefinitionRtSurface`

[line 319](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L319)

The surfaces as their materials mean them (RtCommon.hlsli, SurfaceIntent), into the
G-buffer's specular colour and smoothness (RtCamera, the surfaces written back).

### function `fragSurface(v2fQuad i)`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L322)

The surfaces' specular colour and smoothness at the pixel, for the G-buffer.

### variable `_ReDefinitionRtSurfaceMode`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L329)

The proxy's surface mode per pixel (RtCamera, surfaceMode): r which way its shine was found, in eighths;
g the meadow's shade; a the occlusion, below a half where the raytracing found no surface.

### function `fragMeadow(v2fQuad i)`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L337)

The terrain past Parallax's grass in a meadow's shade, and the space centre's lawn as bright as the
terrain beside it (RtCommon.hlsli, MeadowShade, in the surface mode's y). These are multiplied into the
G-buffer's albedo, a distant meadow's darker colour, for the sun's light and the sky's alike. The
lawn's occlusion as the terrain's (RtCommon.hlsli, LawnOcclusion, in w) goes into the G-buffer's. The
result is 1 where the raytracing found no surface. It holds half the factors, which pass 16 blends in
twice, up to 2.

### function `fragSurfaceView(v2fQuad i)`

[line 351](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L351)

The surfaces' overlay (RtCamera.SurfaceView), over the finished picture: each surface's
shine as its material means it. Dark grey is matt. Blue to green to yellow to red runs from
rough to smooth, brighter the stronger it reflects. Stripes mark where the G-buffer's own
shine was kept (Unity's physically based or an unknown shader). Stripes across mark the
space centre's ground, and stripes down with magenta mark where no material was found at the
pixel, each by the shine it gets. Cyan is KSP's sea. The sky is as it is.

### variable `_ReDefinitionFlatAmbient`

[line 392](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L392)

Pass 14, after the G-buffer, from a copy of the light buffer. It takes KSP's flat ambient
light out where a surface's own G-buffer pass put it there, its albedo times
RenderSettings.ambientLight. That is Unity's for the shaders Deferred does not replace.
The raytraced diffuse light comes in its place in the reflections pass
(ReDefinitionDeferredReflections.shader), as for every other surface. It acts only where the
light buffer holds that and nothing else, within a tenth: an emissive surface keeps
its light.

### function `fragUnbakeAmbient(v2f i)`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L395)

The light buffer's texel less the albedo times the flat ambient light, where it holds that alone.

### variable `_ReDefinitionRtOn`

[line 410](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L410)

Pass 15, after the sun's screen-space shadows, into two texels. They hold how Unity fades its
shadow out towards the shadow distance in forward rendering, as it set it for them
(UnityShadowLibrary.cginc, UnityComputeShadowFade): \_LightShadowData, whose z and w
are the fade's scale and bias, and unity\_ShadowFadeCenterAndType. The pass runs only for the
raytraced camera: the sun's other cameras leave what it wrote.

### function `fragShadowFade(v2f i)`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtCapture.shader#L413)

The two texels of pass 15: Unity's fade data on the left, its fade centre and type on the right.

