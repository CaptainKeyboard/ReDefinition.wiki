# tools/hud_probe.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py)

## module `tools/hud_probe.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L1)

What DLSS frame generation does to KSP's HUD, measured in the game.

KSP runs on the launch pad with the HUD showing and the camera turning on the scene probe's
sweep (src/Probe/FlipProbe.cs, -redefinitionProbeShowHud). It runs once per case of a DLSS-G
configuration (the package's preset, the proxy's keys). The proxy's screen recording takes
the frames the monitor shows, generated frames included. Then the HUD's regions of each
generated frame are compared with the rendered frames either side of it.

The KSP install's settings files are copied before the run and put back after it
(tools/benchmark\_matrix.py's Install). The package's files and the experimental DLLs this
tool is told to use (--dxgi, --mod) are removed and put back too. Python 3 with numpy and
Pillow.

Usage: python tools/hud\_probe.py &lt;command&gt;. The command run &lt;out folder&gt; [--cases auto,c,...]
starts KSP once per case. The command analyze &lt;case folder&gt;... [--regions ...] gives the
numbers, from the recordings. The command truth &lt;reference&gt; &lt;folder&gt;... [--json f] compares each
recording against a reference one. The command crops &lt;case folder&gt; &lt;out folder&gt; writes
side-by-side crops of the HUD.

### function `case`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L43)

One case: the package's ini with the DLSS-G preset and level 2 logging plus the sections given, and the
    proxy's keys. KSP's extra arguments for the flip sweep are in arguments, or in launch the whole command line
    in place of the sweep's.

### function `sha`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L104)

The SHA-256 of the file as hex, to tell which build of a DLL is in place.

### function `set_root_display`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L110)

KSP's settings.cfg text with the screen size and full screen set; raises where a key is missing.

### function `run`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L120)

Start KSP once per case with its package ini, proxy keys and settings, and copy each run's logs, shots,
    recording and dumps into &lt;out&gt;/&lt;case&gt;; the install's files and DLLs are put back after.

### function `load_frames`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L221)

The recording's frames in order, a frame the monitor showed again dropped, with the
    game frame each carries (frames.txt).

### function `classify`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L246)

Real or generated. DLSS-G presents its generated frame after the Present of the newer
    rendered frame and before that frame, so the frames sharing a game frame number end with
    the rendered one. The number is stamped from the proxy's Present times, so the order is
    settled by the strict alternation of 2x instead. Its phase is voted over a window of frames
    by those labels.

### function `parse_regions`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L271)

name:x0,y0,x1,y1 in fractions of the frame, separated by ';'.

### function `grey`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L281)

An RGB image as grey (channel mean).

### function `gradient`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L286)

The magnitude of the grey image's forward differences, one pixel smaller each way.

### function `static_mask`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L295)

The pixels of the box that stay put through the whole recording while the camera
    turns: the HUD where it is opaque (the scene behind it moves, and a pixel of it does not).

### function `psnr`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L304)

The PSNR in dB of a mean square error on 8-bit levels; 99 for none.

### function `measure`

[line 310](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L310)

Per region, over every generated frame with a rendered one on each side, it finds the
    HUD's pixels that never move in the recording (the static mask). There it measures the
    generated frame's difference to the mean of the two rendered frames: mean absolute, PSNR,
    and the share of pixels off by more than bad\_levels. It also measures the frame's edge
    sharpness against theirs.

### function `analyze`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L348)

Classify each recording's frames, print the HUD regions' measures of the generated frames, and write them to
    --json if given.

### function `small`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L372)

The RGB image averaged over factor x factor blocks, for the cheap pose match.

### function `scene_window`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L378)

Where the scene alone shows (no HUD): the camera pose is matched on it.

### function `dilate`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L384)

The mask grown by a square of the radius (wrapping at the image's edges).

### function `edge_band`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L394)

The ring of pixels within radius of the edge of the static mask, on either side:
    where the HUD's opaque parts meet what shows through or around them.

### function `against_truth`

[line 400](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L400)

Each frame against the reference frame showing the same camera pose (the closest in
    the scene window), per region, as PSNR by kind of frame. It takes the region's whole
    box, its pixels that never move (the HUD where it is opaque), and the ring along the
    edge of those (where the HUD meets the scene). It also takes the edge sharpness of the
    frame against the reference's there. The reference is a rendered frame at every pose, no frame
    generation, so what it shows is what a generated frame should show.

### function `frames_of_kind`

[line 445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L445)

The frames classified as that kind (real or generated).

### function `truth`

[line 450](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L450)

Measure each recording against the reference recording, per region and kind of frame, print the table and
    write it to --json if given.

### function `crops`

[line 481](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L481)

Save, for three generated frames of the sweep, each region beside the rendered frames before and after it,
    scaled up by --scale.

### function `main`

[line 504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/hud_probe.py#L504)

Parse the command line and run the subcommand: run, analyze, truth or crops.

