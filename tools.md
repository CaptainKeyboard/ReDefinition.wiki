# tools

794 elements in 52 files, 100.0 % documented.

| File | What it is |
|---|---|
| [CLikeScanner.cs](tools-DocLock-CLikeScanner.cs) | The brace languages are C, C++, HLSL, the CG code in Unity's shaders, and compute shaders. |
| [CSharpScanner.cs](tools-DocLock-CSharpScanner.cs) | C#'s elements, read with Roslyn: types, delegates, methods, constructors, finalisers, operators, properties, indexers, events, fields, constants, enum members. |
| [ConfigScanner.cs](tools-DocLock-ConfigScanner.cs) | The configuration files' elements, read line by line: an ini file, its sections and its keys (ReDefinitionProxy.ini), and a KSP ConfigNode file and its nodes (the registrations, profiles and Module Manager patches under GameData/ReDefinition). |
| [Element.cs](tools-DocLock-Element.cs) | One element of the code that must be documented: a type, a member, a function, a shader pass, a script. |
| [Lint.cs](tools-DocLock-Lint.cs) | The comment contract (docs/development/writing-code-comments.md) as checks that a machine can make. |
| [Lock.cs](tools-DocLock-Lock.cs) | The lock: per element the fingerprints of its code and of its documentation when they were last recorded, one line each (id, code, documentation), sorted. |
| [Program.cs](tools-DocLock-Program.cs) | The developer documentation's check. |
| [ScriptScanner.cs](tools-DocLock-ScriptScanner.cs) | The script languages' elements are read line by line. |
| [WikiSite.cs](tools-DocLock-WikiSite.cs) | The wiki as a site and not a dump. |
| [Program.cs](tools-Refactor-Program.cs) | Restructures the repository from a manifest, so that a move of many files is one reviewed step and not a hand edit of every reference. |
| [Usings.cs](tools-Refactor-Usings.cs) | Adds the usings a move makes necessary: for a moved type, to every file that names it from outside its new namespace; for a moved file, the old namespace, whose types it used without saying so. |
| [\_\_init\_\_.py](tools-__init__.py) | Makes tools/ a package, so the tests import its scripts as tools.&lt;name&gt; (python -m unittest from the repository root). |
| [analyze\_fg\_inputs.py](tools-analyze_fg_inputs.py) | Checks frame generation's inputs from an input dump (FrameGenerationDump.cpp). |
| [analyze\_flip.py](tools-analyze_flip.py) | Frame generation's frames against rendered ones, with NVIDIA's FLIP. |
| [analyze\_probe.py](tools-analyze_probe.py) | Measures what the vessel does to the sky around it in a scene probe (src/Probe/SceneProbe.cs). |
| [analyze\_renderdoc\_pair.py](tools-analyze_renderdoc_pair.py) | Finds the stage of a frame that changes the sky beside the vessel. |
| [analyze\_rt\_turn.py](tools-analyze_rt_turn.py) | Measures the raytracing test player's camera turn (RtTurnRunner). |
| [analyze\_upscale\_turn.py](tools-analyze_upscale_turn.py) | Measures the test player's camera turn through each upscaler (RtTurnRunner -upscale). |
| [benchmark\_matrix.py](tools-benchmark_matrix.py) | The standing comparison of upscalers, frame generation, raytracing and latency models. |
| [build\_rt\_player.py](tools-build_rt_player.py) | Builds and runs the raytracing test player (docs/development/flow-raytracing.md, "Testing without the game"). |
| [audit\_ffx\_fields.py](tools-checks-audit_ffx_fields.py) | Checks that every field of the FidelityFX descriptors the proxy fills is accounted for. |
| [check\_bundled\_mods.ps1](tools-checks-check_bundled_mods.ps1) | Checks the bundled mods outside the game. |
| [check\_common.ps1](tools-checks-check_common.ps1) | Shared by the check scripts. |
| [check\_docs.ps1](tools-checks-check_docs.ps1) | Checks what the pages under docs/ have to hold (docs/development/writing-these-pages.md): links that lead somewhere, paths that exist, no dash asides, lines that fit, and an opening that says who the page is for. |
| [check\_foreign\_code.ps1](tools-checks-check_foreign_code.ps1) | Checks what ReDefinition takes for granted about other mods' code (src/Core/ForeignAssumptions.cs) against the mods installed, outside the game. |
| [check\_key\_bindings.ps1](tools-checks-check_key_bindings.ps1) | Checks the key bindings outside the game. |
| [check\_profile\_parser.ps1](tools-checks-check_profile_parser.ps1) | Checks the graphics profile reader outside the game. |
| [cpu\_samples.py](tools-cpu_samples.py) | Reports where the game's main thread spends its time, from the CPU sampler's file (src/DxgiProxy/Latency/CpuSampler.h, -redefinitionProbeCpuSample). |
| [craft\_stages.py](tools-craft_stages.py) | Stages of stock crafts, worked out offline from their files. |
| [export\_rt\_scene.py](tools-export_rt_scene.py) | Exports a test scene for the raytracing harness from KSP's own files. |
| [fetch\_amd\_runtime.py](tools-fetch_amd_runtime.py) | Fetches AMD's FidelityFX runtimes for the player package. |
| [fg\_dump.py](tools-fg_dump.py) | Frame generation's input dump (FrameGenerationDump.cpp): frames.txt and the texture files beside it, written by the synthetic dumps and turn\_to\_fg\_dump.py and read by analyze\_fg\_inputs.py. |
| [flip\_probe.ps1](tools-flip_probe.ps1) | Measures frame generation's frames against rendered ones with FLIP, in the game, without anyone at the keyboard (src/Probe/FlipProbe.cs). |
| [hud\_probe.py](tools-hud_probe.py) | What DLSS frame generation does to KSP's HUD, measured in the game. |
| [make\_bar\_dump.py](tools-make_bar_dump.py) | Writes a synthetic input dump (the format of FrameGenerationDump.cpp) for the harness replay that stands for the vessel on the pad while the camera turns. |
| [make\_fg\_test\_dump.py](tools-make_fg_test_dump.py) | Writes a synthetic input dump (the format of FrameGenerationDump.cpp) for the harness replay. |
| [make\_icon.py](tools-make_icon.py) | Draws the mod's pictures: the toolbar icon, the planner's button, the planner's symbols, and the planet for a forum post. |
| [measure\_fg\_turn.py](tools-measure_fg_turn.py) | Measures frame generation on the test player's camera turn. |
| [port\_fsr3\_shaders.py](tools-port_fsr3_shaders.py) | Ports ndepoel/FSR3Unity so its compute shaders compile with Unity 2019.4.18f1 -- the version KSP 1.12.5 was built with. |
| [renderdoc\_gpu\_times.py](tools-renderdoc_gpu_times.py) | GPU time per pass of a RenderDoc capture, to see where a frame's GPU time goes. |
| [renderdoc\_probe.ps1](tools-renderdoc_probe.ps1) | Starts KSP under RenderDoc with the scene probe (src/Probe/RenderDocCapture.cs). |
| [renderdoc\_stages.py](tools-renderdoc_stages.py) | Saves the scene colour of a RenderDoc capture after each stage of the frame, for tools/analyze\_renderdoc\_pair.py. |
| [replay\_fg.ps1](tools-replay_fg.ps1) | Plays an input dump through frame generation in the proxy harness and measures the result. |
| [replay\_measure.py](tools-replay_measure.py) | Cuts a replay recording (tools/replay\_fg.ps1) to the replay window and deletes the rest. |
| [sea\_reflection\_check.py](tools-sea_reflection_check.py) | The sun's and the moons' reflections on the sea, as the light probe captured them, against a physical model. |
| [side\_by\_side.py](tools-side_by_side.py) | Shots of the same names from two light probe runs side by side, one picture each, captioned: as with Scatterer and without it. |
| [surface\_sheet.py](tools-surface_sheet.py) | The probe's surface images (RtCamera.WriteSurfaceImages) as pictures and figures per region. |
| [\_\_init\_\_.py](tools-tests-__init__.py) | Makes tools/tests/ a package, so python -m unittest discovers the tests of the tools in it. |
| [test\_benchmark\_matrix.py](tools-tests-test_benchmark_matrix.py) | The log parser and the matrix of tools/benchmark\_matrix.py, on excerpts of the logs a probe start writes (tools/tests/fixtures). |
| [turn\_to\_fg\_dump.py](tools-turn_to_fg_dump.py) | Writes frames of the test player's camera turn (RtTurnRunner) as frame generation's input dump (FrameGenerationDump.cpp), so that tools/replay\_fg.ps1 plays them through frame generation as it plays the game's. |
| [unity\_profile.ps1](tools-unity_profile.ps1) | Runs KSP once with Unity's development player in place of its release one, for Unity's own profiler. |
| [vendor\_probe.ps1](tools-vendor_probe.ps1) | Runs the vendors' own checks of what ReDefinition hands their upscalers and frame generation, in the game, without anyone at the keyboard (src/Probe/VendorProbe.cs). |
