# tests/ReDefinition.Tests/SituationTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SituationTests.cs)

### class `ReDefinition.Tests.SituationTests`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SituationTests.cs#L10)

The situation the flight panel and the round gauge follow
(FlightProfiles.Classify), with the bounds it keeps once on, and the round
gauge's fixed scales.

### method `ReDefinition.Tests.SituationTests.Aloft(double,double)`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SituationTests.cs#L14)

A vessel in the air with the given vertical speed and height over the ground, no docking port near.

### method `ReDefinition.Tests.SituationTests.PastTheApoapsisStaysTheAscent`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SituationTests.cs#L21)

Past the apoapsis while circularising: sinking at 75 km with the
periapsis still under the ground stays the ascent.

### method `ReDefinition.Tests.SituationTests.FallingBackLowIsALanding`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SituationTests.cs#L28)

Coming down faster than 5 m/s below 20 km over the ground turns the ascent into a landing.

### method `ReDefinition.Tests.SituationTests.SinkingSlowlyIsNoLandingYet`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SituationTests.cs#L35)

Sinking slowly low down is no landing yet.

### method `ReDefinition.Tests.SituationTests.ALandingKeepsWhileHovering`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SituationTests.cs#L42)

A lander hovering or rising a little stays landing; climbing away ends it.

### method `ReDefinition.Tests.SituationTests.ADescentFromOrbitStaysTheOrbit`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SituationTests.cs#L51)

Out of orbit, down to the landing's height, it stays the orbit.

### method `ReDefinition.Tests.SituationTests.ATargetMattersInOrbitOnly`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SituationTests.cs#L59)

A target makes no rendezvous while climbing, only in orbit.

### method `ReDefinition.Tests.SituationTests.DockingKeepsItsWiderBound`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SituationTests.cs#L72)

A port 2.2 km off: docking goes on at 2 km, and stays on to 2.5 km.

### method `ReDefinition.Tests.SituationTests.WingsInTheAirFlyAndDoNotLand`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SituationTests.cs#L86)

A winged vessel in the air is flying, even sinking fast low down, and not landing.

### method `ReDefinition.Tests.SituationTests.TheGaugesScalesAreFixed`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SituationTests.cs#L97)

The gauge's scales are logarithmic and fixed: time up to ten minutes, a minute at 64 %; speed up to
100 m/s, 1 m/s at 35 %.

