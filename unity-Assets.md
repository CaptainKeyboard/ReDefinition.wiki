# unity/Assets

577 elements in 24 files, 100.0 % documented.

| File | What it is |
|---|---|
| [BundleBuilder.cs](unity-Assets-ReDefinition-Editor-BundleBuilder.cs) | Builds the compute shaders into an AssetBundle and puts it next to the plugin. |
| [IncludeCheck.cs](unity-Assets-ReDefinition-Editor-IncludeCheck.cs) | Compiles Include/ReDefinitionIncludeCheck.shader, which calls every function of ReDefinition.cginc, for the player KSP runs, in a bundle of its own that is thrown away. |
| [MotionVectorCheck.cs](unity-Assets-ReDefinition-Editor-MotionVectorCheck.cs) | Checks the motion vectors ReDefinition computes against Unity's own, in a Windows player. |
| [ReDefinition.cginc](unity-Assets-ReDefinition-Include-ReDefinition.cginc) | x upscaler active, y frame generation active, z history reset this frame, w interface version -- 0 without ReDefinition. |
| [ReDefinitionIncludeCheck.shader](unity-Assets-ReDefinition-Include-ReDefinitionIncludeCheck.shader) | Compiles every function of ReDefinition.cginc (Editor/IncludeCheck.cs). |
| [MotionVectorProbe.cs](unity-Assets-ReDefinition-MotionVectorCheck-MotionVectorProbe.cs) | The player half of MotionVectorCheck (Editor/MotionVectorCheck.cs): a deferred camera that renders into a render texture, as every camera ReDefinition redirects does, and a sphere. |
| [MotionVectorProbeFar.cs](unity-Assets-ReDefinition-MotionVectorCheck-MotionVectorProbeFar.cs) | Ground far away, seen from far away (SceneMotion in the plugin). |
| [MotionVectorProbeRepair.cs](unity-Assets-ReDefinition-MotionVectorCheck-MotionVectorProbeRepair.cs) | Unity's motion vectors repaired where Unity has not written them (UnityMotionRepair in the plugin): the same two buffers on the check camera, the buffer cleared at the end of every frame and pass 3 at BeforeImageEffectsOpaque. |
| [MotionVectorProbeShadow.cs](unity-Assets-ReDefinition-MotionVectorCheck-MotionVectorProbeShadow.cs) | Hidden/ReDefinition/VesselShadow as VesselShadowLayer in the plugin draws it, over a red block casting its shadow onto a white ground under a directional light with shadows. |
| [ReDefinitionCloudMoonlight.shader](unity-Assets-ReDefinition-Shaders-ReDefinitionCloudMoonlight.shader) | A moon's light on EVE's raymarched clouds, per pixel (src/Raytracing/Ksp/EveCloudRelight.cs). |
| [ReDefinitionCloudMotion.shader](unity-Assets-ReDefinition-Shaders-ReDefinitionCloudMotion.shader) | EVE's raymarched clouds and the distant planets in the motion vectors the upscalers and frame generation read (CloudMotionVectors and ScaledSpaceMotion in the plugin). |
| [ReDefinitionDeferredReflections.shader](unity-Assets-ReDefinition-Shaders-ReDefinitionDeferredReflections.shader) | Modified version of Unity built-in shader source. |
| [ReDefinitionKscGrass.compute](unity-Assets-ReDefinition-Shaders-ReDefinitionKscGrass.compute) | Parallax's output this frame (TransformData) |
| [ReDefinitionKscGround.shader](unity-Assets-ReDefinition-Shaders-ReDefinitionKscGround.shader) | The space centre's ground drawn with its lawn as Parallax's terrain beside it (src/Scenery/KscGround.cs). |
| [ReDefinitionMasks.shader](unity-Assets-ReDefinition-Shaders-ReDefinitionMasks.shader) | The masks ReDefinition hands FSR next to colour, depth and motion vectors (UpscalerMasks in the plugin). |
| [ReDefinitionMoonGlow.shader](unity-Assets-ReDefinition-Shaders-ReDefinitionMoonGlow.shader) | A moon's disc made to stand out in the sky (src/Raytracing/Ksp/MoonGlow.cs). |
| [ReDefinitionMotionAudit.shader](unity-Assets-ReDefinition-Shaders-ReDefinitionMotionAudit.shader) | The active vessel's motion vectors checked and written pixel by pixel (VesselMotionVectors in the plugin). |
| [ReDefinitionRtCapture.shader](unity-Assets-ReDefinition-Shaders-ReDefinitionRtCapture.shader) | The raytracing's inputs, copied in the scene camera's OnRenderImage (src/Raytracing/RtCamera.cs). |
| [ReDefinitionRtClouds.shader](unity-Assets-ReDefinition-Shaders-ReDefinitionRtClouds.shader) | The main body's cloud layer for the raytracing (src/Raytracing/Ksp/RtEveClouds.cs). |
| [ReDefinitionRtForwardLight.shader](unity-Assets-ReDefinition-Shaders-ReDefinitionRtForwardLight.shader) | The raytraced light added to the frame (src/Raytracing/RtCamera.cs, docs/development/flow-raytracing.md, "Where the raytraced light enters Unity's lighting"). |
| [ReDefinitionRtReproject.cginc](unity-Assets-ReDefinition-Shaders-ReDefinitionRtReproject.cginc) | 1 around the raytraced camera's rendering (RtCamera's flag buffers), 0 for every other camera. |
| [ReDefinitionRtScatter.compute](unity-Assets-ReDefinition-Shaders-ReDefinitionRtScatter.compute) | the mesh's to the world; row 3 may hold a colour |
| [ReDefinitionScreenSpaceShadows.shader](unity-Assets-ReDefinition-Shaders-ReDefinitionScreenSpaceShadows.shader) | Collects cascaded shadows into screen space buffer |
| [ReDefinitionVesselShadow.shader](unity-Assets-ReDefinition-Shaders-ReDefinitionVesselShadow.shader) | The active vessel's shadow for frame generation (VesselShadowLayer in the plugin). |
