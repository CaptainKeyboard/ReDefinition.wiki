# src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl)

### cbuffer `Step`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L15)

A dispatch's root constants (RaytracingDenoise.cpp); iteration is the à-trous step's number
from 0.

### field `Step::stepSize`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L17)

the à-trous step, 1, 2, 4...

### field `Step::signalKind`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L18)

0 a scalar in x, 1 a colour in rgb, 2 the reflections' colour

### field `Step::stepFlags`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L21)

(Raytracing.h, kRtDenoised); for the à-trous steps, which of the
four signals (kAtrousSignals) are there, one bit each

### field `Step::iteration`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L25)

4: the last à-trous step, which writes the texture Unity reads;
bits 8 to 11: how many à-trous steps filter the sun's visibility;
in the temporal pass, bits 8 to 13: the sun's longest history

### variable `inputA`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L30)

The denoiser's bindings in space 3 of the service's root signature (RaytracingDevice.cpp,
BuildPipelinesLocked).

### variable `inputB`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L31)

(with the comment of the run above)

### variable `inputC`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L32)

(with the comment of the run above)

### variable `linearDepthNow`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L33)

(with the comment of the run above)

### variable `normalNow`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L34)

(with the comment of the run above)

### variable `linearDepthBefore`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L35)

(with the comment of the run above)

### variable `normalBefore`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L36)

(with the comment of the run above)

### variable `motion`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L37)

(with the comment of the run above)

### variable `outputA`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L38)

(with the comment of the run above)

### variable `outputB`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L39)

(with the comment of the run above)

### variable `inputD`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L44)

The à-trous steps' fourth signal, and their third and fourth outputs. Reconstruct.hlsl
has the Ray Reconstruction guides in u2 and u3. The texture inputD shares t5 with
linearDepthBefore. The temporal step reads the one, the à-trous steps the other, and
no pass reads both (RaytracingDenoise.cpp binds t5 by the step).

### variable `outputC`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L45)

(with the comment of the run above)

### variable `outputD`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L46)

(with the comment of the run above)

### function `Luminance(float4 value)`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L49)

The value the filter weighs by: a scalar signal's x, a colour's luminance (Rec. 709).

### function `DenoisePrepare(uint3 id SV_DispatchThreadID)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L56)

The view distance (clip w) and world normal of this frame, for the denoiser and for
the next frame's history.

### function `DenoiseTemporal(uint3 id SV_DispatchThreadID)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L78)

Temporal: the noisy signal (A) blended into the history (B) found where the pixel was
the frame before, with the moments (C). Writes the colour (A) and the moments and
history length (B).

### function `DepthWeight(float zp ,float zq ,float step)`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L184)

How much a tap at view distance zq counts for a pixel at zp: falling with their difference
relative to zp, the more slowly the wider the step.

### function `Pow32(float x)`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L190)

x to the 32nd and 64th power by squaring, without pow's logarithm and exponential.

### function `Pow64(float x)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L200)

x to the 64th power: Pow32 squared.

### function `DenoiseVariance(uint3 id SV_DispatchThreadID)`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L209)

Variance: from the moments where the history is long enough, else from the
neighbourhood's colours. Writes the colour with the standard deviation in w (A): the
later à-trous steps keep it in half floats, whose range a variance outgrows.

### variable `kAtrousSignals`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L253)

The signals of the à-trous steps, by their bit in signalKind: the sun's visibility, the
diffuse light, the reflections, the occlusion (Raytracing.h, kRtDenoised).

### function `IsColour(uint s)`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L256)

Whether the à-trous signal s is a colour (the diffuse light, the reflections).

### function `ReadSignal(uint s ,int2 p)`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L262)

The à-trous signal s at pixel p, from its input (A to D).

### function `SignalLuminance(uint s ,float4 value)`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L274)

Luminance for the à-trous signal s, which takes its kind from s rather than signalKind.

### function `NearestHalf(float4 value)`

[line 282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L282)

The half float nearest to each value. A typed store of a full float into a half-float
texture rounds towards zero, which over the three steps in half floats took 0.06 to
0.09 % off the signals (measured). The nearest errs both ways alike.

### function `WriteSignal(uint s ,uint2 id ,float4 value ,float z)`

[line 293](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L293)

What an à-trous step writes: the colour and its standard deviation for the next step.
The last step writes the texture Unity reads instead: a scalar in x with the view depth
in w, as the sun's pass writes it, or a colour in rgb.

### function `DenoiseAtrous(uint3 id SV_DispatchThreadID)`

[line 311](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Denoise.hlsl#L311)

One à-trous step at stepSize for each signal there: its colour and variance (as the
standard deviation, in w) filtered by a 5x5 B3 spline kernel, each tap weighed by how
alike its depth, normal and luminance are.

