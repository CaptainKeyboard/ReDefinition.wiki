# Harmony hooks

Every patch of the game's or another mod's code goes through `HarmonyHooks.Install` (`src/Core/HarmonyHooks.cs`), which installs all of a class's hooks or none. Each row is a place that installs hooks, with the patch's id.

| Patch id | Installed by | File |
|---|---|---|
| `ReDefinition.DeltaVTools` | `DeltaVTools` | [`src/Hud/DeltaVTools.cs:94`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/DeltaVTools.cs#L94) |
| `ReDefinition.EscapeGuard` | `EscapeGuard` | [`src/Ui/EscapeGuard.cs:96`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs#L96) |
| `ReDefinition.FlightPanel` | `FlightPanel` | [`src/Hud/Panel/FlightPanel.cs:79`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L79) |
| `ReDefinition.KscArrival` | `KscArrival` | [`src/Menu/KscArrival.cs:66`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L66) |
| `ReDefinition.LoadingScreen." + found.Name` | `LoadingScreenWindows` | [`src/Window/LoadingScreenWindows.cs:40`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/LoadingScreenWindows.cs#L40) |
| `ReDefinition.NavballDrag` | `NavballDrag` | [`src/Hud/NavballDrag.cs:79`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L79) |
| `ReDefinition.ReflectionProbeFix` | `ReflectionProbeFix` | [`src/Scenery/ReflectionProbeFix.cs:36`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ReflectionProbeFix.cs#L36) |
| `ReDefinition.ScattererTaa` | `HostStack` | [`src/Upscaler/Compatibility/HostStack.ScattererTaa.cs:29`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L29) |
| `ReDefinition.ScattererTaaVessels` | `HostStack` | [`src/Upscaler/Compatibility/HostStack.ScattererTaa.cs:44`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L44) |
| `ReDefinition.ScreenCoordinates` | `ScreenCoordinates` | [`src/Upscaler/Rig/ScreenCoordinates.cs:37`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ScreenCoordinates.cs#L37) |
| `ReDefinition.TimeWarpButton` | `TimeWarpButton` | [`src/Hud/TimeWarpButton.cs:80`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L80) |
| `ReDefinition.TufxSave` | `HostStack` | [`src/Upscaler/Compatibility/HostStack.Tufx.cs:88`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L88) |
