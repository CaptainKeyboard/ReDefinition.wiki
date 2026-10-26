# Raytracing

The managed side of ReDefinition's raytracing: it collects what the rays see, hands it to the
proxy, and sets up the light that comes back into Unity's lighting.

## Start here

| File | Read it for |
|---|---|
| [`src/Raytracing/Ksp/RtKsp.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs) | `RaytracingMode`, `RtKsp.Apply` and `RtKsp.Update`: the raytracing in KSP. |
| [`src/Raytracing/RtCamera.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs) | The raytracing of one camera: the packets, the passes, the frame. |
| [`src/Raytracing/RtScene.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs) | `IRtSource`, `RtItem`, and how meshes and materials reach the proxy. |
| [`src/Raytracing/Ksp/RtKspSources.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs) | What the rays see: vessels, terrain, the space centre, Parallax's scatter. |
| [`src/Raytracing/RtLighting.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtLighting.cs) | The two lighting shaders that take Unity's place while it runs. |
| [`src/Raytracing/RtMaterialIntent.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs) | How a material's shine is meant, for the surfaces the rays write back. |
| [`src/Raytracing/Ksp/RtReflectors.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtReflectors.cs) | The sun-lit planet and moons as the rays' lights. |

## What it does

- `RtKsp` owns the `RtCamera` on the scene camera and feeds it the sun, the sky, the floating
  origin's shifts and the upscaler's jitter.
- `RtCamera` fills its `RtScene` each frame from the sources and issues the proxy's render events
  through `RtNative` ([`src/Proxy/RtNative.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/RtNative.cs)).
- `RtScene` hands each mesh and material over once and the instances every frame.
- `RtMaterial`, `RtMaterialIntent`, `RtDeferredLook` and `RtForwardHighlight` work out what a ray
  that hits a surface takes: albedo, shine and the highlight the forward light keeps.
- `RtStockTerrain` and `RtTerrainColour` work out the ground's colour as KSP's and Parallax's
  terrain shaders give it.
- `Ksp/RtKspMods.cs` reaches into the installed mods (Deferred, Scatterer, PlanetShine, Kopernicus,
  Parallax), each only where it is there.
- `Ksp/RtReflectors.cs`, `RtReflectorLight`, `CloudLightBlend` and `Ksp/NightAdaptation.cs` make
  the moons' light; `Ksp/EveCloudMoonlight.cs` and `Ksp/EveCloudRelight.cs` put it on EVE's clouds.
- `Ksp/RtEveClouds.cs`, `Ksp/SeaFrameAnchor.cs`, `Ksp/SeaHighlights.cs`, `Ksp/MoonGlow.cs` and
  `Ksp/EditorHallShine.cs` cover clouds, sea and moons in the sky, and the editors' halls.

The area is a stop on
[Raytracing from scene to screen](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-raytracing.md) and on
[A frame in the mod](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-frame.md).

## What it uses and what uses it

It uses Api, Core, Modules, Probe, Proxy, Scenery and Upscaler.
The add-on in the root, Diagnostics, Modules, Probe, Scenery, Settings and Upscaler name it.

## Rules of the area

- `RtKsp` needs no other mod. A mod that is not installed leaves its part out
  ([`src/Raytracing/Ksp/RtKspMods.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs)).
- `RtLighting` keeps what it replaced and sets it again when raytracing goes
  (`RtLighting.Keep`, `RtLighting.Restore`, called from [`src/Raytracing/RtCamera.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs)).
- A camera that raytracing failed on is not tried again until the setting changes, because each
  try leaves a packet ring behind (`RtKsp.Apply` clears `failedOn`).
- When the proxy's device changes, `RtScene` hands everything over again.
- The flags, signals and packet layouts are the contract in
  [`src/DxgiProxy/Raytracing/Shaders/RtContract.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h). [`tests/ReDefinition.Tests/RtContractTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtContractTests.cs)
  holds [`src/Proxy/RtNative.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/RtNative.cs) to it.
- [`src/Raytracing/CloudLightBlend.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/CloudLightBlend.cs) and [`src/Raytracing/RtReflectorLight.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtReflectorLight.cs) stay free of Unity
  and KSP, so the tests can run them.
- A surface's shine goes through `RtMaterialIntent` and `RtNative`'s `Surface` constants, so that
  the managed and the native side agree on the intent.

983 elements in 23 files, 100.0 % documented.

**Uses:** [Api](src-Api), [Core](src-Core), [Modules](src-Modules), [Proxy](src-Proxy), [Upscaler](src-Upscaler)

**Used by:** [add-on](src), [Diagnostics](src-Diagnostics), [Modules](src-Modules), [Probe](src-Probe), [Settings](src-Settings), [Upscaler](src-Upscaler)

| File | What it is |
|---|---|
| [CloudLightBlend.cs](src-Raytracing-CloudLightBlend.cs) | The one light EVE's raymarched clouds take (Scatterer's \_Sun\_WorldSunDir and \_sunColor), made from the sun and a moon as the sun sets and rises (EveCloudMoonlight). |
| [EditorHallShine.cs](src-Raytracing-Ksp-EditorHallShine.cs) | The VAB's and SPH's halls as their materials mean their shine (RtMaterialIntent) while the raytracing runs. |
| [EveCloudMoonlight.cs](src-Raytracing-Ksp-EveCloudMoonlight.cs) | A moon's light on EVE's clouds, while the raytracing lights the ground with it (RtReflectors). |
| [EveCloudRelight.cs](src-Raytracing-Ksp-EveCloudRelight.cs) | The moon's light on EVE's raymarched clouds per pixel, as a second sun with the moon's values, while the sun sets and the clouds still in its light keep it. |
| [MoonGlow.cs](src-Raytracing-Ksp-MoonGlow.cs) | The moons of the planet the camera is at made to stand out in the sky: each disc a little brighter, with a soft glow round it, the more the darker the sky. |
| [NightAdaptation.cs](src-Raytracing-Ksp-NightAdaptation.cs) | How dark the sky is where the camera is, 0 by day to 1 once the sun is some degrees under the horizon. |
| [RtEveClouds.cs](src-Raytracing-Ksp-RtEveClouds.cs) | EVE's cloud layer over the main body, for the rays (RtCommon.hlsli: CloudTransmittance, CloudOverSky). |
| [RtKsp.cs](src-Raytracing-Ksp-RtKsp.cs) | The raytracing in KSP: the scene camera's RtCamera while the setting is on, fed from KSP's scene -- vessels, terrain, the space centre -- with the sun, the sky, the floating origin's shifts and the upscaler's jitter. |
| [RtKspMods.cs](src-Raytracing-Ksp-RtKspMods.cs) | The installed mods raytracing reaches into, each only where it is there (docs/development/flow-raytracing.md, "Installed mods"). |
| [RtKspSources.cs](src-Raytracing-Ksp-RtKspSources.cs) | Opaque, drawn, on a layer the scene camera draws, and not hung on a camera. |
| [RtReflectors.cs](src-Raytracing-Ksp-RtReflectors.cs) | The bodies the sun lights, as the raytracing's lights (docs/development/flow-raytracing.md, "Light sources"). |
| [SeaFrameAnchor.cs](src-Raytracing-Ksp-SeaFrameAnchor.cs) | The sea's frame for the waves (RtCamera.Sea; RtCommon.hlsli, MakeSeaFrame): a point on the main body's sea level, by latitude and longitude, so that it turns with the body, and its east and north, world space. |
| [SeaHighlights.cs](src-Raytracing-Ksp-SeaHighlights.cs) | The sun's own glint on the sea, where the raytraced reflections do not carry it. |
| [RtCamera.cs](src-Raytracing-RtCamera.cs) | The raytracing of one camera (docs/development/flow-raytracing.md, "How the frame goes"). |
| [RtDeferredLook.cs](src-Raytracing-RtDeferredLook.cs) | What of a surface's colour stays diffuse where Deferred shades it, for the forward light without Deferred (Raytracing.hlsl, ForwardLight): the same light and colour over the frame as with Deferred. |
| [RtForwardHighlight.cs](src-Raytracing-RtForwardHighlight.cs) | The sun's highlight a material's shader draws by itself. |
| [RtLighting.cs](src-Raytracing-RtLighting.cs) | ReDefinition's two lighting shaders in Unity's place while raytracing is on (docs/development/flow-raytracing.md, "Where the raytraced light enters Unity's lighting"): the screen-space shadows, and, where Deferred has set its own, the deferred reflections. |
| [RtMaterial.cs](src-Raytracing-RtMaterial.cs) | What a ray that hits a surface takes of its material: albedo, specular colour, smoothness and emission, from the material's properties. |
| [RtMaterialIntent.cs](src-Raytracing-RtMaterialIntent.cs) | How a material's shine is meant, by its shader's family and its own values, for the surfaces the raytracing writes back into Unity's G-buffer (RtCommon.hlsli, SurfaceIntent). |
| [RtReflectorLight.cs](src-Raytracing-RtReflectorLight.cs) | How much of the sun's light a body the sun lights sends to the scene, and how bright the raytracing makes it (docs/development/flow-raytracing.md, "Light sources"). |
| [RtScene.cs](src-Raytracing-RtScene.cs) | The meshes, materials and instances handed to the proxy. |
| [RtStockTerrain.cs](src-Raytracing-RtStockTerrain.cs) | The ground's colour as KSP's own terrain shaders give it (Terrain/PQS/\*), for the rays, worked out per vertex and handed over as the vertex colours, with the material's albedo black and its vertex factor 1 (RtScene). |
| [RtTerrainColour.cs](src-Raytracing-RtTerrainColour.cs) | The ground's colour as Parallax's terrain shaders give it, for the rays. |
