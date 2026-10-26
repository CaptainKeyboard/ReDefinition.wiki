# tools/unity_profile.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/unity_profile.ps1)

## script `tools/unity_profile.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/unity_profile.ps1#L1)

Runs KSP once with Unity's development player in place of its release one, for Unity's
own profiler. KSP's release player has none of its samplers, and the development player
of the same Unity version (2019.4.18f1, from the editor's Windows support) has them
all. The probe's flight is left to run with its clouds. The perf monitor logs the
main thread's time by script and by Unity's samplers (culling, rendering, physics,
the canvases, the scripts, GC) into KSP.log. The GPU profiler logs the GPU's frame.
Unity's profiler records into &lt;KSP&gt;\\ReDefinitionCaptures\\&lt;time&gt;-unity-profile\\unity-profile.raw, which the
editor's Profiler window loads. KSP's own UnityPlayer.dll is put back afterwards.

The development player is stricter: what a mod does in a MonoBehaviour's constructor
that Unity does not allow throws there and not in the game (HUDReplacer's GUI skins).

Usage:

tools\\unity\_profile.ps1 [-Ksp &lt;KSP folder&gt;] [-Unity &lt;Unity editor folder&gt;] [-TimeoutSeconds 600]

