# src/Scenery/FireflyIdle.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs)

## class `ReDefinition.Scenery.FireflyIdle`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L24)

Firefly's re-entry effects not drawn while they show nothing. Firefly keeps, for
each vessel in an atmosphere, a command buffer on the flight camera that draws an
envelope over every part with its effect shader. It also keeps an orthographic camera that
renders the vessel into its airstream texture. Both run every frame, on the launch pad too,
where the effects' strength is 0. That costs 2.2 ms of the GPU's 19.7 for the Kerbal X on the
pad (RenderDoc, 2026-10-05, 621 draws), and the vessel once more for the airstream.
Its shader draws nothing below an entry strength of 50 in its main pass and of 1000
in its bow shock (their geometry stages return). Its glow pass, which is all
that is left, stays below a thousandth of a visible step under a strength of 1
(GlowPass.cginc: alpha and heat both scale with \_EntryStrength / 4000). Below the
sleep threshold (0.5) the command buffer is emptied and the airstream camera stopped. At the wake
threshold (1) and above, Firefly's own PopulateCommandBuffer fills the buffer again and the camera runs.
OwnSettings.FireflyIdle switches it. Switched off, every idle vessel's effects are
woken that way.

### constant `ReDefinition.Scenery.FireflyIdle.WakeAt`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L29)

The entry strength at which idle effects are drawn again, and below which drawn ones go idle: apart, so that
a strength around one threshold does not switch them every frame.

### constant `ReDefinition.Scenery.FireflyIdle.SleepBelow`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Scenery.FireflyIdle.entryStrength`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L34)

Taken as the first vessel is looked at, not as the type is first touched:
FireflyInstalled is asked where Unity's engine is not there, outside the
game.

### field `ReDefinition.Scenery.FireflyIdle.moduleType`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L37)

Firefly's AtmoFxModule and the members of it and of its AtmoFxVessel this reads and calls.

### field `ReDefinition.Scenery.FireflyIdle.fxVesselField, isLoadedField, bufferField, cameraField, materialField`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Scenery.FireflyIdle.readFxVessel`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L41)

The fields read for every module each frame, through compiled getters: a
FieldInfo's GetValue boxes the bool (CompiledGetter).

### field `ReDefinition.Scenery.FireflyIdle.readIsLoaded`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Scenery.FireflyIdle.readMaterial`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Scenery.FireflyIdle.readBuffer`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Scenery.FireflyIdle.readCamera`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Scenery.FireflyIdle.populate`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Scenery.FireflyIdle.idle`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L48)

Modules whose effects are idle now.

### field `ReDefinition.Scenery.FireflyIdle.gone`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L49)

(with the comment of the run above)

### method `ReDefinition.Scenery.FireflyIdle.Start`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L53)

Looks up Firefly's module and vessel members; anything missing, or Firefly changed (ForeignAssumptions),
leaves this switched off.

### method `ReDefinition.Scenery.FireflyIdle.OnDestroy`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L82)

Wakes the idle vessels where the flight goes on without this add-on.

### method `ReDefinition.Scenery.FireflyIdle.OnQuitting`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L95)

Application.quitting: the game ends, so OnDestroy wakes nothing.

### field `ReDefinition.Scenery.FireflyIdle.leaving`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L101)

Whether the flight or the game is ending, set by OnLeaving and OnQuitting; OnDestroy then wakes nothing.

### method `ReDefinition.Scenery.FireflyIdle.OnLeaving(GameScenes)`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L104)

A scene change is requested: the flight ends, so OnDestroy wakes nothing.

### property `ReDefinition.Scenery.FireflyIdle.SwitchedOn`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L110)

Whether the player keeps it on (OwnSettings.FireflyIdle).

### property `ReDefinition.Scenery.FireflyIdle.FireflyInstalled`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L120)

Whether Firefly is installed: the window's switch shows only then.

### method `ReDefinition.Scenery.FireflyIdle.LateUpdate`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L127)

Every frame: each loaded vessel's effects emptied below SleepBelow and woken again at WakeAt; any failure
wakes them all and stops this for the flight.

### method `ReDefinition.Scenery.FireflyIdle.Wake(object)`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L212)

Has Firefly fill the module's command buffer again (PopulateCommandBuffer) and switches its airstream camera on.

