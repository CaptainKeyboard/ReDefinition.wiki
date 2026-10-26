# src/Engineer/Planner/PlannerBodies.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerBodies.cs)

### class `ReDefinition.Engineer.PlannerBodies`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerBodies.cs#L12)

The bodies of the loaded system as the planner needs them (PlannerBody),
from FlightGlobals.Bodies: the stock system or whatever Kopernicus
loads. The order the planner lists them in: the star, then each body
followed by its moons, each level by the size of its orbit.

### field `ReDefinition.Engineer.PlannerBodies.Bodies`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerBodies.cs#L15)

The bodies in the game's order (FlightGlobals.Bodies), their indices in the planner's order, and the home body's.

### field `ReDefinition.Engineer.PlannerBodies.Order`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerBodies.cs#L16)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerBodies.Home`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerBodies.cs#L17)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerBodies.LowOrbitMargin`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerBodies.cs#L20)

In metres: a low orbit's height over the atmosphere, and over the highest ground of a body without air.

### constant `ReDefinition.Engineer.PlannerBodies.TerrainMargin`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerBodies.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerBodies.logged`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerBodies.cs#L23)

Whether the low orbits went to the log yet: once per game.

### method `ReDefinition.Engineer.PlannerBodies.Read`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerBodies.cs#L26)

The bodies of the system loaded now; none where the game has none yet.

### method `ReDefinition.Engineer.PlannerBodies.HighSpeedOfSound(CelestialBody)`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerBodies.cs#L79)

The speed of sound where the pressure has fallen to AirLaunch.HighAir of
the sea level's (CelestialBody.GetPressure, GetTemperature, GetDensity,
GetSpeedOfSound); 0 without air.

### method `ReDefinition.Engineer.PlannerBodies.AddWithMoons(int)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerBodies.cs#L97)

The body, then each of its moons with their own moons, nearest orbit first.

### method `ReDefinition.Engineer.PlannerBodies.LowOrbit(CelestialBody)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerBodies.cs#L110)

Above the atmosphere, or above the highest ground where the terrain is
known; a twentieth of the radius and the same margin otherwise. In
whole kilometres.

### method `ReDefinition.Engineer.PlannerBodies.IndexOf(string)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerBodies.cs#L128)

By the name the game knows the body by, whatever the language.

### method `ReDefinition.Engineer.PlannerBodies.MaxAltitude(int)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerBodies.cs#L136)

How high an orbit may be: inside the body's sphere of influence.

