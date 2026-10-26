# tests/ReDefinition.Tests/VesselShadowLayerTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/VesselShadowLayerTests.cs)

### class `ReDefinition.Tests.VesselShadowLayerTests`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/VesselShadowLayerTests.cs#L8)

CasterBounds.Plausible: which renderer bounds may size the light map.

### field `ReDefinition.Tests.VesselShadowLayerTests.Vessel`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/VesselShadowLayerTests.cs#L12)

The vessel's position the bounds are measured against.

### method `ReDefinition.Tests.VesselShadowLayerTests.PartsBoundsCount`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/VesselShadowLayerTests.cs#L15)

A part's bounds a few metres in size, next to the vessel, count.

### method `ReDefinition.Tests.VesselShadowLayerTests.BoundsAsMeasuredInFlightDoNot`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/VesselShadowLayerTests.cs#L23)

The bounds of 10^17 m a renderer gave in flight do not count: they would stretch the light map until
the vessel's shadow vanished.

### method `ReDefinition.Tests.VesselShadowLayerTests.BoundsLongerThanAVesselDoNot`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/VesselShadowLayerTests.cs#L32)

A renderer 300 m long, beyond the 250 m allowed a side, does not count.

### method `ReDefinition.Tests.VesselShadowLayerTests.BoundsFarFromTheVesselDoNot`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/VesselShadowLayerTests.cs#L39)

A small renderer whose centre lies 600 m from the vessel, beyond the 500 m allowed, does not count.

### method `ReDefinition.Tests.VesselShadowLayerTests.BoundsNotFiniteDoNot`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/VesselShadowLayerTests.cs#L46)

Bounds with a NaN centre or an infinite size do not count.

