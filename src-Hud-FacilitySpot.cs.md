# src/Hud/FacilitySpot.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FacilitySpot.cs)

## class `ReDefinition.Hud.FacilitySpot`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FacilitySpot.cs#L14)

Where a button over one of the space centre's buildings stands in flight
(AssemblyReturn, SpaceCentreButtons). It is the middle of the building's hall,
found once it is there. It lies over the middle of the largest drawn part that is
also solid (a collider on it: the SPH's model\_sph\_exterior\_main, not the
light flare 90 m up its tower, sharedassets9) and not the ground (Ground). It is half
as high as the roof stands there, which a ray down onto the building's colliders finds.
The tower beside the SPH's hall would make the hall's box twice as high.
The spot also holds the building's colliders, which the button stands before
(WorldButton.Place).

### field `ReDefinition.Hud.FacilitySpot.Name`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FacilitySpot.cs#L18)

The facility's name; its transform in the space centre; the colliders of the building, once its hall is found;
the button's place, in the building's own space, and whether it is measured.

### field `ReDefinition.Hud.FacilitySpot.Place`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FacilitySpot.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Hud.FacilitySpot.Solid`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FacilitySpot.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Hud.FacilitySpot.middle`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FacilitySpot.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Hud.FacilitySpot.measured`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FacilitySpot.cs#L22)

(with the comment of the run above)

### field `ReDefinition.Hud.FacilitySpot.retryAt`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FacilitySpot.cs#L25)

Where no hall is drawn yet, looked for again only after this time: the
search goes through every renderer of the building.

### constant `ReDefinition.Hud.FacilitySpot.RetryEvery`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FacilitySpot.cs#L26)

(with the comment of the run above)

### constructor `ReDefinition.Hud.FacilitySpot.FacilitySpot(string,Transform)`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FacilitySpot.cs#L29)

`name`: the facility's, for the log; `place`: its transform.

### method `ReDefinition.Hud.FacilitySpot.Middle(CelestialBody)`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FacilitySpot.cs#L36)

The middle in the world, `home` the body the space centre stands on.

### method `ReDefinition.Hud.FacilitySpot.Ground(Bounds,Vector3,Vector3)`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FacilitySpot.cs#L92)

Whether a part is the ground the building stands on rather than the
building. The space centre's ground pieces follow the terrain and reach
far under the building's origin. Of each facility's
model\_\*\_exterior\_ground, 38 to 45 % of the height stands above it, of the
halls 79 to 96 % (measured for the VAB, tracking station, mission control,
astronaut complex, R&D and administration). Without this test the R&D's and the
administration's ground, larger than any hall of theirs, would be taken.

### method `ReDefinition.Hud.FacilitySpot.Find(string,CelestialBody,string)`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FacilitySpot.cs#L105)

Finds the space centre's facility of that name (PSystemSetup's: VAB, SPH,
TrackingStation, AstronautComplex, MissionControl, RnD, Administration, ...),
with the body it stands on. It is null where it is not there. `label` names it
in the log; the facility's name where null.

