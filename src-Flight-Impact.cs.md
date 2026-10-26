# src/Flight/Impact.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs)

### class `ReDefinition.Flight.Impact`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs#L13)

When a vessel's path meets the ground: its orbit, followed from now to its
next periapsis, against the height of the ground under each point of it at
the time the vessel gets there (CelestialBody.TerrainAltitude, the sea's
surface over water, below the datum where there is no sea; the body turning
beneath: the longitude moves west by its turn since now). Drag is not counted: in air the vessel falls later than
this says. First in steps along the way, then by halving the step where the
height over the ground turns negative. NaN where it does not meet the ground:
on the ground already, or a periapsis above the highest ground there is.

### constant `ReDefinition.Flight.Impact.Steps`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs#L16)

The steps along the way to the periapsis, and the halvings of the step where the ground is met.

### constant `ReDefinition.Flight.Impact.Halvings`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Flight.Impact.cachedFor`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs#L21)

One search per vessel and fifth of a second, for the gauge and the panel
alike.

### field `ReDefinition.Flight.Impact.cachedAt`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs#L22)

(with the comment of the run above)

### field `ReDefinition.Flight.Impact.cached`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs#L23)

(with the comment of the run above)

### constant `ReDefinition.Flight.Impact.ClearTolerance`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs#L33)

A search that met no ground up to the periapsis holds while the vessel
keeps to that path, until the periapsis: the stretch it looked at is
fixed in time, and so is the ground under it as the body turns. Orbits
under the highest ground's radius that never meet the ground (the Mun's
low orbits over its plains) would otherwise look at 201 heights every
0.2 s and find none. The path counts as the same while the orbit puts the
vessel where it did halfway to the periapsis and at it, to within
ClearTolerance metres; a burn moves it, and the next search looks again.

### field `ReDefinition.Flight.Impact.clearUntil`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Flight.Impact.clearMiddle`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Flight.Impact.clearAtMiddle, clearAtEnd`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs#L36)

(with the comment of the run above)

### method `ReDefinition.Flight.Impact.Seconds(Vessel)`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs#L39)

The seconds until the vessel's path meets the ground; NaN where it does not.

### method `ReDefinition.Flight.Impact.StillClear(Vessel)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs#L50)

Whether the last search's clear path still holds: the same vessel on the same path, before its end.

### method `ReDefinition.Flight.Impact.Search(Vessel)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs#L60)

The search the class's comment describes; a path that stays clear is held for half its length (StillClear).

### method `ReDefinition.Flight.Impact.Above(Orbit,CelestialBody,double,double,double)`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Impact.cs#L101)

How high the vessel stands over the ground `after` seconds from `now`;
over the highest ground there is, its height over the datum, without
asking the terrain: on the way down from a high orbit most steps are.

