# src/Upscaler/Rig/UpscalerRig.Diagnostics.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs)

## class `ReDefinition.Upscaler.UpscalerRig`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L13)

The rig's part for "Write diagnostics to log": what the cameras, the
inputs, the masks and the proxy's textures hold, read back where numbers
are needed.

### field `ReDefinition.Upscaler.UpscalerRig.probePixel`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L16)

The CPU textures the readbacks land in: one pixel for SamplePixel, the downscaled image for ReadBack.

### field `ReDefinition.Upscaler.UpscalerRig.readback`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L17)

(with the comment of the run above)

### method `ReDefinition.Upscaler.UpscalerRig.DescribeNativeHandles`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L22)

Whether the proxy can address the rig's textures, and whether the
address holds: a pointer that changed since setup would have to be asked
for again every frame; zero means the texture has no D3D resource yet.

### method `ReDefinition.Upscaler.UpscalerRig.AppendHandle(StringBuilder,string,RenderTexture,IntPtr)`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L39)

One texture's line: size, format and native pointer, against the pointer taken at setup.

### method `ReDefinition.Upscaler.UpscalerRig.LogDiagnostics`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L66)

What a black or wrong image does not show: whether the cameras render
into the rig's texture, whether the redirect holds, and which other
CommandBuffers sit on the cameras.

### method `ReDefinition.Upscaler.UpscalerRig.DescribeShear(CameraRedirect)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L200)

Whether the jitter reached the render.

The shear sits in m02/m12 of the projection matrix. Other code writes
camera.projectionMatrix too -- Scatterer's TemporalAntiAliasing in its own
OnPreCull -- and where it overwrites the jitter, the upscaler gets an
image without subpixel offset while computing against a jitter that is
not in it.

### method `ReDefinition.Upscaler.UpscalerRig.MaxElementDelta(Matrix4x4,Matrix4x4)`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L246)

The largest difference between two matrices, element by element; 0 where they are the same bit for bit.

### method `ReDefinition.Upscaler.UpscalerRig.Shear(float,float)`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L258)

A projection's jitter terms (m02, m12) as a pair with six decimals.

### method `ReDefinition.Upscaler.UpscalerRig.DescribeHooks(Camera)`

[line 264](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L264)

The command buffers on the camera's common events, as event:name, for the camera list in the log.

### method `ReDefinition.Upscaler.UpscalerRig.DescribeDepth(RenderTexture)`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L295)

Depth across the whole buffer: in KSP a centre pixel mostly hits the sky
and reports the far plane.

The values are device depth with a reversed Z axis: 1 is near, 0 is
far. Everything at 0 means no depth arrives, and without depth the
upscaler cannot detect disocclusion.

### method `ReDefinition.Upscaler.UpscalerRig.ClipRange(Matrix4x4)`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L314)

Near and far plane from a projection matrix. Where they differ from the
camera's nearClipPlane/farClipPlane, KSP set a projection of its own.

### method `ReDefinition.Upscaler.UpscalerRig.Distance(float,float)`

[line 334](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L334)

A reversed device depth as a distance, near plane / depth, in m or km; infinite at the far plane.

### method `ReDefinition.Upscaler.UpscalerRig.DescribeInputMasks`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L345)

The masks the rig sends: the transparency mask's coverage, the reactive source and its coverage, and for
the renderers' mask how many draws it made of how many transparent renderers, with a problem it reported.

### method `ReDefinition.Upscaler.UpscalerRig.Coverage(RenderTexture)`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L358)

How much of a mask marks anything (red above 0.01) and its mean, from the downscaled readback.

### method `ReDefinition.Upscaler.UpscalerRig.ReadBack(RenderTexture)`

[line 374](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L374)

Read back downscaled: 320x180 is enough for a statistic.

### method `ReDefinition.Upscaler.UpscalerRig.ReadLuminance(RenderTexture)`

[line 398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L398)

The red channel of the downscaled readback: depth, or a mask, one value per pixel.

### method `ReDefinition.Upscaler.UpscalerRig.DescribeMotion(RenderTexture)`

[line 409](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L409)

Statistics across the whole buffer: motion at the edge of the image --
the vehicles around the space centre, a rotating part -- leaves the
centre pixel at zero.

### method `ReDefinition.Upscaler.UpscalerRig.SamplePixel(RenderTexture)`

[line 437](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Diagnostics.cs#L437)

A single pixel tells an image from a black one.

