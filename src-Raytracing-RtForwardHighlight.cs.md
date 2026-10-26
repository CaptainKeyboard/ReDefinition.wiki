# src/Raytracing/RtForwardHighlight.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtForwardHighlight.cs)

### class `ReDefinition.Raytracing.RtForwardHighlight`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtForwardHighlight.cs#L15)

The sun's highlight a material's shader draws by itself, which the forward light
takes out of the frame's colour before it relights it, and puts back as it was
(Raytracing.hlsl, ForwardLight): without it the highlight was scaled with the light
the raytracing replaces, brighter in a dim ambient light than in a bright one. In
Unity's colour space the specular colour, and in w the shape: above 0 the exponent of
Unity's legacy Blinn-Phong (Lighting.cginc, UnityBlinnPhongLight; its gloss in the
main texture's alpha), otherwise minus the smoothness of Unity's standard shader
(UnityStandardBRDF.cginc, BRDF1\_Unity\_PBS). All 0 where the highlight is not known:
a texture's smoothness or gloss map, KSP's mapped and other shaders, which keep
theirs in the frame's colour as before.

### constant `ReDefinition.Raytracing.RtForwardHighlight.DielectricGamma`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtForwardHighlight.cs#L18)

unity\_ColorSpaceDielectricSpec (UnityCG.cginc), gamma and linear.

### constant `ReDefinition.Raytracing.RtForwardHighlight.DielectricLinear`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtForwardHighlight.cs#L19)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtForwardHighlight.Of(Material,bool)`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtForwardHighlight.cs#L22)

The material's highlight as the class comment describes it, in gamma or linear colour; zero where not known.

