# src/Scenery

- [src/Scenery/FireflyIdle.cs](src-Scenery-FireflyIdle.cs) -- Firefly's re-entry effects not drawn while they show nothing.
- [src/Scenery/KscGrass.cs](src-Scenery-KscGrass.cs) -- Parallax's grass on the space centre's lawns.
- [src/Scenery/KscGround.cs](src-Scenery-KscGround.cs) -- The space centre's lawns drawn as Parallax's terrain beside them.
- [src/Scenery/ParallaxScatterFields.cs](src-Scenery-ParallaxScatterFields.cs) -- Parallax Continued's scatters as ReDefinition reads them, for the space centre's grass (KscGrass) and the rays (Raytracing.RtKspMods.ParallaxScatter): ScatterManager.Instance.activeScatterRenderers, and each ScatterRenderer's planetName, scatter (its scatterName, distributionParams.range and useCraftPosition), meshLOD0-2, instancedMaterialLOD0-2 and outputLOD0-2 (Parallax Continued 1.0.0, Scatter System/ScatterManager.cs, ScatterRenderer.cs, Scatter.cs; public).
- [src/Scenery/ReflectionProbeFix.cs](src-Scenery-ReflectionProbeFix.cs) -- KSP's flight reflection probe switched on again after it was switched off outside a flight (KSP 1.12.5, decompiled).
- [src/Scenery/RunwayLights.cs](src-Scenery-RunwayLights.cs) -- The runway's lights dimmed.
