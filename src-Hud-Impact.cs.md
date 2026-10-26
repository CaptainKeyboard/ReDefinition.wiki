# src/Hud/Impact.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs)

## class `ReDefinition.Hud.Impact`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs#L14)

When a vessel's path meets the ground. The orbit is followed from now to its
next periapsis. At each point of it the vessel's height is set against the height of
the ground under that point at the time the vessel gets there. The ground is
CelestialBody.TerrainAltitude, the sea's surface over water, and below the datum
where there is no sea. The body turns beneath, so the longitude moves west by its
turn since now. Drag is not counted: in air the vessel falls later than
this says. First in steps along the way, then by halving the step where the
height over the ground turns negative. NaN where it does not meet the ground:
on the ground already, or a periapsis above the highest ground there is.

### constant `ReDefinition.Hud.Impact.Steps`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs#L17)

The steps along the way to the periapsis, and the halvings of the step where the ground is met.

### constant `ReDefinition.Hud.Impact.Halvings`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Hud.Impact.cachedFor`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs#L22)

One search per vessel and fifth of a second, for the gauge and the panel
alike.

### field `ReDefinition.Hud.Impact.cachedAt`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs#L23)

(with the comment of the run above)

### field `ReDefinition.Hud.Impact.cached`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs#L24)

(with the comment of the run above)

### constant `ReDefinition.Hud.Impact.ClearTolerance`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs#L34)

A search that met no ground up to the periapsis holds while the vessel
keeps to that path, until the periapsis. The stretch it looked at is
fixed in time, and so is the ground under it as the body turns. Orbits
under the highest ground's radius that never meet the ground (the Mun's
low orbits over its plains) would otherwise look at 201 heights every
0.2 s and find none. The path counts as the same while the orbit puts the
vessel where it did halfway to the periapsis and at it, to within
ClearTolerance metres; a burn moves it, and the next search looks again.

### field `ReDefinition.Hud.Impact.clearUntil`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Hud.Impact.clearMiddle`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Hud.Impact.clearAtMiddle, clearAtEnd`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs#L37)

(with the comment of the run above)

### method `ReDefinition.Hud.Impact.Seconds(Vessel)`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs#L40)

The seconds until the vessel's path meets the ground; NaN where it does not.

### method `ReDefinition.Hud.Impact.StillClear(Vessel)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs#L51)

Whether the last search's clear path still holds: the same vessel on the same path, before its end.

### method `ReDefinition.Hud.Impact.Search(Vessel)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs#L61)

The search the class's comment describes; a path that stays clear is held for half its length (StillClear).

### method `ReDefinition.Hud.Impact.Above(Orbit,CelestialBody,double,double,double)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Impact.cs#L102)

How high the vessel stands over the ground `after` seconds from `now`;
over the highest ground there is, its height over the datum, without
asking the terrain: on the way down from a high orbit most steps are.

