# src/Flight/AutoAltimeter.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AutoAltimeter.cs)

### class `ReDefinition.Flight.AutoAltimeter`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AutoAltimeter.cs#L15)

The altimeter switches itself between the height above sea level and above
the ground, while the setting says so (OwnSettings.AutoAltimeter): to the
ground's below Low metres over it and on the ground, back to the sea's above
High, and between them it stays, so that it does not flicker at the edge.
KSP's own button switches it as before (AltitudeTumbler.ChangeAltimeterMode);
a mode set by hand stays until the rule would switch by itself again. KSP's
AltitudeTumbler.SetModeTumbler sets the mode, turns the drum that shows it and
keeps it with the vessel (Vessel.altimeterDisplayState); decompiled.

### constant `ReDefinition.Flight.AutoAltimeter.Low`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AutoAltimeter.cs#L20)

In metres over the ground: the ground's height below Low, the sea's above High; and how often, in seconds, the
rule is checked.

### constant `ReDefinition.Flight.AutoAltimeter.High`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AutoAltimeter.cs#L21)

(with the comment of the run above)

### constant `ReDefinition.Flight.AutoAltimeter.Interval`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AutoAltimeter.cs#L22)

(with the comment of the run above)

### field `ReDefinition.Flight.AutoAltimeter.next`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AutoAltimeter.cs#L25)

When the rule is checked next, and the vessel it was last checked for.

### field `ReDefinition.Flight.AutoAltimeter.vessel`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AutoAltimeter.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Flight.AutoAltimeter.wanted`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AutoAltimeter.cs#L28)

What the rule wants now, and what was last set here; unknown at first.

### field `ReDefinition.Flight.AutoAltimeter.set`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AutoAltimeter.cs#L29)

(with the comment of the run above)

### method `ReDefinition.Flight.AutoAltimeter.Update`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AutoAltimeter.cs#L33)

Every Interval: the altimeter set as the rule wants, unless the player set it by hand since and the rule has not
changed its mind.

### method `ReDefinition.Flight.AutoAltimeter.Rule(bool,double,AltimeterDisplayState)`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AutoAltimeter.cs#L65)

Above the ground below Low and on it, above the sea over High, and between
them what it was; above the sea where nothing was decided yet.

