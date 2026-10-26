# src/OurModules.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs)

### class `ReDefinition.OurModules`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L26)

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
graphics card (ProfileValue); a value may be Auto, which stands for what fits the card and
the screen (AutoSettings). Its sharpness is taste and stays the player's. None of them can
be changed without a graphics profile chosen: only a profile makes ReDefinition active
(ReDefinitionAddon).

### field `ReDefinition.OurModules.Upscaler`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L30)

The upscaler: on or off, the technique and its mode, the render height, the DLSS model, the sharpness, and
whether the upscaler is the only antialiasing.

### field `ReDefinition.OurModules.FrameGeneration`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L188)

Frame generation: the switch a profile sets, and the player's technique and multiplier rows.

### field `ReDefinition.OurModules.Latency`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L268)

The low latency mode (docs/development/low-latency.md): Auto, or Off. Written into the
proxy's ini, which reads it within a second.

### field `ReDefinition.OurModules.Raytracing`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L294)

Raytracing: how much of the lighting, and how often its light bounces
(docs/development/raytracing.md). Not a quality a profile sets: it asks for a GPU
with raytracing and costs what the player decides to spend.

### field `ReDefinition.OurModules.raytracingAskedAt`

[line 515](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L515)

Whether the proxy offers raytracing on this GPU (RtNative.Ready), asked once a second: a row asks
it in every frame.

### field `ReDefinition.OurModules.raytracingOffered`

[line 516](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L516)

(with the comment of the run above)

### method `ReDefinition.OurModules.RaytracingOffered`

[line 519](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L519)

The cached answer, asked of the proxy again once a second has passed.

### method `ReDefinition.OurModules.LightColourLabel(string)`

[line 538](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L538)

The light colour row's value as its row names it.

### method `ReDefinition.OurModules.PercentLabel(string)`

[line 551](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L551)

A fraction's value as a whole percentage, e.g. "50 %".

### method `ReDefinition.OurModules.TracesDiffuseLight(OwnSettings)`

[line 557](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L557)

Whether the raytracing traces the diffuse light: in Light and Full.

### method `ReDefinition.OurModules.RaytracingModeOf(string)`

[line 564](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L564)

The raytracing mode a value names; Off where it names none.

### method `ReDefinition.OurModules.RaytracingLabel(string)`

[line 571](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L571)

The raytracing row's names for its modes.

### field `ReDefinition.OurModules.Hotkeys`

[line 584](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L584)

ReDefinition's own hotkeys, in the Keys tab beside the mods' and KSP's.
A profile never sets a binding, so none of them is a quality setting.

### field `ReDefinition.OurModules.FlightUi`

[line 631](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L631)

The flight UI's own, in the Gameplay tab with KSP's flight settings.

### field `ReDefinition.OurModules.Scaling`

[line 875](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L875)

What KSP leaves unscaled (Scaling/UiScaling).

### constant `ReDefinition.OurModules.ScalingSection`

[line 892](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L892)

The heading the scaling rows stand under in their tab.

### field `ReDefinition.OurModules.MainMenuScene`

[line 895](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L895)

The main menu's scene (Menu/MenuFireworks).

### field `ReDefinition.OurModules.SpaceCentre`

[line 925](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L925)

The space centre's look (Scenery/KscGrass).

### field `ReDefinition.OurModules.ReEntry`

[line 958](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L958)

Firefly's re-entry effects (Scenery/FireflyIdle).

### field `ReDefinition.OurModules.Dashboard`

[line 978](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L978)

The dashboard for phones, tablets and touch screens (Dashboard/DashboardServer): its server
listens on this computer always, on the network with this switch.

### constant `ReDefinition.OurModules.DashboardSection`

[line 995](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L995)

The heading the dashboard's rows stand under in the Devices tab.

### field `ReDefinition.OurModules.All`

[line 998](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L998)

Every module, in the order their rows stand where Order ties; profiles find them here by name.

### field `ReDefinition.OurModules.Dialogs`

[line 1007](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L1007)

The rows that open a dialog, kept apart from the modules' settings (ModuleDialog).

### method `ReDefinition.OurModules.DialogRows(SettingCategory)`

[line 1025](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L1025)

The dialog rows that stand in that tab.

### method `ReDefinition.OurModules.Find(string)`

[line 1034](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L1034)

A module by its name in a profile's MODULE node; null where there is none.

### method `ReDefinition.OurModules.Rows`

[line 1043](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L1043)

Every module's settings under General in the order their rows stand; those
not present (ModuleSetting.Present) left out.

### method `ReDefinition.OurModules.Rows(SettingCategory,bool)`

[line 1049](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L1049)

The rows of a tab that stand in Display (or the tab itself) or in Detail's group.

### method `ReDefinition.OurModules.Rows(SettingCategory)`

[line 1056](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L1056)

Every module's settings in that tab, the present ones only, sorted by Order; equal orders keep the modules'
order.

### method `ReDefinition.OurModules.ModesRightToLeft`

[line 1076](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L1076)

Auto, then the modes from UltraPerformance on the left to AA only on the right: they
run from NativeAA = 0 to UltraPerformance = 5, so the row shows them
mirrored.

### method `ReDefinition.OurModules.DlssModelOf(string)`

[line 1086](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L1086)

A DLSS model by its name, case aside.

### method `ReDefinition.OurModules.Backend(string)`

[line 1092](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L1092)

An upscaler technique by its name, case aside.

### method `ReDefinition.OurModules.FrameGenerationTechniqueLabel(string)`

[line 1099](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L1099)

The frame generation row's value column: the technique, and for Auto what it makes of it; a
technique chosen that is not the one running yet says so.

### method `ReDefinition.OurModules.FrameGenerationTakesEffect(string)`

[line 1116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L1116)

Off, and the technique the proxy's swapchain was made for, take effect at once; another one when KSP
starts again (the window asks then whether to restart).

### method `ReDefinition.OurModules.LowLatencyLabel(string)`

[line 1125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L1125)

Auto with the technique that lowers the latency in brackets (ReflexFrames); any other value as it is.

### method `ReDefinition.OurModules.TechniqueLabel(UpscalerBackend)`

[line 1133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L1133)

The technique's name; for AMD's and Intel's the version their DLL runs, e.g. "FSR 4.1.1", once it is known.

### method `ReDefinition.OurModules.Mode(string)`

[line 1142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OurModules.cs#L1142)

An upscaler mode by its name, case aside.

