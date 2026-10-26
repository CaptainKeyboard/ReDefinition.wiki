# tools/tests/test_benchmark_matrix.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py)

### module `tools/tests/test_benchmark_matrix.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1)

The log parser and the matrix of tools/benchmark\_matrix.py, on excerpts of the logs a
probe start writes (tools/tests/fixtures).

    python -m unittest

### function `fixture`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L19)

The text of a log excerpt in tools/tests/fixtures.

### function `scenario`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L25)

A scenario of the AMD DLL at raytracing Off as \_start makes one, with the frame generation and latency model given.

### function `fixture_start`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L33)

The start the fixture logs were written by: frame generation off without a latency model, then FSR's with Reflex
and the brake.

### class `ConfigLineTest`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L43)

The proxy's "Config:" line read back into its keys (parse\_config).

### function `ConfigLineTest.test_values_with_a_space_stay_whole`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L45)

A value with a space in it (the pacing's spin) stays whole, and the keys after it are read.

### function `ConfigLineTest.test_the_reload_note_is_not_a_value`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L52)

The note in brackets after a reloaded configuration's keys is left out of the values.

### class `ProxyLogTest`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L58)

The fixture's proxy log as parse\_proxy\_log reads it.

### function `ProxyLogTest.setUp`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L60)

The fixture's proxy log, parsed again for each test.

### function `ProxyLogTest.test_load_and_reloads`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L64)

The first Config line is the load's, the three after it are reloads, each with its values.

### function `ProxyLogTest.test_reports`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L70)

A frame time report's frames, mean, frames displayed and refresh rate, and the number of reports.

### function `ProxyLogTest.test_latency_lines`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L79)

The latency lines' lowering, NVIDIA's latency reports and the brake's waits are read.

### function `ProxyLogTest.test_frame_generation_kind`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L86)

The fixture's lines say that FSR's frame generation was set up.

### class `RtBuildTest`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L91)

The raytracing's mesh build lines of the proxy log and their summary for a start.

### function `RtBuildTest.test_the_mesh_builds_of_a_start`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L101)

Only the lines with the GPU's time count; the summary adds frames, meshes and triangles and keeps the slowest
times; no build gives None.

### function `RtBuildTest.test_the_default_matrix_pins_the_build_keys`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L112)

The default matrix sets every BLAS, TLAS and Mega Geometry key at load, so that no run takes the install's.

### class `KspLogTest`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L120)

The fixture's KSP.log as parse\_ksp\_log reads it.

### function `KspLogTest.test_probe_lines`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L122)

The GPU, the upscaler that ran with its mode and render size, the probe's key sets and its shots by index.

### class `PhaseTest`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L133)

Each phase of a start measured in its window from both logs (phases\_of\_start).

### function `PhaseTest.phases`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L135)

The fixture logs' phases for the start given, with 3 s of settling.

### function `PhaseTest.test_each_phase_measured_inside_its_window`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L140)

The FG off and the FSR phase: reports, fps, latency, NVIDIA's latency, the brake, the frame generation that ran
and the proxy's configuration, without warnings.

### function `PhaseTest.test_what_did_not_run_as_asked_is_named`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L165)

An upscaler, a proxy key and frame generation other than the phase asked for each give a warning.

### function `PhaseTest.test_mod_keys_and_the_settling_time_of_a_phase`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L176)

A phase's own settling time moves its window's start, mod.&lt;key&gt; keys are not checked against the proxy, and a
raytracing mode other than the one asked for is named.

### function `PhaseTest.test_a_setting_the_probe_does_not_know_is_a_problem`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L198)

The probe's "no setting" line becomes a problem of the start.

### function `PhaseTest.test_a_missing_phase_is_a_problem`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L204)

A phase the probe never set is left out, and the start's problems say how many sets it made.

### function `PhaseTest.test_repeated_phases_are_one`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L213)

Consecutive phases of one key merge into one window, their repeats counted and their warnings joined.

### class `ClockTest`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L225)

The logs' times of day turned into one clock that runs on past midnight (\_timed\_lines).

### function `ClockTest.test_midnight`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L227)

A line after midnight lies one second after the one before it, not a day before.

### function `ClockTest.test_a_stale_line_of_another_day_does_not_move_the_ksp_clock`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L232)

ModuleManager's line of an earlier start in KSP.log leaves the clock of the mod's lines alone.

### class `MatrixTest`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L243)

The default matrix's main group expanded into starts and phases (expand).

### function `MatrixTest.setUp`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L247)

The default matrix, read again for each test, which may change it.

### function `MatrixTest.test_default_matrix_on_nvidia`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L252)

On NVIDIA with every resource: the FSR, DLSS-G and preset C starts, their phase counts, values at load and
row labels; Anti-Lag 2 skipped.

### function `MatrixTest.test_preset_c_is_a_start_of_its_own_with_the_rows_it_names`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L276)

DLSS-G's preset C is a start of its own with only the renderings it names, checked as DLSS-G, its rows keyed
apart, the rest as the plain DLSS-G start.

### function `MatrixTest.test_the_first_phase_after_a_change_settles_longer`

[line 299](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L299)

The first phase after a change of the rendering is a rebuild with the longer settling, run twice.

### function `MatrixTest.test_the_start_begins_with_its_first_rendering`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L314)

The start's settings.cfg holds its first rendering's upscaler and raytracing, with frame generation on.

### function `MatrixTest.test_without_the_files_their_starts_are_skipped`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L321)

Without the DLLs and the DLSS-G package, the techniques and kinds that need them are skipped with their reason.

### function `MatrixTest.test_on_amd`

[line 330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L330)

On AMD: one FSR start without DLSS, and Anti-Lag 2 among the latency models.

### function `MatrixTest.test_separate_starts`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L337)

"separate\_starts" by technique splits each kind's start per upscaler, each with its own settings and proxy values.

### function `MatrixTest.test_a_technique_is_one_line`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L347)

A technique added to the matrix is measured at every raytracing mode with nothing else to name.

### function `MatrixTest.test_every_set_names_every_key`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L354)

Every key set of the probe's argument names every key the matrix varies, the first in a fixed order.

### function `MatrixTest.test_the_radiance_cache_is_a_rendering_of_its_own`

[line 368](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L368)

The radiance cache is a rendering of its own at FSR 3 and RT Full without a latency model, keyed apart, right
after the plain one; XeSS-FG's start takes it with XeLL.

### function `MatrixTest.test_the_opacity_micromaps_are_the_last_rendering_of_the_start`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L394)

The micromaps' phases end each start that has them, only their key at 1, also with separate starts.

### function `MatrixTest.test_xessfg_runs_with_xell_alone`

[line 424](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L424)

XeSS-FG's start loads its DLLs and runs with XeLL alone, and no other start has XeLL.

### function `MatrixTest.test_dlssg_rows_are_their_own`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L441)

DLSS-G's rows have keys of their own: no scenario key appears in two places of the run.

### function `MatrixTest.test_estimate`

[line 450](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L450)

The default run on NVIDIA with every resource is estimated at 25 to 35 minutes.

### class `FileEditTest`

[line 458](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L458)

The edits of the proxy's ini and the mod's settings.cfg, and NVIDIA's driver number.

### function `FileEditTest.test_ini`

[line 461](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L461)

The first line of a [Proxy] key is set, comments and later lines of it stay, a missing key goes at the
section's end, CRLF kept.

### function `FileEditTest.test_cfg`

[line 468](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L468)

A key of settings.cfg is replaced where it is, a missing one added before the closing brace.

### function `FileEditTest.test_driver`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L474)

Windows' driver version 32.0.15.9716 is NVIDIA's 597.16; no version gives None.

### class `InstallTest`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L480)

The install's snapshot and restore, the profile start and the DLSS-G package, in a temporary KSP folder.

### function `InstallTest.setUp`

[line 483](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L483)

A temporary KSP folder with KSP's settings, the proxy's ini, the mod's settings.cfg and a DLL that is not a
settings file.

### function `InstallTest.tearDown`

[line 494](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L494)

Deletes the temporary folder with the KSP folder and the snapshot in it.

### function `InstallTest.write`

[line 499](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L499)

Writes the text to the file, replacing what it held.

### function `InstallTest.test_snapshot_and_restore`

[line 504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L504)

The snapshot takes the three settings files, and the restore puts back the one the run changed.

### function `InstallTest.test_restore_removes_settings_files_the_run_made`

[line 514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L514)

A settings file the run made is removed; a file of KSP's own written since stays and is only named.

### function `InstallTest.package`

[line 528](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L528)

A DLSS-G package folder in the temporary folder, with an extra folder (sr); without its runtime folder where
not complete.

### function `InstallTest.test_a_partial_package_is_removed_after_the_start`

[line 540](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L540)

A copy of the package that fails half way is removed and KSP is not started; the next copy clears a stale one.

### function `InstallTest.test_the_starts_begin_from_the_settings_the_profile_left`

[line 559](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L559)

apply\_profile returns the settings.cfg the profile start left, and a start's values are set over that.

### function `InstallTest.test_a_profile_that_did_not_apply_stops_the_run`

[line 579](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L579)

A profile start without an "applied" line raises, which stops the run.

### function `InstallTest.test_a_start_writes_its_values_into_the_packages_ini`

[line 587](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L587)

The package's ini gets the ceiling and the start's values by section, its comments and CRLF line endings kept.

### function `InstallTest.test_the_packages_ini_values`

[line 604](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L604)

set\_package\_ini\_value replaces a key, adds one to its section or a missing section, and skips commented keys.

### function `InstallTest.test_package_in_and_out`

[line 614](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L614)

The package is copied without the folders it does not use (sr), with the ceiling set, and removed again.

### class `FakeWindows`

[line 630](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L630)

The calls of bm.\_Win32, with a window that Windows lets through after `allow` of them.

### function `FakeWindows.__init__`

[line 634](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L634)

Window 7, the window in front, whether 7 is minimised, and the one call Windows lets through.

### function `FakeWindows.find_window`

[line 642](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L642)

Every process has window 7.

### function `FakeWindows.foreground`

[line 646](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L646)

The window in front now.

### function `FakeWindows.minimised`

[line 650](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L650)

Whether window 7 is minimised.

### function `FakeWindows.restore`

[line 654](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L654)

Notes the call and shows the window again.

### function `FakeWindows._try`

[line 659](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L659)

Notes the call; the one allow names puts window 7 in front. True where it is in front.

### function `FakeWindows.set_foreground`

[line 666](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L666)

The plain request, noted as "plain".

### function `FakeWindows.set_foreground_attached`

[line 670](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L670)

The request with the input queue shared, noted as "attached".

### function `FakeWindows.alt_tap`

[line 674](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L674)

The Alt press, noted as "alt".

### class `StagesLineTest`

[line 679](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L679)

The latency stages line, as the proxy's source writes it, read by parse\_proxy\_log.

### function `StagesLineTest.test_the_parser_reads_the_line_the_proxy_writes`

[line 680](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L680)

The five labels are the proxy's (LowLatency.cpp, names[]): both change together.

### class `ForegroundTest`

[line 698](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L698)

Foreground's ways of keeping the game's window in front, on FakeWindows.

### function `ForegroundTest.test_no_window_of_a_process_that_is_not_there`

[line 700](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L700)

A process id without a window gives False.

### function `ForegroundTest.test_a_window_in_front_is_left_alone`

[line 704](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L704)

A window in front, even one that says it is minimised, gets no call.

### function `ForegroundTest.test_the_gentlest_way_that_works_is_the_one_taken`

[line 710](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L710)

The plain request comes first; the one with the input queue shared only where the plain one failed.

### function `ForegroundTest.test_a_window_is_restored_only_where_it_is_minimised`

[line 719](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L719)

Restore is called only for a minimised window, before the request.

### function `ForegroundTest.test_alt_is_tapped_once_and_last`

[line 729](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L729)

Alt is tapped only after both requests failed, once for a process; after a refusal the window is left alone
for the retry time.

### function `ForegroundTest.test_the_wait_ends_once_the_window_is_in_front`

[line 745](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L745)

A window found in front ends the wait after a refusal, so that the next keep asks again at once.

### function `ForegroundTest.test_the_help_says_the_machine_is_not_to_be_used`

[line 758](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L758)

The command line's help says not to use the machine while a run is going.

### function `ForegroundTest.test_the_games_window_out_of_the_foreground_is_told_by_the_proxys_last_word`

[line 767](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L767)

\_unfocused\_at follows the proxy's last DLSS-G line on the window's focus before the time given.

### class `DocTest`

[line 781](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L781)

benchmarks.md made from records of the fixture's start: the tables and the runs' sections.

### function `DocTest.record`

[line 783](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L783)

A record of the fixture's start, its fps scaled, on a fixed machine, commit and profile.

### function `DocTest.test_table_and_runs`

[line 801](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L801)

Table and runs replace what lay between the markers, rows compare with the baseline and the run before, and
the newest run comes first.

### function `DocTest.matrix_line`

[line 816](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L816)

The "Matrix" line of the record's run section.

### function `DocTest.test_the_matrix_line_names_the_settling_the_phases_had`

[line 821](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L821)

The line's settling seconds are the phases' own, those of starts that differ joined with a slash.

### function `DocTest.test_a_matrix_outside_the_repository_is_named_by_its_file`

[line 837](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L837)

A matrix file outside the repository is named by its file name, one inside by its path relative to it.

### function `read_source`

[line 850](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L850)

The text of a file of the repository, by its path's parts.

### class `GroupTest`

[line 856](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L856)

The default matrix's groups: their selection, their expansion and each group's starts and phases.

### function `GroupTest.setUp`

[line 860](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L860)

The default matrix, read again for each test, which may change it.

### function `GroupTest.starts`

[line 864](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L864)

The starts of one group on NVIDIA with every resource.

### function `GroupTest.test_the_default_run_is_the_main_matrix`

[line 869](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L869)

Without --group only the main matrix runs; "all", named and unknown groups; no other group is a default.

### function `GroupTest.test_every_group_expands_with_unique_rows_and_starts`

[line 882](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L882)

Every group expands to starts of its own with unique ids and rows, and one key set per phase.

### function `GroupTest.test_every_phase_of_every_group_names_the_live_rendering_keys`

[line 896](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L896)

A group without the radiance cache, the micromaps or the cut-out tests still sets their keys to 0 in every
        phase: left out, the install's ini would decide, and a player with rtOpacityMicromaps=1 in it would
        measure every group with micromaps.

### function `GroupTest.test_a_key_no_group_has_is_refused`

[line 912](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L912)

A misspelt key in a group is refused; the keys only a group has are not.

### function `GroupTest.test_no_start_has_a_command_line_past_what_windows_takes`

[line 923](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L923)

No start of any group passes Windows' command line limit, and the probe's arguments begin and end as they must.

### function `GroupTest.test_raytracing_modes`

[line 931](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L931)

rt-modes: FSR 3 and DLSS at every raytracing mode, DLSS with RR on and off, FG off and FSR's, no latency model.

### function `GroupTest.test_frame_generation_steps`

[line 947](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L947)

frame-steps: DLSS-G's start sets each multiplier live at RT Off and Full with the ceiling raised; FSR's start
names 2x; the step's key and reference row.

### function `GroupTest.test_the_main_matrix_has_no_steps`

[line 975](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L975)

No phase of the main matrix names the frame generation multiplier.

### function `GroupTest.test_presets_across_the_four_upscalers`

[line 982](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L982)

dlssg-presets: Auto and C each a start over the four upscalers at RT Off and Full; FSR's start has the rows
without frame generation.

### function `GroupTest.test_latency_brake_targets`

[line 1002](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1002)

latency-brake: the brake at 4, 2 and 1 ms beside no latency model, with FSR's and DLSS-G's frame generation.

### function `GroupTest.test_build_variants_are_starts_of_their_own`

[line 1015](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1015)

blas: each build variant a start of its own with its proxy values at load, two phases each, under 25 minutes.

### function `GroupTest.test_the_grass_scene_is_a_dimension`

[line 1040](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1040)

grass: the pad and the grass scene each a start, with the probe's argument, row keys and labels, and the extra
renderings in both, the micromaps last.

### function `GroupTest.test_the_grass_scene_needs_parallax`

[line 1068](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1068)

Without Parallax the grass scene is skipped with its reason; the other groups stay the same.

### function `GroupTest.test_a_start_carries_the_line_its_scene_must_leave_in_the_log`

[line 1079](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1079)

The grass start's "ready" pattern matches only the probe's line of a landed pod on grassland, the probe's
reason is kept, and SceneProbe.cs writes those lines.

### function `GroupTest.test_a_scene_that_was_not_made_has_no_rows`

[line 1098](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1098)

A start without its scene's line has no phases and says why; with the line it is measured.

### function `GroupTest.test_a_start_without_rows_is_said_in_its_groups_table`

[line 1116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1116)

A group's start without phases is named in that group's section of the page with its problem.

### function `GroupTest.test_parallax_is_found_by_its_plugin`

[line 1125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1125)

Parallax's folder is the one with a Parallax DLL in its Plugins, not a texture pack's.

### function `GroupTest.test_a_scene_the_matrix_does_not_define_is_refused`

[line 1143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1143)

A group that names a scene the matrix does not define raises.

### function `GroupTest.test_a_group_may_extend_and_name_entries`

[line 1149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1149)

A group takes entries by id or extends them; an id the matrix lacks raises.

### function `GroupTest.test_the_plan_names_each_groups_phases_and_minutes`

[line 1162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1162)

plan prints the table of groups with starts, phases and minutes, and names the groups left out.

### function `GroupTest.test_the_help_names_the_groups`

[line 1180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1180)

The run command's help and the module's text both name --group.

### function `GroupTest.test_the_estimate_of_the_default_run_stays`

[line 1190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1190)

The default run on NVIDIA with every resource stays under an hour.

### class `StepCheckTest`

[line 1196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1196)

The frame generation step checked against the frames presented per rendered frame (\_step\_check).

### function `StepCheckTest.test_a_step_the_gpu_did_not_deliver_is_named`

[line 1198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1198)

3x shown as 2.0 is not delivered, within the tolerance it is; Dynamic, no step and FG off are not held to one.

### function `StepCheckTest.test_the_phase_carries_the_check_and_the_warning`

[line 1212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1212)

A phase with a step carries its check, and a warning where the step was not delivered.

### function `StepCheckTest.test_a_step_that_is_over_delivered_is_named_as_well`

[line 1226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1226)

More frames than the step asked for is not delivered either; the tolerance's edge; rounding half up.

### function `StepCheckTest.test_a_repeated_phase_is_judged_on_the_merged_window`

[line 1237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1237)

The first pass of a rendering's first phase has the frame generation coming up (1.7 shown per rendered frame);
        the phase is both passes, 1.85, and its step check, its notes and the frame generation that ran are of that.

### function `StepCheckTest.test_the_multiplier_lines_of_the_phase_are_kept`

[line 1277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1277)

The proxy's and the mod's multiplier lines are read, and a phase keeps its frame generation lines.

### class `OptionsRecordTest`

[line 1288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1288)

The options a record keeps: the proxy's configuration and its parts, the mod's multiplier, the package's ini.

### function `OptionsRecordTest.test_composite_values_have_their_parts`

[line 1291](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1291)

The brake's and the DLSS-G mode's composite values give their parts as keys, with the defaults where a part
is missing.

### function `OptionsRecordTest.test_the_proxys_config_line_holds_every_key_it_reads`

[line 1302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1302)

Every ini key Config.cpp reads is in the line the record keeps: the options of a phase are the line's.

### function `OptionsRecordTest.test_the_mods_multiplier_is_a_setting_the_probe_sets_by_key`

[line 1323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1323)

The mod has the frameGenerationMultiplier setting, and the probe sets the mod's settings by mod.&lt;key&gt; keys.

### function `OptionsRecordTest.test_the_package_ini_is_read_by_section`

[line 1331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1331)

parse\_ini\_sections reads the values by section, comments left out and the spaces around "=" trimmed.

### function `OptionsRecordTest.test_a_record_names_the_package_ini_and_the_scene_of_each_start`

[line 1337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1337)

build\_record of a raw folder gives each start and phase its group, scene, package ini, proxy ini and settings.

### class `GroupDocTest`

[line 1370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1370)

The page's tables per group, from records of a group "steps".

### function `GroupDocTest.group_record`

[line 1372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1372)

A DocTest record as a run of one group with the ratio columns, its second phase a 3x step not delivered.

### function `GroupDocTest.test_one_table_a_group_with_its_own_latest_run`

[line 1386](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1386)

Each group gets a table from its own latest run, compared with the group's run before, with the columns it
asks for.

### function `GroupDocTest.test_the_rt_build_columns`

[line 1406](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1406)

A group that shows rt\_builds gets the build columns, the times to two digits.

### function `GroupDocTest.test_a_scene_compares_with_its_own_baseline`

[line 1416](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1416)

A row of another scene compares with the baseline in that scene.

### class `PageClaimsTest`

[line 1424](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1424)

What docs/development/benchmarks.md says about the plan is what plan prints.

### function `PageClaimsTest.setUp`

[line 1429](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1429)

The default matrix and the text of the benchmarks page.

### function `PageClaimsTest.test_the_group_table_has_the_starts_phases_and_minutes_of_the_plan`

[line 1434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1434)

The page's table of groups has the starts, phases and minutes the plan computes, in the matrix's order.

### function `PageClaimsTest.test_the_text_on_the_default_run_is_the_plans`

[line 1444](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/tests/test_benchmark_matrix.py#L1444)

The page's numbers for the default run, with every file and with none, are the plan's.

