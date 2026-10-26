# src/Dashboard/FlyByWire.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs)

### class `ReDefinition.Dashboard.FlyByWire`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L19)

&lt;summary&gt;
Steering from a dashboard on the active vessel, in two ways:
&lt;list type="bullet"&gt;
&lt;item&gt;Rates: pitch, yaw and roll added to the player's own input, as keys would.&lt;/item&gt;
&lt;item&gt;A target attitude, direction and roll: the vessel turns there and stays (dragging the
navball; the roll buttons turn the target about its own axis). With a target altitude the
turn is spread over the climb or descent to that altitude, linearly, as an S-curve, or (auto)
as MechJeb's classic gravity turn.&lt;/item&gt;
&lt;/list&gt;
Rates have to be repeated while a finger is down and run out after &lt;see cref="HoldSeconds"/&gt;,
so a dropped connection never leaves the controls deflected. A target is held until the
player steers with the keyboard or a joystick, the vessel changes, or the dashboard resets it.
&lt;/summary&gt;

### constant `ReDefinition.Dashboard.FlyByWire.HoldSeconds`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L22)

How long a rate or a roll-button press holds without being repeated.

### constant `ReDefinition.Dashboard.FlyByWire.PitchSign`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L25)

KSP's pitch axis, checked in the game: positive raises the nose, like a nose-up input.

### constant `ReDefinition.Dashboard.FlyByWire.MAX_RATE`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L38)

The turn to a target, in two loops (as MechJeb and KSP's SAS do it in principle):
- The nose turns along the shortest way to the target's (a great circle, about the axis
square to both), the vessel rolls about the nose by itself; the one never bends the
other's way. The wanted turning speed is what the vessel can still brake from before
the target: sqrt(2 \* BRAKE \* alpha \* error), alpha being how fast the vessel can change
its turning speed about that axis (its torque over its moment of inertia). Near the
target it is error / SETTLE instead, at most MAX\_RATE.
- Per axis of the vessel, the input brings its turning speed (Vessel.angularVelocityD) to
the wanted one within RESPONSE seconds, at the vessel's alpha; an integral part (over
INTEGRAL seconds) grows while the vessel lags behind, so steady drag or an off-centre
thrust cannot hold it short of the target.

### constant `ReDefinition.Dashboard.FlyByWire.BRAKE`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L39)

share of the vessel's alpha planned for braking

### constant `ReDefinition.Dashboard.FlyByWire.SETTLE`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L40)

seconds: near the target the error is closed over this time

### constant `ReDefinition.Dashboard.FlyByWire.RESPONSE`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L41)

seconds in which the input brings the turning speed to the wanted one

### constant `ReDefinition.Dashboard.FlyByWire.INTEGRAL`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L42)

seconds in which a steady lag adds as much again through the integral part

### constant `ReDefinition.Dashboard.FlyByWire.MIN_ALPHA`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L43)

radians per second squared, when nothing is known

### constant `ReDefinition.Dashboard.FlyByWire.ALPHA_EVERY`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L44)

seconds between readings of the vessel's torque

### constant `ReDefinition.Dashboard.FlyByWire.ROLL_RATE`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L46)

How fast the roll buttons turn the target about its axis, in radians per second.

### constant `ReDefinition.Dashboard.FlyByWire.KEEP_WAY_ROUND`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L48)

Further than this from the aim, the nose keeps the way round it has taken.

### constant `ReDefinition.Dashboard.FlyByWire.PLAYER_INPUT`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L51)

Player input above this on pitch, yaw or roll takes the target away (below it is a
joystick's resting noise).

### field `ReDefinition.Dashboard.FlyByWire.pitch, yaw, roll, until`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L55)

The rates last set and when they run out (Time.realtimeSinceStartup), and the vessel whose
OnFlyByWire carries Apply.

### field `ReDefinition.Dashboard.FlyByWire.attached`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FlyByWire.steering`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L60)

Whether a target attitude is held (target, targetTop), with the roll buttons' direction and their
end, the turn's state, the vessel's alpha and when it was read.

### field `ReDefinition.Dashboard.FlyByWire.armed`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L62)

Paused, a target can be set and adjusted but is not steered to; play starts the turn.

### field `ReDefinition.Dashboard.FlyByWire.target, targetTop`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L63)

north, east, up: the target's nose and its top

### field `ReDefinition.Dashboard.FlyByWire.rollDir`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FlyByWire.rollUntil`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FlyByWire.turn`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FlyByWire.alpha`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L67)

pitch, roll, yaw: as Alpha last read it, every ALPHA\_EVERY

### field `ReDefinition.Dashboard.FlyByWire.alphaAt`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FlyByWire.altitudeSet, spreading`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L72)

The target altitude, and the turn spread over the way there: it started at startAttitude
(north, east, up) and at startAltitude.

### field `ReDefinition.Dashboard.FlyByWire.targetAltitude, startAltitude`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FlyByWire.startAttitude`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L74)

(with the comment of the run above)

### enum `ReDefinition.Dashboard.FlyByWire.Curve`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L82)

How the turn is spread over the way to the target altitude. Auto climbs as MechJeb's classic
ascent with its automatic turn does: straight up until 5 % of the atmosphere's height or about
99 m/s, then the pitch falls with ((altitude - turn start) / (turn end - turn start))^0.4,
the turn ending at 85 % of the atmosphere's height or the target altitude if lower; the nose
stays within 2000 Pa\*rad / dynamic pressure of the surface prograde (MechJeb's Q-alpha limit).
Going down it is the S-curve.

### enum member `ReDefinition.Dashboard.FlyByWire.Curve.Linear`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L82)

(with the comment of the run above)

### enum member `ReDefinition.Dashboard.FlyByWire.Curve.S`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L82)

(with the comment of the run above)

### enum member `ReDefinition.Dashboard.FlyByWire.Curve.Auto`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FlyByWire.curve`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L83)

the shape chosen, the S-curve until the dashboard picks another

### constant `ReDefinition.Dashboard.FlyByWire.AUTO_SHAPE`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L84)

the power the share of the way climbed is raised to

### constant `ReDefinition.Dashboard.FlyByWire.AUTO_TURN_START_SHARE, AUTO_TURN_START_SPEED`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L85)

m/s, MechJeb's 18.5^3 / 64

### constant `ReDefinition.Dashboard.FlyByWire.AUTO_TURN_END_SHARE`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L86)

(with the comment of the run above)

### constant `ReDefinition.Dashboard.FlyByWire.AUTO_VACUUM_START`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L87)

metres climbed first on an airless body

### constant `ReDefinition.Dashboard.FlyByWire.Q_ALPHA`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L88)

Pa \* rad, MechJeb's limit on dynamic pressure times angle of attack

### constant `ReDefinition.Dashboard.FlyByWire.AOA_UP`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L91)

Above the prograde the nose may go this many times further: a climb that has gone flatter
than the curve has to be pulled up again, or it would follow its prograde to the horizon.

### field `ReDefinition.Dashboard.FlyByWire.autoTurnStart`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L93)

Where the turn left the straight climb, or NaN while still climbing straight.

### method `ReDefinition.Dashboard.FlyByWire.Set(float,float,float)`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L96)

&lt;summary&gt;Values from -1 to 1. Pitch up, yaw right and roll right are positive.&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.Release`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L105)

Ends the rates at once (v.fbwOff); a target attitude stays.

### method `ReDefinition.Dashboard.FlyByWire.SteerTo(Vector3d,Vector3d)`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L113)

&lt;summary&gt;Turn to this attitude: the nose to t, the top to top (both north, east, up). With a
target altitude set, the turn is spread from where the steering points now (or, without a
target, from the vessel's attitude) over the way from the present altitude.&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.Restart`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L129)

The spread turn starts again here: from the attitude aimed at now, at the present altitude.
Called before the target or the target altitude changes, so the turn goes on from where it
is instead of from where an earlier one began.

### method `ReDefinition.Dashboard.FlyByWire.Aim(Vessel,Vector3d,Vector3d)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L145)

What the steering points at now (north, east, up): the target, or with a target altitude the
part of the turn that belongs to the altitude reached.

### method `ReDefinition.Dashboard.FlyByWire.AutoTurn(Vessel)`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L161)

Auto's share of the turn done: none while climbing straight, then MechJeb's curve.

### method `ReDefinition.Dashboard.FlyByWire.AutoAltitude(Vessel)`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L179)

Auto's target altitude where none is set, when the vessel is below it (in an atmosphere) or
on the ground (without one); higher up the turn is done at once, as without an altitude.

### method `ReDefinition.Dashboard.FlyByWire.KeepNearPrograde(Vessel,Vector3d,Vector3d)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L194)

In the atmosphere a nose far off the airflow costs speed and can flip the vessel: the aim
stays within Q\_ALPHA / dynamic pressure of the surface prograde, as MechJeb keeps it. Above
the prograde it may go further, so a climb gone too flat is pulled up again.

### method `ReDefinition.Dashboard.FlyByWire.SteerRoll(double)`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L212)

&lt;summary&gt;While repeated, turn the target about its axis: 1 rolls right, -1 left. Without a
target the vessel's present attitude becomes one.&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.SteerLetGo`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L227)

&lt;summary&gt;The finger is off the ball. The target stays: nothing to do.&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.SetAltitude(double)`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L232)

&lt;summary&gt;The altitude above sea level by which the turn to the target is to be done.&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.SetSCurve(bool)`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L243)

&lt;summary&gt;The turn is spread as an S-curve (slow, faster, slow) or linearly.&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.SetCurve(string)`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L249)

&lt;summary&gt;"linear", "s" or "auto".&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.SetCurve(Curve)`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L255)

Changes the shape; a turn under way starts again from where it is, so it does not jump.

### method `ReDefinition.Dashboard.FlyByWire.SetArmed(bool)`

[line 264](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L264)

&lt;summary&gt;Play (true) steers to the target; pause (false) only holds it, to be adjusted.&lt;/summary&gt;

### property `ReDefinition.Dashboard.FlyByWire.Armed`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L273)

n.steerArmed: whether play is on, the vessel steered to the target rather than it only held.

### method `ReDefinition.Dashboard.FlyByWire.Reset`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L276)

Drops the target and the target altitude (v.steerReset, and on a change of vessel).

### property `ReDefinition.Dashboard.FlyByWire.Target`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L284)

&lt;summary&gt;The direction the vessel is turning to (north, east, up), or null.&lt;/summary&gt;

### property `ReDefinition.Dashboard.FlyByWire.TargetTop`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L290)

&lt;summary&gt;Where the vessel's top will point there (north, east, up), or null.&lt;/summary&gt;

### property `ReDefinition.Dashboard.FlyByWire.TargetAltitude`

[line 296](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L296)

&lt;summary&gt;The target altitude in metres, or null.&lt;/summary&gt;

### property `ReDefinition.Dashboard.FlyByWire.SCurve`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L302)

n.steerSCurve: whether the turn is spread as an S-curve.

### property `ReDefinition.Dashboard.FlyByWire.CurveName`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L305)

n.steerCurve: the shape's name as SetCurve(string) takes it, "linear", "s" or "auto".

### method `ReDefinition.Dashboard.FlyByWire.Follow(Vessel)`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L308)

&lt;summary&gt;Keeps the callback on the vessel the player flies. Called every frame.&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.Apply(FlightCtrlState)`

[line 323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L323)

The vessel's OnFlyByWire, each physics step: steers to the target, then adds the rates while they hold.

### method `ReDefinition.Dashboard.FlyByWire.Present(Vessel,Vector3d,Vector3d)`

[line 334](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L334)

The vessel's nose and top as north, east, up.

### method `ReDefinition.Dashboard.FlyByWire.Steer(FlightCtrlState)`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L346)

One step of the turn to the target: rolls the target while a roll button holds, gives the target up
where the player steers, and otherwise sets pitch, yaw and roll from Inputs.

### class `ReDefinition.Dashboard.FlyByWire.Turn`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L394)

What the turn keeps from frame to frame: the vessel's axes and its turning speed worked out
from them, the axis the nose turns about, the roll error, the integral parts.

### field `ReDefinition.Dashboard.FlyByWire.Turn.HaveLast`

[line 396](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L396)

whether the fields below hold a previous frame

### field `ReDefinition.Dashboard.FlyByWire.Turn.Nose, Right, Top, Spin, Axis`

[line 397](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L397)

the axes last frame, the turning speed, the nose's axis

### field `ReDefinition.Dashboard.FlyByWire.Turn.Roll, PitchI, YawI, RollI`

[line 398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L398)

the roll error last frame and each axis's integral part

### method `ReDefinition.Dashboard.FlyByWire.Turn.Clear`

[line 401](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L401)

Forgets the last frame, the turning speed and the integral parts, for a turn that starts anew.

### method `ReDefinition.Dashboard.FlyByWire.Inputs(Turn,Vector3d,Vector3d,Vector3d,Vector3d,Vector3d,Vector3d,double)`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L413)

The input on pitch, yaw and roll (x, y, z), each -1 to 1, that turns a vessel with these axes
(nose, right, top) to the aim and its top, all in one frame; `alpha` per axis as Alpha gives
it (pitch, roll, yaw). Positive pitch raises the nose towards the top, positive yaw turns it
right, positive roll turns the top right. Free of Unity, tested.

### method `ReDefinition.Dashboard.FlyByWire.Wanted(double,double)`

[line 464](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L464)

The turning speed wanted towards the target from an error (radians) at the vessel's alpha
about that axis: what it can still brake from, near the target error / SETTLE.

### method `ReDefinition.Dashboard.FlyByWire.Command(double,double,double,double,double,double)`

[line 473](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L473)

Input for one axis from the turning speed wanted about it and the one it has (radians per
second), at the vessel's alpha about it, and the change of turning speed it needs besides
(radians per second squared). Positive input speeds the turn up.

### method `ReDefinition.Dashboard.FlyByWire.Alpha(Vessel)`

[line 486](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L486)

How fast the vessel can change its turning speed on each axis (pitch, roll, yaw), from the
torque its parts can give (reaction wheels, gimbals, RCS, control surfaces) over its moment
of inertia. Half the average of the two directions, as aerodynamics and thrust vary.

### method `ReDefinition.Dashboard.FlyByWire.Continue(double,double)`

[line 509](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L509)

An error near 180 degrees would flip between turning one way and the other with every small
movement, so the vessel hardly starts. The error is kept continuous instead: once a way round
is taken it is kept, up to 270 degrees, and only beyond that measured afresh.

### method `ReDefinition.Dashboard.FlyByWire.Wrap(double)`

[line 516](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L516)

An angle difference brought into -pi..pi.

### method `ReDefinition.Dashboard.FlyByWire.Clamp(double)`

[line 524](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L524)

A control input held within -1 to 1.

