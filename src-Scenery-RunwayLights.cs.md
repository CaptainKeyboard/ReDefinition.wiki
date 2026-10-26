# src/Scenery/RunwayLights.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs)

## class `ReDefinition.Scenery.RunwayLights`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L21)

The runway's lights dimmed. KSP draws them, pools of light around each lamp
included, with the runway's light meshes (Section1\_lights to Section4\_lights,
End09\_lights, End27\_lights; measured 2026-10-05: without them the pools are gone).
Each is an additive sprite (model\_vab\_interior\_lights, Legacy Shaders/Particles/Additive)
and a lamp (model\_vab\_exterior\_details\_01, KSP/Scenery/Emissive/Specular), both
materials the other buildings' lights share. KSP brightens them by the time of day
each LateUpdate, a property block per renderer with its colour for the materials it
animates (TimeOfDayAnimation.MaterialProperty, by the material's name). Next to the
other lights of the space centre the runway's stand out far too bright (the player,
2026-10-05). Before each camera draws, after KSP set its block, every material of
the runway's light meshes gets a block of its own, which Unity uses in place of the
renderer's. It holds KSP's colour of this frame, or the material's own, scaled.

### field `ReDefinition.Scenery.RunwayLights.RunwayLight`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L26)

The names of the runway's light meshes; the colour properties of materials no animation sets; the light
renderers found, kept for the scene; the brightness, 0.5 unless the light probe sets it (Brightness).

### field `ReDefinition.Scenery.RunwayLights.OwnColours`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Scenery.RunwayLights.lights`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Scenery.RunwayLights.brightness`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Scenery.RunwayLights.animations`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L32)

The time-of-day animations in the scene, from which a material's colour of the frame is read.

### field `ReDefinition.Scenery.RunwayLights.Light.Renderer`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L40)

The light's renderer, its shared materials, and by material the colour property and its animation.

### field `ReDefinition.Scenery.RunwayLights.Light.Materials`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Scenery.RunwayLights.Light.Properties`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Scenery.RunwayLights.Light.Animations`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Scenery.RunwayLights.resolved`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L47)

The lights found, each with what Dim needs of it.

### field `ReDefinition.Scenery.RunwayLights.block`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L51)

Made in Start: Unity does not allow a MaterialPropertyBlock in a MonoBehaviour's
constructor, where a field initializer runs (a development player throws, and
the component's other fields stay empty).

### field `ReDefinition.Scenery.RunwayLights.drawnFrame`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Scenery.RunwayLights.changedAt`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L55)

When the space centre's buildings last changed -- upgraded, collapsed, rebuilt --,
for a look a second later, when the new models stand; -1 for none since.

### property `ReDefinition.Scenery.RunwayLights.Brightness`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L58)

The lights' brightness, 1 as KSP draws them.

### property `ReDefinition.Scenery.RunwayLights.Lights`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L65)

The runway's light renderers found so far.

### method `ReDefinition.Scenery.RunwayLights.Start`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L76)

The lights are looked for as the scene starts, 5 and 20 seconds into it for the models
spawned after it began, and a second after the space centre's buildings changed.
KSP switches a city's parts on and off by distance without changing its hierarchy,
and the inactive ones are found too. Every ten seconds only while none is found, as
in a flight far from the space centre, whose city is not active then. Not
throughout, each look going through every renderer of every city.

### method `ReDefinition.Scenery.RunwayLights.OnDestroy`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L119)

Unsubscribes from the cameras and the space centre's events.

### method `ReDefinition.Scenery.RunwayLights.OnFacilityUpgraded(Upgradeables.UpgradeableFacility,int)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L128)

A facility was upgraded: the lights are looked for again a second later, when the new models stand.

### method `ReDefinition.Scenery.RunwayLights.OnStructureChanged(DestructibleBuilding)`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L134)

A building collapsed or was repaired: the lights are looked for again a second later.

### method `ReDefinition.Scenery.RunwayLights.LookForLights`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L141)

Every runway light mesh of every city, inactive ones included, added to those found, and the time-of-day
animations found anew.

### method `ReDefinition.Scenery.RunwayLights.Dim(Camera)`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L162)

Before the first camera of each frame draws: every material of the runway's lights gets a block with its
colour scaled by the brightness, or at full brightness KSP's own block back.

### field `ReDefinition.Scenery.RunwayLights.unanimated`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L199)

Whether the lights were found and none of their materials has a time-of-day
animation found for it: the city's parts off as they were looked for. Where some
have one, the others are materials no animation colours. animationsAt: when the
animations alone were last looked for.

### field `ReDefinition.Scenery.RunwayLights.animationsAt`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L200)

(with the comment of the run above)

### method `ReDefinition.Scenery.RunwayLights.Resolve`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L203)

Each light's materials with the property and the animation of each, found anew from lights and animations.

### method `ReDefinition.Scenery.RunwayLights.Animated(Material,string,TimeOfDayAnimation)`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L232)

The time-of-day animation that colours the material, and its property: KSP's
colour of the frame is the animation's then.

## class `ReDefinition.Scenery.RunwayLights.Light`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L37)

Per light, found with it: its materials and, for each, the property its colour is
in and the time-of-day animation that sets it, if one does. They are looked up when the
lights are looked for, not every frame (names, arrays and delegates would be new
garbage each time).

