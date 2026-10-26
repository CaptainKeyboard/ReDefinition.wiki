# src/Raytracing/RtDeferredLook.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs)

## class `ReDefinition.Raytracing.RtDeferredLook`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs#L18)

What of a surface's colour stays diffuse where Deferred shades it, for the forward
light without Deferred (Raytracing.hlsl, ForwardLight): the same light and colour
over the frame as with Deferred. Deferred draws KSP's shaders with Unity's standard
shading, which takes the specular colour off the diffuse one (the energy
conservation of UnityStandardUtils.cginc). Its replacements are read from Deferred 1.3.5,
shaders/.../Replaced shaders. Other shaders Deferred leaves as they are. The sets below
name the shaders each setup covers.

Measured on the launch pad with raytracing on, a stock copy against the same with
Deferred (2026-10-13). Without this share the lawn came out 1.3 times and the rocket
1.2 times as bright as with Deferred, Deferred's 0.77 and 0.83 of them. With it,
within 4 of 255 in each channel (lawn 46,58,42 against 48,61,42).

### field `ReDefinition.Raytracing.RtDeferredLook.Metallic`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs#L22)

The terrain's (Terrain/PQS/\*) and the space centre's ground (Diffuse Ground KSC, Diffuse Multiply)
shaders: Deferred shades them in the metallic setup at metallic 0, a dielectric's specular.

### field `ReDefinition.Raytracing.RtDeferredLook.WithHighlight`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs#L36)

KSP's part and scenery shaders with a highlight (SPECULAR\_ON): Deferred's specular setup
(LegacyToStandard.cginc) takes their \_SpecColor / pi.

### field `ReDefinition.Raytracing.RtDeferredLook.Diffuse`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs#L46)

KSP's diffuse shaders: Deferred's specular setup (LegacyToStandard.cginc) gives them a specular of 0.5 / pi.

### field `ReDefinition.Raytracing.RtDeferredLook.Mapped`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs#L53)

KSP's shaders with a specular map: the specular from the map's mean colour.

### property `ReDefinition.Raytracing.RtDeferredLook.Dielectric`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs#L59)

unity\_ColorSpaceDielectricSpec in the active colour space: 0.2209 in gamma space, 0.04 linear.

### method `ReDefinition.Raytracing.RtDeferredLook.DiffuseShare(Material)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs#L67)

The share, 1 where Deferred would not change the shader. The terrain and the space centre's ground take the
same share, so that they keep the balance KSP's own shaders draw them in. Deferred's colour formulas for
them, and its tarmac colour, would leave lawn, terrain and runway in light and dark bands.

