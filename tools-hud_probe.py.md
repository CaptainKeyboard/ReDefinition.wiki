# tools/hud_probe.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py)

### module `tools/hud_probe.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L1)

What DLSS frame generation does to KSP's HUD, measured in the game.

KSP runs on the launch pad with the HUD showing and the camera turning on the scene probe's
sweep (src/Probe/FlipProbe.cs, -redefinitionProbeShowHud), once per case of a DLSS-G
configuration (the package's preset, the proxy's keys); the proxy's screen recording takes
the frames the monitor shows, generated frames included. Then the HUD's regions of each
generated frame are compared with the rendered frames either side of it.

    python tools/hud\_probe.py run  &lt;out folder&gt; [--cases auto,c,...]    KSP started once per case
    python tools/hud\_probe.py analyze &lt;case folder&gt;... [--regions ...]  the numbers, from the recordings
    python tools/hud\_probe.py truth &lt;reference&gt; &lt;folder&gt;... [--json f]  each recording against a reference one
    python tools/hud\_probe.py crops &lt;case folder&gt; &lt;out folder&gt;          side-by-side crops of the HUD

The KSP install's settings files are copied before the run and put back after it
(tools/benchmark\_matrix.py's Install); the package's files and the experimental DLLs this
tool is told to use (--dxgi, --mod) are removed and put back too. Python 3 with numpy and
Pillow.

### function `case`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L42)

One case: the package's ini with the DLSS-G preset and level 2 logging plus the sections given, the proxy's
    keys, KSP's extra arguments for the flip sweep, or in launch the whole command line in place of the sweep's.

### function `sha`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L102)

The SHA-256 of the file as hex, to tell which build of a DLL is in place.

### function `set_root_display`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L108)

KSP's settings.cfg text with the screen size and full screen set; raises where a key is missing.

### function `run`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L118)

Start KSP once per case with its package ini, proxy keys and settings, and copy each run's logs, shots,
    recording and dumps into &lt;out&gt;/&lt;case&gt;; the install's files and DLLs are put back after.

### function `load_frames`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L219)

The recording's frames in order, a frame the monitor showed again dropped, with the
    game frame each carries (frames.txt).

### function `classify`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L244)

Real or generated. DLSS-G presents its generated frame after the Present of the newer
    rendered frame and before that frame, so the frames sharing a game frame number end with
    the rendered one; the number is stamped from the proxy's Present times, so the order is
    settled by the strict alternation of 2x instead, its phase voted over a window of frames
    by those labels.

### function `parse_regions`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L269)

name:x0,y0,x1,y1 in fractions of the frame, separated by ';'.

### function `grey`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L279)

An RGB image as grey (channel mean).

### function `gradient`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L284)

The magnitude of the grey image's forward differences, one pixel smaller each way.

### function `static_mask`

[line 293](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L293)

The pixels of the box that stay put through the whole recording while the camera
    turns: the HUD where it is opaque (the scene behind it moves, and a pixel of it does not).

### function `psnr`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L302)

The PSNR in dB of a mean square error on 8-bit levels; 99 for none.

### function `measure`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L308)

Per region, over every generated frame with a rendered one on each side: the HUD's
    pixels that never move in the recording (the static mask), the generated frame's
    difference to the mean of the two rendered frames there -- mean absolute, PSNR, the
    share of pixels off by more than bad\_levels -- and its edge sharpness against theirs.

### function `analyze`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L345)

Classify each recording's frames, print the HUD regions' measures of the generated frames, and write them to
    --json if given.

### function `small`

[line 369](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L369)

The RGB image averaged over factor x factor blocks, for the cheap pose match.

### function `scene_window`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L375)

Where the scene alone shows (no HUD): the camera pose is matched on it.

### function `dilate`

[line 381](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L381)

The mask grown by a square of the radius (wrapping at the image's edges).

### function `edge_band`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L391)

The ring of pixels within radius of the edge of the static mask, on either side:
    where the HUD's opaque parts meet what shows through or around them.

### function `against_truth`

[line 397](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L397)

Each frame against the reference frame showing the same camera pose (the closest in
    the scene window), per region, as PSNR by kind of frame: the region's whole box; its
    pixels that never move (the HUD where it is opaque); the ring along the edge of those
    (where the HUD meets the scene); and the edge sharpness of the frame against the
    reference's there. The reference is a rendered frame at every pose, no frame
    generation, so what it shows is what a generated frame should show.

### function `frames_of_kind`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L442)

The frames classified as that kind (real or generated).

### function `truth`

[line 447](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L447)

Measure each recording against the reference recording, per region and kind of frame, print the table and
    write it to --json if given.

### function `crops`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L478)

Save, for three generated frames of the sweep, each region beside the rendered frames before and after it,
    scaled up by --scale.

### function `main`

[line 501](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L501)

Parse the command line and run the subcommand: run, analyze, truth or crops.

