# src/Modules/OurModules.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs)

## class `ReDefinition.Modules.OurModules`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L27)

ReDefinition's own features as modules (docs/development/architecture.md):
the upscaler, frame generation, raytracing, the hotkeys, the flight interface
and the scaling of mods' windows, their settings over ReDefinition's
settings file (OwnSettings). What a profile's MODULE node names comes from
here (ProfileApplier), and so do the rows under General in the settings
window and in KSP's settings dialog (KspSettingsSection). Both edit a copy
and commit it through the add-on's setters (ReDefinitionAddon.Apply); the FSR rig
stays as it is.

A profile sets the graphics settings of these modules -- the upscaler, its mode, frame
generation, raytracing, Ray Reconstruction and the low latency mode -- by the class of the
graphics card (ProfileValue). A value may be Auto, which stands for what fits the card and
the screen (AutoSettings). Its sharpness is taste and stays the player's. None of them can
be changed without a graphics profile chosen: only a profile makes ReDefinition active
(ReDefinitionAddon).

### field `ReDefinition.Modules.OurModules.Upscaler`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L31)

The upscaler: on or off, the technique and its mode, the render height, the DLSS model, the sharpness, and
whether the upscaler is the only antialiasing.

### field `ReDefinition.Modules.OurModules.FrameGeneration`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L189)

Frame generation: the switch a profile sets, and the player's technique and multiplier rows.

### field `ReDefinition.Modules.OurModules.Latency`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L269)

The low latency mode (src/DxgiProxy/Latency/README.md): Auto, or Off. Written into the
proxy's ini, which reads it within a second.

### field `ReDefinition.Modules.OurModules.Raytracing`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L295)

Raytracing: how much of the lighting, and how often its light bounces
(docs/development/flow-raytracing.md). Not a quality a profile sets: it asks for a GPU
with raytracing and costs what the player decides to spend.

### field `ReDefinition.Modules.OurModules.raytracingAskedAt`

[line 516](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L516)

Whether the proxy offers raytracing on this GPU (RtNative.Ready), asked once a second: a row asks
it in every frame.

### field `ReDefinition.Modules.OurModules.raytracingOffered`

[line 517](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L517)

(with the comment of the run above)

### method `ReDefinition.Modules.OurModules.RaytracingOffered`

[line 520](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L520)

The cached answer, asked of the proxy again once a second has passed.

### method `ReDefinition.Modules.OurModules.LightColourLabel(string)`

[line 539](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L539)

The light colour row's value as its row names it.

### method `ReDefinition.Modules.OurModules.PercentLabel(string)`

[line 552](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L552)

A fraction's value as a whole percentage, e.g. "50 %".

### method `ReDefinition.Modules.OurModules.TracesDiffuseLight(OwnSettings)`

[line 558](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L558)

Whether the raytracing traces the diffuse light: in Light and Full.

### method `ReDefinition.Modules.OurModules.RaytracingModeOf(string)`

[line 565](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L565)

The raytracing mode a value names; Off where it names none.

### method `ReDefinition.Modules.OurModules.RaytracingLabel(string)`

[line 572](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L572)

The raytracing row's names for its modes.

### field `ReDefinition.Modules.OurModules.Hotkeys`

[line 585](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L585)

ReDefinition's own hotkeys, in the Keys tab beside the mods' and KSP's.
A profile never sets a binding, so none of them is a quality setting.

### field `ReDefinition.Modules.OurModules.FlightUi`

[line 632](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L632)

The flight UI's own, in the Gameplay tab with KSP's flight settings.

### field `ReDefinition.Modules.OurModules.Scaling`

[line 876](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L876)

What KSP leaves unscaled (Scaling/UiScaling).

### constant `ReDefinition.Modules.OurModules.ScalingSection`

[line 893](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L893)

The heading the scaling rows stand under in their tab.

### field `ReDefinition.Modules.OurModules.MainMenuScene`

[line 896](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L896)

The main menu's scene (Menu/MenuFireworks).

### field `ReDefinition.Modules.OurModules.SpaceCentre`

[line 926](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L926)

The space centre's look (Scenery/KscGrass).

### field `ReDefinition.Modules.OurModules.ReEntry`

[line 959](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L959)

Firefly's re-entry effects (Scenery/FireflyIdle).

### field `ReDefinition.Modules.OurModules.Dashboard`

[line 979](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L979)

The dashboard for phones, tablets and touch screens (Dashboard/DashboardServer): its server
listens on this computer always, on the network with this switch.

### constant `ReDefinition.Modules.OurModules.DashboardSection`

[line 996](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L996)

The heading the dashboard's rows stand under in the Devices tab.

### field `ReDefinition.Modules.OurModules.All`

[line 999](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L999)

Every module, in the order their rows stand where Order ties; profiles find them here by name.

### field `ReDefinition.Modules.OurModules.Dialogs`

[line 1008](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L1008)

The rows that open a dialog, kept apart from the modules' settings (ModuleDialog).

### method `ReDefinition.Modules.OurModules.DialogRows(SettingCategory)`

[line 1026](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L1026)

The dialog rows that stand in that tab.

### method `ReDefinition.Modules.OurModules.Find(string)`

[line 1035](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L1035)

A module by its name in a profile's MODULE node; null where there is none.

### method `ReDefinition.Modules.OurModules.Rows`

[line 1044](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L1044)

Every module's settings under General in the order their rows stand; those
not present (ModuleSetting.Present) left out.

### method `ReDefinition.Modules.OurModules.Rows(SettingCategory,bool)`

[line 1050](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L1050)

The rows of a tab that stand in Display (or the tab itself) or in Detail's group.

### method `ReDefinition.Modules.OurModules.Rows(SettingCategory)`

[line 1057](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L1057)

Every module's settings in that tab, the present ones only, sorted by Order; equal orders keep the modules'
order.

### method `ReDefinition.Modules.OurModules.ModesRightToLeft`

[line 1077](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L1077)

Auto, then the modes from UltraPerformance on the left to AA only on the right: they
run from NativeAA = 0 to UltraPerformance = 5, so the row shows them
mirrored.

### method `ReDefinition.Modules.OurModules.DlssModelOf(string)`

[line 1087](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L1087)

A DLSS model by its name, case aside.

### method `ReDefinition.Modules.OurModules.Backend(string)`

[line 1093](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L1093)

An upscaler technique by its name, case aside.

### method `ReDefinition.Modules.OurModules.FrameGenerationTechniqueLabel(string)`

[line 1100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L1100)

The frame generation row's value column: the technique, and for Auto what it makes of it; a
technique chosen that is not the one running yet says so.

### method `ReDefinition.Modules.OurModules.FrameGenerationTakesEffect(string)`

[line 1117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L1117)

Off, and the technique the proxy's swapchain was made for, take effect at once; another one when KSP
starts again (the window asks then whether to restart).

### method `ReDefinition.Modules.OurModules.LowLatencyLabel(string)`

[line 1126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L1126)

Auto with the technique that lowers the latency in brackets (ReflexFrames); any other value as it is.

### method `ReDefinition.Modules.OurModules.TechniqueLabel(UpscalerBackend)`

[line 1134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L1134)

The technique's name; for AMD's and Intel's the version their DLL runs, e.g. "FSR 4.1.1", once it is known.

### method `ReDefinition.Modules.OurModules.Mode(string)`

[line 1143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OurModules.cs#L1143)

An upscaler mode by its name, case aside.

