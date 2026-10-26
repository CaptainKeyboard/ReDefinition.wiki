# tools/renderdoc_stages.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/renderdoc_stages.py)

## module `tools/renderdoc_stages.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/renderdoc_stages.py#L1)

Saves the scene colour of a RenderDoc capture after each stage of the frame, for
tools/analyze\_renderdoc\_pair.py. It runs inside RenderDoc's own Python.

A stage is a run of draws by one shader into the scene camera's colour target
(TempBuffer 57, Unity's name for it in KSP) or ReDefinition's colour after the
upscaler. The target is saved after the last draw of each run, as &lt;tag&gt;\_&lt;nn&gt;.dds,
with &lt;tag&gt;.txt naming each (index, event, shader). The scene's depth after the
lighting goes to &lt;tag&gt;\_depth.dds, the frame as it went to the screen to
&lt;tag&gt;\_final.png. Shader names are Unity's, as RenderDoc shows them.

Usage, inside RenderDoc:

    set RDC=&lt;capture.rdc&gt;& set RDC\_TAG=with& set RDC\_DIR=&lt;folder&gt;
    qrenderdoc.exe --python tools\\\\renderdoc\_stages.py

### function `log`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/renderdoc_stages.py#L31)

Write a line to the stage list at once, so a crash of the replay leaves what came before.

