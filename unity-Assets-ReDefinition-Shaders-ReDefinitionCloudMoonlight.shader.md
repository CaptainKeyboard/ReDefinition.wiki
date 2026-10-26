# unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader)

### shader `Hidden/ReDefinition/CloudMoonlight`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L28)

A moon's light on EVE's raymarched clouds, per pixel (src/Raytracing/Ksp/EveCloudRelight.cs):
EVE's reconstructed cloud buffer for the frame -- the clouds in the sun's light, as Scatterer's
raymarching shader lights them -- copied with the moon's light added at each pixel's cloud, a
second sun with the moon's values. The copy then stands in for EVE's buffer for everything
that reads it this frame (colorBuffer, scattererReconstructedCloud); EVE's own buffer, its
history, stays as EVE wrote it. Built into redefinition.shaders by BundleBuilder.

Read off Scatterer-EVE/RaymarchCloud (Scatterer 0.908, scatterershaders-directx,
disassembled), which lights the clouds once per pixel at the weighted mean point of the
cloud along the ray: the light the sun gives there in through the atmosphere (Bruneton's
analytic optical depth times Scatterer's transmittance table), the planet's shadow with its
soft edge (the sun as a disc 20 planet radii out), and EVE's two phase functions, direct and
multiple (directPhaseFunctionProperties, multiplePhaseFunctionProperties: two
Henyey-Greenstein lobes each); and the sky's light the sun gives the cloud, from
Scatterer's irradiance table at the cloud's height and the sun's height over its horizon,
times EVE's skylight multiplier and tint and Scatterer's exposure. The same here with the
moon's direction. The two get a gain each, from the light probe's calibration against the
raymarching's own moonlight, which holds what is not repeated here. No extinction between
the camera and the cloud: with it the moon's light came out red where the raymarching's is
blue (light probe, 2026-10-23, night with the Mun at 41 degrees: blue over red 0.52 with it,
1.57 without, the raymarching's 1.50), and the direct light alone, without it, matches the
raymarching's moonlight within 2 per cent in each colour. The light's way through the cloud
itself, which the raymarching takes from EVE's light volume along the sun, comes from the
layer's coverage map along the moon's (RtEveClouds' packed map, as the rays' cloud
shadows read it). Where EVE's reconstruction writes them (Scatterer-EVE/
ReconstructRaymarchedClouds, its third target): the distance from the camera to that point
in hundreds of metres, below 0 where there is no cloud.

### pass `Pass 0`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L39)

The one pass: EVE's cloud buffer copied with the moon's light added, blitted by EveCloudRelight.

### variable `_MainTex`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L49)

rgb: the clouds' light, premultiplied, before Scatterer's tone mapping; a: the
transmittance.

### variable `_ReDefinitionCloudDistance`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L50)

(with the comment of the run above)

### variable `_ReDefinitionCloudInvProjection`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L53)

The camera's projection inverted (OpenGL's, as unity\_CameraInvProjection) and
its camera-to-world matrix, as EVE reconstructs each pixel's ray with them.

### variable `_ReDefinitionCloudCameraToWorld`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L54)

(with the comment of the run above)

### variable `_ReDefinitionCloudCamera`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L56)

xyz: the camera relative to the planet's centre; w: the planet's radius (Rg).

### variable `_ReDefinitionCloudMoon`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L58)

xyz: towards the moon from the planet's centre; w: Rt, the atmosphere's top.

### variable `_ReDefinitionCloudMoonColour`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L60)

rgb: the moon's light on the clouds, times their colour and the gain; 0 for none.

### variable `_ReDefinitionCloudSkyColour`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L63)

rgb: the same for the sky's light the moon gives, times EVE's skylight multiplier,
Scatterer's exposure and its own gain; a: EVE's skylight tint multiplier.

### variable `_ReDefinitionCloudIrradianceRect`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L66)

Scatterer's irradiance table's place in the atlas, and its size (SKY\_W, \_H) in zw
of \_ReDefinitionCloudSkySize.

### variable `_ReDefinitionCloudSkySize`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L67)

(with the comment of the run above)

### variable `_ReDefinitionCloudHeights`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L69)

x: HR, y: HM, the scale heights; z, w: the cloud layers' inner and outer radius.

### variable `_ReDefinitionCloudBetaR`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L70)

(with the comment of the run above)

### variable `_ReDefinitionCloudBetaMEx`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L71)

(with the comment of the run above)

### variable `_ReDefinitionCloudDirectPhase`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L72)

(with the comment of the run above)

### variable `_ReDefinitionCloudMultiplePhase`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L73)

(with the comment of the run above)

### variable `_ReDefinitionCloudAtlas`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L76)

Scatterer's atmosphere atlas, its transmittance table's place in it, the
table's size (TRANSMITTANCE\_W, \_H) in zw and the atlas's in xy.

### variable `_ReDefinitionCloudTransmittanceRect`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L77)

(with the comment of the run above)

### variable `_ReDefinitionCloudAtlasSizes`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L78)

(with the comment of the run above)

### variable `_ReDefinitionCloudMap`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L82)

The layer's packed coverage map (RtEveClouds): r coverage, g the density curve;
from the planet's centre to the map in the rows; x the coverage fade, y the
density fade, z the other fades together, w how strongly the cloud shadows itself.

### variable `_ReDefinitionCloudMapRow0`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L83)

(with the comment of the run above)

### variable `_ReDefinitionCloudMapRow1`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L84)

(with the comment of the run above)

### variable `_ReDefinitionCloudMapRow2`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L85)

(with the comment of the run above)

### variable `_ReDefinitionCloudMapFades`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L86)

(with the comment of the run above)

### variable `_ReDefinitionCloudDebug`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L90)

0: the clouds lit; 1: where each pixel's point lies -- green inside the layer's
shell, red outside it, blue without a distance; 2: the moon's direct light alone;
3: the sky's light it gives alone; 4 to 7 the parts of the light (frag).

### variable `kPi`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L92)

(with the comment of the run above)

### function `OpticalDepth(float H ,float r ,float mu ,float d ,float Rg)`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L96)

Bruneton's analytic optical depth over `d` from radius r at cosine mu, scale
height H, as Scatterer's cloud shader evaluates it.

### function `Table(float r ,float mu)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L110)

Scatterer's transmittance table at radius r and cosine mu (the ozone's, where it
has one), which its shader multiplies into the analytic transmittance.

### function `Transmittance(float r ,float mu)`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L122)

The light's way to the atmosphere's top from radius r at cosine mu: 0 where the
ground stands in it, 1 above the atmosphere.

### function `SkyLight(float r ,float mu)`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L152)

The sky's light a light gives a cloud at radius r, its cosine over the cloud's
horizon mu, as Scatterer's cloud shader takes it from the irradiance table: times
200, its colour drawn towards grey by EVE's tint multiplier.

### function `Lit(float3 position ,float3 towards)`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L166)

Scatterer's planet shadow at a point: 1 lit, 0 in the shadow, with the light as a
disc 20 planet radii out from the centre.

### function `Lobe(float g ,float cosine)`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L182)

EVE's Henyey-Greenstein lobe as its shader writes it.

### function `Phase(float4 lobes ,float cosine)`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L188)

One of EVE's phase functions: its two lobes (g in x and z) weighted by y and w.

### function `Density(float3 position)`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L195)

The layer's density at a point relative to the planet's centre, as the rays'
cloud shadows read it (RtCommon.hlsli, CloudTransmittanceAt).

### function `SelfShadow(float3 position ,float3 towards)`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L211)

How much of the moon's light reaches the point through the layer above it: six
samples towards the moon to the layer's top, each a slice of a column whose whole
lets 1 / (1 + 7 d + 26 d^2) through, as the rays' cloud shadow takes it.

### function `frag(v2f_img i)`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMoonlight.shader#L229)

The pixel's clouds as EVE wrote them plus the moon's direct and sky light at the cloud's point; with
\_ReDefinitionCloudDebug set, the probe's views instead.

