# src/Flight/HeldVessel.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HeldVessel.cs)

### class `ReDefinition.Flight.HeldVessel`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HeldVessel.cs#L7)

A vessel a static cache was worked out for, held without keeping it, and
the parts it hangs on to, alive once its scene is gone.

### field `ReDefinition.Flight.HeldVessel.held`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HeldVessel.cs#L10)

The vessel, held weakly; null for none.

### method `ReDefinition.Flight.HeldVessel.Is(Vessel)`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HeldVessel.cs#L13)

Whether `vessel` is the one held; null is, while none is held.

### method `ReDefinition.Flight.HeldVessel.Set(Vessel)`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HeldVessel.cs#L21)

Holds `vessel` in place of the one before; null holds none.

