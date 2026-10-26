# src/Raytracing/Ksp/MoonGlow.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs)

## class `ReDefinition.Raytracing.MoonGlow`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L19)

The moons of the planet the camera is at made to stand out in the sky: each disc a
little brighter, with a soft glow round it, the more the darker the sky. Moons only:
at a moon its planet is no moon of the sky's. Where the main body, or at a moon its
planet, stands in front of a moon, the shader leaves those pixels out, and so where
Scatterer's ocean, which the depth texture does not hold, covers the sky. On the
flight's scene camera, where it sees sky, before the transparent pass, so that
clouds and the atmosphere draw over it (ReDefinitionMoonGlow.shader). It lights
nothing: the moons' light on the scene is the raytracing's (RtReflectors). The
player, 2026-10-03: the moon "should stand out more when you look at it, not make
more light".

### constant `ReDefinition.Raytracing.MoonGlow.Event`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L23)

Drawn before the transparent pass; the shader's inputs; the blockers' array handed to it each frame.

### field `ReDefinition.Raytracing.MoonGlow.MoonId`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Raytracing.MoonGlow.ColourId`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Raytracing.MoonGlow.BlockersId`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Raytracing.MoonGlow.OceanId`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Raytracing.MoonGlow.DistanceId`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Raytracing.MoonGlow.blockers`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Raytracing.MoonGlow.depthAdded`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L31)

Whether the camera's depth texture was asked for by this, to take back.

### field `ReDefinition.Raytracing.MoonGlow.HeldOff`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L34)

For the light probe: no glow, to compare.

### field `ReDefinition.Raytracing.MoonGlow.material`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L37)

The glow's material, the quad it draws over the screen, the command buffer, and the camera it is on.

### field `ReDefinition.Raytracing.MoonGlow.screen`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Raytracing.MoonGlow.command`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Raytracing.MoonGlow.attached`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Raytracing.MoonGlow.properties`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L44)

Made in Start: Unity does not allow a MaterialPropertyBlock in a MonoBehaviour's
constructor, where a field initializer runs (a development player throws, and
the component's other fields stay empty).

### field `ReDefinition.Raytracing.MoonGlow.moons`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L45)

(with the comment of the run above)

### method `ReDefinition.Raytracing.MoonGlow.Start`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L48)

Loads the shader and makes the full-screen quad and the command buffer; without the shader the add-on stays off.

### method `ReDefinition.Raytracing.MoonGlow.OnDestroy`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L68)

Takes the command buffer off and frees what Start made.

### method `ReDefinition.Raytracing.MoonGlow.Detach`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L77)

The command buffer off the camera it is on, and the depth texture taken back where this asked for it.

### method `ReDefinition.Raytracing.MoonGlow.LateUpdate`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L91)

Every frame the command buffer moves to the flight camera if it changed, then is filled anew with a quad per
moon of the system in or near the frame. It is empty in the map view, while held off or with the glow
switched off.

### method `ReDefinition.Raytracing.MoonGlow.Blocker(CelestialBody,Vector3d)`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L161)

A body's centre relative to the eye and its radius in w, for the shader's blockers.

