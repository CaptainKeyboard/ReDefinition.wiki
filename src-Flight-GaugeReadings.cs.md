# src/Flight/GaugeReadings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs)

### class `ReDefinition.Flight.GaugeReading`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L12)

A value as the round gauge shows it: its text (null for none), where it
stands on the mode's scale (0 to 1), its caution and warning bands on that
scale (from, to; null for none), a limit's tick (NaN for none), and 0 fine,
1 in the caution band, 2 in the warning band.

### field `ReDefinition.Flight.GaugeReading.Text`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L15)

In the order the class's comment names them; Level 0, 1 or 2.

### field `ReDefinition.Flight.GaugeReading.Fill`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L16)

(with the comment of the run above)

### field `ReDefinition.Flight.GaugeReading.Caution`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Flight.GaugeReading.Warning`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Flight.GaugeReading.Mark`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Flight.GaugeReading.Level`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L20)

(with the comment of the run above)

### struct `ReDefinition.Flight.EngineFuel`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L26)

One engine of a stage as the gauge counts it: the propellant it can reach,
now and with full tanks, in tonnes, and its full fuel flow in tonnes per
second.

### field `ReDefinition.Flight.EngineFuel.Name`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L29)

The part's name, for the log; the propellant now and full, in tonnes; the flow, in tonnes per second.

### field `ReDefinition.Flight.EngineFuel.Left`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Flight.EngineFuel.Full`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Flight.EngineFuel.Flow`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L32)

(with the comment of the run above)

### property `ReDefinition.Flight.EngineFuel.Seconds`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L35)

How long it burns on what it can reach, at full thrust.

### class `ReDefinition.Flight.GaugeReadings`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L45)

The round gauge's figures from plain numbers (RoundGauge reads them from
the game): what the digits say and where the arc stands, on scales that are
fixed for each figure. Free of Unity, tested (GaugeReadingTests) against a
simulated flight.

### field `ReDefinition.Flight.GaugeReadings.TenthToQuarter`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L49)

The bands that do not change, made once: a reading is made every frame.
Read only.

### field `ReDefinition.Flight.GaugeReadings.LastTenth`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Flight.GaugeReadings.LastTenSeconds`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L51)

(with the comment of the run above)

### method `ReDefinition.Flight.GaugeReadings.TimeScale(double)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L55)

Seconds on a logarithmic scale up to ten minutes: a minute at 64 %, ten
seconds at 37 %.

### method `ReDefinition.Flight.GaugeReadings.SpeedScale(double)`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L62)

Metres per second on a logarithmic scale up to 100 m/s: 1 m/s at 35 %,
10 m/s at 67 %.

### method `ReDefinition.Flight.GaugeReadings.Timed(IList<EngineFuel>,double)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L70)

Which of a stage's engines its burn time is counted for: the one whose
own time left is nearest to it; -1 for none. A stage that ends as its
boosters burn out is timed by them, not by the core that burns on.

### method `ReDefinition.Flight.GaugeReadings.Stage(IList<EngineFuel>,double)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L89)

The stage's burn time left at full thrust. The scale: the tanks of the
engine that time is counted for, empty to full as built, so that the arc
runs out with the digits. Caution below a quarter, warning below a
tenth.

### method `ReDefinition.Flight.GaugeReadings.Countdown(double)`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L106)

Before a burn: the time until it starts, on the time scale; caution in
the last ten seconds.

### method `ReDefinition.Flight.GaugeReadings.Burning(double,double)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L119)

During a burn: the delta-v left, against what the node asked for as the
burn started; caution in the last tenth.

### method `ReDefinition.Flight.GaugeReadings.Impact(double,double)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L135)

The time until the vessel's path meets the ground, on the time scale.
The limit, where `countdown` to the last moment to brake is known: the
time to impact left at that moment, a tick with the warning band below
it and caution a third above.

### method `ReDefinition.Flight.GaugeReadings.SafeClosing(double)`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L149)

A safe speed to close at from `distance`: a hundredth of it per second,
at least 0.2 m/s.

### method `ReDefinition.Flight.GaugeReadings.Closing(double,double)`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L157)

How fast the vessel closes on its target, on the speed scale. The limit:
the safe speed for the distance, a tick; caution up to one and a half
times it, warning beyond.

### constant `ReDefinition.Flight.GaugeReadings.AttackScale`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L174)

The angle of attack, either way, from 0 to 40 degrees. The limit: the
angle where the wings give the most lift, warning beyond it, caution
from four fifths of it.

### method `ReDefinition.Flight.GaugeReadings.Attack(double,double)`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/GaugeReadings.cs#L177)

The angle of attack against `stall`, the wings' angle of most lift, in degrees.

