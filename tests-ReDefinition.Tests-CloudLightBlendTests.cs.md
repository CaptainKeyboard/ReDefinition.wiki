# tests/ReDefinition.Tests/CloudLightBlendTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CloudLightBlendTests.cs)

### class `ReDefinition.Tests.CloudLightBlendTests`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CloudLightBlendTests.cs#L8)

The clouds' one light from the sun and a moon as the sun sets (CloudLightBlend).

### constant `ReDefinition.Tests.CloudLightBlendTests.Kerbin`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CloudLightBlendTests.cs#L12)

Kerbin's radius in metres, and one degree in radians.

### constant `ReDefinition.Tests.CloudLightBlendTests.Degree`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CloudLightBlendTests.cs#L13)

(with the comment of the run above)

### method `ReDefinition.Tests.CloudLightBlendTests.OnKerbinACloudAtTwoKilometresSeesTheSunFiveDegreesDownAndAtTenTen`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CloudLightBlendTests.cs#L17)

The dip at which the sun leaves a cloud: about 4.9 degrees at 2.2 km on Kerbin, 10.4 at 10 km, none
below the ground.

### method `ReDefinition.Tests.CloudLightBlendTests.TheSunLightsAloneDownToTheBaseAndNotBeyondTheTop`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CloudLightBlendTests.cs#L26)

The sun's share is full down to the base's dip, none beyond the top's, and falls steadily between.

### method `ReDefinition.Tests.CloudLightBlendTests.TheSunLeavesTheFarthestCloudsTwiceAsDeep`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CloudLightBlendTests.cs#L42)

The farthest clouds of a layer topping out at 10 km see the sun some 21 degrees
under the camera's horizon on Kerbin: the moon takes over only by then.

### method `ReDefinition.Tests.CloudLightBlendTests.FromAboveTheFarthestCloudsLieFurtherRound`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CloudLightBlendTests.cs#L54)

From 3 km up the camera sees past the ground's horizon, some 5.7 degrees round
the planet further, and the clouds there keep the sun so much longer.

### method `ReDefinition.Tests.CloudLightBlendTests.TheHandoffStartsWhereTheSunLeavesTheLastCloud`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CloudLightBlendTests.cs#L66)

With the moon's light per pixel, the one light stays the sun's until the sun
reaches no cloud in view, then turns to the moon over two degrees.

### method `ReDefinition.Tests.CloudLightBlendTests.TheMoonsLightPerPixelEasesInAsTheSunGoesDown`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CloudLightBlendTests.cs#L81)

The moon's light per pixel is none from 5 degrees of sun elevation up, full from the horizon down, and
half at 2.5 degrees.

### method `ReDefinition.Tests.CloudLightBlendTests.AThinLayerStillFadesOverTwoDegrees`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CloudLightBlendTests.cs#L93)

A layer whose base and top see the sun leave at the same dip still fades over the narrowest window
of two degrees, not at once.

### method `ReDefinition.Tests.CloudLightBlendTests.TheLightMovesFromTheSunToTheMoonWithoutAJump`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CloudLightBlendTests.cs#L104)

As the sun's reach falls from 1 to 0 the light's direction turns steadily towards the moon, unit
length throughout: the sun's direction at full reach, the moon's at none.

### method `ReDefinition.Tests.CloudLightBlendTests.WithoutWeightOrWhereTheyCancelTheStrongerOneStays`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CloudLightBlendTests.cs#L129)

Where neither light has any weight, or the two cancel, the light keeps a direction of unit length
along one of them instead of none.

### method `ReDefinition.Tests.CloudLightBlendTests.Normalize(double[])`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CloudLightBlendTests.cs#L140)

Scales a three-component vector to unit length in place.

