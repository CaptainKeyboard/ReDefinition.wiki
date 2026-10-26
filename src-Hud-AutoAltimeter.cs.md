# src/Hud/AutoAltimeter.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AutoAltimeter.cs)

## class `ReDefinition.Hud.AutoAltimeter`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AutoAltimeter.cs#L15)

The altimeter switches itself between the height above sea level and above
the ground, while the setting says so (OwnSettings.AutoAltimeter). It switches to the
ground's below Low metres over it and on the ground, and back to the sea's above
High. Between them it stays, so that it does not flicker at the edge.
KSP's own button switches it as before (AltitudeTumbler.ChangeAltimeterMode);
a mode set by hand stays until the rule would switch by itself again. KSP's
AltitudeTumbler.SetModeTumbler sets the mode, turns the drum that shows it and
keeps it with the vessel (Vessel.altimeterDisplayState); decompiled.

### constant `ReDefinition.Hud.AutoAltimeter.Low`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AutoAltimeter.cs#L20)

In metres over the ground: the ground's height below Low, the sea's above High; and how often, in seconds, the
rule is checked.

### constant `ReDefinition.Hud.AutoAltimeter.High`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AutoAltimeter.cs#L21)

(with the comment of the run above)

### constant `ReDefinition.Hud.AutoAltimeter.Interval`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AutoAltimeter.cs#L22)

(with the comment of the run above)

### field `ReDefinition.Hud.AutoAltimeter.next`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AutoAltimeter.cs#L25)

When the rule is checked next, and the vessel it was last checked for.

### field `ReDefinition.Hud.AutoAltimeter.vessel`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AutoAltimeter.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Hud.AutoAltimeter.wanted`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AutoAltimeter.cs#L28)

What the rule wants now, and what was last set here; unknown at first.

### field `ReDefinition.Hud.AutoAltimeter.set`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AutoAltimeter.cs#L29)

(with the comment of the run above)

### method `ReDefinition.Hud.AutoAltimeter.Update`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AutoAltimeter.cs#L33)

Every Interval: the altimeter set as the rule wants, unless the player set it by hand since and the rule has not
changed its mind.

### method `ReDefinition.Hud.AutoAltimeter.Rule(bool,double,AltimeterDisplayState)`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AutoAltimeter.cs#L65)

Above the ground below Low and on it, above the sea over High, and between
them what it was; above the sea where nothing was decided yet.

