# src/Upscaler/Rig/UpscalerRig.Preview.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs)

## class `ReDefinition.Upscaler.UpscalerRig`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L7)

The rig's part for the preview of what the upscaler receives, in the diagnostics window.

### constant `ReDefinition.Upscaler.UpscalerRig.PreviewWidth`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L10)

The size of the tinted previews, whatever the render size; the source is read back scaled to it.

### constant `ReDefinition.Upscaler.UpscalerRig.PreviewHeight`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L11)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.preview`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L14)

The tinted preview and its pixels, the time it is next read back, and the scale it was tinted by.

### field `ReDefinition.Upscaler.UpscalerRig.previewPixels`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L15)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.nextPreview`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L16)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.previewGain`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L17)

(with the comment of the run above)

### property `ReDefinition.Upscaler.UpscalerRig.PreviewGain`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L20)

The scale of the last tinted preview: the 99th percentile of motion in pixels, the nearest depth, or 1.

### enum member `ReDefinition.Upscaler.UpscalerRig.PreviewMode.MotionVectors`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L26)

The motion vectors, tinted by direction and scaled to their 99th percentile.

### enum member `ReDefinition.Upscaler.UpscalerRig.PreviewMode.Depth`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L28)

The depth copy, scaled to the nearest depth in it.

### enum member `ReDefinition.Upscaler.UpscalerRig.PreviewMode.LowRes`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L30)

The rendered image as the upscaler receives it.

### enum member `ReDefinition.Upscaler.UpscalerRig.PreviewMode.Upscaled`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L32)

The upscaler's output.

### enum member `ReDefinition.Upscaler.UpscalerRig.PreviewMode.TransparencyMask`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L34)

The transparency and composition mask (UpscalerMasks).

### enum member `ReDefinition.Upscaler.UpscalerRig.PreviewMode.ReactiveMask`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L36)

The reactive mask: the renderers' or FSR's automatic one.

### method `ReDefinition.Upscaler.UpscalerRig.GetPreview(PreviewMode)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L45)

Preview of what the upscaler receives and returns.

Colour and result can be drawn directly; motion vectors and depth
cannot, their raw values are too small to be visible. Those get tinted
and scaled by the 99th percentile of the respective image instead of by
a fixed factor.

### method `ReDefinition.Upscaler.UpscalerRig.ColourMotion(Color[])`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L79)

Red is motion to the right, green upwards, grey is still.

### method `ReDefinition.Upscaler.UpscalerRig.ColourDepth(Color[])`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L106)

Near is bright, far is dark. The raw value would be almost black
throughout, hence normalising to the nearest point in the image.

### method `ReDefinition.Upscaler.UpscalerRig.ColourMask(Color[])`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L121)

A mask as it is: white is 1.

### method `ReDefinition.Upscaler.UpscalerRig.ReactiveTexture`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L132)

The reactive mask FSR is given: the drawn one, or what FSR's own generator made.

## enum `ReDefinition.Upscaler.UpscalerRig.PreviewMode`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Preview.cs#L23)

What the diagnostics window's preview shows.

