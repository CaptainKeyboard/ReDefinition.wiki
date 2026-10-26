# tools/sea_reflection_check.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/sea_reflection_check.py)

## module `tools/sea_reflection_check.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/sea_reflection_check.py#L1)

The sun's and the moons' reflections on the sea, as the light probe captured them,
against a physical model.

The sea's slopes are as Cox and Munk measured them, Gaussian (Beckmann's distribution).
Their mean square slope m^2 is the raytracing's (Scatterer's variance per pixel,
m = 2 alpha, or STOCK\_M2 for KSP's own sea). The specular microfacet BRDF is
D G / (4 N.L N.V) with Smith's shadowing (Walter et al. 2007). A disc of solid angle
Omega and radiance L is a source of irradiance L Omega, which holds where the slopes
spread it far wider than the disc. No Fresnel term: the traced picture holds the light
before it (Raytracing.hlsl, SpecularLight).

For each shot (&lt;name&gt;.json, &lt;name&gt;-traced.pfm, &lt;name&gt;-alpha.pfm from
LightProbe.LogOceanTextures) it compares the traced light averaged over bins against
the model's. The bins are in the body's frame: degrees below the horizontal and azimuth
from the body's. The model's light is the average of the glints a pixel resolves or the
glow it does not.

Ratio: traced / model over the path's core (model above half its peak). Peak: depression
of the brightest bin, traced and model. Extent: the path's depressions above half the
peak, along the body's azimuth. Half: the path's half width at half the peak, degrees
across, at the peak's row. Sparkle: standard deviation / mean of the traced pixels in the
core, glints near by, an even glow far off.

With --log, the sun's colour the raytracing traced with is taken from the probe's line
for the shot ("traced RGBA(...)"), for shots whose data predate it in the JSON.

Usage:

  python tools/sea\_reflection\_check.py &lt;ReDefinitionCaptures/...-probe folder&gt; [--log KSP.log] [name ...]
  python tools/sea\_reflection\_check.py --noise
  python tools/sea\_reflection\_check.py --waves &lt;ReDefinitionCaptures/...-probe folder&gt;

### function `read_pfm`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/sea_reflection_check.py#L57)

A PFM image (colour or grey) as a float array of height x width x channels, row 0 at the bottom.

### function `input_colour`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/sea_reflection_check.py#L68)

A colour as the raytracing takes it: converted from gamma to linear by Unity's polynomial where the shot says
    its inputs are gamma, else as it is; negative channels clamped.

### function `g1`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/sea_reflection_check.py#L75)

Smith's shadowing for Beckmann's distribution of roughness m, in Walter et al.'s rational approximation.

### function `specular`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/sea_reflection_check.py#L82)

D G / (4 N.V) for unit vectors (..., 3) and roughness m: the light reflected per
    unit of irradiance from l.

### function `luminance`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/sea_reflection_check.py#L96)

Rec. 709 luminance of linear RGB.

### function `traced_sun_colours`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/sea_reflection_check.py#L101)

Per shot name, the colour the raytracing traced with, from the probe's 'Probe: light' lines in the log.

### function `screenshot`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/sea_reflection_check.py#L112)

The shot's screenshot as linear light, rows from the bottom up as the PFMs, or None.

### function `analyse`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/sea_reflection_check.py#L122)

The shot against the model; `picture` in place of the traced light, as the
    screenshot to measure the path as the player sees it.

### function `ripple_gradient_rms`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/sea_reflection_check.py#L304)

The root mean square of the gradient of RtCommon.hlsli's RippleNoise per unit of
    its coordinate, total and along each axis, sampled: what SeaRipples divides by.

### function `world_points`

[line 326](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/sea_reflection_check.py#L326)

A shot's pixels as points relative to the main body's centre, world space, from its
    depth (Scatterer's ocean's where the probe wrote it; Direct3D's reversed z), and its
    camera; with the shot's data.

### function `waves_in_place`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/sea_reflection_check.py#L348)

The light probe's check that the waves stay on the water (LightProbe.WavesInPlace).
    Each water pixel of the first shot is found in the second, taken after the camera moved,
    by its place on the body. The check gives the angle between the two shots' wave normals
    there. Waves fixed to the water give the same normal at the same place.

### function `main`

[line 387](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/sea_reflection_check.py#L387)

Compare the waves (--waves), measure the ripple noise (--noise), or print the table of every shot.

