# src/Upscaler/MotionVectors/SkinnedMotionVectors.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs)

## class `ReDefinition.Upscaler.SkinnedMotionVectors`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L28)

Motion vectors for skinned geometry: kerbals, and planted flags, whose part
plays its deploy animation (FlagSite) on a skinned mesh, as the editor's
background flag has one (EditorBackgroundFlag; both decompiled).

None of KSP's shaders has a MotionVectors pass (docs/development/flow-frame.md),
so a renderer on Object mode draws its motion with Unity's own
Hidden/Internal-MotionVectors. That shader is not only transform based.
Its vertex function takes the previous position from TEXCOORD4 where Unity has
one: "\_HasLastPositionData ? float4(v.oldPos, 1) : v.vertex"
(builtin\_shaders-2019.4.18f1, DefaultResourcesExtra/Internal-MotionVectors.shader).
A skinned renderer keeps it with SkinnedMeshRenderer.skinnedMotionVectors,
which "Specifies whether skinned motion vectors should be used for this
renderer" (Unity ScriptReference 2019.4). A renderer on Camera mode draws no
motion of its own: "Use only camera movement to track motion".

So while the rig runs with the switch on, every skinned renderer gets
skinnedMotionVectors on, and Object where it was on Camera. What it had is
put back when the rig goes. ForceNoMotion is left as it is: another mod set
it, and Scatterer's is HostStack's to undo. Not reached this way
is geometry a material's vertex function moves: the internal shader draws
the mesh without it.

### field `ReDefinition.Upscaler.SkinnedMotionVectors.Original.Renderer`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L34)

The renderer, its skinnedMotionVectors flag and its motion vector mode as first seen.

### field `ReDefinition.Upscaler.SkinnedMotionVectors.Original.SkinnedMotionVectors`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Upscaler.SkinnedMotionVectors.Original.Mode`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.SkinnedMotionVectors.SweepSeconds`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L41)

Seconds between the sweeps that catch the rest, from an event to the follow-up sweep (and the
editor's least gap), the least gap after other events, and how many names the diagnostics list.

### constant `ReDefinition.Upscaler.SkinnedMotionVectors.FollowUpSeconds`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L42)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.SkinnedMotionVectors.MinEventSeconds`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L43)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.SkinnedMotionVectors.NamesListed`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Upscaler.SkinnedMotionVectors.changed`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L48)

The renderers changed, in order and by instance id; when the next sweep is due and when the last
ran (unscaled time); whether an event or the editor asked for one; whether the events are subscribed.

### field `ReDefinition.Upscaler.SkinnedMotionVectors.byId`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Upscaler.SkinnedMotionVectors.nextSweep`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Upscaler.SkinnedMotionVectors.lastSweep`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Upscaler.SkinnedMotionVectors.dirty`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Upscaler.SkinnedMotionVectors.editorDirty`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Upscaler.SkinnedMotionVectors.subscribed`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L54)

(with the comment of the run above)

### method `ReDefinition.Upscaler.SkinnedMotionVectors.Refresh(bool)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L63)

From the rig's Update: while wanted, a sweep when something may have
brought skinned renderers and every ten seconds; everything put back as
soon as it is not wanted. Kerbals and flags come with vessels, EVAs, the IVA view, the editor's ship
and scene loads. Those start a sweep, never closer than a quarter of a
second to the last, a second for the editor's, which come with every part
attached. A second later one more follows for what they finished building,
and every ten seconds one catches the rest.

### method `ReDefinition.Upscaler.SkinnedMotionVectors.MarkDirty`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L90)

For what brings skinned renderers without an event: a scene load that
keeps the rig (UpscalerRig).

### method `ReDefinition.Upscaler.SkinnedMotionVectors.Subscribe`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L97)

Listens to the events that bring kerbals and flags: vessels, flags planted, EVAs, camera modes, the
editor's ship.

### method `ReDefinition.Upscaler.SkinnedMotionVectors.Unsubscribe`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L110)

Stops listening to the events Subscribe added; nothing where it is not subscribed.

### method `ReDefinition.Upscaler.SkinnedMotionVectors.OnVessel(Vessel)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L124)

A vessel loaded, created or switched to, or a flag planted: a sweep soon.

### method `ReDefinition.Upscaler.SkinnedMotionVectors.OnEva(GameEvents.FromToAction<Part,Part>)`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L130)

A kerbal went on EVA: a sweep soon.

### method `ReDefinition.Upscaler.SkinnedMotionVectors.OnCamera(CameraManager.CameraMode)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L136)

The camera mode changed, the IVA view among them: a sweep soon.

### method `ReDefinition.Upscaler.SkinnedMotionVectors.OnShip(ShipConstruct)`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L142)

The editor's ship changed: a sweep, at most one a second.

### method `ReDefinition.Upscaler.SkinnedMotionVectors.Sweep`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L149)

Every skinned renderer in the scene gets skinnedMotionVectors on and Object for Camera mode; the
state first seen is kept for Restore.

### method `ReDefinition.Upscaler.SkinnedMotionVectors.Restore`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L186)

A flag or mode changed since stays.

### method `ReDefinition.Upscaler.SkinnedMotionVectors.Describe(int)`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L207)

For the diagnostics: the skinned renderers drawn this frame on the given
layers, by what decides their motion vectors, with the first few names.
isVisible means drawn by any camera, shadows included.

## class `ReDefinition.Upscaler.SkinnedMotionVectors.Original`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SkinnedMotionVectors.cs#L31)

A renderer changed here, with the state it had before, to be put back.

