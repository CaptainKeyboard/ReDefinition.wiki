# Assumptions about other mods

What ReDefinition takes for granted about code it does not own. `tools/checks/check_foreign_code.ps1` verifies each against the installed build, and the game logs the ones that do not hold.

| Id | Mod | What is assumed |
|---|---|---|
| `eve-cloud-jitter` | EVE | EVE's volumetric clouds take the upscaler's jitter |
| `eve-cloud-motion` | EVE | the clouds' own motion vectors in the upscaler's |
| `scatterer-cloud-reconstruction` | Scatterer | the motion vectors Scatterer's cloud reconstruction writes |
| `eve-cloud-composite` | EVE | the clouds' fade and shell in the upscaler's masks |
| `eve-shadows` | EVE | EVE's cloud shadows and clouds sized for the upscaler |
| `scatterer-godrays` | Scatterer | Scatterer's godrays sized for the upscaler |
| `scatterer-godray-history` | Scatterer | Scatterer's godray history without outlines |
| `scatterer-taa` | Scatterer | Scatterer's TAA off while the upscaler runs |
| `scatterer-smaa` | Scatterer | Scatterer's SMAA off while the upscaler runs |
| `deferred-smaa` | Deferred | Deferred's SMAA off in the editors while the upscaler runs |
| `scatterer-ocean-mask` | Scatterer | Scatterer's ocean in the upscaler's masks |
| `scatterer-ocean-reflections` | Scatterer | Scatterer's ocean mirrors the raytraced scene |
| `scatterer-ocean-sun` | Scatterer | the sun's reflection on the ocean |
| `deferred-reflections` | Deferred | raytraced light through ReDefinition's copy of Deferred's reflections shader |
| `deferred-ssr` | Deferred | Deferred's reflections sized for the upscaler |
| `deferred-ssr-hold` | Deferred | Deferred's reflections held for the raytraced ones |
| `tufx-post-processing` | TUFX | TUFX's effects split around the upscaler |
| `tufx-antialiasing` | TUFX | TUFX's antialiasing off while the upscaler runs |
| `tufx-profiles` | TUFX | TUFX's scene profiles in ReDefinition's window |
| `parallax-tessellation` | Parallax | Parallax's tessellation kept at display density |
| `parallax-scatters` | Parallax | Parallax's scatters in the raytraced scene and on the lawns |
| `distantobject-sky` | Distant Object | the night sky's stars behind a body |
| `distantobject-settings` | Distant Object | Distant Object's settings in ReDefinition's window |
| `4ksp` | 4kSP | 4kSP's map scaling left to ReDefinition's |
| `4ksp-rnd` | 4kSP Expanded | 4kSP's R&D scaling left to ReDefinition's |
| `4ksp-windows` | 4kSP Expanded | 4kSP's window scaling left to ReDefinition's |
| `better-time-warp` | Better Time Warp | Better Time Warp's button in the time panel |
| `maneuver-node-evolved` | Maneuver Node Evolved | the maneuver gizmo's size |
| `kopernicus-shaders` | Kopernicus | Kopernicus's enforced terrain shader level |
| `kopernicus-star` | Kopernicus | the raytraced sun as Kopernicus's current star |
| `firefly-idle` | Firefly | Firefly's re-entry effects skipped while they show nothing |
| `eve-rt-clouds` | EVE | EVE's clouds over the rays: the moons' light, the water's discs, reflections |
| `scatterer-settings` | Scatterer | Scatterer's settings in ReDefinition's window |
| `kerbal-frame-generator` | Kerbal Frame Generator | its frame blend off while the upscaler runs |
| `toolbar-loading-screen` | Toolbar | the Toolbar's buttons off KSP's loading screen |
| `mechjeb-loading-screen` | MechJeb | MechJeb's menu off KSP's loading screen |
| `toolbarcontrol-buttons` | ToolbarControl | other mods' toolbar buttons hidden by their mod |
| `persistentrotation-button` | Persistent Rotation | its toolbar button left to the window's row |
| `scatterer-cloud-light` | Scatterer | EVE's clouds lit by a moon at night |
| `eve-cloud-relight` | EVE | EVE's clouds lit by a moon per pixel as the sun sets |
| `scatterer-cloud-atmosphere` | Scatterer | the moon's light per pixel lit as Scatterer lights the clouds |
