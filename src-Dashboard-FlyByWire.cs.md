# src/Dashboard/FlyByWire.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs)

## class `ReDefinition.Dashboard.FlyByWire`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L17)

&lt;summary&gt;
Steers the active vessel from a dashboard, in two ways.
Rates add pitch, yaw and roll to the player's own input, as keys would.
A target attitude, direction and roll, makes the vessel turn there and stay (dragging the
navball; the roll buttons turn the target about its own axis).
With a target altitude the turn is spread over the climb or descent to that altitude,
linearly, as an S-curve, or (auto) as MechJeb's classic gravity turn.
Rates have to be repeated while a finger is down and run out after &lt;see cref="HoldSeconds"/&gt;,
so a dropped connection never leaves the controls deflected. A target is held until the
player steers with the keyboard or a joystick, the vessel changes, or the dashboard resets it.
&lt;/summary&gt;

### constant `ReDefinition.Dashboard.FlyByWire.HoldSeconds`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L20)

How long a rate or a roll-button press holds without being repeated.

### constant `ReDefinition.Dashboard.FlyByWire.PitchSign`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L23)

KSP's pitch axis, checked in the game: positive raises the nose, like a nose-up input.

### constant `ReDefinition.Dashboard.FlyByWire.MAX_RATE`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L28)

The most the turn to a target turns, 20 degrees per second in radians. The turn runs in two
loops, as MechJeb and KSP's SAS do it in principle: Wanted works out the turning speed and
Command brings the vessel to it.

### constant `ReDefinition.Dashboard.FlyByWire.BRAKE`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L29)

share of the vessel's alpha planned for braking

### constant `ReDefinition.Dashboard.FlyByWire.SETTLE`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L30)

seconds: near the target the error is closed over this time

### constant `ReDefinition.Dashboard.FlyByWire.RESPONSE`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L31)

seconds in which the input brings the turning speed to the wanted one

### constant `ReDefinition.Dashboard.FlyByWire.INTEGRAL`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L32)

seconds in which a steady lag adds as much again through the integral part

### constant `ReDefinition.Dashboard.FlyByWire.MIN_ALPHA`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L33)

radians per second squared, when nothing is known

### constant `ReDefinition.Dashboard.FlyByWire.ALPHA_EVERY`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L34)

seconds between readings of the vessel's torque

### constant `ReDefinition.Dashboard.FlyByWire.ROLL_RATE`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L36)

How fast the roll buttons turn the target about its axis, in radians per second.

### constant `ReDefinition.Dashboard.FlyByWire.KEEP_WAY_ROUND`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L38)

Further than this from the aim, the nose keeps the way round it has taken.

### constant `ReDefinition.Dashboard.FlyByWire.PLAYER_INPUT`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L41)

Player input above this on pitch, yaw or roll takes the target away (below it is a
joystick's resting noise).

### field `ReDefinition.Dashboard.FlyByWire.pitch, yaw, roll, until`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L45)

The rates last set and when they run out (Time.realtimeSinceStartup), and the vessel whose
OnFlyByWire carries Apply.

### field `ReDefinition.Dashboard.FlyByWire.attached`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FlyByWire.steering`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L50)

Whether a target attitude is held (target, targetTop), with the roll buttons' direction and their
end, the turn's state, the vessel's alpha and when it was read.

### field `ReDefinition.Dashboard.FlyByWire.armed`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L52)

Paused, a target can be set and adjusted but is not steered to; play starts the turn.

### field `ReDefinition.Dashboard.FlyByWire.target, targetTop`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L53)

north, east, up: the target's nose and its top

### field `ReDefinition.Dashboard.FlyByWire.rollDir`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FlyByWire.rollUntil`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FlyByWire.turn`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FlyByWire.alpha`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L57)

pitch, roll, yaw: as Alpha last read it, every ALPHA\_EVERY

### field `ReDefinition.Dashboard.FlyByWire.alphaAt`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FlyByWire.altitudeSet, spreading`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L62)

The target altitude, and the turn spread over the way there: it started at startAttitude
(north, east, up) and at startAltitude.

### field `ReDefinition.Dashboard.FlyByWire.targetAltitude, startAltitude`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FlyByWire.startAttitude`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L64)

(with the comment of the run above)

### enum member `ReDefinition.Dashboard.FlyByWire.Curve.Linear`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L72)

(with the comment of the run above)

### enum member `ReDefinition.Dashboard.FlyByWire.Curve.S`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L72)

(with the comment of the run above)

### enum member `ReDefinition.Dashboard.FlyByWire.Curve.Auto`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FlyByWire.curve`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L73)

the shape chosen, the S-curve until the dashboard picks another

### constant `ReDefinition.Dashboard.FlyByWire.AUTO_SHAPE`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L74)

the power the share of the way climbed is raised to

### constant `ReDefinition.Dashboard.FlyByWire.AUTO_TURN_START_SHARE, AUTO_TURN_START_SPEED`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L75)

m/s, MechJeb's 18.5^3 / 64

### constant `ReDefinition.Dashboard.FlyByWire.AUTO_TURN_END_SHARE`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L76)

(with the comment of the run above)

### constant `ReDefinition.Dashboard.FlyByWire.AUTO_VACUUM_START`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L77)

metres climbed first on an airless body

### constant `ReDefinition.Dashboard.FlyByWire.Q_ALPHA`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L78)

Pa \* rad, MechJeb's limit on dynamic pressure times angle of attack

### constant `ReDefinition.Dashboard.FlyByWire.AOA_UP`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L81)

Above the prograde the nose may go this many times further: a climb that has gone flatter
than the curve has to be pulled up again, or it would follow its prograde to the horizon.

### field `ReDefinition.Dashboard.FlyByWire.autoTurnStart`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L83)

Where the turn left the straight climb, or NaN while still climbing straight.

### method `ReDefinition.Dashboard.FlyByWire.Set(float,float,float)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L86)

&lt;summary&gt;Values from -1 to 1. Pitch up, yaw right and roll right are positive.&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.Release`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L95)

Ends the rates at once (v.fbwOff); a target attitude stays.

### method `ReDefinition.Dashboard.FlyByWire.SteerTo(Vector3d,Vector3d)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L103)

&lt;summary&gt;Turn to this attitude: the nose to t, the top to top (both north, east, up). With a
target altitude set, the turn is spread from where the steering points now (or, without a
target, from the vessel's attitude) over the way from the present altitude.&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.Restart`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L119)

The spread turn starts again here: from the attitude aimed at now, at the present altitude.
Called before the target or the target altitude changes, so the turn goes on from where it
is instead of from where an earlier one began.

### method `ReDefinition.Dashboard.FlyByWire.Aim(Vessel,Vector3d,Vector3d)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L135)

What the steering points at now (north, east, up): the target, or with a target altitude the
part of the turn that belongs to the altitude reached.

### method `ReDefinition.Dashboard.FlyByWire.AutoTurn(Vessel)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L151)

Auto's share of the turn done: none while climbing straight, then MechJeb's curve.

### method `ReDefinition.Dashboard.FlyByWire.AutoAltitude(Vessel)`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L169)

Auto's target altitude where none is set, when the vessel is below it (in an atmosphere) or
on the ground (without one); higher up the turn is done at once, as without an altitude.

### method `ReDefinition.Dashboard.FlyByWire.KeepNearPrograde(Vessel,Vector3d,Vector3d)`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L184)

In the atmosphere a nose far off the airflow costs speed and can flip the vessel: the aim
stays within Q\_ALPHA / dynamic pressure of the surface prograde, as MechJeb keeps it. Above
the prograde it may go further, so a climb gone too flat is pulled up again.

### method `ReDefinition.Dashboard.FlyByWire.SteerRoll(double)`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L202)

&lt;summary&gt;While repeated, turn the target about its axis: 1 rolls right, -1 left. Without a
target the vessel's present attitude becomes one.&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.SteerLetGo`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L217)

&lt;summary&gt;The finger is off the ball. The target stays: nothing to do.&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.SetAltitude(double)`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L222)

&lt;summary&gt;The altitude above sea level by which the turn to the target is to be done.&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.SetSCurve(bool)`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L233)

&lt;summary&gt;The turn is spread as an S-curve (slow, faster, slow) or linearly.&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.SetCurve(string)`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L239)

&lt;summary&gt;"linear", "s" or "auto".&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.SetCurve(Curve)`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L245)

Changes the shape; a turn under way starts again from where it is, so it does not jump.

### method `ReDefinition.Dashboard.FlyByWire.SetArmed(bool)`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L254)

&lt;summary&gt;Play (true) steers to the target; pause (false) only holds it, to be adjusted.&lt;/summary&gt;

### property `ReDefinition.Dashboard.FlyByWire.Armed`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L263)

n.steerArmed: whether play is on, the vessel steered to the target rather than it only held.

### method `ReDefinition.Dashboard.FlyByWire.Reset`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L266)

Drops the target and the target altitude (v.steerReset, and on a change of vessel).

### property `ReDefinition.Dashboard.FlyByWire.Target`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L274)

&lt;summary&gt;The direction the vessel is turning to (north, east, up), or null.&lt;/summary&gt;

### property `ReDefinition.Dashboard.FlyByWire.TargetTop`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L280)

&lt;summary&gt;Where the vessel's top will point there (north, east, up), or null.&lt;/summary&gt;

### property `ReDefinition.Dashboard.FlyByWire.TargetAltitude`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L286)

&lt;summary&gt;The target altitude in metres, or null.&lt;/summary&gt;

### property `ReDefinition.Dashboard.FlyByWire.SCurve`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L292)

n.steerSCurve: whether the turn is spread as an S-curve.

### property `ReDefinition.Dashboard.FlyByWire.CurveName`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L295)

n.steerCurve: the shape's name as SetCurve(string) takes it, "linear", "s" or "auto".

### method `ReDefinition.Dashboard.FlyByWire.Follow(Vessel)`

[line 298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L298)

&lt;summary&gt;Keeps the callback on the vessel the player flies. Called every frame.&lt;/summary&gt;

### method `ReDefinition.Dashboard.FlyByWire.Apply(FlightCtrlState)`

[line 313](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L313)

The vessel's OnFlyByWire, each physics step: steers to the target, then adds the rates while they hold.

### method `ReDefinition.Dashboard.FlyByWire.Present(Vessel,Vector3d,Vector3d)`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L324)

The vessel's nose and top as north, east, up.

### method `ReDefinition.Dashboard.FlyByWire.Steer(FlightCtrlState)`

[line 336](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L336)

One step of the turn to the target: rolls the target while a roll button holds; unless paused, it gives
the target up where the player steers and otherwise sets pitch, yaw and roll from Inputs.

### field `ReDefinition.Dashboard.FlyByWire.Turn.HaveLast`

[line 386](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L386)

whether the fields below hold a previous frame

### field `ReDefinition.Dashboard.FlyByWire.Turn.Nose, Right, Top, Spin, Axis`

[line 387](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L387)

the axes last frame, the turning speed, the nose's axis

### field `ReDefinition.Dashboard.FlyByWire.Turn.Roll, PitchI, YawI, RollI`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L388)

the roll error last frame and each axis's integral part

### method `ReDefinition.Dashboard.FlyByWire.Turn.Clear`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L391)

Forgets the last frame, the turning speed and the integral parts, for a turn that starts anew.

### method `ReDefinition.Dashboard.FlyByWire.Inputs(Turn,Vector3d,Vector3d,Vector3d,Vector3d,Vector3d,Vector3d,double)`

[line 403](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L403)

The input on pitch, yaw and roll (x, y, z), each -1 to 1. It turns a vessel with these axes
(nose, right, top) to the aim and its top, all in one frame. `alpha` is per axis as Alpha gives
it (pitch, roll, yaw). Positive pitch raises the nose towards the top, positive yaw turns it
right, positive roll turns the top right. Free of Unity, tested.

### method `ReDefinition.Dashboard.FlyByWire.Wanted(double,double)`

[line 459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L459)

The turning speed wanted towards the target from an error (radians) at the vessel's alpha
about that axis. It is what the vessel can still brake from before the target:
sqrt(2 \* BRAKE \* alpha \* error), where alpha is how fast the vessel can change its turning
speed about that axis (its torque over its moment of inertia). Near the target it is
error / SETTLE instead, at most MAX\_RATE. The nose turns along the shortest way to the
target's, a great circle about the axis square to both. The vessel rolls about the nose by
itself, so the one never bends the other's way.

### method `ReDefinition.Dashboard.FlyByWire.Command(double,double,double,double,double,double)`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L472)

Input for one axis from the turning speed wanted about it and the one it has (radians per
second), at the vessel's alpha about it, and the change of turning speed it needs besides
(radians per second squared). Positive input speeds the turn up. This is the second loop of
the turn: per axis of the vessel, the input brings its turning speed (Vessel.angularVelocityD)
to the wanted one within RESPONSE seconds, at the vessel's alpha. An integral part, over
INTEGRAL seconds, grows while the vessel lags behind, so steady drag or an off-centre thrust
cannot hold it short of the target.

### method `ReDefinition.Dashboard.FlyByWire.Alpha(Vessel)`

[line 485](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L485)

How fast the vessel can change its turning speed on each axis (pitch, roll, yaw), from the
torque its parts can give (reaction wheels, gimbals, RCS, control surfaces) over its moment
of inertia. Half the average of the two directions, as aerodynamics and thrust vary.

### method `ReDefinition.Dashboard.FlyByWire.Continue(double,double)`

[line 508](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L508)

An error near 180 degrees would flip between turning one way and the other with every small
movement, so the vessel hardly starts. The error is kept continuous instead: once a way round
is taken it is kept, up to 270 degrees, and only beyond that measured afresh.

### method `ReDefinition.Dashboard.FlyByWire.Wrap(double)`

[line 515](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L515)

An angle difference brought into -pi..pi.

### method `ReDefinition.Dashboard.FlyByWire.Clamp(double)`

[line 523](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L523)

A control input held within -1 to 1.

## enum `ReDefinition.Dashboard.FlyByWire.Curve`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L72)

How the turn is spread over the way to the target altitude. Auto climbs as MechJeb's classic
ascent with its automatic turn does. It goes straight up until 5 % of the atmosphere's height
or about 99 m/s, then the pitch falls with ((altitude - turn start) / (turn end - turn start))^0.4.
The turn ends at 85 % of the atmosphere's height or the target altitude if lower.
The nose stays within 2000 Pa\*rad / dynamic pressure of the surface prograde (MechJeb's
Q-alpha limit). Going down it is the S-curve.

## class `ReDefinition.Dashboard.FlyByWire.Turn`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs#L384)

What the turn keeps from frame to frame: the vessel's axes and its turning speed worked out
from them, the axis the nose turns about, the roll error, the integral parts.

