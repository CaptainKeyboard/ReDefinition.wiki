# src/Scaling/MapNodeScale.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/MapNodeScale.cs)

### class `ReDefinition.Scaling.MapNodeScaleFlight`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/MapNodeScale.cs#L16)

The map's icons and their captions at the UI scale. KSP keeps them at a fixed
number of pixels: it puts every MapNode into one container under the main
canvas and scales that container by 1 / uiScale (MapViewCanvasUtil.
ResetNodeCanvasContainerScale), and sizes each icon in pixels
(MapNode.Create's pixelSize, 14 to 32); decompiled. The positions are in
pixels too, so the container stays as KSP has it; each node is scaled about
its own centre instead (MapNode's own transform, which KSP only moves), and
its icon, caption, hover label and click area grow with it. 4kSP's own sizing
of them is turned off (OtherScalers).

### class `ReDefinition.Scaling.MapNodeScaleTrackingStation`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/MapNodeScale.cs#L22)

The same in the tracking station.

### class `ReDefinition.Scaling.MapNodeScale`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/MapNodeScale.cs#L28)

The scaling itself; KSPAddon starts a class in one scene, hence one subclass per scene.

### field `ReDefinition.Scaling.MapNodeScale.noted`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/MapNodeScale.cs#L31)

Whether the log has noted the scaling.

### method `ReDefinition.Scaling.MapNodeScale.LateUpdate`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/MapNodeScale.cs#L34)

Every frame: each node's scale set to the UI scale where it differs; noted once, when the first nodes exist.

