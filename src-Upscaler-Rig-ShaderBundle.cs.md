# src/Upscaler/Rig/ShaderBundle.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs)

## class `ReDefinition.Upscaler.ShaderBundle`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L16)

Loads the precompiled compute shaders from the AssetBundle.

A Unity player cannot compile shaders at run time: they come from the
editor of exactly the version the game was built with, 2019.4.18f1. The
bundle is built in unity/ with the menu item "ReDefinition / Build
AssetBundle".

### constant `ReDefinition.Upscaler.ShaderBundle.BundleName`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L19)

The bundle's file name in GameData/ReDefinition/Shaders.

### constant `ReDefinition.Upscaler.ShaderBundle.PrepareInputs`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L24)

Order does not matter, but the names have to match the file names in
unity/Assets/ReDefinition/Shaders -- Unity names the asset after the
file.

### constant `ReDefinition.Upscaler.ShaderBundle.LumaPyramid`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L25)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ShaderBundle.ShadingChangePyramid`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L26)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ShaderBundle.ShadingChange`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L27)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ShaderBundle.PrepareReactivity`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L28)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ShaderBundle.LumaInstability`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L29)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ShaderBundle.Accumulate`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L30)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ShaderBundle.AccumulateSharpen`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L31)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ShaderBundle.Rcas`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L32)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ShaderBundle.AutoGenReactive`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ShaderBundle.TcrAutoGen`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L34)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ShaderBundle.DebugView`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ShaderBundle.bundle`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L38)

The loaded bundle, and the upscaler's compute shaders in it by object name (filled by the first Load).

### field `ReDefinition.Upscaler.ShaderBundle.byName`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L39)

(with the comment of the run above)

### property `ReDefinition.Upscaler.ShaderBundle.LastError`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L42)

Why the last Load returned null, for the caller to show; null after a Load that succeeded.

### property `ReDefinition.Upscaler.ShaderBundle.BundlePath`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L45)

The bundle's full path under KSP's GameData.

### method `ReDefinition.Upscaler.ShaderBundle.Load(bool,bool)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L61)

Returns null and sets LastError when something is missing. The caller
should be able to display that instead of just throwing.
Two sets in the bundle: one with HDR\_COLOR\_INPUT, one without. The camera
decides which -- KSP renders without HDR in the editor and with it in
flight; a forced floating point buffer changes the clamping during
blending and turns the water at the horizon transparent.

### constant `ReDefinition.Upscaler.ShaderBundle.MaskShaderName`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L140)

The shaders command buffers draw with, from the same bundle: the masks'
(UpscalerMasks) and the one for EVE's clouds in the motion vectors
(CloudMotionVectors).

### constant `ReDefinition.Upscaler.ShaderBundle.CloudMotionShaderName`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L141)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ShaderBundle.MotionAuditShaderName`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L143)

The vessel's motion vectors written and checked per pixel (VesselMotionVectors).

### constant `ReDefinition.Upscaler.ShaderBundle.VesselShadowShaderName`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L145)

The vessel's shadow kept out of frame generation's motion (VesselShadowLayer).

### field `ReDefinition.Upscaler.ShaderBundle.namedShaders`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L146)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ShaderBundle.namedShaderErrors`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L147)

(with the comment of the run above)

### method `ReDefinition.Upscaler.ShaderBundle.LoadShader(string,string)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L151)

Null and the reason where it is not there. Searched once per loaded
bundle: a bundle without it stays without it.

### field `ReDefinition.Upscaler.ShaderBundle.passCounts`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L187)

How many passes each loaded shader has, once a material of it was made.

### method `ReDefinition.Upscaler.ShaderBundle.MakeMaterial(string,string,int,string,bool)`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L192)

A material of the bundle's shader `shaderName`, named `materialName`; null
and the reason where the shader is not there or has fewer than `passes`
passes -- `outdated` then: the bundle is older than this build.

### method `ReDefinition.Upscaler.ShaderBundle.LoadCompute(string,string)`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L213)

A compute shader of ReDefinition's own by its file name, or null and the
reason; searched once per loaded bundle, like LoadShader.

### field `ReDefinition.Upscaler.ShaderBundle.namedComputes`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L240)

LoadCompute's answers by name, null where the bundle lacks the shader.

### method `ReDefinition.Upscaler.ShaderBundle.Unload`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L243)

Forgets every shader looked up and unloads the bundle with all its assets.

### method `ReDefinition.Upscaler.ShaderBundle.Get(string,List<string>)`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L256)

The upscaler's compute shader `name`, or null with the name added to `missing` (where that is given).

### method `ReDefinition.Upscaler.ShaderBundle.Keys`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs#L268)

The names of the upscaler's compute shaders in the bundle, sorted, for the log.

