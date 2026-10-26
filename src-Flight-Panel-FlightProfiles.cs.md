# src/Flight/Panel/FlightProfiles.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs)

### enum `ReDefinition.Flight.Panel.PanelSituation`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L10)

The situations the flight panel has a profile for, and switches to by itself.

### enum member `ReDefinition.Flight.Panel.PanelSituation.Ascent`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L13)

The situations FlightProfiles.Classify tells apart, each with its built-in profile.

### enum member `ReDefinition.Flight.Panel.PanelSituation.Orbit`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L14)

(with the comment of the run above)

### enum member `ReDefinition.Flight.Panel.PanelSituation.Rendezvous`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L15)

(with the comment of the run above)

### enum member `ReDefinition.Flight.Panel.PanelSituation.Landing`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L16)

(with the comment of the run above)

### enum member `ReDefinition.Flight.Panel.PanelSituation.Docking`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L17)

(with the comment of the run above)

### enum member `ReDefinition.Flight.Panel.PanelSituation.Air`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L18)

(with the comment of the run above)

### enum member `ReDefinition.Flight.Panel.PanelSituation.Manual`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L20)

A profile of the player's own, shown only when picked.

### class `ReDefinition.Flight.Panel.FlightProfile`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L25)

A set of readouts the flight panel shows together (ReadoutCatalog), under a
tab of its own; for one situation, which the panel switches to by itself.

### field `ReDefinition.Flight.Panel.FlightProfile.Name`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L28)

Its name on the tab; its situation; the readouts' keys, in the order shown.

### field `ReDefinition.Flight.Panel.FlightProfile.Situation`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightProfile.Keys`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L30)

(with the comment of the run above)

### property `ReDefinition.Flight.Panel.FlightProfile.Builtin`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L34)

One of the six ReDefinition ships, one per situation: never deleted, so
that the panel always has a profile to switch to.

### class `ReDefinition.Flight.Panel.FlightProfiles`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L44)

The flight panel's profiles as the player keeps them, in
PluginData/flightpanel.cfg, for every save; the defaults where there is no
file. A key the catalogue no longer has is dropped as it loads, and a
situation's profile missing from the file comes back as shipped.

### constant `ReDefinition.Flight.Panel.FlightProfiles.RootName`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L47)

The file's node that holds the profiles.

### method `ReDefinition.Flight.Panel.FlightProfiles.Defaults`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L50)

The six built-in profiles, as shipped.

### method `ReDefinition.Flight.Panel.FlightProfiles.Make(string,PanelSituation,string[])`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L67)

A profile of those readouts.

### field `ReDefinition.Flight.Panel.FlightProfiles.current`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L75)

The profiles, loaded on first use.

### property `ReDefinition.Flight.Panel.FlightProfiles.Current`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L78)

The profiles as the panel shows them, loaded from the file on first use.

### property `ReDefinition.Flight.Panel.FlightProfiles.Path`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L88)

Where the profiles are kept.

### method `ReDefinition.Flight.Panel.FlightProfiles.Load`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L95)

The profiles from the file, keys the catalogue does not have dropped, and each situation's missing profile back
as shipped.

### method `ReDefinition.Flight.Panel.FlightProfiles.Save`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L125)

Writes the profiles to the file.

### method `ReDefinition.Flight.Panel.FlightProfiles.TryParse(string,PanelSituation)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L144)

The situation by its name, any case; false where the text names none.

### struct `ReDefinition.Flight.Panel.FlightProfiles.Facts`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L160)

What the situation is worked out from.

### field `ReDefinition.Flight.Panel.FlightProfiles.Facts.Grounded`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L163)

On the ground, landed, splashed or waiting on the launch site.

### field `ReDefinition.Flight.Panel.FlightProfiles.Facts.Orbital`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L165)

In orbit or escaping (Vessel.Situations ORBITING, ESCAPING).

### field `ReDefinition.Flight.Panel.FlightProfiles.Facts.Flying`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L167)

In the air (Vessel.Situations FLYING).

### field `ReDefinition.Flight.Panel.FlightProfiles.Facts.Winged`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L169)

Wings enough to fly on (Wings); a target set.

### field `ReDefinition.Flight.Panel.FlightProfiles.Facts.Target`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L170)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightProfiles.Facts.Port`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L172)

How far the target's docking port is, in metres; NaN without one.

### field `ReDefinition.Flight.Panel.FlightProfiles.Facts.VerticalSpeed`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L174)

The vertical speed in m/s, up positive; the height over the ground in metres.

### field `ReDefinition.Flight.Panel.FlightProfiles.Facts.OverGround`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L175)

(with the comment of the run above)

### constant `ReDefinition.Flight.Panel.FlightProfiles.DockingEnter, DockingLeave`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L180)

Where a situation starts, and the wider bounds it keeps to once it is
on, so that a value about a bound does not switch back and forth.

### constant `ReDefinition.Flight.Panel.FlightProfiles.LandingEnterHeight, LandingLeaveHeight`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L181)

(with the comment of the run above)

### constant `ReDefinition.Flight.Panel.FlightProfiles.LandingEnterSpeed, LandingLeaveSpeed`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L182)

(with the comment of the run above)

### method `ReDefinition.Flight.Panel.FlightProfiles.Classify(Facts,PanelSituation?)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L193)

The situation the vessel is in, given the one before (null at first):
a docking port as the target within 2 km (kept to 2.5 km), docking; on
the ground, ascent; on wings in the air, flying; coming down faster than
5 m/s below 20 km over the ground without wings, landing, kept while it
sinks, hovers or climbs slower than 2 m/s below 25 km; in orbit, or
coming from there (a descent from orbit, above the landing's height),
rendezvous with a target and orbit without; else ascent, the climb and
the coast to a periapsis still under the ground included, past the
apoapsis too.

### method `ReDefinition.Flight.Panel.FlightProfiles.Read(Vessel)`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L209)

The facts of the vessel now.

### constant `ReDefinition.Flight.Panel.FlightProfiles.Hold`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L229)

The situation once it has held for a while: a new one takes over after
two seconds, so that a moment about a bound switches nothing. One for
the panel and the round gauge alike, followed for the active vessel,
afresh for another.

### field `ReDefinition.Flight.Panel.FlightProfiles.heldFor`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L230)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightProfiles.last`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L231)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightProfiles.held`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L232)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightProfiles.lastSince`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L233)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightProfiles.readFrame`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L234)

(with the comment of the run above)

### method `ReDefinition.Flight.Panel.FlightProfiles.Held(Vessel)`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L237)

The vessel's situation once held for Hold seconds; read once per frame.

### field `ReDefinition.Flight.Panel.FlightProfiles.wingedFor`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L261)

The vessel Winged last looked at, when, and what it found.

### field `ReDefinition.Flight.Panel.FlightProfiles.wingedAt`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L262)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightProfiles.winged`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L263)

(with the comment of the run above)

### method `ReDefinition.Flight.Panel.FlightProfiles.Winged(Vessel)`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L266)

Looked at once a second: the search goes through every part's modules.

### method `ReDefinition.Flight.Panel.FlightProfiles.Wings(Vessel)`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightProfiles.cs#L280)

Wings enough to fly on: the lift of its lifting surfaces that are no
control surfaces, pods or heat shields (ModuleLiftingSurface.
deflectionLiftCoeff: a basic fin 0.2, a wing panel 1 and more), at least 2
and at least 0.1 per tonne, so that a rocket's fins and a Mk2 fuselage do
not make it a plane.

