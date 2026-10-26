# src/Probe/ViewProbe.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs)

## class `ReDefinition.Probe.ViewProbe`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L28)

-redefinitionProbeViews "pitch,distance,heading;...": the flight camera is put at each pose in turn.
Pitch is in degrees (positive looks down), distance in metres, heading in degrees from the one it
started with. Each pose gets a shot with the raytracing in each mode of -redefinitionProbeViewModes
"Off,Full" (the mode the settings hold where none is given), as &lt;shot&gt;-v&lt;i&gt;-&lt;mode&gt;.png. The probe shows
how a surface looks from near and far, steep and flat: the grass against the ground beside it.
With -redefinitionProbeSurfaces, in each mode with the raytracing on, the surfaces of each view are
written too (&lt;shot&gt;-v&lt;i&gt;-&lt;mode&gt;-&lt;name&gt;.bin), at half the resolution, which tools/surface\_sheet.py makes
into pictures and figures per region. With -redefinitionProbeViewOverlay, the surfaces' overlay
(RtCamera.SurfaceView) is written as &lt;shot&gt;-v&lt;i&gt;-&lt;mode&gt;-overlay.png.
With -redefinitionProbeViewTarget &lt;part of a name&gt;, the views are about the renderer so named instead of the vessel.

-redefinitionProbeNoGloss gives Parallax's materials no shine. Specular, Fresnel rim and
environment reflection are set to nothing, and so is the raytracing's shine for them, which it reads from
the same values (RtMaterialIntent). They are set again every two seconds, since Parallax makes its
scatter's materials as the scatter loads.

### constant `ReDefinition.Probe.ViewProbe.ViewsArgument`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L31)

The switch with the poses, the surfaces written per view, and the Parallax properties that hold its shine.

### field `ReDefinition.Probe.ViewProbe.SurfaceNames`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Probe.ViewProbe.SpecularIntensity`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Probe.ViewProbe.EnvironmentMapFactor`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Probe.ViewProbe.FresnelColor`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L35)

(with the comment of the run above)

### property `ReDefinition.Probe.ViewProbe.NoGloss`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L38)

Whether KSP was started to take Parallax's shine off.

### method `ReDefinition.Probe.ViewProbe.TakeGlossOff`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L44)

Parallax's shine off on every material of its shaders found now; how many.

### method `ReDefinition.Probe.ViewProbe.KeepGlossOff`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L73)

TakeGlossOff every two seconds for as long as the flight lasts, each change logged.

### method `ReDefinition.Probe.ViewProbe.Run(string,string,string)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L85)

The views: the camera about the vessel or the named renderer, and for each raytracing mode and each set of
proxy keys every pose shot, with its timings, surfaces and overlay where the switches ask for them.

### method `ReDefinition.Probe.ViewProbe.Timings(string)`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L234)

Six seconds of the raytracing passes' GPU times and the frame time at a pose, averaged, into the log.

### method `ReDefinition.Probe.ViewProbe.Number(string,float)`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L259)

A number in the invariant culture; false where the text is none.

