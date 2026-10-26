# src/Raytracing/RtReflectorLight.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtReflectorLight.cs)

## class `ReDefinition.Raytracing.RtReflectorLight`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtReflectorLight.cs#L21)

How much of the sun's light a body the sun lights sends to the scene, and how bright
the raytracing makes it (docs/development/flow-raytracing.md, "Light sources"). Free of
Unity and KSP, for the tests.

Physically a sphere that scatters as Lambert's law says sends, at the phase angle a
(sun, body, observer), the irradiance
E = E\_sun at the body \* albedo \* 2/3 \* phase(a) \* (R / d)^2.
Here phase(a) = (sin a + (pi - a) cos a) / pi, R is its radius and d its distance
(the Lambert sphere's phase integral; Russell
1916). For the Mun over Kerbin, full, that is some 6e-5 of the sunlight: too faint
to see on a screen without the eye's adaptation. The raytracing takes the square
root of that share, times ten. That keeps the order of the bodies, Minmus fainter
than the Mun and the Mun's crescent fainter than its full disc, and brings the full
Mun to some 0.06 of the sunlight. It also eases the result towards 0.3, so that a planet that
fills half the sky from a low orbit, physically some 0.15 already, stays below the
sun. The player's percentage scales the result.

### constant `ReDefinition.Raytracing.RtReflectorLight.Boost`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtReflectorLight.cs#L24)

The factor on the square root of the share, and the brightness the result eases towards (see above).

### constant `ReDefinition.Raytracing.RtReflectorLight.Ceiling`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtReflectorLight.cs#L25)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtReflectorLight.Phase(double)`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtReflectorLight.cs#L28)

Lambert's sphere at the phase angle, in radians: 1 full, 0 new.

### method `ReDefinition.Raytracing.RtReflectorLight.Share(double,double,double,double,double,double)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtReflectorLight.cs#L37)

The share of the sunlight at the observer the body sends there: albedo, phase
angle, its radius and distance, and the sun's distance from the observer and
from the body.

### method `ReDefinition.Raytracing.RtReflectorLight.Brightness(double,double)`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtReflectorLight.cs#L48)

The raytracing's brightness for that share, in units of the sunlight, at the
player's percentage.

