# src/Engineer/EditorLaunchButton.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs)

### class `ReDefinition.Engineer.EditorLaunchButton`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L18)

A launch button over the launch pad seen through the VAB's door, and over
the runway seen from the SPH (docs/player/planner.md): the editors' scenery
holds the space centre's pad and runway outside (VABscenery/Background/
LaunchPadMedium, the pad's model; SPHscenery/SpaceCenter/Runway; level10 and
level11, read with UnityPy). Over the pad it stands on the launch pad itself
(ksp\_pad\_launchPad, where a vessel stands at the model's origin), not on the
middle of the whole complex with its tanks, ramps and flag pole. It looks like the space centre's own button for
the pad or the runway (WorldButton, KscButtons) and launches there as KSP's
launch button does (EditorLogic.launchVessel with the site's name), while
KSP's own launch button can be pressed.

### field `ReDefinition.Engineer.EditorLaunchButton.marker`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L24)

The button in the world; the pad or the runway it stands over, the launch site's name KSP takes, and the space
centre button it looks like; its place on top of what the pad or runway draws, in their own space, and how far it
is brought towards the camera; and whether that place was measured from something drawn.

### field `ReDefinition.Engineer.EditorLaunchButton.place`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorLaunchButton.site`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorLaunchButton.look`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorLaunchButton.middle`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorLaunchButton.reach`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorLaunchButton.measured`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L30)

(with the comment of the run above)

### method `ReDefinition.Engineer.EditorLaunchButton.Start`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L33)

Waits for the editor and KSP's interface, then looks for the pad or the runway in the scenery for up to 15 seconds.

### method `ReDefinition.Engineer.EditorLaunchButton.Find(string,string)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L60)

The transform of that name somewhere under the scenery of that name.

### method `ReDefinition.Engineer.EditorLaunchButton.OnDestroy`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L72)

The button goes with the editor.

### method `ReDefinition.Engineer.EditorLaunchButton.LateUpdate`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L79)

Shows the button over the pad or the runway while KSP's own launch button can be pressed, and hides it otherwise.

### method `ReDefinition.Engineer.EditorLaunchButton.Over(Transform)`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L104)

On the top of what the place draws: over the launch pad above the model's
origin, which is where a vessel stands; over the runway on its middle.

### method `ReDefinition.Engineer.EditorLaunchButton.Launch`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L115)

Launches as KSP's launch button does, from the site the button stands over.

