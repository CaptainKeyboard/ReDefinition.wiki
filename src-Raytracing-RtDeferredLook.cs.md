# src/Raytracing/RtDeferredLook.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs)

### class `ReDefinition.Raytracing.RtDeferredLook`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs#L26)

What of a surface's colour stays diffuse where Deferred shades it, for the forward
light without Deferred (Raytracing.hlsl, ForwardLight): the same light and colour
over the frame as with Deferred. Deferred draws KSP's shaders with Unity's standard
shading, which takes the specular colour off the diffuse one (the energy
conservation of UnityStandardUtils.cginc), its replacements read (Deferred 1.3.5,
shaders/.../Replaced shaders):
- the terrain's (Terrain/PQS/\*) and the space centre's ground (Diffuse Ground KSC,
Diffuse Multiply): the metallic setup at metallic 0, a dielectric's specular,
unity\_ColorSpaceDielectricSpec (0.2209 in gamma space, 0.04 linear);
- KSP's part and scenery shaders: the specular setup, LegacyToStandard.cginc's
specular: \_SpecColor / pi where the shader has KSP's highlight (SPECULAR\_ON), 0.5 / pi
for the diffuse ones, the specular map for the mapped ones.
The terrain and the space centre's ground take the same share, so that they keep the
balance KSP's own shaders draw them in (Deferred's colour formulas for them, and its
tarmac colour, left lawn, terrain and runway in light and dark bands). Other shaders
Deferred leaves as they are.
Measured on the launch pad with raytracing on, a stock copy against the same with
Deferred (2026-10-13): without this share the lawn came out 1.3 times and the rocket
1.2 times as bright as with Deferred -- Deferred's 0.77 and 0.83 of them --; with it,
within 4 of 255 in each channel (lawn 46,58,42 against 48,61,42).

### field `ReDefinition.Raytracing.RtDeferredLook.Metallic`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs#L29)

The terrain's and the space centre's ground shaders: Deferred shades them metallic at 0.

### field `ReDefinition.Raytracing.RtDeferredLook.WithHighlight`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs#L42)

KSP's shaders with a highlight (SPECULAR\_ON): Deferred's specular is their \_SpecColor / pi.

### field `ReDefinition.Raytracing.RtDeferredLook.Diffuse`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs#L52)

KSP's diffuse shaders: Deferred gives them a specular of 0.5 / pi.

### field `ReDefinition.Raytracing.RtDeferredLook.Mapped`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs#L59)

KSP's shaders with a specular map: the specular from the map's mean colour.

### property `ReDefinition.Raytracing.RtDeferredLook.Dielectric`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs#L65)

unity\_ColorSpaceDielectricSpec in the active colour space.

### method `ReDefinition.Raytracing.RtDeferredLook.DiffuseShare(Material)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtDeferredLook.cs#L71)

The share, 1 where Deferred would not change the shader.

