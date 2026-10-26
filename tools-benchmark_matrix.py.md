# tools/benchmark_matrix.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py)

### module `tools/benchmark_matrix.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1)

The standing comparison of upscalers, frame generation, raytracing and latency models.

Runs the scene probe's flight (the launch pad, or a field of grass) once per KSP start of a
scenario matrix (tools/benchmark\_matrix.json), sets the proxy's live keys in turn inside
each start, reads the frame rate and the latency of each phase from the logs, and writes the
run to docs/development/benchmarks/&lt;date&gt;.json and the tables in docs/development/benchmarks.md.
The matrix is split into groups: the main matrix runs by default, the others (raytracing
modes, frame generation steps, DLSS-G presets, latency brake targets, build variants, a
grass scene) each by --group NAME.

    python tools/benchmark\_matrix.py run                 the default groups (the main matrix)
    python tools/benchmark\_matrix.py run --group NAME    one named group, or --group all
    python tools/benchmark\_matrix.py plan                the groups, starts and phases, with minutes, nothing run
    python tools/benchmark\_matrix.py parse &lt;raw folder&gt;  a run's logs read again
    python tools/benchmark\_matrix.py render              benchmarks.md from the JSON files

The KSP install's settings files are copied before the run and put back after it, also
when a start fails (snapshot and restore, as the probe scripts do). Python's standard
library only.

### function `load_matrix`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L86)

The scenario matrix, read from its JSON file.

### function `_vendor_ok`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L92)

Whether a matrix entry runs on this vendor's GPU: one without "vendors", or a vendor not known, always does.

### function `scenario_label`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L98)

The row's name in the tables: variant, scene, upscaler, raytracing (with RR, cache, micromaps or
    tweak), frame generation (with its step) and latency model, joined by middle dots.

### function `scenario_key`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L119)

The rows' key: the radiance cache's, the opacity micromaps', a tweak's, a frame
    generation step's, a scene's and a variant's rows have theirs, the others keep the key
    they had before those were rows of their own, so that runs before and after compare.

### function `group_list`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L156)

Every group, the main matrix (the matrix's own top-level lists) first.

### function `select_groups`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L163)

The groups a run or plan covers: the default ones, or those named ("all" is every one).

### function `_entry`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L177)

A list entry of a group: an id of the matrix's own list, or a dict that may extend one.

### function `resolve_group`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L193)

The matrix a group runs: the matrix's own values with the group's over them.

    A key the group names that neither the matrix nor a group knows is refused: a misspelt
    "techniques" would leave the matrix's own list in place and run something else.

### function `expand`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L220)

The starts of the groups (the default ones, or those named by id), each with its
    phases (the key sets) in order, as (starts, skipped); skipped as (what, why).

    A group is the matrix with its own values over it (resolve\_group); the main matrix is the
    matrix's own lists. A group's "scenes" (the probe's scenes, matrix["scenes"]) and
    "variants" (values for the proxy at load, "proxy\_load", each a start of its own) multiply
    its starts: the id of a start of another group than the main begins with the group's and
    ends with its variant's and scene's. A scene may name "requires" (resources, as the
    techniques do: a scene whose resource is missing is skipped) and "ready", a regular
    expression the probe's line in KSP.log must match for the scene to have been the one
    measured (scene\_unavailable).

### function `_expand_cell`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L274)

The starts one group, scene and variant ask for, each with its phases (the key sets) in order.

    Only what is read at load splits the starts: the frame generation kind
    (frameGenerationTechnique, and the DLSS-G package next to KSP\_x64.exe), and whatever
    "separate\_starts" names. The upscaler, the raytracing mode and Ray Reconstruction
    are the mod's own settings, which the probe sets live through its mod.&lt;key&gt; keys; the
    radiance cache ("radiance\_cache") is the proxy's live key, a rendering of its own for
    the one technique and raytracing mode it names, with the latency models it names; so
    are the opacity micromaps ("opacity\_micromaps"), the last rendering of the start that
    has that technique and mode: the first live 1 makes the passes' pipelines with micromap
    support, which they keep, so no row after it is without.
    A frame generation kind may name a "kind" other than its id (a variant of the same
    technology, its rows checked against that kind), "dlssg\_ini" (sections, keys and values
    written into the DLSS-G package's ini for its start) and "only" (the renderings it is
    measured with: "techniques", "raytracing", and "extras": false for none of the radiance
    cache's and the micromaps').
    Returns (starts, skipped), skipped as (what, why).

### function `_allowed`

[line 368](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L368)

Whether the frame generation kind is measured with the rendering ("only").

### function `_as_list`

[line 383](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L383)

The value as a list: a list stays, anything else becomes a list of one.

### function `_split_value`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L388)

The rendering's value of one "separate\_starts" dimension, as a part of a start's id; renderings
    with different values go into different starts.

### function `_fill`

[line 401](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L401)

The value as text with each {name} replaced by that resource's path; an unknown name stays as written.

### function `_mod_values`

[line 406](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L406)

The mod's settings that make this rendering, by their settings.cfg keys. Every
    phase names all of them, so that none inherits a value from the phase before.

### function `_start`

[line 417](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L417)

One KSP start of a frame generation kind: the settings.cfg and proxy values it loads with, and
    its phases, every rendering with frame generation off (where the kind has those) and on, at each
    step, with each latency model, repeated as phase\_repeats says. plain\_off names the "FG off" rows
    plainly; else they say which kind's files were loaded.

### function `set_package_ini_value`

[line 519](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L519)

The DLSS-G package's ini with section's key set to value: the key's line where the
    section has one, else a line after the section's last one, else the section at the end.
    The rest of the file, its comments and line endings stay.

### function `ini_sets_argument`

[line 557](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L557)

-redefinitionProbeShotIni's value: the sets in order, each with every key the
    matrix varies, so that no set inherits a value from the one before it.

### function `probe_arguments`

[line 563](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L563)

KSP\_x64.exe's arguments for one start: the probe, the scene's, and every set of keys.

### function `command_length`

[line 570](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L570)

The characters of the command line a start launches KSP with (Windows takes 32767).

### function `start_seconds`

[line 575](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L575)

The seconds a start is expected to take: the launch and quit, the flight's wait and each phase's set.

### function `estimate_seconds`

[line 580](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L580)

The seconds the starts are expected to take, with the profile's own start before them where asked.

### function `parse_cfg_values`

[line 587](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L587)

The key = value lines of a settings.cfg, in order.

### function `set_cfg_values`

[line 597](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L597)

settings.cfg with each key set: its line replaced where it is, added before the
    closing brace of the ReDefinition block where it is not.

### function `set_ini_values`

[line 614](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L614)

ReDefinitionProxy.ini with each key set in its [Proxy] section, as xshot.sh does it:
    the first line of a key replaced (GetPrivateProfileString reads the first), a missing
    key appended to the section.

### function `_seconds`

[line 667](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L667)

A log line's time of day, from its hour, minute, second and millisecond strings, in seconds.

### function `_timed_lines`

[line 672](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L672)

(seconds, text) of each timestamped line, the clock carried over midnight. With
    keep, only the lines containing it count: KSP.log holds ModuleManager's log of an
    earlier start, its times a day off, and those must not move the clock.

### function `parse_config`

[line 691](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L691)

The keys of a "Config:" or "Config reloaded:" line, as written (Config.cpp
    Describe). A value with a space in it, "pacing=0.1/0.1/spin 2", stays whole.

### function `_with_parts`

[line 706](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L706)

The parts of the values the proxy writes as one ("latencyBrake=1/4.000000/1/dlssg"; "dlssgMode=on/3f")
    as keys of their own, so that every option of the record can be read by its name. The
    composite value stays as written.

### function `parse_proxy_log`

[line 723](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L723)

What ReDefinitionProxy.log says, each entry with its time: the Config lines at load and on
    reload, the frame time reports, the latency, NVIDIA's latency, the brake, the stages, the
    raytracing's mesh builds, and the lines of the backbuffer, the upscalers and frame generation.

### function `scene_unavailable`

[line 792](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L792)

Why the start's scene was not the one measured, or None: the scene names a line of the probe
    ("ready", a regular expression) that KSP.log must hold, and the probe says why in a line of its
    own when it could not make the scene (it quits then). A start without a "ready" is not checked.

### function `_unfocused_at`

[line 804](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L804)

Whether the proxy's last word on the game's window before t was that it is not in the
    foreground while DLSS-G is asked to generate (SwapChainProxyStreamline.cpp).

### function `parse_ksp_log`

[line 818](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L818)

What KSP.log says of the mod, each entry with its time: the GPU, the upscaler set up, the
    probe's key sets and shots, the profile, Ray Reconstruction, the raytracing mode and the frame
    generation multiplier. Only the mod's lines move the clock (\_timed\_lines).

### function `_align`

[line 860](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L860)

KSP.log's times on the proxy log's clock: both are the local time of day, and a
    run past midnight moves one of them a day on.

### function `_in_window`

[line 872](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L872)

The entries whose interval lies inside the window: a report at time t covers the
    report\_seconds before it.

### function `aggregate`

[line 878](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L878)

One phase's numbers from the proxy's reports in its window: the fps over all frames (frames by
    busy time), the frames shown, the percentiles and the latency medians; a part without reports is
    left out of the result.

### function `_last_before`

[line 918](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L918)

The last entry at or before time t (the entries in time order), or None.

### function `_fg_kind_ran`

[line 927](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L927)

Which frame generation the proxy set up in this start, from its own lines.

### function `phases_of_start`

[line 944](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L944)

Each phase of one start, measured: the window from the proxy's reload of the
    phase's keys plus settle\_seconds to the probe's shot that ends the phase.

### function `rt_builds_of`

[line 1059](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1059)

The frames of a start that built 50 meshes or more, as the proxy logged them, and the
    slowest of them: the raytracing's load spike at the flight's start, which the phases'
    steady frame rates do not show. The proxy's rtBlas\* and rtMegaGeometry keys of the
    start's proxy\_load decide how they were built.

### function `_ratio_findings`

[line 1072](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1072)

The notes the frames presented per rendered frame give a phase of scenario s, and its
    step check: frame generation asked for and not there, held off and there, a step not delivered.

### function `_step_check`

[line 1092](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1092)

What a frame generation step asked for and what the frames per rendered frame show:
    asked "3x" and 2.0 presented per rendered frame is a step the GPU or the driver did not
    deliver (shown\_as the whole number nearest), and so is 2x asked for with 3.0 shown: a
    multiplier that did not reach the proxy. Dynamic has no number to be held to.

### function `_same_number`

[line 1108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1108)

Whether two values are the same number ("1" and "1.000000"), or, where either is not a number, the same text.

### function `_merge_repeats`

[line 1116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1116)

Consecutive phases of the same scenario (phase\_repeats) as one window, from the
    first one's start after its settling time to the last one's end.

### class `_Win32`

[line 1142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1142)

The few user32 calls that bring a process's window forward. Windows only.

### function `_Win32.__init__`

[line 1145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1145)

Loads user32 and kernel32 and declares the argument and return types of the calls used.

### function `_Win32.find_window`

[line 1164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1164)

The process's top-level window, or None.

### function `_Win32.foreground`

[line 1183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1183)

The window in front now.

### function `_Win32.minimised`

[line 1187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1187)

Whether the window is minimised to the taskbar.

### function `_Win32.restore`

[line 1191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1191)

Shows a minimised window again at its size and place.

### function `_Win32.set_foreground`

[line 1195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1195)

Asks Windows to put the window in front; True where it is in front afterwards.

### function `_Win32.set_foreground_attached`

[line 1200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1200)

Sharing the input queue of the window in front is what lets this process take the foreground.

### function `_Win32.alt_tap`

[line 1213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1213)

An Alt press, which Windows counts as input.

### class `Foreground`

[line 1220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1220)

Keeps a process's window in front, as little intrusively as it can. NVIDIA's DLSS-G
    generates nothing while the game's window is not (Streamline: "DLSS-G disabled: window not
    focused"), and a KSP that this tool starts is not given the foreground when another
    program's window is in front. keep() does nothing while the window is in front; else it
    restores it only if it is minimised, asks plainly, then with the input queue of the window
    in front shared, and taps Alt only once for a process, when both failed. After a failure
    it leaves the window alone for FOREGROUND\_RETRY\_SECONDS.

### function `Foreground.__init__`

[line 1229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1229)

For the process pid; win and clock stand in for \_Win32 and time.monotonic in the tests.

### function `Foreground.keep`

[line 1237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1237)

True where the window is in front afterwards; False where there is none, or Windows did
        not allow it.

### function `bring_to_front`

[line 1263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1263)

Makes the top-level window of the process the foreground window once (Foreground). False
    where there is no such window, or Windows did not allow it. Windows only.

### class `Install`

[line 1269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1269)

The KSP install a run uses: its settings files' snapshot and restore, the launch, and the
    DLSS-G package put next to KSP\_x64.exe and taken away again.

### function `Install.__init__`

[line 1273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1273)

For the KSP folder ksp.

### function `Install.path`

[line 1277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1277)

A path inside the KSP folder.

### function `Install.settings_files`

[line 1281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1281)

The settings files of the install (SNAP\_EXT), relative to its folder: those in the folder
        itself, and every one under GameData and PluginData.

### function `Install.snap`

[line 1294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1294)

Copies every settings file into out/files and writes out/snap.json with the snapshot's time;
        returns the number of files copied.

### function `Install.restore`

[line 1324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1324)

Puts the snapshot in out back: changed files copied over, settings files made since removed,
        other files written since only named. Returns the lines that say what was done.

### function `Install.running`

[line 1359](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1359)

Whether a KSP\_x64.exe is running, as tasklist sees it; False where tasklist cannot be run.

### function `Install.launch`

[line 1367](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1367)

KSP\_x64.exe with these arguments, from its own folder, until it quits.

### function `Install.package_in_place`

[line 1403](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1403)

The DLSS-G package's files and folder that lie next to KSP\_x64.exe now.

### function `Install.put_package`

[line 1407](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1407)

Copies the DLSS-G package from its folder next to KSP\_x64.exe, its ini with MaxGeneratedFrames
        and the start's own sections, keys and values set.

### function `Install.remove_package`

[line 1426](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1426)

Deletes the DLSS-G package's files and folder from next to KSP\_x64.exe, those that are there.

### function `Install.build_identity`

[line 1434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1434)

The proxy's dxgi.dll and the mod's ReDefinition.dll in the install: the start of each one's
        SHA-256 and its modification time, by path.

### function `Install.latest_capture_run`

[line 1448](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1448)

The newest "-run" folder under ReDefinitionCaptures (where the probe's shots go), or None.

### function `machine_record`

[line 1457](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1457)

The GPUs and drivers as Windows names them, the CPU and the memory.

### function `nvidia_driver_from_windows`

[line 1485](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1485)

NVIDIA's driver number from Windows' version of it: 32.0.15.9716 is 597.16.

### function `vendor_of`

[line 1493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1493)

The vendor of the machine record's first adapter that names one ("NVIDIA", "AMD", "Intel"), or None.

### function `git_record`

[line 1503](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1503)

The repository's commit, short commit, branch, and whether tracked files have local changes.

### function `run`

[line 1516](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1516)

The run command: checks the install and the starts, snapshots the settings, applies the profile,
    runs each start, restores the settings (also after a failure), then writes the record and the page.

### function `apply_profile`

[line 1601](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1601)

The profile applied in a KSP start of its own, from the given settings. Returns its
    log lines and the mod's settings.cfg as the profile left it: the profile sets the
    mod's own module too (the upscaler's quality and model), so every start begins from
    that file rather than from the one before the profile.

### function `matrix_label`

[line 1625](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1625)

The matrix file as the record names it: relative to the repository, or just its name where it
    lies outside (a matrix of one run kept in a scratch folder, or on another drive).

### function `_save_plan`

[line 1635](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1635)

Writes the run's plan to plan.json in its raw folder, which build\_record reads.

### function `run_start`

[line 1641](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1641)

One start: writes its settings.cfg and proxy ini (the first phase's keys at load), puts the
    DLSS-G package in place where it needs it, launches KSP with the probe, then copies the logs and
    shots this start wrote into the raw folder and puts the settings template back.

### function `resources_of`

[line 1693](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1693)

The resources the matrix's entries may require, by name, each only where its files are there: the
    DLSS-G package, the AMD, XeSS and XeSS-FG DLL folders (the given one, else the KSP folder) and Parallax.

### function `parallax_folder`

[line 1718](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1718)

The folder of Parallax's plugin in the install's GameData (ParallaxContinued, or Parallax in
    older versions; the texture packs, Parallax\_\*, are not it), or None.

### function `parse_ini_sections`

[line 1739](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1739)

An ini file's values by section, comments left out: {"DLSSG": {"Preset": "C"}, ...}.

### function `build_record`

[line 1753](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1753)

The run's record from its raw folder: plan.json and each start's logs, settings, package ini and
    outcome, parsed into its phases (phases\_of\_start); a start without logs says it did not run.

### function `record_groups`

[line 1812](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1812)

The groups a record covers: those it names, the main matrix for a record from before there were groups.

### function `rows_of`

[line 1817](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1817)

The phases of a record as rows; of one group only where it is given.

### function `group_definition`

[line 1831](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1831)

The group's entry of the record's matrix (the main group is the matrix itself).

### function `_baseline_key`

[line 1843](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1843)

The key of the row every row of the group is compared with: the group's baseline, or the
    matrix's, in the scene (and the variant) of the row it is compared with.

### function `_reference_key`

[line 1853](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1853)

The same rendering without frame generation and without a latency model.

### function `_pct`

[line 1862](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1862)

How many percent a lies above b (negative below), or None where either is missing or b is 0.

### function `_fmt`

[line 1869](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1869)

A table cell's number with the digits given, a sign where asked and the unit after; a dash for None.

### function `summary_table`

[line 1877](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1877)

The group's comparison table in Markdown: each row's fps and latency, against the group's
    baseline, the same rendering with frame generation off and no latency model, and the previous
    record; the columns the group's "show" names (ratio, rt\_builds) in addition.

### function `_machine_line`

[line 1925](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1925)

The run's machine in one line: the GPU of the record's vendor (else the first), its driver, the
    CPU, memory, Windows, the screen and render size of the first upscaler that ran, and the refresh rate.

### function `_matrix_shown`

[line 1948](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1948)

The matrix file of a record as the page shows it: a path outside the repository (a record from before
    matrix\_label) only by its name.

### function `_settling`

[line 1955](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1955)

The seconds the record's phases settled before they were measured, as text: those the phases
    name (a group may settle longer than the matrix does), else the record's own. Several values,
    for a record of groups that differ, are joined with a slash.

### function `run_section`

[line 1968](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1968)

A run's section of benchmarks.md: its date, commit, build, machine, profile, groups and matrix,
    and, folded, what ran in each phase, the proxy's load configuration, the package ini, the scene
    arguments and the raytracing's load spikes.

### function `load_records`

[line 2052](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2052)

Every run's record in the folder as (file name, record), by file name, so oldest first.

### function `_wrapped`

[line 2064](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2064)

The text broken into lines of at most width characters; empty for no text.

### function `tables_of`

[line 2069](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2069)

The comparison tables, one section per group: the group's latest record, its rows
    against the group's baseline and, for the fps, against the record of the group before.

### function `group_ids_of`

[line 2104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2104)

The ids of the groups of the record's matrix, the main matrix first.

### function `render_doc`

[line 2109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2109)

benchmarks.md with the table of each group's latest run and every run's section, newest
    first, between the markers; the text around the markers stays as written.

### function `_replace_between`

[line 2118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2118)

The text with what lies between the two markers replaced by body; the markers stay.

### function `write_results`

[line 2125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2125)

Writes the record to docs/development/benchmarks/&lt;stamp&gt;.json and, unless no\_doc, benchmarks.md again.

### function `render`

[line 2136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2136)

The render command: benchmarks.md written again from every record in the results folder.

### function `plan_command`

[line 2146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2146)

The plan command: prints each start with its settings, proxy values and phases, what is skipped,
    and per group the starts, phases and minutes, without running anything.

### function `parse_command`

[line 2182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2182)

The parse command: a run's raw folder read again into its record, written with the page.

### function `main`

[line 2188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2188)

The command line: run, plan, parse and render, with the options they share.

