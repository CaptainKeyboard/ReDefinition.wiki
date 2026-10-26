# src/Scaling/UiScaling.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/UiScaling.cs)

### class `ReDefinition.Scaling.UiScaling`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/UiScaling.cs#L9)

The scale for what KSP draws at a fixed number of pixels, whatever its UI
scale (docs/development/ui-scaling.md), and the mods that scale the same
things, whose scaling OtherScalers turns off.

### constant `ReDefinition.Scaling.UiScaling.FourkSpMap`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/UiScaling.cs#L14)

4kSP: the map's icons and captions (FourkSP.FourkSP), the R&D screen
(4kSP-RnD) and other mods' IMGUI windows (4kSP-ModWindows); DMagic's
Maneuver Node Evolved: the maneuver gizmo.

### constant `ReDefinition.Scaling.UiScaling.FourkSpRnD`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/UiScaling.cs#L15)

(with the comment of the run above)

### constant `ReDefinition.Scaling.UiScaling.FourkSpWindows`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/UiScaling.cs#L16)

(with the comment of the run above)

### constant `ReDefinition.Scaling.UiScaling.ManeuverNodeEvolved`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/UiScaling.cs#L17)

(with the comment of the run above)

### property `ReDefinition.Scaling.UiScaling.World`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/UiScaling.cs#L20)

KSP's UI scale.

### property `ReDefinition.Scaling.UiScaling.ModWindows`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/UiScaling.cs#L26)

Other mods' IMGUI windows at KSP's UI scale (OwnSettings.ScaleModWindows).

### method `ReDefinition.Scaling.UiScaling.Note(string)`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/UiScaling.cs#L36)

Once per scene and piece: what it scales, at which scale.

