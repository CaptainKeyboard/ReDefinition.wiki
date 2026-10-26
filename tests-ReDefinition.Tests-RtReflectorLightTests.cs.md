# tests/ReDefinition.Tests/RtReflectorLightTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtReflectorLightTests.cs)

### class `ReDefinition.Tests.RtReflectorLightTests`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtReflectorLightTests.cs#L9)

The light of a body the sun lights (RtReflectorLight): Lambert's sphere, and the
raytracing's brightness for it.

### constant `ReDefinition.Tests.RtReflectorLightTests.MunRadius`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtReflectorLightTests.cs#L13)

The Mun: 200 km radius, 12 000 km from Kerbin; its surface some 0.3 linear.

### constant `ReDefinition.Tests.RtReflectorLightTests.MunDistance`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtReflectorLightTests.cs#L14)

(with the comment of the run above)

### method `ReDefinition.Tests.RtReflectorLightTests.TheSphereIsFullAtNoPhaseAngleAndDarkAtHalfACircle`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtReflectorLightTests.cs#L18)

Lambert's phase function: 1 at no phase angle, 1/pi at a half moon, 0 at the new, and falling in
between.

### method `ReDefinition.Tests.RtReflectorLightTests.TheFullMunSendsAFewHundredThousandthsOfTheSunlight`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtReflectorLightTests.cs#L30)

The full Mun sends the albedo times 2/3 times its angular radius squared, between 5 and 6
hundred-thousandths of the sunlight.

### method `ReDefinition.Tests.RtReflectorLightTests.NothingFromInsideABodyOrWithoutOne`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtReflectorLightTests.cs#L40)

No light from a body when the observer is inside it or it has no radius, and no brightness without a
share or a percentage.

### method `ReDefinition.Tests.RtReflectorLightTests.TheFullMunLightsWithSomeSixHundredthsOfTheSun`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtReflectorLightTests.cs#L50)

At the default 100 % the full Mun lights the scene with between 5 and 7 hundredths of the sunlight.

### method `ReDefinition.Tests.RtReflectorLightTests.BrighterBodiesStayBrighterAndBelowTheCeiling`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtReflectorLightTests.cs#L59)

A larger share always gives more brightness, but never reaches the ceiling of 0.3 of the sunlight.

### method `ReDefinition.Tests.RtReflectorLightTests.ThePercentageScalesTheBrightness`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtReflectorLightTests.cs#L73)

The player's percentage scales the brightness in proportion.

### method `ReDefinition.Tests.RtReflectorLightTests.TheSunsDistanceToTheBodyCounts`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtReflectorLightTests.cs#L83)

The sun twice as far from the body as from the observer: a quarter of the light
at the observer reaches the body.

