# src/Probe/ViewProbe.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs)

### class `ReDefinition.Probe.ViewProbe`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L25)

-redefinitionProbeViews "pitch,distance,heading;...": the flight camera put at each pose in turn -- pitch in
degrees (positive looks down), distance in metres, heading in degrees from the one it started with --
and a shot of each with the raytracing in each mode of -redefinitionProbeViewModes "Off,Full" (the
mode the settings hold where none is given), as &lt;shot&gt;-v&lt;i&gt;-&lt;mode&gt;.png. For how a surface looks from
near and far, steep and flat: the grass against the ground beside it. With -redefinitionProbeSurfaces,
in each mode with the raytracing on, the surfaces of each view too (&lt;shot&gt;-v&lt;i&gt;-&lt;mode&gt;-&lt;name&gt;.bin), at
half the resolution, which tools/surface\_sheet.py makes into pictures and figures per region; with
-redefinitionProbeViewOverlay, the surfaces' overlay (RtCamera.SurfaceView) as &lt;shot&gt;-v&lt;i&gt;-&lt;mode&gt;-overlay.png.
With -redefinitionProbeViewTarget &lt;part of a name&gt;, about the renderer so named instead of the vessel.

-redefinitionProbeNoGloss: Parallax's materials without their shine -- specular, Fresnel rim and
environment reflection set to nothing, and so the raytracing's shine for them too, which it reads from
the same values (RtMaterialIntent) -- set again every two seconds, since Parallax makes its scatter's
materials as the scatter loads.

### constant `ReDefinition.Probe.ViewProbe.ViewsArgument`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L28)

The switch with the poses, the surfaces written per view, and the Parallax properties that hold its shine.

### field `ReDefinition.Probe.ViewProbe.SurfaceNames`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Probe.ViewProbe.SpecularIntensity`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Probe.ViewProbe.EnvironmentMapFactor`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Probe.ViewProbe.FresnelColor`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L32)

(with the comment of the run above)

### property `ReDefinition.Probe.ViewProbe.NoGloss`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L35)

Whether KSP was started to take Parallax's shine off.

### method `ReDefinition.Probe.ViewProbe.TakeGlossOff`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L41)

Parallax's shine off on every material of its shaders found now; how many.

### method `ReDefinition.Probe.ViewProbe.KeepGlossOff`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L70)

TakeGlossOff every two seconds for as long as the flight lasts, each change logged.

### method `ReDefinition.Probe.ViewProbe.Run(string,string,string)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L82)

The views: the camera about the vessel or the named renderer, and for each raytracing mode and each set of
proxy keys every pose shot, with its timings, surfaces and overlay where the switches ask for them.

### method `ReDefinition.Probe.ViewProbe.Timings(string)`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L231)

Six seconds of the raytracing passes' GPU times and the frame time at a pose, averaged, into the log.

### method `ReDefinition.Probe.ViewProbe.Number(string,float)`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L256)

A number in the invariant culture; false where the text is none.

