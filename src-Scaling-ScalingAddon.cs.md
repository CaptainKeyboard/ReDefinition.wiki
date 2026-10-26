# src/Scaling/ScalingAddon.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs)

## class `ReDefinition.Scaling.ScalingAddon`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L13)

Installs what scales at KSP's methods (ScalingHooks, RnDNodeHooks) and other
mods' windows (ModWindowScale), and turns off other mods' scaling of the same things
(OtherScalers), once, as the game starts.

### method `ReDefinition.Scaling.ScalingAddon.Awake`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L17)

Kept over scene changes; installs each part on its own.

### method `ReDefinition.Scaling.ScalingAddon.Install(string,string,Action)`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L27)

Runs one installer; a failure is logged as a warning of the kind `key`, and the others still install.

## class `ReDefinition.Scaling.FlightScaling`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L41)

In flight: the vessel labels, CommNet's lines and the maneuver gizmo.

### field `ReDefinition.Scaling.FlightScaling.commNet`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L45)

The lines and gizmos scaled, and whether the log has noted the scaling.

### field `ReDefinition.Scaling.FlightScaling.gizmos`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Scaling.FlightScaling.noted`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L47)

(with the comment of the run above)

### method `ReDefinition.Scaling.FlightScaling.LateUpdate`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L50)

Every frame: the labels, lines and gizmo at the UI scale; the log notes it once.

### method `ReDefinition.Scaling.FlightScaling.VesselLabelsAt(float)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L67)

KSP keeps each label at the size of a pixel. It parents the label keeping its
world scale, and puts it back so as the UI scale changes
(BaseLabel.ResetParent: SetParent(null), localScale one, SetParent back).
It places the label by anchoredPosition in the canvas's units (VesselLabels,
WorldToMainCanvas); decompiled.
Here the label's own scale, about its anchor, is set to the world scale wanted over its parent's.

## class `ReDefinition.Scaling.TrackingStationScaling`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L85)

In the tracking station: CommNet's lines.

### field `ReDefinition.Scaling.TrackingStationScaling.commNet`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L89)

CommNet's lines, scaled in this scene.

### method `ReDefinition.Scaling.TrackingStationScaling.LateUpdate`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L92)

Every frame: CommNet's lines at the UI scale.

## class `ReDefinition.Scaling.CommNetLines`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L101)

CommNet's lines: KSP sets them every frame from its public widths, 4 px in
the map and 1 px in flight (CommNetUI.lineWidth2D, lineWidth3D;
decompiled). Those widths are set from KSP's own times the scale.

### field `ReDefinition.Scaling.CommNetLines.ui`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L104)

The CommNetUI the widths were read from, and its own widths before scaling.

### field `ReDefinition.Scaling.CommNetLines.width2D`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L105)

(with the comment of the run above)

### field `ReDefinition.Scaling.CommNetLines.width3D`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L106)

(with the comment of the run above)

### method `ReDefinition.Scaling.CommNetLines.At(float)`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L109)

Every frame: KSP's widths times the scale, read again from each new CommNetUI.

## class `ReDefinition.Scaling.ManeuverGizmos`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L131)

The maneuver node's gizmo. KSP draws it at a fixed number of screen pixels
(ManeuverGizmoBase: screenSize, from the gizmo's prefab, over Screen.height in
LateUpdate; decompiled). Each gizmo's own screenSize, as it appears, is
multiplied by the scale; one KSP shrinks to minimise it (screenSize 0) is left
to shrink, and one opened again is a new one. Its handles and their drag
distances follow its size. DMagic's Maneuver Node Evolved's writes to the same
field are removed (OtherScalers), so that the size seen first is KSP's.

### field `ReDefinition.Scaling.ManeuverGizmos.sizes`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L134)

Each gizmo's own size as it first appeared open, shared with OtherScalers.

### field `ReDefinition.Scaling.ManeuverGizmos.gone`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L135)

(with the comment of the run above)

### field `ReDefinition.Scaling.ManeuverGizmos.logged`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L136)

(with the comment of the run above)

### method `ReDefinition.Scaling.ManeuverGizmos.OpenSize(ManeuverGizmoBase)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L139)

The gizmo's size when open, at the current scale; 0 for one not seen open.

### method `ReDefinition.Scaling.ManeuverGizmos.At(float)`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L147)

Every frame: each open gizmo of the active vessel's nodes at its own size times the scale; destroyed ones dropped.

