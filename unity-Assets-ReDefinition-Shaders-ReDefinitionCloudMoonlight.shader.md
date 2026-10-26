# unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader)

## shader `Hidden/ReDefinition/CloudMoonlight`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L17)

A moon's light on EVE's raymarched clouds, per pixel (src/Raytracing/Ksp/EveCloudRelight.cs).
EVE's reconstructed cloud buffer for the frame holds the clouds in the sun's light, as
Scatterer's raymarching shader lights them. This shader copies it with the moon's light added
at each pixel's cloud, a second sun with the moon's values. The copy then stands in for EVE's
buffer for everything that reads it this frame (colorBuffer, scattererReconstructedCloud).
EVE's own buffer, its history, stays as EVE wrote it. Built into redefinition.shaders by
BundleBuilder.

Read off Scatterer-EVE/RaymarchCloud (Scatterer 0.908, scatterershaders-directx,
disassembled), which lights the clouds once per pixel at the weighted mean point of the
cloud along the ray. That light is the light the sun gives there in through the atmosphere
(Transmittance), the planet's shadow with its soft edge (Lit), and EVE's two phase
functions, direct and multiple (Phase). The sky's light the sun gives the cloud comes on
top (SkyLight). The same is done here with the moon's direction. The two get a gain each,
from the light probe's calibration against the raymarching's own moonlight, which holds
what is not repeated here.

### pass `Pass 0`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L28)

The one pass: EVE's cloud buffer copied with the moon's light added, blitted by EveCloudRelight.

### variable `_MainTex`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L38)

rgb: the clouds' light, premultiplied, before Scatterer's tone mapping; a: the
transmittance.

### variable `_ReDefinitionCloudDistance`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L42)

The distance from the camera to the cloud's weighted mean point in hundreds of metres, below 0
where there is no cloud. EVE's reconstruction writes it (Scatterer-EVE/
ReconstructRaymarchedClouds, its third target).

### variable `_ReDefinitionCloudInvProjection`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L45)

The camera's projection inverted (OpenGL's, as unity\_CameraInvProjection) and
its camera-to-world matrix, as EVE reconstructs each pixel's ray with them.

### variable `_ReDefinitionCloudCameraToWorld`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L46)

(with the comment of the run above)

### variable `_ReDefinitionCloudCamera`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L48)

xyz: the camera relative to the planet's centre; w: the planet's radius (Rg).

### variable `_ReDefinitionCloudMoon`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L50)

xyz: towards the moon from the planet's centre; w: Rt, the atmosphere's top.

### variable `_ReDefinitionCloudMoonColour`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L52)

rgb: the moon's light on the clouds, times their colour and the gain; 0 for none.

### variable `_ReDefinitionCloudSkyColour`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L55)

rgb: the same for the sky's light the moon gives, times EVE's skylight multiplier,
Scatterer's exposure and its own gain; a: EVE's skylight tint multiplier.

### variable `_ReDefinitionCloudIrradianceRect`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L58)

Scatterer's irradiance table's place in the atlas, and its size (SKY\_W, \_H) in zw
of \_ReDefinitionCloudSkySize.

### variable `_ReDefinitionCloudSkySize`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L59)

(with the comment of the run above)

### variable `_ReDefinitionCloudHeights`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L61)

x: HR, y: HM, the scale heights; z, w: the cloud layers' inner and outer radius.

### variable `_ReDefinitionCloudBetaR`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L62)

(with the comment of the run above)

### variable `_ReDefinitionCloudBetaMEx`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L63)

(with the comment of the run above)

### variable `_ReDefinitionCloudDirectPhase`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L64)

(with the comment of the run above)

### variable `_ReDefinitionCloudMultiplePhase`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L65)

(with the comment of the run above)

### variable `_ReDefinitionCloudAtlas`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L68)

Scatterer's atmosphere atlas, its transmittance table's place in it, the
table's size (TRANSMITTANCE\_W, \_H) in zw and the atlas's in xy.

### variable `_ReDefinitionCloudTransmittanceRect`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L69)

(with the comment of the run above)

### variable `_ReDefinitionCloudAtlasSizes`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L70)

(with the comment of the run above)

### variable `_ReDefinitionCloudMap`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L75)

The layer's packed coverage map (RtEveClouds): r coverage, g the density curve.
The rows take a position from the planet's centre to the map. In the fades, x is the
coverage fade, y the density fade, z the other fades together, w how strongly the cloud
shadows itself.

### variable `_ReDefinitionCloudMapRow0`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L76)

(with the comment of the run above)

### variable `_ReDefinitionCloudMapRow1`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L77)

(with the comment of the run above)

### variable `_ReDefinitionCloudMapRow2`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L78)

(with the comment of the run above)

### variable `_ReDefinitionCloudMapFades`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L79)

(with the comment of the run above)

### variable `_ReDefinitionCloudDebug`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L84)

Mode 0 shows the clouds lit. Mode 1 shows where each pixel's point lies: green inside
the layer's shell, red outside it, blue without a distance. Mode 2 shows the moon's
direct light alone. Mode 3 shows the sky's light it gives alone. Modes 4 to 7 show
the parts of the light (frag).

### variable `kPi`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L86)

(with the comment of the run above)

### function `OpticalDepth(float H ,float r ,float mu ,float d ,float Rg)`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L90)

Bruneton's analytic optical depth over `d` from radius r at cosine mu, scale
height H, as Scatterer's cloud shader evaluates it.

### function `Table(float r ,float mu)`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L104)

Scatterer's transmittance table at radius r and cosine mu (the ozone's, where it
has one), which its shader multiplies into the analytic transmittance.

### function `Transmittance(float r ,float mu)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L117)

The light's way to the atmosphere's top from radius r at cosine mu: 0 where the
ground stands in it, 1 above the atmosphere. It is Bruneton's analytic optical depth
(OpticalDepth) times Scatterer's transmittance table (Table).

### function `SkyLight(float r ,float mu)`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L147)

The sky's light a light gives a cloud at radius r, its cosine over the cloud's
horizon mu. It comes from Scatterer's irradiance table, as Scatterer's cloud shader
takes it: times 200, its colour drawn towards grey by EVE's tint multiplier.

### function `Lit(float3 position ,float3 towards)`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L161)

Scatterer's planet shadow at a point, with its soft edge: 1 lit, 0 in the shadow, with the
light as a disc 20 planet radii out from the centre.

### function `Lobe(float g ,float cosine)`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L177)

EVE's Henyey-Greenstein lobe as its shader writes it.

### function `Phase(float4 lobes ,float cosine)`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L185)

One of EVE's phase functions, direct or multiple (directPhaseFunctionProperties,
multiplePhaseFunctionProperties: two Henyey-Greenstein lobes each): its two lobes (g in x
and z) weighted by y and w.

### function `Density(float3 position)`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L192)

The layer's density at a point relative to the planet's centre, as the rays'
cloud shadows read it (RtCommon.hlsli, CloudTransmittanceAt).

### function `SelfShadow(float3 position ,float3 towards)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L210)

How much of the moon's light reaches the point through the layer above it. It takes six
samples towards the moon to the layer's top, each a slice of a column whose whole
lets 1 / (1 + 7 d + 26 d^2) through, as the rays' cloud shadow takes it. The raymarching
takes the light's way through the cloud itself from EVE's light volume along the sun. Here it
comes from the layer's coverage map along the moon's (RtEveClouds' packed map).

### function `frag(v2f_img i)`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L232)

The pixel's clouds as EVE wrote them plus the moon's direct and sky light at the cloud's point; with
\_ReDefinitionCloudDebug set, the probe's views instead. There is no extinction between the camera and
the cloud, because with it the moon's light came out red where the raymarching's is blue. The
measurement is the light probe's of 2026-10-23, night with the Mun at 41 degrees: blue over red
0.52 with it, 1.57 without, the raymarching's 1.50. The direct light alone, without it, matches the raymarching's moonlight within
2 per cent in each colour.

