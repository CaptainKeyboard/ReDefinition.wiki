# src/Hud/FlightStartMode.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FlightStartMode.cs)

## class `ReDefinition.Hud.FlightStartMode`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FlightStartMode.cs#L14)

The flight scene starts in KSP's maneuver mode rather than its staging mode,
while the setting says so (OwnSettings.FlightStartsInManeuverMode). KSP's
FlightUIModeController.Start sets STAGING (decompiled); its maneuver button
sets MANEUVER\_INFO through SetMode and then updates its buttons' highlight
(OnManeuverPress, UpdateHighlighting), which is done here the same way once
KSP's Start has run.

### field `ReDefinition.Hud.FlightStartMode.UpdateHighlighting`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FlightStartMode.cs#L18)

KSP's FlightUIModeController.UpdateHighlighting, not public; null where it has none.

### method `ReDefinition.Hud.FlightStartMode.Start`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FlightStartMode.cs#L22)

Waits for KSP's own Start to set the staging mode, then switches to the maneuver mode as its button does.

