# Scaling

What KSP leaves at a fixed number of pixels, scaled to KSP's UI scale, and the other mods'
scaling of the same things, turned off.

## Start here

| File | Read it for |
|---|---|
| [`src/Scaling/ScalingAddon.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs) | The add-on that installs every piece, and the scene classes `FlightScaling`, `TrackingStationScaling`, `CommNetLines` and `ManeuverGizmos`. |
| [`src/Scaling/UiScaling.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/UiScaling.cs) | The scale (`UiScaling.World`), the `ModWindows` switch and the names of the mods it turns off. |
| [`src/Scaling/ScalingHooks.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs) | The Harmony hooks for the editor gizmos, the orbit lines and the portrait gallery. |
| [`src/Scaling/ModWindowScale.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs) | Other mods' IMGUI windows at the UI scale. |
| [`src/Scaling/OtherScalers.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs) | Turning off 4kSP, 4kSP Expanded and Maneuver Node Evolved where they scale the same thing. |

## What it does

- `ScalingAddon` installs `ScalingHooks`, `ModWindowScale`, `RnDNodeHooks` and `OtherScalers` once,
  as the game starts.
- `MapNodeScale` scales the map's icons and captions every frame, in flight and in the tracking
  station.
- `FlightScaling` scales the vessel labels every frame and runs `CommNetLines` and `ManeuverGizmos`.
  `TrackingStationScaling` runs `CommNetLines` in the tracking station.
- `SpaceCentreScaling` and `RnDNodeHooks` enlarge the R&D tree, its nodes and the parts list.
- `ModWindowScale` sets a `GUI.matrix` on every `GUI.Window` call so that a mod's window grows
  about its top left corner.

The area is a stop on [The features on screen](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-game-ui.md). What each
piece scales, and how KSP sizes it, is in
[UI scaling of what KSP leaves unscaled](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/README.md).

## What it uses and what uses it

It uses Core. Ui uses it.

## Rules of the area

- `UiScaling.World` is `GameSettings.UI_SCALE`, clamped to 0.25 to 8 ([`src/Scaling/UiScaling.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/UiScaling.cs)).
- Each piece installs on its own. A piece that fails logs a compatibility warning and leaves the
  others installed (`ScalingAddon.Install`).
- Scaling of other mods' windows is switchable by `OwnSettings.ScaleModWindows`, read through
  `UiScaling.ModWindows` ([`src/Scaling/UiScaling.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/UiScaling.cs)).
- Where another mod scales the same thing, `OtherScalers` turns that scaling off, so that nothing
  is scaled twice ([`src/Scaling/OtherScalers.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs)).
- `ModWindowScale` puts the previous `GUI.matrix` back in a postfix and in a finalizer, so a
  throwing window call leaves it as it was ([`src/Scaling/ModWindowScale.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs)).

125 elements in 7 files, 100.0 % documented.

**Uses:** [Core](src-Core)

| File | What it is |
|---|---|
| [MapNodeScale.cs](src-Scaling-MapNodeScale.cs) | The scaling itself; KSPAddon starts a class in one scene, hence one subclass per scene. |
| [ModWindowScale.cs](src-Scaling-ModWindowScale.cs) | Other mods' IMGUI windows at KSP's UI scale. |
| [OtherScalers.cs](src-Scaling-OtherScalers.cs) | Other mods that scale what ReDefinition scales, their scaling turned off so that ReDefinition's applies alone and nothing is scaled twice. |
| [ScalingAddon.cs](src-Scaling-ScalingAddon.cs) | Installs what scales at KSP's methods (ScalingHooks, RnDNodeHooks) and other mods' windows (ModWindowScale), and turns off other mods' scaling of the same things (OtherScalers), once, as the game starts. |
| [ScalingHooks.cs](src-Scaling-ScalingHooks.cs) | What KSP sizes once, as it makes it, at a fixed number of pixels (src/Scaling/README.md; decompiled). |
| [SpaceCentreScaling.cs](src-Scaling-SpaceCentreScaling.cs) | The R&D screen. |
| [UiScaling.cs](src-Scaling-UiScaling.cs) | The scale for what KSP draws at a fixed number of pixels, whatever its UI scale (src/Scaling/README.md), and the mods that scale the same things, whose scaling OtherScalers turns off. |
