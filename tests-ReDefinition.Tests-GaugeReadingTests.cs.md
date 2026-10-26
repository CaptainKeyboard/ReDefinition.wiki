# tests/ReDefinition.Tests/GaugeReadingTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GaugeReadingTests.cs)

## class `ReDefinition.Tests.GaugeReadingTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GaugeReadingTests.cs#L11)

The round gauge's figures (GaugeReadings): the arc has to show what the
digits show, on a scale that stays as it is.

### method `ReDefinition.Tests.GaugeReadingTests.Engine(string,double,double,double)`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GaugeReadingTests.cs#L16)

An engine with what its tanks hold, what they held as built, and the flow it burns, in tonnes and
tonnes a second.

### method `ReDefinition.Tests.GaugeReadingTests.TheStageArcRunsOutWithTheDigitsWhileBoostersDrop`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GaugeReadingTests.cs#L27)

A core of 20 t at 0.1 t/s with two pairs of boosters, 4 t and 6 t each at
0.08 t/s, dropped pair by pair as they burn out. That takes 50 s, then 25 s more,
then the core alone. The digits are the time until the stage's boosters
are empty, as KSP counts a stage. The test flies in half seconds. Throughout, the
arc stands at the digits' share of the timed engine's full burn, falls
with them, and is empty as the stage ends.

### method `ReDefinition.Tests.GaugeReadingTests.TheCoresTanksDoNotHoldTheArcUp`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GaugeReadingTests.cs#L76)

What went wrong in flight: every engine's tanks summed. With the
boosters at their last second the core is still four fifths full, and
the arc stood there.

### method `ReDefinition.Tests.GaugeReadingTests.NoStageWithoutABurnTimeOrEngines`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GaugeReadingTests.cs#L91)

GaugeReadings.Stage gives no reading, null, for a list of no engines or for a burn time of 0.

### method `ReDefinition.Tests.GaugeReadingTests.TheImpactArcReachesItsTickAtTheMomentToBrake`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GaugeReadingTests.cs#L100)

The impact's tick stands where the time to impact is at the last moment
to brake, and the arc reaches it as that moment comes.

### method `ReDefinition.Tests.GaugeReadingTests.TheImpactTickMatchesTheFallAtTheMomentToBrake`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GaugeReadingTests.cs#L126)

The case is the Mun from 5000 m at 50 m/s down (1.63 m/s^2, 5 of thrust). The
ground comes in (-50 + sqrt(2500 + 2 \* 1.63 \* 5000)) / 1.63 = 53.4 s. The burn
lights in 38.4 s, at 1880 m and 112.6 m/s, from where the fall would take
15.1 s more. The tick stands at those 15.1 s: the time to impact the
gauge shows as the moment to brake comes. With the countdown at the speed
now (92.6 s) it stood at zero.

### method `ReDefinition.Tests.GaugeReadingTests.TheScalesDoNotMoveWithTheLimits`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GaugeReadingTests.cs#L141)

The same time to impact stands at the same place, whatever the limit.

### method `ReDefinition.Tests.GaugeReadingTests.ClosingAgainstTheSafeSpeed`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GaugeReadingTests.cs#L152)

Closing on a target, the tick stands at the safe speed, a hundredth of the distance per second but at
least 0.2 m/s. The level is caution above it and warning beyond one and a half times it. An empty arc means
moving away.

### method `ReDefinition.Tests.GaugeReadingTests.TheBurnCountsDownThenRunsOut`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GaugeReadingTests.cs#L168)

Before a burn the arc counts down the time to it, caution in the last ten seconds; during it, the
delta-v left as a share of what the burn started with, caution in the last tenth.

### method `ReDefinition.Tests.GaugeReadingTests.TheAngleOfAttackAgainstTheStall`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GaugeReadingTests.cs#L183)

The angle of attack fills the arc from 0 to 40 degrees either way: caution from four fifths of the
stall angle, warning beyond it, the warning band starting at the stall.

### method `ReDefinition.Tests.GaugeReadingTests.BandsLieOnTheScale`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GaugeReadingTests.cs#L194)

Every band lies on the scale, from its lower to its upper end.

