# src/Raytracing/Ksp/RtKsp.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs)

### enum `ReDefinition.Raytracing.RaytracingMode`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L12)

How much of the lighting is raytraced (docs/development/raytracing.md, "What
raytracing replaces").

### enum member `ReDefinition.Raytracing.RaytracingMode.Off`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L15)

KSP's and the mods' own lighting alone.

### enum member `ReDefinition.Raytracing.RaytracingMode.Shadows`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L17)

The sun's shadows raytraced.

### enum member `ReDefinition.Raytracing.RaytracingMode.Light`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L19)

Also the occlusion and the light from the sky and the surfaces around.

### enum member `ReDefinition.Raytracing.RaytracingMode.Full`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L21)

What Light raytraces, and the reflections.

### enum `ReDefinition.Raytracing.RaytracingLightColour`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L31)

The colour of the raytraced light from the sky and the surfaces around a point
(ReDefinitionDeferredReflections.shader, RtCamera.AmbientColour), its strength the
rays' in every case: its own; the colour of Deferred's ambient light, as without
the raytracing; or grey, so that a surface in shadow keeps its own colour. Measured
2026-10-19 at the launch pad, against the frame without the raytracing, the
vegetation's chromaticity off by 13 / 14 thousandths by day, 14 / 19 in the evening
and 25 / 21 at night with its own, by at most 6 grey.

### enum member `ReDefinition.Raytracing.RaytracingLightColour.Raytraced`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L34)

The rays' own colour.

### enum member `ReDefinition.Raytracing.RaytracingLightColour.AsWithout`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L36)

The colour of Deferred's ambient light, as without the raytracing.

### enum member `ReDefinition.Raytracing.RaytracingLightColour.Neutral`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L38)

Grey, so that a surface in shadow keeps its own colour.

### class `ReDefinition.Raytracing.RtKsp`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L46)

The raytracing in KSP: the scene camera's RtCamera while the setting is on, fed
from KSP's scene -- vessels, terrain, the space centre -- with the sun, the sky,
the floating origin's shifts and the upscaler's jitter. It needs no other mod:
where Deferred, Scatterer or EVE are there, the lighting shaders fit in with
them.

### field `ReDefinition.Raytracing.RtKsp.DefaultLightColour`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L49)

The setting's default, while no addon holds the player's choice.

### field `ReDefinition.Raytracing.RtKsp.mode`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L52)

The mode and bounces applied; the RtCamera on the scene camera and that camera; the scene's sources.

### field `ReDefinition.Raytracing.RtKsp.bounces`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.attached`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.attachedTo`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.vessels`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.terrain`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.scenery`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.clouds`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L60)

EVE's cloud layer for the rays, where EVE draws one.

### field `ReDefinition.Raytracing.RtKsp.scatter`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L61)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.probe`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.seaFrame`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.hall`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.lookedUpIn`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.lookedUpAt`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.loggedProblem`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.failedOn`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L70)

A camera raytracing failed on, not tried again until the setting changes: each
try leaves a packet ring behind (PacketRing, never freed).

### field `ReDefinition.Raytracing.RtKsp.nextReport`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.retryAt`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L74)

When attaching may be tried again after the proxy or the shaders were not ready:
not every frame, which would ask the proxy and load the bundle each time.

### constant `ReDefinition.Raytracing.RtKsp.RetrySeconds`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L75)

(with the comment of the run above)

### property `ReDefinition.Raytracing.RtKsp.Mode`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L78)

The mode last applied.

### method `ReDefinition.Raytracing.RtKsp.Apply(RaytracingMode,int)`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L81)

The player's mode and bounces (1 to 8), handed to the running camera; a camera that failed is tried again.

### method `ReDefinition.Raytracing.RtKsp.SettingsFor(RaytracingMode,int)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L93)

The passes a mode runs: Shadows the sun's shadows, Light also the occlusion and the diffuse light, Full also
the reflections; the rest as RtSettings.Full.

### method `ReDefinition.Raytracing.RtKsp.Update(Camera)`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L105)

Every frame, from the add-on's Update: on the scene camera while on.

### method `ReDefinition.Raytracing.RtKsp.Attach(Camera)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L132)

Puts an RtCamera on the scene camera with all its inputs from KSP and the mods and its scene's sources;
tried again in RetrySeconds while the proxy or the bundle is not ready, never again on a camera it failed on.

### method `ReDefinition.Raytracing.RtKsp.Shift(Vector3d)`

[line 289](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L289)

A floating origin shift as the native side takes it.

### method `ReDefinition.Raytracing.RtKsp.Detach(string)`

[line 296](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L296)

Also after KSP destroyed the scene camera with its RtCamera on a scene change:
the sources still hold their baked meshes then.

### method `ReDefinition.Raytracing.RtKsp.Problem(string)`

[line 313](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L313)

Logs a reason the raytracing does not run, once until it changes.

### method `ReDefinition.Raytracing.RtKsp.Probe`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L321)

The sky's reflection probe for the rays' environment, null while there is none.

### method `ReDefinition.Raytracing.RtKsp.LookUp`

[line 330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L330)

The reflection probe, looked up on a scene change and every five seconds, as it
may come later -- every half second while there is none: KSP makes the flight's a
few seconds into the scene, and until then the rays saw a flat grey sky.

### field `ReDefinition.Raytracing.RtKsp.lastCheck`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L348)

What the raytracing works from, as one line in the log whenever it changes, checked
every two seconds: what the scene camera draws into, whose sea there is and whether
it takes the raytraced reflections, and what is missing. Lines with "missing" name
an input the raytracing goes without.

### field `ReDefinition.Raytracing.RtKsp.nextCheck`

[line 349](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L349)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKsp.check`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L350)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtKsp.SelfCheck(Camera)`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L354)

The self-check described above; the fields hold the line last logged, when the next check is due, and the
line's buffer.

### method `ReDefinition.Raytracing.RtKsp.Report`

[line 396](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L396)

What went into the scene and what it cost, every thirty seconds into the log.

