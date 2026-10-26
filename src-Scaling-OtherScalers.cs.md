# src/Scaling/OtherScalers.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs)

## class `ReDefinition.Scaling.OtherScalers`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs#L25)

Other mods that scale what ReDefinition scales, their scaling turned off so
that ReDefinition's applies alone and nothing is scaled twice.
The rest of each mod stays as it is (their sources were read).
Of 4kSP and 4kSP Expanded, FourkSP.UpdateNodes sizes the map's icons and
captions, and its toolbar button has a window that sets only those sizes.
Of 4kSP Expanded's R&D part, its bootstrap's Start patches the R&D part
list, and RDSceneScaler.Start hooks the R&D screen's opening.
Of 4kSP Expanded's window part, its bootstrap's Start patches the IMGUI
window methods.
Maneuver Node Evolved is handled in OtherScalers.KeepManeuverGizmo.
Those Starts run in the main menu or later, after this is installed as the
game starts.
Each is patched only where its mod is installed.
4kSP's R&D and window parts are skipped only where ReDefinition's own scaling of the same is in
(and, for the windows, switched on as the bootstrap starts). Otherwise they scale as the mod means them to.

### constant `ReDefinition.Scaling.OtherScalers.HarmonyId`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs#L29)

The Harmony id the patches are installed under (one suffix per mod), the type of 4kSP Expanded's R&D
screen hook, and the binding of every method looked up.

### constant `ReDefinition.Scaling.OtherScalers.FourkSpRnDScene`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs#L30)

(with the comment of the run above)

### constant `ReDefinition.Scaling.OtherScalers.Any`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs#L31)

(with the comment of the run above)

### method `ReDefinition.Scaling.OtherScalers.Install`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs#L34)

Turns off the scaling of each of those mods that is installed; from ScalingAddon as the game starts.

### method `ReDefinition.Scaling.OtherScalers.Guarded(string,System.Action)`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs#L49)

Runs one installer; a failure is logged as a warning, and the other mods are still handled.

### method `ReDefinition.Scaling.OtherScalers.KeepManeuverGizmo`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs#L66)

Redirects Maneuver Node Evolved's writes to the gizmo's screenSize to Store (KeepScreenSize).
The writes are in ManeuverController.LateUpdate and gizmoSpawn.
Store keeps ReDefinition's size and only reopens a gizmo KSP collapsed, where its "Force Maneuver Node Open" asks for that.
The mod's snapping, input and other windows stay.

### method `ReDefinition.Scaling.OtherScalers.Missing(string,string)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs#L91)

Warns that a method to turn off was not found in the installed mod.

### field `ReDefinition.Scaling.OtherScalers.skipWhen`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs#L99)

The methods named on the mod's type skipped, where the mod is installed.
By method skipped: whether ReDefinition's own scaling of the same runs.

### method `ReDefinition.Scaling.OtherScalers.Skip(string,string,System.Func<bool>,string[])`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs#L102)

Patches the named methods of `type` to be skipped while `oursRuns`; nothing where the mod is not installed.

### method `ReDefinition.Scaling.OtherScalers.SkipOriginal(MethodBase)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs#L126)

Harmony prefix of every method Skip patched: false, skipping the original, while ReDefinition's scaling runs.

### field `ReDefinition.Scaling.OtherScalers.replaced`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs#L142)

How many stores to screenSize KeepScreenSize redirected, counted for the log.

### method `ReDefinition.Scaling.OtherScalers.KeepScreenSize(IEnumerable<CodeInstruction>)`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs#L146)

Every store to ManeuverGizmoBase.screenSize a call to Store, which takes
the same two operands.

### method `ReDefinition.Scaling.OtherScalers.Store(ManeuverGizmoBase,float)`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/OtherScalers.cs#L168)

Maneuver Node Evolved's size for the gizmo: ignored while the gizmo is
open; where KSP collapsed it (screenSize 0 on a click beside it) and the
mod opens it again, it opens at ReDefinition's size.

