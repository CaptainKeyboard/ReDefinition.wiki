# src/Raytracing/Ksp/RtReflectors.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs)

## class `ReDefinition.Raytracing.RtReflectors`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L22)

The bodies the sun lights, as the raytracing's lights (docs/development/flow-raytracing.md,
"Light sources"). They are the planet the camera is at, the main body or
the planet it orbits, and that planet's moons. Farther planets are left out.
Each one's light at the camera follows from its albedo, its phase, its size and its distance
(RtReflectorLight), in the colour of its surface and of the star. The two brightest
go to the proxy, each a disc of its angular size. The rays sample the disc with its
shadow, so the Mun lights only where it stands in the sky and nothing lies between.
The main body is none of them: rays that miss the scene and meet its sphere take
its light there (RtCommon.hlsli, PlanetRadiance), from its albedo (PlanetAlbedo).

The lights are tinted cool. At night the eye sees moonlight bluish, though it is
nearly the sun's colour (the Purkinje effect), and a night lit in the sun's colour
looks warm (the player, 2026-10-03: "not cool enough").

A body's colour and albedo are its scaled-space texture's average, linear: read
once per body, rendered down to a few pixels, as its texture is not readable.

### field `ReDefinition.Raytracing.RtReflectors.Grey`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L25)

Where a body has no texture to read.

### field `ReDefinition.Raytracing.RtReflectors.colours`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtReflectors.retryAt`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtReflectors.placeholders`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L31)

Textures read as white placeholders, with their size and update count then: not
read again while those stay, as each read waits for the GPU (ReadPixels). The
body's own texture, once loaded, is another texture or the same one filled.

### method `ReDefinition.Raytracing.RtReflectors.Shape(Texture)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L34)

A texture's size and update count, which change when it is filled or replaced.

### method `ReDefinition.Raytracing.RtReflectors.Placeholder(Texture)`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L40)

Whether the texture was read as a white placeholder and has not changed since.

### field `ReDefinition.Raytracing.RtReflectors.Candidate.Towards`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L51)

The direction from the eye to the body, its angular radius, its light, the distance to its surface, the
light's luminance, and its disc's colour as a reflected ray sees it.

### field `ReDefinition.Raytracing.RtReflectors.Candidate.Radius`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtReflectors.Candidate.Colour`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtReflectors.Candidate.Reach`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtReflectors.Candidate.Luminance`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtReflectors.Candidate.Surface`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtReflectors.Candidate.Order`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L58)

The brightest at 100 %, whatever the player's percentage.

### field `ReDefinition.Raytracing.RtReflectors.Candidate.Body`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtReflectors.candidates`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L63)

The frame's candidates, brightest first after sorting, and the bodies of the camera's planet's system.

### field `ReDefinition.Raytracing.RtReflectors.system`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtReflectors.NightTint`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L66)

Luminance 1: 0.2126 \* 0.83 + 0.7152 \* 1.01 + 0.0722 \* 1.42.

### method `ReDefinition.Raytracing.RtReflectors.SystemOf(CelestialBody,CelestialBody,List<CelestialBody>)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L70)

The planet `main` belongs to -- itself, or the one it circles -- and its moons,
into `bodies`; false where there is none, as at the star itself.

### method `ReDefinition.Raytracing.RtReflectors.Fill(float[],float[],Vector3d,CelestialBody,float,float)`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L90)

Fills lights as RtCamera.Lights asks, for a camera at `eye` (world) over `main`,
at the player's percentage `percent`. Returns the number of lights.
`surfaces` gets, per light, its body's albedo times the star's colour, linear, which a
reflected ray sees on its disc, at the player's percentage `mirrored`.

### field `ReDefinition.Raytracing.RtReflectors.lastCount`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L182)

What Fill handed over last, for the diagnostics log (RtKsp.Report).

### field `ReDefinition.Raytracing.RtReflectors.lastLuminance`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L183)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtReflectors.brightest`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L186)

The brightest light Fill found last, the frame and the main body it was for: the
light EVE's clouds take at night (EveCloudMoonlight).

### field `ReDefinition.Raytracing.RtReflectors.brightestFrame`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L187)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtReflectors.brightestMain`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L188)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtReflectors.brightestEye`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L189)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtReflectors.combinedTowards`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L190)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtReflectors.combinedColour`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L191)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtReflectors.Combined(CelestialBody,CelestialBody,Vector3d,Vector3,Color)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L200)

The bodies' light over `main` as the raytracing takes it this frame or the last
few, as one. It gives the brightest body, the camera (world), the direction from it the
bodies' light comes from, each weighted by its brightness, and their colours
together, in units of the sunlight, linear, at the player's percentage. So a
moon as small as Minmus counts for as little as it lights, and the light does not
jump from one body to another as their order changes. It is false where the raytracing
has handed over none since, as while it is off.

### method `ReDefinition.Raytracing.RtReflectors.Describe`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L213)

The lights Fill handed over last, by their luminance, for the diagnostics log (RtKsp.Report).

### method `ReDefinition.Raytracing.RtReflectors.PlanetAlbedo(CelestialBody)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L223)

The main body's albedo, linear, for the rays that meet its sphere.

### method `ReDefinition.Raytracing.RtReflectors.Luminance(Color)`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L229)

Rec. 709 luminance of a linear colour.

### field `ReDefinition.Raytracing.RtReflectors.ColourMaps`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L237)

Where the scaled-space shaders keep the surface's colour: Parallax's in
\_ColorMap, its \_MainTex white (ParallaxScaled.shader); KSP's and Kopernicus's in
\_MainTex.

### method `ReDefinition.Raytracing.RtReflectors.ColourOf(CelestialBody)`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L242)

The body's scaled-space texture, averaged and linear, once it is there: Parallax
loads it when the body comes into view (ScaledOnDemandComponent), a white
placeholder until then. Grey meanwhile, tried again every ten seconds.

### method `ReDefinition.Raytracing.RtReflectors.Average(Texture)`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L287)

Rendered down to 16 by 16 and read back: the bytes are gamma-space values in
gamma space, sRGB codes in linear space, linear either way once decoded.

## struct `ReDefinition.Raytracing.RtReflectors.Candidate`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs#L47)

A body's light as Fill weighs it, before the two brightest are handed over.

