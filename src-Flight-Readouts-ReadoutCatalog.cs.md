# src/Flight/Readouts/ReadoutCatalog.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs)

### class `ReDefinition.Flight.Readouts.Readout`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L13)

One value the flight panel can show (HUD, docs/player/flight-panel.md): its
key, which profiles name; its title in capitals, as KSP's maneuver panel
titles its fields; the group it is listed under; its value, and a second one
where it has two, such as a height and the time until it; and when it applies
(a target for the rendezvous values, a docking port for the docking ones).

### field `ReDefinition.Flight.Readouts.Readout.Key`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L17)

As the class's comment names them: the key, the title, the group, the value, the second value (null for none),
and when it applies (null for always).

### field `ReDefinition.Flight.Readouts.Readout.Title`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Flight.Readouts.Readout.Group`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Flight.Readouts.Readout.Value`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Flight.Readouts.Readout.Second`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Flight.Readouts.Readout.Applies`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L22)

(with the comment of the run above)

### property `ReDefinition.Flight.Readouts.Readout.Paired`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L25)

Whether it shows two values.

### class `ReDefinition.Flight.Readouts.ReadoutCatalog`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L32)

Every value the flight panel can show, grouped as players look for them.

### constant `ReDefinition.Flight.Readouts.ReadoutCatalog.Orbit`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L35)

The names of the groups the readouts are listed under.

### constant `ReDefinition.Flight.Readouts.ReadoutCatalog.Surface`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Flight.Readouts.ReadoutCatalog.Vessel`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L37)

(with the comment of the run above)

### constant `ReDefinition.Flight.Readouts.ReadoutCatalog.Air`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L38)

(with the comment of the run above)

### constant `ReDefinition.Flight.Readouts.ReadoutCatalog.Rendezvous`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L39)

(with the comment of the run above)

### constant `ReDefinition.Flight.Readouts.ReadoutCatalog.Docking`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Flight.Readouts.ReadoutCatalog.Groups`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L43)

The groups in the order they are listed.

### field `ReDefinition.Flight.Readouts.ReadoutCatalog.Invariant`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L46)

Every number in the invariant culture.

### field `ReDefinition.Flight.Readouts.ReadoutCatalog.All`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L49)

Every readout, in the order of their groups.

### method `ReDefinition.Flight.Readouts.ReadoutCatalog.HasTarget(ReadoutFrame)`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L327)

Whether the vessel has a target with an orbit.

### method `ReDefinition.Flight.Readouts.ReadoutCatalog.HasPort(ReadoutFrame)`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L333)

Whether the target is a docking port and the vessel has a control point.

### method `ReDefinition.Flight.Readouts.ReadoutCatalog.Ratio(double,ReadoutFrame)`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L339)

`thrust` against the vessel's weight where it is, to two places; "-" where it weighs nothing.

### method `ReDefinition.Flight.Readouts.ReadoutCatalog.RelativeNode(ReadoutFrame,bool)`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L347)

The countdown to the vessel's ascending or descending node with the target's plane, from the orbit round the
target's body (Mutual); "-" where there is none.

### method `ReDefinition.Flight.Readouts.ReadoutCatalog.Find(string)`

[line 356](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutCatalog.cs#L356)

The readout with that key; null where there is none.

