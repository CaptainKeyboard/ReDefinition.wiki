# src/Hud/Readouts/ReadoutCatalog.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs)

## class `ReDefinition.Hud.Readouts.Readout`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L13)

One value the flight panel can show (HUD, docs/player/flight-panel.md). A readout
has a key, which profiles name, and a title in capitals, as KSP's maneuver panel
titles its fields. It has the group it is listed under. It has a value, and a second one
where it has two, such as a height and the time until it. It also says when it applies
(a target for the rendezvous values, a docking port for the docking ones).

### field `ReDefinition.Hud.Readouts.Readout.Key`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L17)

As the class's comment names them: the key, the title, the group, the value, the second value (null for none),
and when it applies (null for always).

### field `ReDefinition.Hud.Readouts.Readout.Title`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Hud.Readouts.Readout.Group`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Hud.Readouts.Readout.Value`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Hud.Readouts.Readout.Second`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Hud.Readouts.Readout.Applies`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L22)

(with the comment of the run above)

### property `ReDefinition.Hud.Readouts.Readout.Paired`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L25)

Whether it shows two values.

## class `ReDefinition.Hud.Readouts.ReadoutCatalog`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L32)

Every value the flight panel can show, grouped as players look for them.

### constant `ReDefinition.Hud.Readouts.ReadoutCatalog.Orbit`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L35)

The names of the groups the readouts are listed under.

### constant `ReDefinition.Hud.Readouts.ReadoutCatalog.Surface`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Hud.Readouts.ReadoutCatalog.Vessel`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L37)

(with the comment of the run above)

### constant `ReDefinition.Hud.Readouts.ReadoutCatalog.Air`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L38)

(with the comment of the run above)

### constant `ReDefinition.Hud.Readouts.ReadoutCatalog.Rendezvous`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L39)

(with the comment of the run above)

### constant `ReDefinition.Hud.Readouts.ReadoutCatalog.Docking`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Hud.Readouts.ReadoutCatalog.Groups`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L43)

The groups in the order they are listed.

### field `ReDefinition.Hud.Readouts.ReadoutCatalog.Invariant`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L46)

Every number in the invariant culture.

### field `ReDefinition.Hud.Readouts.ReadoutCatalog.All`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L49)

Every readout, in the order of their groups.

### method `ReDefinition.Hud.Readouts.ReadoutCatalog.HasTarget(ReadoutFrame)`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L327)

Whether the vessel has a target with an orbit.

### method `ReDefinition.Hud.Readouts.ReadoutCatalog.HasPort(ReadoutFrame)`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L333)

Whether the target is a docking port and the vessel has a control point.

### method `ReDefinition.Hud.Readouts.ReadoutCatalog.Ratio(double,ReadoutFrame)`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L339)

`thrust` against the vessel's weight where it is, to two places; "-" where it weighs nothing.

### method `ReDefinition.Hud.Readouts.ReadoutCatalog.RelativeNode(ReadoutFrame,bool)`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L347)

The countdown to the vessel's ascending or descending node with the target's plane, from the orbit round the
target's body (Mutual); "-" where there is none.

### method `ReDefinition.Hud.Readouts.ReadoutCatalog.Find(string)`

[line 356](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs#L356)

The readout with that key; null where there is none.

