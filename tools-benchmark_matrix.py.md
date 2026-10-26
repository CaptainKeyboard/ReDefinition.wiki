# tools/benchmark_matrix.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py)

## module `tools/benchmark_matrix.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1)

The standing comparison of upscalers, frame generation, raytracing and latency models.

Runs the scene probe's flight (the launch pad, or a field of grass) once per KSP start of a
scenario matrix (tools/benchmark\_matrix.json). It sets the proxy's live keys in turn inside
each start and reads the frame rate and the latency of each phase from the logs. It writes the
run to docs/development/benchmarks/&lt;date-time&gt;.json and the tables in docs/development/benchmarks.md.
The matrix is split into groups: the main matrix runs by default, the others (raytracing
modes, frame generation steps, DLSS-G presets, latency brake targets, build variants, a
grass scene) each by --group NAME.

The KSP install's settings files are copied before the run and put back after it, also
when a start fails (snapshot and restore, as the probe scripts do). Python's standard
library only.

Usage: python tools/benchmark\_matrix.py &lt;command&gt;. The command run runs the default groups (the
main matrix). The command run --group NAME runs one named group, and run --group all runs all. The command plan
prints the groups, starts and phases, with minutes, and runs nothing. The command parse &lt;raw
folder&gt; reads a run's logs again. The command render writes benchmarks.md from the JSON files.

## class `_Win32`

[line 1140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1140)

The few user32 calls that bring a process's window forward. Windows only.

### function `_Win32.__init__`

[line 1143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1143)

Loads user32 and kernel32 and declares the argument and return types of the calls used.

### function `_Win32.find_window`

[line 1162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1162)

The process's top-level window, or None.

### function `_Win32.foreground`

[line 1181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1181)

The window in front now.

### function `_Win32.minimised`

[line 1185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1185)

Whether the window is minimised to the taskbar.

### function `_Win32.restore`

[line 1189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1189)

Shows a minimised window again at its size and place.

### function `_Win32.set_foreground`

[line 1193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1193)

Asks Windows to put the window in front; True where it is in front afterwards.

### function `_Win32.set_foreground_attached`

[line 1198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1198)

Sharing the input queue of the window in front is what lets this process take the foreground.

### function `_Win32.alt_tap`

[line 1211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1211)

An Alt press, which Windows counts as input.

## class `Foreground`

[line 1218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1218)

Keeps a process's window in front, as little intrusively as it can. NVIDIA's DLSS-G
    generates nothing while the game's window is not in front (Streamline: "DLSS-G disabled:
    window not focused"). A KSP that this tool starts is not given the foreground when another
    program's window is in front. The method keep() does nothing while the window is in front.
    Otherwise it restores the window only if it is minimised, asks plainly, then asks with the
    input queue of the window in front shared. When both failed, it taps Alt, only once for a
    process. After a failure it leaves the window alone for FOREGROUND\_RETRY\_SECONDS.

### function `Foreground.__init__`

[line 1227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1227)

For the process pid; win and clock stand in for \_Win32 and time.monotonic in the tests.

### function `Foreground.keep`

[line 1235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1235)

True where the window is in front afterwards; False where there is none, or Windows did
        not allow it.

## class `Install`

[line 1267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1267)

The KSP install a run uses: its settings files' snapshot and restore, the launch, and the
    DLSS-G package put next to KSP\_x64.exe and taken away again.

### function `Install.__init__`

[line 1271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1271)

For the KSP folder ksp.

### function `Install.path`

[line 1275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1275)

A path inside the KSP folder.

### function `Install.settings_files`

[line 1279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1279)

The settings files of the install (SNAP\_EXT), relative to its folder: those in the folder
        itself, and every one under GameData and PluginData.

### function `Install.snap`

[line 1292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1292)

Copies every settings file into out/files and writes out/snap.json with the snapshot's time;
        returns the number of files copied.

### function `Install.restore`

[line 1322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1322)

Puts the snapshot in out back: changed files copied over, settings files made since removed,
        other files written since only named. Returns the lines that say what was done.

### function `Install.running`

[line 1357](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1357)

Whether a KSP\_x64.exe is running, as tasklist sees it; False where tasklist cannot be run.

### function `Install.launch`

[line 1365](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1365)

KSP\_x64.exe with these arguments, from its own folder, until it quits.

### function `Install.package_in_place`

[line 1401](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1401)

The DLSS-G package's files and folder that lie next to KSP\_x64.exe now.

### function `Install.put_package`

[line 1405](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1405)

Copies the DLSS-G package from its folder next to KSP\_x64.exe, its ini with MaxGeneratedFrames
        and the start's own sections, keys and values set.

### function `Install.remove_package`

[line 1424](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1424)

Deletes the DLSS-G package's files and folder from next to KSP\_x64.exe, those that are there.

### function `Install.build_identity`

[line 1432](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1432)

The proxy's dxgi.dll and the mod's ReDefinition.dll in the install: the start of each one's
        SHA-256 and its modification time, by path.

### function `Install.latest_capture_run`

[line 1446](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1446)

The newest "-run" folder under ReDefinitionCaptures (where the probe's shots go), or None.

### function `load_matrix`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L85)

The scenario matrix, read from its JSON file.

### function `_vendor_ok`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L91)

Whether a matrix entry runs on this vendor's GPU: one without "vendors", or a vendor not known, always does.

### function `scenario_label`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L97)

The row's name in the tables: variant, scene, upscaler, raytracing (with RR, cache, micromaps or
    tweak), frame generation (with its step) and latency model, joined by middle dots.

### function `scenario_key`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L118)

The rows' key. The radiance cache's, the opacity micromaps', a tweak's, a frame
    generation step's, a scene's and a variant's rows have theirs. The others keep the key
    they had before those were rows of their own, so that runs before and after compare.

### function `group_list`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L155)

Every group, the main matrix (the matrix's own top-level lists) first.

### function `select_groups`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L162)

The groups a run or plan covers: the default ones, or those named ("all" is every one).

### function `_entry`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L176)

A list entry of a group: an id of the matrix's own list, or a dict that may extend one.

### function `resolve_group`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L192)

The matrix a group runs: the matrix's own values with the group's over them.

    A key the group names that neither the matrix nor a group knows is refused: a misspelt
    "techniques" would leave the matrix's own list in place and run something else.

### function `expand`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L219)

The starts of the groups (the default ones, or those named by id), each with its
    phases (the key sets) in order, as (starts, skipped); skipped as (what, why).

    A group is the matrix with its own values over it (resolve\_group); the main matrix is the
    matrix's own lists. A group's "scenes" (matrix["scenes"]) and "variants" (proxy values at
    load, "proxy\_load") multiply its starts. The id of a start outside the main group begins with the group's and ends with its variant's and scene's. A scene may name
    "requires" (resources; a scene with one missing is skipped) and "ready" (see
    scene\_unavailable).

### function `_expand_cell`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L270)

The starts one group, scene and variant ask for, each with its phases (the key sets) in order.

    Only what is read at load splits the starts: the frame generation kind
    (frameGenerationTechnique, and the DLSS-G package next to KSP\_x64.exe), and whatever
    "separate\_starts" names. The radiance cache ("radiance\_cache") is the proxy's live key, a rendering of its own for
    the one technique and raytracing mode it names, with the latency models it names. So
    are the opacity micromaps ("opacity\_micromaps"), the last rendering of the start that
    has that technique and mode.
    Returns (starts, skipped), skipped as (what, why).

### function `_allowed`

[line 357](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L357)

Whether the frame generation kind is measured with the rendering ("only").

    The kind's "only" names the renderings it is measured with: "techniques", "raytracing", and
    "extras": false for none of the radiance cache's, the micromaps' and the tweaks'.

### function `_as_list`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L375)

The value as a list: a list stays, anything else becomes a list of one.

### function `_split_value`

[line 380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L380)

The rendering's value of one "separate\_starts" dimension, as a part of a start's id; renderings
    with different values go into different starts.

### function `_fill`

[line 393](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L393)

The value as text with each {name} replaced by that resource's path; an unknown name stays as written.

### function `_mod_values`

[line 398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L398)

The mod's settings that make this rendering, by their settings.cfg keys. The upscaler,
    the raytracing mode and Ray Reconstruction are the mod's own settings, which the probe sets
    live through its mod.&lt;key&gt; keys. Every phase names all of them, so that none inherits a
    value from the phase before.

### function `_start`

[line 411](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L411)

One KSP start of a frame generation kind. It holds the settings.cfg and proxy values the start
    loads with, and its phases. The phases are every rendering with frame generation off (where the
    kind has those) and on, at each step, with each latency model, repeated as phase\_repeats says.
    The argument plain\_off names the "FG off" rows plainly, else they say which kind's files were
    loaded. A kind may name a "kind" other than
    its id (a variant of the same technology, its rows checked against that kind) and "dlssg\_ini"
    (sections, keys and values written into the DLSS-G package's ini for its start).

### function `set_package_ini_value`

[line 516](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L516)

The DLSS-G package's ini with section's key set to value: the key's line where the
    section has one, else a line after the section's last one, else the section at the end.
    The rest of the file, its comments and line endings stay.

### function `ini_sets_argument`

[line 554](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L554)

-redefinitionProbeShotIni's value: the sets in order, each with every key the
    matrix varies, so that no set inherits a value from the one before it.

### function `probe_arguments`

[line 560](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L560)

KSP\_x64.exe's arguments for one start: the probe, the scene's, and every set of keys.

### function `command_length`

[line 567](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L567)

The characters of the command line a start launches KSP with (Windows takes 32767).

### function `start_seconds`

[line 572](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L572)

The seconds a start is expected to take: the launch and quit, the flight's wait and each phase's set.

### function `estimate_seconds`

[line 577](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L577)

The seconds the starts are expected to take, with the profile's own start before them where asked.

### function `parse_cfg_values`

[line 584](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L584)

The key = value lines of a settings.cfg, in order.

### function `set_cfg_values`

[line 594](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L594)

settings.cfg with each key set: its line replaced where it is, added before the
    closing brace of the ReDefinition block where it is not.

### function `set_ini_values`

[line 611](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L611)

ReDefinitionProxy.ini with each key set in its [Proxy] section, as xshot.sh does it:
    the first line of a key replaced (GetPrivateProfileString reads the first), a missing
    key appended to the section.

### function `_seconds`

[line 664](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L664)

A log line's time of day, from its hour, minute, second and millisecond strings, in seconds.

### function `_timed_lines`

[line 669](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L669)

(seconds, text) of each timestamped line, the clock carried over midnight. With
    keep, only the lines containing it count: KSP.log holds ModuleManager's log of an
    earlier start, its times a day off, and those must not move the clock.

### function `parse_config`

[line 688](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L688)

The keys of a "Config:" or "Config reloaded:" line, as written (Config.cpp
    Describe). A value with a space in it, "pacing=0.1/0.1/spin 2", stays whole.

### function `_with_parts`

[line 703](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L703)

The parts of the values the proxy writes as one ("latencyBrake=1/4.000000/1/dlssg"; "dlssgMode=on/3f")
    as keys of their own, so that every option of the record can be read by its name. The
    composite value stays as written.

### function `parse_proxy_log`

[line 720](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L720)

What ReDefinitionProxy.log says, each entry with its time. It holds the Config lines at load
    and on reload, the frame time reports, the latency, NVIDIA's latency and the brake. It also
    holds the stages, the raytracing's mesh builds, and the lines of the backbuffer, the upscalers
    and frame generation.

### function `scene_unavailable`

[line 790](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L790)

Why the start's scene was not the one measured, or None. The scene names a line of the probe
    ("ready", a regular expression) that KSP.log must hold. The probe says why in a line of its
    own when it could not make the scene (it quits then). A start without a "ready" is not checked.

### function `_unfocused_at`

[line 802](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L802)

Whether the proxy's last word on the game's window before t was that it is not in the
    foreground while DLSS-G is asked to generate (SwapChainProxyStreamline.cpp).

### function `parse_ksp_log`

[line 816](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L816)

What KSP.log says of the mod, each entry with its time: the GPU, the upscaler set up, the
    probe's key sets and shots, the profile, Ray Reconstruction, the raytracing mode and the frame
    generation multiplier. Only the mod's lines move the clock (\_timed\_lines).

### function `_align`

[line 858](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L858)

KSP.log's times on the proxy log's clock: both are the local time of day, and a
    run past midnight moves one of them a day on.

### function `_in_window`

[line 870](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L870)

The entries whose interval lies inside the window: a report at time t covers the
    report\_seconds before it.

### function `aggregate`

[line 876](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L876)

One phase's numbers from the proxy's reports in its window: the fps over all frames (frames by
    busy time), the frames shown, the percentiles and the latency medians; a part without reports is
    left out of the result.

### function `_last_before`

[line 916](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L916)

The last entry at or before time t (the entries in time order), or None.

### function `_fg_kind_ran`

[line 925](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L925)

Which frame generation the proxy set up in this start, from its own lines.

### function `phases_of_start`

[line 942](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L942)

Each phase of one start, measured: the window from the proxy's reload of the
    phase's keys plus settle\_seconds to the probe's shot that ends the phase.

### function `rt_builds_of`

[line 1057](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1057)

The frames of a start that built 50 meshes or more, as the proxy logged them, and the
    slowest of them: the raytracing's load spike at the flight's start, which the phases'
    steady frame rates do not show. The proxy's rtBlas\* and rtMegaGeometry keys of the
    start's proxy\_load decide how they were built.

### function `_ratio_findings`

[line 1070](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1070)

The notes the frames presented per rendered frame give a phase of scenario s, and its
    step check: frame generation asked for and not there, held off and there, a step not delivered.

### function `_step_check`

[line 1090](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1090)

What a frame generation step asked for and what the frames per rendered frame show.
    Asked "3x" and 2.0 presented per rendered frame is a step the GPU or the driver did not
    deliver (shown\_as the whole number nearest). So is 2x asked for with 3.0 shown, which is a
    multiplier that did not reach the proxy. Dynamic has no number to be held to.

### function `_same_number`

[line 1106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1106)

Whether two values are the same number ("1" and "1.000000"), or, where either is not a number, the same text.

### function `_merge_repeats`

[line 1114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1114)

Consecutive phases of the same scenario (phase\_repeats) as one window, from the
    first one's start after its settling time to the last one's end.

### function `bring_to_front`

[line 1261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1261)

Makes the top-level window of the process the foreground window once (Foreground). False
    where there is no such window, or Windows did not allow it. Windows only.

### function `machine_record`

[line 1455](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1455)

The GPUs and drivers as Windows names them, the CPU and the memory.

### function `nvidia_driver_from_windows`

[line 1483](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1483)

NVIDIA's driver number from Windows' version of it: 32.0.15.9716 is 597.16.

### function `vendor_of`

[line 1491](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1491)

The vendor of the machine record's first adapter that names one ("NVIDIA", "AMD", "Intel"), or None.

### function `git_record`

[line 1501](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1501)

The repository's commit, short commit, branch, and whether tracked files have local changes.

### function `run`

[line 1514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1514)

The run command: checks the install and the starts, snapshots the settings, applies the profile,
    runs each start, restores the settings (also after a failure), then writes the record and the page.

### function `apply_profile`

[line 1599](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1599)

The profile applied in a KSP start of its own, from the given settings. Returns its
    log lines and the mod's settings.cfg as the profile left it. The profile sets the
    mod's own module too (the upscaler's quality and model), so every start begins from
    that file rather than from the one before the profile.

### function `matrix_label`

[line 1623](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1623)

The matrix file as the record names it: relative to the repository, or just its name where it
    lies outside (a matrix of one run kept in a scratch folder, or on another drive).

### function `_save_plan`

[line 1633](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1633)

Writes the run's plan to plan.json in its raw folder, which build\_record reads.

### function `run_start`

[line 1639](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1639)

One start. It writes its settings.cfg and proxy ini (the first phase's keys at load), puts the
    DLSS-G package in place where it needs it, and launches KSP with the probe. Then it copies the
    logs and shots this start wrote into the raw folder and puts the settings template back.

### function `resources_of`

[line 1691](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1691)

The resources the matrix's entries may require, by name, each only where its files are there: the
    DLSS-G package, the AMD, XeSS and XeSS-FG DLL folders (the given one, else the KSP folder) and Parallax.

### function `parallax_folder`

[line 1716](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1716)

The folder of Parallax's plugin in the install's GameData (ParallaxContinued, or Parallax in
    older versions; the texture packs, Parallax\_\*, are not it), or None.

### function `parse_ini_sections`

[line 1737](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1737)

An ini file's values by section, comments left out: {"DLSSG": {"Preset": "C"}, ...}.

### function `build_record`

[line 1751](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1751)

The run's record from its raw folder: plan.json and each start's logs, settings, package ini and
    outcome, parsed into its phases (phases\_of\_start); a start without logs says it did not run.

### function `record_groups`

[line 1810](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1810)

The groups a record covers: those it names, the main matrix for a record from before there were groups.

### function `rows_of`

[line 1815](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1815)

The phases of a record as rows; of one group only where it is given.

### function `group_definition`

[line 1829](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1829)

The group's entry of the record's matrix (the main group is the matrix itself).

### function `_baseline_key`

[line 1841](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1841)

The key of the row every row of the group is compared with: the group's baseline, or the
    matrix's, in the scene (and the variant) of the row it is compared with.

### function `_reference_key`

[line 1851](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1851)

The same rendering without frame generation and without a latency model.

### function `_pct`

[line 1860](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1860)

How many percent a lies above b (negative below), or None where either is missing or b is 0.

### function `_fmt`

[line 1867](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1867)

A table cell's number with the digits given, a sign where asked and the unit after; a dash for None.

### function `summary_table`

[line 1875](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1875)

The group's comparison table in Markdown. It holds each row's fps and latency, against the
    group's baseline (the same rendering with frame generation off and no latency model) and the
    previous record. The columns the group's "show" names (ratio, rt\_builds) come in addition.

### function `_machine_line`

[line 1923](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1923)

The run's machine in one line: the GPU of the record's vendor (else the first), its driver, the
    CPU, memory, Windows, the screen and render size of the first upscaler that ran, and the refresh rate.

### function `_matrix_shown`

[line 1946](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1946)

The matrix file of a record as the page shows it: a path outside the repository (a record from before
    matrix\_label) only by its name.

### function `_settling`

[line 1953](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1953)

The seconds the record's phases settled before they were measured, as text: those the phases
    name (a group may settle longer than the matrix does), else the record's own. Several values,
    for a record of groups that differ, are joined with a slash.

### function `run_section`

[line 1966](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L1966)

A run's section of benchmarks.md: its date, commit, build, machine, profile, groups and matrix,
    and, folded, what ran in each phase, the proxy's load configuration, the package ini, the scene
    arguments and the raytracing's load spikes.

### function `load_records`

[line 2050](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2050)

Every run's record in the folder as (file name, record), by file name, so oldest first.

### function `_wrapped`

[line 2062](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2062)

The text broken into lines of at most width characters; empty for no text.

### function `tables_of`

[line 2067](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2067)

The comparison tables, one section per group: the group's latest record, its rows
    against the group's baseline and, for the fps, against the record of the group before.

### function `group_ids_of`

[line 2102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2102)

The ids of the groups of the record's matrix, the main matrix first.

### function `render_doc`

[line 2107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2107)

benchmarks.md with the table of each group's latest run and every run's section, newest
    first, between the markers; the text around the markers stays as written.

### function `_replace_between`

[line 2116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2116)

The text with what lies between the two markers replaced by body; the markers stay.

### function `write_results`

[line 2123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2123)

Writes the record to docs/development/benchmarks/&lt;stamp&gt;.json and, unless no\_doc, benchmarks.md again.

### function `render`

[line 2134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2134)

The render command: benchmarks.md written again from every record in the results folder.

### function `plan_command`

[line 2144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2144)

The plan command: prints each start with its settings, proxy values and phases, what is skipped,
    and per group the starts, phases and minutes, without running anything.

### function `parse_command`

[line 2180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2180)

The parse command: a run's raw folder read again into its record, written with the page.

### function `main`

[line 2186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/benchmark_matrix.py#L2186)

The command line: run, plan, parse and render, with the options they share.

