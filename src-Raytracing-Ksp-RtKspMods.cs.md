# src/Raytracing/Ksp/RtKspMods.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs)

## class `ReDefinition.Raytracing.RtKspMods`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L12)

The installed mods raytracing reaches into, each only where it is there
(docs/development/flow-raytracing.md, "Installed mods").

### field `ReDefinition.Raytracing.RtKspMods.looked`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L16)

Whether the assemblies were looked through (Look); Kopernicus's current star and the light of a Sun;
PlanetShine's switch.

### field `ReDefinition.Raytracing.RtKspMods.kopernicusCurrent`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.starLight`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.planetShineOn`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.planetShineRead`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L22)

PlanetShine's switch, read every frame through a compiled getter: a
FieldInfo's GetValue boxes the bool.

### field `ReDefinition.Raytracing.RtKspMods.deferredReflections`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L23)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.starShifter`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.scatterer`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.oceanNode`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L29)

Scatterer's OceanNode, its prolandManager and that one's parentCelestialBody
(Scatterer, OceanNode.cs, ProlandManager.cs; public); the body last looked at,
when, and whether one of the nodes belongs to it.

### field `ReDefinition.Raytracing.RtKspMods.nodeManager, managerBody`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.oceanBody`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.oceanLookedAt`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.oceanOnBody`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.oceanReadsLogged`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.shifterColour`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.parallaxFailed`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L38)

Parallax's scatters, read through Scenery.ParallaxScatterFields; off for the run
once reading them failed.

### field `ReDefinition.Raytracing.RtKspMods.grassRangeFailed`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.grassRange, grassRangeAboutVessel`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.grassRangeAt`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L41)

(with the comment of the run above)

### property `ReDefinition.Raytracing.RtKspMods.ScattererInstalled`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L44)

Whether Scatterer is installed: its atmosphere colours the sun's light.

### method `ReDefinition.Raytracing.RtKspMods.Look`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L55)

Looks once through the loaded assemblies for Kopernicus, PlanetShine, Scatterer and Deferred and the members
read from each; a mod whose members are not found is left out.

### method `ReDefinition.Raytracing.RtKspMods.SceneBody`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L112)

The body the scene stands on: the flight's main body, the home body at the space
centre; null elsewhere.

### field `ReDefinition.Raytracing.RtKspMods.starFrame`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L120)

The star, its light and its colour as this frame found them: asked for several
times a frame, by reflection where Kopernicus is installed.

### field `ReDefinition.Raytracing.RtKspMods.frameSunLight`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.frameStarColour`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L122)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.frameStarBody`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L123)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtKspMods.LookAtStar`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L126)

Finds the star, its light and its colour once per frame.

### method `ReDefinition.Raytracing.RtKspMods.SunLight`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L139)

The light of the star that lights the scene: Kopernicus's current star, or
KSP's sun. Not the brightest directional light: KSP's scaled-space copy of the
sun is at least as bright, and PlanetShine's and Kopernicus's other stars'
lights are directional.

### method `ReDefinition.Raytracing.RtKspMods.StarColour`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L148)

The colour of the star's light as it leaves the star, before any atmosphere
tints the scene's light (Scatterer does): Kopernicus's for its current star,
white for KSP's sun.

### method `ReDefinition.Raytracing.RtKspMods.StarBody`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L156)

The star that lights the scene as a body: Kopernicus's current star, or KSP's
sun (Sun.sun); null where there is none, as in the editors.

### method `ReDefinition.Raytracing.RtKspMods.StarBodyOnly`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L165)

The same body alone, for a caller outside the raytracing that runs every frame
(DistantObjectBehaviour): this frame's where it was looked at already, else
looked for without the light and its colour, which allocate.

### method `ReDefinition.Raytracing.RtKspMods.FindSunLight`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L171)

SunLight's lookup: Kopernicus's current star's light, KSP's sun's, or the brightest directional light.

### method `ReDefinition.Raytracing.RtKspMods.FindStarColour`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L188)

StarColour's lookup: the colour Kopernicus's current star gives its light, white without Kopernicus.

### method `ReDefinition.Raytracing.RtKspMods.FindStarBody`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L201)

StarBody's lookup: Kopernicus's current star, KSP's Sun, or the planetarium's sun.

### field `ReDefinition.Raytracing.RtKspMods.brightest`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L215)

Where KSP has no Sun, as in the editors: the scene's brightest directional
light, looked for once a second, and none found kept for that second too.

### field `ReDefinition.Raytracing.RtKspMods.brightestFound`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L216)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.brightestAt`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L217)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtKspMods.BrightestDirectional`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L220)

The scene's brightest active directional light, as described above; null for none.

### method `ReDefinition.Raytracing.RtKspMods.ParallaxScatter(List<RtGpuItem>)`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L241)

Parallax's scatter this frame: per active renderer and level of detail, the
append buffer its evaluation filled in LateUpdate, with its mesh and material.
A shared scatter draws its parent's buffers with a mesh of its own: both are
there.

### method `ReDefinition.Raytracing.RtKspMods.ParallaxVessel(Vector3)`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L285)

Where Parallax draws its scatters about the vessel from (RuntimeOperations.vectorCraftPos): the
active vessel's position, without one the camera's.

### method `ReDefinition.Raytracing.RtKspMods.ParallaxGrassRange(float)`

[line 296](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L296)

How far Parallax draws its grass, in metres. The result is the longest range of the active scatters named
grass that it culls about the camera. `aboutVessel` is the longest range of those it culls about the active
vessel (Scenery.ParallaxScatterFields.AboutVessel). Kerbin's main grass is 320 m of the vessel in
Parallax\_StockScatterTextures, its tall grass 400 m of the camera. Each is 0 where none is (or another
version of Parallax). Asked once a second.

### method `ReDefinition.Raytracing.RtKspMods.ParallaxScatterMaterials(List<Material>)`

[line 330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L330)

The materials Parallax draws its scatter with this scene, every active renderer's
three levels of detail.

### field `ReDefinition.Raytracing.RtKspMods.planetShineHeld`

[line 359](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L359)

PlanetShine's light is off while the raytraced diffuse light brings the planet's
and the moons'. The planet's comes from the reflection probe, which sees it
(FlightReflectionProbe's culling mask has Scaled Scenery), or as a light where
there is none. The moons' come as lights (RtReflectors). It goes back as it was afterwards. Where the player
switches it on meanwhile, in PlanetShine's own window, that is the player's choice, and it stays.

### field `ReDefinition.Raytracing.RtKspMods.planetShineBefore`

[line 360](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L360)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtKspMods.planetShineLeft`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L361)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtKspMods.HoldPlanetShine(bool)`

[line 365](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L365)

Holds (true) or gives back (false) PlanetShine's light as described above; called every frame while the
raytracing runs and with false on Detach.

### field `ReDefinition.Raytracing.RtKspMods.reflectionsHeld`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L413)

Deferred's screen-space reflections off on the scene camera while the raytraced
reflections take the specular light, and back as they were afterwards. With
them on, Deferred's reflection pass leaves the probe's specular out
(useSSROnCurrentCamera, Internal-DeferredReflections.shader). Their own pass
adds the traced or the probe's in its place (ScreenSpaceReflections.shader,
pass 0, Blend One One). ReDefinition's reflection pass writes the raytraced
specular regardless, which then counted twice. Where the player or another mod
switches it on meanwhile, it stays.

### field `ReDefinition.Raytracing.RtKspMods.reflectionsLeft`

[line 414](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L414)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtKspMods.OceanNeedsDeferredReflections`

[line 420](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L420)

Whether Scatterer's ocean is there and its code is not the one the raytraced
reflections were checked against (ForeignAssumptions.ScattererOceanReflections):
then Deferred's screen-space reflections stay on, as the ocean reads their
result whether they run or not.

### method `ReDefinition.Raytracing.RtKspMods.StockOcean`

[line 426](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L426)

Whether the scene's body has a sea and it is KSP's own: no Scatterer ocean draws it.

### field `ReDefinition.Raytracing.RtKspMods.oceanNodes`

[line 436](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L436)

Whether Scatterer draws an ocean on the body: one of its ocean nodes belongs to it,
looked for at most once a second. A planet pack's sea without Scatterer's ocean
configuration, or Scatterer's ocean switched off, leaves KSP's sea. Where the
fields are not found, Scatterer's presence decides.

### field `ReDefinition.Raytracing.RtKspMods.oceanSearchedAt`

[line 437](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L437)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtKspMods.ScattererOcean(CelestialBody)`

[line 440](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L440)

Whether Scatterer draws an ocean on `body`, as described above; true where its fields are not found.

### method `ReDefinition.Raytracing.RtKspMods.OceanReadsHeldReflections`

[line 487](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L487)

Whether Scatterer's ocean is drawn and reads Deferred's screen-space reflections
while they are held for the raytraced ones: then it takes the raytraced
reflections in their place (RtCamera.OceanReflections). Scatterer registers its
ocean with Deferred's reflections and reads their result, ssrOutput, whether
they run or not (measured: useOceanSSR 1 with them off, KSP.log).

### method `ReDefinition.Raytracing.RtKspMods.HoldDeferredReflections(bool,Camera)`

[line 506](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspMods.cs#L506)

Holds (true) or gives back (false) the reflections as described above; called every frame from RtKsp.Update
and with false on Detach. It switches them in Update, outside any camera's render: the component adds its
command buffers in OnPreRender and takes those same ones off in OnPostRender, which sets
useSSROnCurrentCamera back to 0.

