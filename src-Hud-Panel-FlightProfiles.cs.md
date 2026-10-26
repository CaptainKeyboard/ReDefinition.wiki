# src/Hud/Panel/FlightProfiles.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs)

## enum `ReDefinition.Hud.Panel.PanelSituation`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L10)

The situations the flight panel has a profile for, and switches to by itself.

### enum member `ReDefinition.Hud.Panel.PanelSituation.Ascent`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L13)

The situations FlightProfiles.Classify tells apart, each with its built-in profile.

### enum member `ReDefinition.Hud.Panel.PanelSituation.Orbit`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L14)

(with the comment of the run above)

### enum member `ReDefinition.Hud.Panel.PanelSituation.Rendezvous`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L15)

(with the comment of the run above)

### enum member `ReDefinition.Hud.Panel.PanelSituation.Landing`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L16)

(with the comment of the run above)

### enum member `ReDefinition.Hud.Panel.PanelSituation.Docking`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L17)

(with the comment of the run above)

### enum member `ReDefinition.Hud.Panel.PanelSituation.Air`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L18)

(with the comment of the run above)

### enum member `ReDefinition.Hud.Panel.PanelSituation.Manual`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L20)

A profile of the player's own, shown only when picked.

## class `ReDefinition.Hud.Panel.FlightProfile`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L25)

A set of readouts the flight panel shows together (ReadoutCatalog), under a
tab of its own; for one situation, which the panel switches to by itself.

### field `ReDefinition.Hud.Panel.FlightProfile.Name`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L28)

Its name on the tab; its situation; the readouts' keys, in the order shown.

### field `ReDefinition.Hud.Panel.FlightProfile.Situation`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightProfile.Keys`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L30)

(with the comment of the run above)

### property `ReDefinition.Hud.Panel.FlightProfile.Builtin`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L34)

One of the six ReDefinition ships, one per situation: never deleted, so
that the panel always has a profile to switch to.

## class `ReDefinition.Hud.Panel.FlightProfiles`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L44)

The flight panel's profiles as the player keeps them, in
PluginData/flightpanel.cfg, for every save; the defaults where there is no
file. A key the catalogue no longer has is dropped as it loads, and a
situation's profile missing from the file comes back as shipped.

### constant `ReDefinition.Hud.Panel.FlightProfiles.RootName`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L47)

The file's node that holds the profiles.

### method `ReDefinition.Hud.Panel.FlightProfiles.Defaults`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L50)

The six built-in profiles, as shipped.

### method `ReDefinition.Hud.Panel.FlightProfiles.Make(string,PanelSituation,string[])`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L67)

A profile of those readouts.

### field `ReDefinition.Hud.Panel.FlightProfiles.current`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L75)

The profiles, loaded on first use.

### property `ReDefinition.Hud.Panel.FlightProfiles.Current`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L78)

The profiles as the panel shows them, loaded from the file on first use.

### property `ReDefinition.Hud.Panel.FlightProfiles.Path`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L88)

Where the profiles are kept.

### method `ReDefinition.Hud.Panel.FlightProfiles.Load`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L95)

The profiles from the file, keys the catalogue does not have dropped, and each situation's missing profile back
as shipped.

### method `ReDefinition.Hud.Panel.FlightProfiles.Save`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L125)

Writes the profiles to the file.

### method `ReDefinition.Hud.Panel.FlightProfiles.TryParse(string,PanelSituation)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L144)

The situation by its name, any case; false where the text names none.

### field `ReDefinition.Hud.Panel.FlightProfiles.Facts.Grounded`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L163)

On the ground, landed, splashed or waiting on the launch site.

### field `ReDefinition.Hud.Panel.FlightProfiles.Facts.Orbital`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L165)

In orbit or escaping (Vessel.Situations ORBITING, ESCAPING).

### field `ReDefinition.Hud.Panel.FlightProfiles.Facts.Flying`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L167)

In the air (Vessel.Situations FLYING).

### field `ReDefinition.Hud.Panel.FlightProfiles.Facts.Winged`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L169)

Wings enough to fly on (Wings); a target set.

### field `ReDefinition.Hud.Panel.FlightProfiles.Facts.Target`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L170)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightProfiles.Facts.Port`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L172)

How far the target's docking port is, in metres; NaN without one.

### field `ReDefinition.Hud.Panel.FlightProfiles.Facts.VerticalSpeed`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L174)

The vertical speed in m/s, up positive; the height over the ground in metres.

### field `ReDefinition.Hud.Panel.FlightProfiles.Facts.OverGround`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L175)

(with the comment of the run above)

### constant `ReDefinition.Hud.Panel.FlightProfiles.DockingEnter, DockingLeave`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L180)

Where a situation starts, and the wider bounds it keeps to once it is
on, so that a value about a bound does not switch back and forth.

### constant `ReDefinition.Hud.Panel.FlightProfiles.LandingEnterHeight, LandingLeaveHeight`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L181)

(with the comment of the run above)

### constant `ReDefinition.Hud.Panel.FlightProfiles.LandingEnterSpeed, LandingLeaveSpeed`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L182)

(with the comment of the run above)

### method `ReDefinition.Hud.Panel.FlightProfiles.Classify(Facts,PanelSituation?)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L194)

The vessel's situation, given the one before (null at first).
Docking: a docking port as the target within 2 km (kept to 2.5 km).
Ascent: on the ground.
Flying: on wings in the air.
Landing: coming down faster than 5 m/s below 20 km over the ground without
wings, kept while it sinks, hovers or climbs slower than 2 m/s below 25 km.
Rendezvous: in orbit, or coming from there (a descent from orbit, above the
landing's height), with a target. Orbit: the same without one.
Otherwise ascent, the climb and the coast to a periapsis still under the
ground included, past the apoapsis too.

### method `ReDefinition.Hud.Panel.FlightProfiles.Read(Vessel)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L210)

The facts of the vessel now.

### constant `ReDefinition.Hud.Panel.FlightProfiles.Hold`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L230)

The situation once it has held for a while: a new one takes over after
two seconds, so that a moment about a bound switches nothing. One for
the panel and the round gauge alike, followed for the active vessel,
afresh for another.

### field `ReDefinition.Hud.Panel.FlightProfiles.heldFor`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L231)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightProfiles.last`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L232)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightProfiles.held`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L233)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightProfiles.lastSince`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L234)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightProfiles.readFrame`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L235)

(with the comment of the run above)

### method `ReDefinition.Hud.Panel.FlightProfiles.Held(Vessel)`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L238)

The vessel's situation once held for Hold seconds; read once per frame.

### field `ReDefinition.Hud.Panel.FlightProfiles.wingedFor`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L262)

The vessel Winged last looked at, when, and what it found.

### field `ReDefinition.Hud.Panel.FlightProfiles.wingedAt`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L263)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightProfiles.winged`

[line 264](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L264)

(with the comment of the run above)

### method `ReDefinition.Hud.Panel.FlightProfiles.Winged(Vessel)`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L267)

Looked at once a second: the search goes through every part's modules.

### method `ReDefinition.Hud.Panel.FlightProfiles.Wings(Vessel)`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L281)

Whether the vessel has wings enough to fly on. That is the lift of its lifting
surfaces that are no control surfaces, pods or heat shields (ModuleLiftingSurface.
deflectionLiftCoeff: a basic fin 0.2, a wing panel 1 and more), at least 2
and at least 0.1 per tonne. So a rocket's fins and a Mk2 fuselage do
not make it a plane.

## struct `ReDefinition.Hud.Panel.FlightProfiles.Facts`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs#L160)

What the situation is worked out from.

