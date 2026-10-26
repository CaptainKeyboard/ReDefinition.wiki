# src/Flight/FlightStartMode.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/FlightStartMode.cs)

### class `ReDefinition.Flight.FlightStartMode`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/FlightStartMode.cs#L15)

The flight scene starts in KSP's maneuver mode rather than its staging mode,
while the setting says so (OwnSettings.FlightStartsInManeuverMode). KSP's
FlightUIModeController.Start sets STAGING (decompiled); its maneuver button
sets MANEUVER\_INFO through SetMode and then updates its buttons' highlight
(OnManeuverPress, UpdateHighlighting), which is done here the same way once
KSP's Start has run.

### field `ReDefinition.Flight.FlightStartMode.UpdateHighlighting`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/FlightStartMode.cs#L19)

KSP's FlightUIModeController.UpdateHighlighting, not public; null where it has none.

### method `ReDefinition.Flight.FlightStartMode.Start`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/FlightStartMode.cs#L23)

Waits for KSP's own Start to set the staging mode, then switches to the maneuver mode as its button does.

