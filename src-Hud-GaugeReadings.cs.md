# src/Hud/GaugeReadings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs)

## class `ReDefinition.Hud.GaugeReading`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L22)

A value as the round gauge shows it. It holds its text (null for none) and where it
stands on the mode's scale (0 to 1). It holds its caution and warning bands on that
scale (from, to; null for none) and a limit's tick (NaN for none). Its level is 0 fine,
1 in the caution band, 2 in the warning band.

The gauge follows FAA AC 23.1311-1C for an electronic dial (9.4, 17.6, 22.7).
The digits and the arc give the same value, the arc on a scale fixed for the mode, so
that the margin to a limit shows at a glance. The limits are marks on the
scale, amber for caution and red for warning. A limit that moves with
the flight (the moment to brake, a safe closing speed) is a tick on it. The
arc is white while the value is fine, amber or red inside those bands. Where
the values span a wide range, the scale is logarithmic, as a vertical speed
indicator's is: fine near zero, compressed high up. The arc moves to a new
value within a fraction of a second.

### field `ReDefinition.Hud.GaugeReading.Text`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L25)

In the order the class's comment names them; Level 0, 1 or 2.

### field `ReDefinition.Hud.GaugeReading.Fill`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Hud.GaugeReading.Caution`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Hud.GaugeReading.Warning`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Hud.GaugeReading.Mark`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Hud.GaugeReading.Level`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L30)

(with the comment of the run above)

## struct `ReDefinition.Hud.EngineFuel`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L36)

One engine of a stage as the gauge counts it: the propellant it can reach,
now and with full tanks, in tonnes, and its full fuel flow in tonnes per
second.

### field `ReDefinition.Hud.EngineFuel.Name`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L39)

The part's name, for the log; the propellant now and full, in tonnes; the flow, in tonnes per second.

### field `ReDefinition.Hud.EngineFuel.Left`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Hud.EngineFuel.Full`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Hud.EngineFuel.Flow`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L42)

(with the comment of the run above)

### property `ReDefinition.Hud.EngineFuel.Seconds`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L45)

How long it burns on what it can reach, at full thrust.

## class `ReDefinition.Hud.GaugeReadings`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L55)

The round gauge's figures from plain numbers (RoundGauge reads them from
the game): what the digits say and where the arc stands, on scales that are
fixed for each figure. Free of Unity, tested (GaugeReadingTests) against a
simulated flight.

### field `ReDefinition.Hud.GaugeReadings.TenthToQuarter`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L59)

The bands that do not change, made once: a reading is made every frame.
Read only.

### field `ReDefinition.Hud.GaugeReadings.LastTenth`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Hud.GaugeReadings.LastTenSeconds`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L61)

(with the comment of the run above)

### method `ReDefinition.Hud.GaugeReadings.TimeScale(double)`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L65)

Seconds on a logarithmic scale up to ten minutes: a minute at 64 %, ten
seconds at 37 %.

### method `ReDefinition.Hud.GaugeReadings.SpeedScale(double)`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L72)

Metres per second on a logarithmic scale up to 100 m/s: 1 m/s at 35 %,
10 m/s at 67 %.

### method `ReDefinition.Hud.GaugeReadings.Timed(IList<EngineFuel>,double)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L80)

Which of a stage's engines its burn time is counted for: the one whose
own time left is nearest to it; -1 for none. A stage that ends as its
boosters burn out is timed by them, not by the core that burns on.

### method `ReDefinition.Hud.GaugeReadings.Stage(IList<EngineFuel>,double)`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L99)

The stage's burn time left at full thrust. The scale: the tanks of the
engine that time is counted for, empty to full as built, so that the arc
runs out with the digits. Caution below a quarter, warning below a
tenth.

### method `ReDefinition.Hud.GaugeReadings.Countdown(double)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L116)

Before a burn: the time until it starts, on the time scale; caution in
the last ten seconds.

### method `ReDefinition.Hud.GaugeReadings.Burning(double,double)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L129)

During a burn: the delta-v left, against what the node asked for as the
burn started; caution in the last tenth.

### method `ReDefinition.Hud.GaugeReadings.Impact(double,double)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L145)

The time until the vessel's path meets the ground, on the time scale.
The limit, where `countdown` to the last moment to brake is known: the
time to impact left at that moment, a tick with the warning band below
it and caution a third above.

### method `ReDefinition.Hud.GaugeReadings.SafeClosing(double)`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L159)

A safe speed to close at from `distance`: a hundredth of it per second,
at least 0.2 m/s.

### method `ReDefinition.Hud.GaugeReadings.Closing(double,double)`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L167)

How fast the vessel closes on its target, on the speed scale. The limit:
the safe speed for the distance, a tick; caution up to one and a half
times it, warning beyond.

### constant `ReDefinition.Hud.GaugeReadings.AttackScale`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L184)

The angle of attack, either way, from 0 to 40 degrees. The limit: the
angle where the wings give the most lift, warning beyond it, caution
from four fifths of it.

### method `ReDefinition.Hud.GaugeReadings.Attack(double,double)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/GaugeReadings.cs#L187)

The angle of attack against `stall`, the wings' angle of most lift, in degrees.

