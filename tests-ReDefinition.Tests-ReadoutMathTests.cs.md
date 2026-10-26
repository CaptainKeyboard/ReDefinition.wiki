# tests/ReDefinition.Tests/ReadoutMathTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReadoutMathTests.cs)

## class `ReDefinition.Tests.ReadoutMathTests`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReadoutMathTests.cs#L9)

The readouts' sums (ReadoutMath), against cases worked out by hand.

### method `ReDefinition.Tests.ReadoutMathTests.TransferToTheMun`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReadoutMathTests.cs#L14)

Kerbin's low orbit, 700 km from its centre, to the Mun's, 12,000 km: the
Mun must lead by 180 (1 - (12,700 / 24,000)^1.5), about 110.7 degrees.

### method `ReDefinition.Tests.ReadoutMathTests.LowerTargetTrails`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReadoutMathTests.cs#L23)

From a high orbit down to a low one the transfer angle comes out above 180 degrees.

### method `ReDefinition.Tests.ReadoutMathTests.TimeToPhaseCloses`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReadoutMathTests.cs#L33)

The time until the phase angle reaches the transfer angle, from the two orbits' angular speeds; a full
turn more once just past, and none when the angle does not close.

### method `ReDefinition.Tests.ReadoutMathTests.SuicideBurnStopsInTime`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReadoutMathTests.cs#L45)

The burn needed now: a vessel at its burn height lights at once and stops in the height it has; with
thrust weaker than gravity there is no burn height.

### method `ReDefinition.Tests.ReadoutMathTests.SuicideBurnCountsTheCoastsGravity`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReadoutMathTests.cs#L64)

On the Mun, 5000 m up at 50 m/s down, 5 m/s^2 of thrust against 1.63 of
gravity. Coasting, the vessel gains speed. The burn lights where
5000 - 50 t - 0.815 t^2 = (50 + 1.63 t)^2 / 6.74. That is after 38.4 s at
(2500 + 2 \* 1.63 \* 5000) / 10 = 1880 m and 112.6 m/s, not after the
(5000 - 371) / 50 = 92.6 s the speed now would take.

### method `ReDefinition.Tests.ReadoutMathTests.Writing`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReadoutMathTests.cs#L88)

How the readouts write distances, speeds, angles, countdowns and durations: units chosen by size, a
speed that rounds to nothing without a minus sign, T - before an event and T + after it.

## class `ReDefinition.Tests.ReadoutCatalogTests`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReadoutMathTests.cs#L107)

The catalogue of flight readouts (ReadoutCatalog): every key once, every
readout titled, in one of the groups, with a value.

### method `ReDefinition.Tests.ReadoutCatalogTests.KeysOnceTitledGrouped`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReadoutMathTests.cs#L111)

Every readout of the catalogue has its own key, a title, a group of ReadoutCatalog.Groups and a value.

### method `ReDefinition.Tests.ReadoutCatalogTests.ShippedProfilesOnePerSituation`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReadoutMathTests.cs#L125)

One shipped profile per situation, none of them deletable.

### method `ReDefinition.Tests.ReadoutCatalogTests.DefaultProfilesNameKnownReadouts`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReadoutMathTests.cs#L139)

Every readout a default profile names is in the catalogue.

### method `ReDefinition.Tests.ReadoutCatalogTests.FreePortsByState`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReadoutMathTests.cs#L149)

The docking readouts measure from a port that can still dock: by its
state's name, every one of ModuleDockingNode's states.

### method `ReDefinition.Tests.ReadoutCatalogTests.PortsFitByNodeType`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReadoutMathTests.cs#L160)

A port fits the target where they share a node type: a Clamp-O-Tron
(size1) a Clamp-O-Tron, not a Junior (size0).

