# src/Hud/HeldVessel.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/HeldVessel.cs)

## class `ReDefinition.Hud.HeldVessel`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/HeldVessel.cs#L7)

A vessel a static cache was worked out for, held without keeping it, and
the parts it hangs on to, alive once its scene is gone.

### field `ReDefinition.Hud.HeldVessel.held`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/HeldVessel.cs#L10)

The vessel, held weakly; null for none.

### method `ReDefinition.Hud.HeldVessel.Is(Vessel)`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/HeldVessel.cs#L13)

Whether `vessel` is the one held; null is, while none is held.

### method `ReDefinition.Hud.HeldVessel.Set(Vessel)`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/HeldVessel.cs#L21)

Holds `vessel` in place of the one before; null holds none.

