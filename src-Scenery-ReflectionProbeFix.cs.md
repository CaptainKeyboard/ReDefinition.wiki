# src/Scenery/ReflectionProbeFix.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ReflectionProbeFix.cs)

## class `ReDefinition.Scenery.ReflectionProbeFix`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ReflectionProbeFix.cs#L23)

KSP's flight reflection probe switched on again after it was switched off
outside a flight (KSP 1.12.5, decompiled).

FlightReflectionProbe.Enable(false) sets turnOff, Enable(true) sets rendering
and leaves turnOff as it is; Update works through both only in a flight, and
there turnOff comes first: it switches the probe off and clears rendering. So
an Enable(true) that follows an Enable(false) before the next flight is lost.
That happens at every start with the reflection refresh Off in KSP's
settings.cfg and Deferred installed. The flight camera, and its probe, are made
while KSP loads, and the probe reads Off and calls Enable(false). Deferred raises
the refresh to Low in the main menu (HandleStockProbe) and calls Enable(true).
In the flight the probe stays off with the refresh at Low. Deferred lights its
ambient from that probe and the raytracing its sky. Measured at the launch
pad, the frame's brightness is 30.6 without raytracing and 18.9 with it, against
58.7 with the probe. Enable(true) here clears turnOff as well.

### field `ReDefinition.Scenery.ReflectionProbeFix.turnOff`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ReflectionProbeFix.cs#L27)

FlightReflectionProbe's private turnOff, which its Update acts on first.

### method `ReDefinition.Scenery.ReflectionProbeFix.Awake`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ReflectionProbeFix.cs#L30)

Installs the postfix once as the game starts, then removes itself.

### method `ReDefinition.Scenery.ReflectionProbeFix.EnablePostfix(FlightReflectionProbe,bool)`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ReflectionProbeFix.cs#L46)

Enable(true) clears turnOff, which KSP leaves set from an Enable(false) before it.

