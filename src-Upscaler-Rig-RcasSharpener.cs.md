# src/Upscaler/Rig/RcasSharpener.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs)

## class `ReDefinition.Upscaler.RcasSharpener`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs#L27)

FSR 3's RCAS pass on its own, after DLSS and XeSS. DLSS sharpens nothing itself.
Its guide calls the sharpening of earlier versions deprecated and points
developers who want a sharper picture to a filter with a slider for the
player (programming guide 3.11). FSR 3 and AMD's DLL run RCAS after
reconstruction. So the slider reaches DLSS and XeSS, which has no
sharpening either (xess\_d3d12\_execute\_params\_t), with the same shader and the
constants FSR 3's own dispatch computes (Fsr3UpscalerContext.RcasConstantsFor).

RCAS reads one texture and writes another. DLSS writes into Input, which this
owns, and RCAS from there into the rig's output -- no copy, and a frame DLSS
does not write leaves the last unsharpened one in Input, never a sharpened one
to be sharpened again. Input is made like the output, with random write, as
DLSS writes it.

Not quite the same strength as FSR 3's own RCAS at the same slider value: that
one scales the colour by FSR's auto exposure before its limiter, which works
against a fixed peak of 1. Here the exposure is an empty 1x1 texture, which
the pass takes for 1 (ffx\_fsr3upscaler\_callbacks\_hlsl.h, Exposure), so dark
scenes sharpen a little less and HDR highlights above 1 not at all.

### constant `ReDefinition.Upscaler.RcasSharpener.Block`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs#L31)

RCAS works in 16x16 blocks (ffx\_fsr3upscaler\_rcas.h), as
Fsr3UpscalerContext dispatches it.

### field `ReDefinition.Upscaler.RcasSharpener.shader`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs#L35)

The RCAS pass and its kernel, its constants and FSR 3's upscaler constants (one struct each) with the
binders that upload them, the 1x1 exposure texture, and the rig's output RCAS writes into.

### field `ReDefinition.Upscaler.RcasSharpener.kernel`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RcasSharpener.rcas`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RcasSharpener.upscaler`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RcasSharpener.rcasBinder`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RcasSharpener.upscalerBinder`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RcasSharpener.exposure`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RcasSharpener.output`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs#L42)

(with the comment of the run above)

### property `ReDefinition.Upscaler.RcasSharpener.Input`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs#L45)

What DLSS writes into; check IsCreated after construction.

### constructor `ReDefinition.Upscaler.RcasSharpener.RcasSharpener(ComputeShader,RenderTexture)`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs#L48)

For the bundle's RCAS pass writing into `output`: makes the binders, the exposure and Input.

### method `ReDefinition.Upscaler.RcasSharpener.Schedule(CommandBuffer,float)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs#L73)

Records into `buffer` the pass from Input into the output at the slider's `sharpness`.

### method `ReDefinition.Upscaler.RcasSharpener.Release`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RcasSharpener.cs#L85)

Frees the constant buffers, Input and the exposure texture; the output stays the rig's.

