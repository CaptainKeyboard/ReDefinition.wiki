# src/Raytracing/RtScene.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs)

### struct `ReDefinition.Raytracing.RtItem`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L12)

One thing the rays see this frame: a submesh of a mesh with its material and
its transform. Sources fill these (IRtSource); the scene hands them over.

### field `ReDefinition.Raytracing.RtItem.Mesh`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L16)

The mesh, its submesh and the material it is drawn with, its transform to the world, and the ray mask
(bits 0-7; 0 for all rays).

### field `ReDefinition.Raytracing.RtItem.SubMesh`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtItem.Material`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtItem.LocalToWorld`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtItem.Mask`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtItem.Flags`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L22)

RtNative.InstanceTerrain for the ground, which Parallax displaces off its mesh.

### interface `ReDefinition.Raytracing.IRtSource`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L27)

Where the rays' scene comes from: KSP's parts, terrain and buildings in the
game (src/Raytracing/Ksp), all renderers of a scene in the test player.

### method `ReDefinition.Raytracing.IRtSource.Collect(List<RtItem>)`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L30)

Adds this frame's items to `into`.

### struct `ReDefinition.Raytracing.RtGpuItem`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L36)

Instances only the GPU knows: an append buffer of transforms (float4x4, the
mesh's to the world, rows 0-2 read), filled for this frame before the camera
draws, as Parallax fills its scatter's (ScatterRenderer.outputLOD0-2).

### field `ReDefinition.Raytracing.RtGpuItem.Transforms`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L40)

The append buffer of transforms, the mesh, its submesh and the material of every instance in it, and the
ray mask (0 for all rays).

### field `ReDefinition.Raytracing.RtGpuItem.Mesh`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtGpuItem.SubMesh`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtGpuItem.Material`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtGpuItem.Mask`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L44)

(with the comment of the run above)

### interface `ReDefinition.Raytracing.IRtGpuSource`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L48)

Where the GPU's instances come from: Parallax's scatter in the game (RtKspMods).

### method `ReDefinition.Raytracing.IRtGpuSource.CollectGpu(List<RtGpuItem>)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L51)

Adds this frame's buffers to `into`.

### class `ReDefinition.Raytracing.RtScene`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L58)

The meshes, materials and instances handed to the proxy. A mesh or material is
handed over once, when first seen, and released when not seen for a while or
destroyed; the instances every frame, relative to the camera. When the proxy's
device changes (its generation), everything is handed over again.

### constant `ReDefinition.Raytracing.RtScene.UnseenFrames`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L61)

Not seen for this many frames: released.

### constant `ReDefinition.Raytracing.RtScene.TexturesPerFrame`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L63)

New material textures drawn a frame, and at most this many on their way back.

### constant `ReDefinition.Raytracing.RtScene.TexturesInFlight`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L64)

(with the comment of the run above)

### class `ReDefinition.Raytracing.RtScene.MeshEntry`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L67)

A submesh handed over.

### field `ReDefinition.Raytracing.RtScene.MeshEntry.Id`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L71)

Its id, the frame it was last seen in, the mesh and submesh, and whether the mesh was built again since,
to be handed over again.

### field `ReDefinition.Raytracing.RtScene.MeshEntry.LastSeen`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.MeshEntry.Mesh`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.MeshEntry.SubMesh`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.MeshEntry.Dirty`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L75)

(with the comment of the run above)

### class `ReDefinition.Raytracing.RtScene.MaterialEntry`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L79)

A material handed over.

### field `ReDefinition.Raytracing.RtScene.MaterialEntry.Id`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L82)

The proxy's id of the material, and the frame it was last seen in.

### field `ReDefinition.Raytracing.RtScene.MaterialEntry.LastSeen`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L83)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.MaterialEntry.Scenery`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L85)

The space centre's (RtMaterialIntent).

### field `ReDefinition.Raytracing.RtScene.MaterialEntry.Texture`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L89)

The texture read for it, or waiting to be: a mod may set it later --
Parallax's scatter gets its textures a frame or more after its materials
(ScatterRenderer.SetMaterialTexturesAsync) -- or change it.

### field `ReDefinition.Raytracing.RtScene.MaterialEntry.Queued`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L91)

Waiting to be read, or being read back.

### field `ReDefinition.Raytracing.RtScene.MaterialEntry.Layer`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L92)

(with the comment of the run above)

### class `ReDefinition.Raytracing.RtScene.TextureRead`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L97)

A material's small texture on its way back from the GPU (AsyncGPUReadback),
with the render texture it was drawn into; kept and used again.

### field `ReDefinition.Raytracing.RtScene.TextureRead.Target`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L101)

The texture drawn into, the material and its entry, the layer of the proxy's texture array it goes to,
and whether it is world-mapped (its average taken).

### field `ReDefinition.Raytracing.RtScene.TextureRead.Material`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.TextureRead.Entry`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.TextureRead.Layer`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.TextureRead.WorldMapped`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L105)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.TextureRead.Epoch`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L108)

The scene's epoch when asked: a new device or a clear since, and the
material's id and layer mean nothing any more.

### field `ReDefinition.Raytracing.RtScene.TextureRead.Done`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L109)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.meshes`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L113)

The submeshes handed over, by Key.

### field `ReDefinition.Raytracing.RtScene.unusable`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L116)

Submeshes that can never be handed over -- not readable, or not triangles -- not
tried again each frame.

### field `ReDefinition.Raytracing.RtScene.failed`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L120)

Submeshes the last hand-over failed for -- empty yet, or refused by the proxy --,
with the frame it failed in: tried again after FailedRetryFrames, not every frame,
each try reading the whole mesh into new arrays and taking the frame's upload budget.

### constant `ReDefinition.Raytracing.RtScene.FailedRetryFrames`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.keysOf`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L122)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.materials`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L123)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.items`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L124)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.sources`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L125)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.gpuSources`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L126)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.gpuCollected`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L127)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.gpuGroups`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L128)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.gpuTaken`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L132)

How many places of each GPU buffer were taken lately, as read back (RtCamera):
a buffer's capacity is what its mod may ever need, Parallax's up to hundreds
of thousands, and every place handed over is an instance to build.

### field `ReDefinition.Raytracing.RtScene.gpuGone`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L133)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtScene.GpuFirstPlaces`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L135)

Places for a buffer not read back yet.

### field `ReDefinition.Raytracing.RtScene.instances`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L136)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.texturesToRead`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L137)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.freeLayers`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L139)

Layers of the proxy's texture array that released materials left.

### constant `ReDefinition.Raytracing.RtScene.TextureCheckFrames`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L142)

A material's texture looked at again: every frame while it has none, else
once in this many frames.

### constant `ReDefinition.Raytracing.RtScene.MissingTextureCheckFrames`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L144)

A material without its texture yet: looked at again this often, frames.

### constant `ReDefinition.Raytracing.RtScene.ReleaseCheckFrames`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L146)

Meshes and materials not seen for UnseenFrames: looked for this often, frames.

### field `ReDefinition.Raytracing.RtScene.RtCutoff`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L147)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtScene.MaterialTexturePass`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L149)

The capture shader's pass that makes a material's small texture.

### field `ReDefinition.Raytracing.RtScene.TextureReader`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L151)

The capture shader's material (RtCamera); without it a plain copy.

### field `ReDefinition.Raytracing.RtScene.nextMeshId`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L152)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.nextMaterialId`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L153)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.nextTextureLayer`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L154)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.generation`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L155)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.frame`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L156)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.epoch`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L157)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.idleReads`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L158)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.lostTargets`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L159)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.readsInFlight`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L160)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.textureRead`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L162)

Where AsyncGPUReadback is not supported: read at once into this texture.

### field `ReDefinition.Raytracing.RtScene.texturePixels`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L163)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.srgbToLinear`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L164)

(with the comment of the run above)

### property `ReDefinition.Raytracing.RtScene.InstanceCount`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L167)

How many instances this frame handed over, for the diagnostics.

### field `ReDefinition.Raytracing.RtScene.GpuItems`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L170)

This frame's GPU instances: the items the camera gathers, each run's place, and
their places together.

### field `ReDefinition.Raytracing.RtScene.GpuFirst`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L171)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.GpuPlaces`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L173)

Each item's places this frame: what it took lately and a quarter more.

### property `ReDefinition.Raytracing.RtScene.GpuTotal`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L175)

All GPU items' places this frame together: the instances the camera gathers.

### property `ReDefinition.Raytracing.RtScene.Eye`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L177)

Where the camera is this frame, for the sources' range.

### property `ReDefinition.Raytracing.RtScene.MeshCount`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L179)

How many submeshes are handed over, for the diagnostics.

### property `ReDefinition.Raytracing.RtScene.MaterialCount`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L181)

How many materials are handed over, for the diagnostics.

### property `ReDefinition.Raytracing.RtScene.Skipped`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L183)

How many items this frame left out because their mesh could not be handed over (yet).

### property `ReDefinition.Raytracing.RtScene.LastSkip`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L185)

Why the last mesh was left out, for the diagnostics.

### property `ReDefinition.Raytracing.RtScene.GammaSpace`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L195)

In gamma space, as KSP renders, Unity's colours are gamma-space values; the
light transport is linear (RtCommon.hlsli), so the materials' colours are taken
to linear before they go over. Their small textures need nothing: the proxy's
array is sRGB, and its decoding of the bytes Unity renders -- gamma-space
values there, sRGB codes in linear space -- gives the linear value either way.
Read where it is used: RtCamera makes the scene as a field, in its constructor,
where Unity does not allow QualitySettings to be read (a development player
throws there, and the raytracing never starts).

### method `ReDefinition.Raytracing.RtScene.AddSource(IRtSource)`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L201)

Adds a source of items, once.

### method `ReDefinition.Raytracing.RtScene.AddGpuSource(IRtGpuSource)`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L207)

Adds a source of GPU instances, once.

### method `ReDefinition.Raytracing.RtScene.Update(RtPosition,int,uint)`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L214)

Everything this frame, relative to the camera at cameraPosition, for the frame
of that index (RtFramePacket's frameIndex).

### method `ReDefinition.Raytracing.RtScene.UpdateGpu(uint)`

[line 272](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L272)

The GPU's runs, each where it starts among them, and their groups for the proxy.

### method `ReDefinition.Raytracing.RtScene.Places(ComputeBuffer)`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L318)

The places handed over for a buffer: what it took lately, a quarter and 64 more, rounded up to 64; GpuFirstPlaces
before a read-back; never more than its capacity.

### method `ReDefinition.Raytracing.RtScene.NoteGpuTaken(ComputeBuffer,int)`

[line 326](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L326)

A buffer's places taken, as read back a frame or two late.

### method `ReDefinition.Raytracing.RtScene.Key(Mesh,int)`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L332)

A submesh's key: the mesh's instance id in the high half, the submesh in the low.

### constant `ReDefinition.Raytracing.RtScene.UploadBudgetMs`

[line 341](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L341)

What reading meshes and handing them over may take of a frame: the rest waits for
the next frames, their instances left out until then. Read all in one frame, a
flight's first frames took up to 27 ms for one mesh and 30 ms for the scene's
update (the perf monitor). The first mesh of a frame is read whatever it takes.

### field `ReDefinition.Raytracing.RtScene.uploadTicks`

[line 342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L342)

(with the comment of the run above)

### property `ReDefinition.Raytracing.RtScene.UploadAllowed`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L345)

Whether this frame's uploads are still within the budget; the first always is.

### method `ReDefinition.Raytracing.RtScene.TimedUpload(Mesh,int,int,Material)`

[line 351](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L351)

Upload, its time counted against the frame's budget.

### method `ReDefinition.Raytracing.RtScene.MeshId(Mesh,int,Material)`

[line 363](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L363)

The proxy's id of a submesh, handed over when first seen; 0 where it cannot
be read, or not yet within this frame's upload budget.
`material`: the one it is drawn with, for the colours KSP's terrain shaders make
of its vertex colours (RtStockTerrain).

### method `ReDefinition.Raytracing.RtScene.Upload(Mesh,int,int,Material)`

[line 411](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L411)

Hands a submesh's vertices, normals (flat ones where it has none), UVs, colours and triangles to the proxy
under `id`; false, with LastSkip saying why, where it is empty or the proxy refuses it.

### method `ReDefinition.Raytracing.RtScene.Invalidate(Mesh)`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L466)

A mesh whose vertices or triangles changed: handed over again when next seen.

### method `ReDefinition.Raytracing.RtScene.FlatNormals(Vector3[],int[])`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L478)

Normals from the triangles, where a mesh brings none.

### method `ReDefinition.Raytracing.RtScene.MaterialId(Material,bool)`

[line 495](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L495)

`scenery`: the space centre's, whose untouched defaults are matt (RtMaterialIntent).

### method `ReDefinition.Raytracing.RtScene.MainTexture(Material)`

[line 524](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L524)

The texture the rays take for the material's colour (RtMaterial.MainTexture).

### method `ReDefinition.Raytracing.RtScene.SendMaterial(Material,int,int,bool)`

[line 533](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L533)

Hands the material's values to the proxy under `id`, its texture at `layer` of the proxy's array (-1 for
none): the surface (RtMaterial), its colour from the terrain's where it is terrain, its shine as meant
(RtMaterialIntent), its diffuse share and highlight for the forward light.

### method `ReDefinition.Raytracing.RtScene.ReadTextures`

[line 598](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L598)

A few material textures a frame: rendered down to 64 pixels, read back without
waiting for the GPU (AsyncGPUReadback; its callback runs on the main thread, in
a later frame) and handed over as a layer of the proxy's array. A synchronous
read would stall the main thread until the GPU caught up.

### method `ReDefinition.Raytracing.RtScene.ReadTexture(Material,MaterialEntry,Texture,bool)`

[line 623](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L623)

Draws one material's texture small and reads it back, without waiting where AsyncGPUReadback is supported.

### method `ReDefinition.Raytracing.RtScene.NewRead`

[line 670](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L670)

A read with its target of MaterialTextureSize and its own callback.

### method `ReDefinition.Raytracing.RtScene.Done(TextureRead,AsyncGPUReadbackRequest)`

[line 689](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L689)

A finished readback, handed over if its material still has the entry and layer
it was read for: released meanwhile, its layer may be another's by now.

### method `ReDefinition.Raytracing.RtScene.Deliver(TextureRead,NativeArray<byte>)`

[line 719](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L719)

The read texture into its layer of the proxy's array, then the material again with that layer; a read
smaller than the size leaves the material without a texture.

### method `ReDefinition.Raytracing.RtScene.Pack(NativeArray<byte>,byte[],int,bool)`

[line 739](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L739)

A small texture as the proxy takes it from Unity's pixels (RGBA, rows from the
bottom): rows from the top, the bytes as they are, which the proxy's sRGB array
decodes to linear values (GammaSpace). A world-mapped one
(RtMaterial.MainTexture) is its average colour throughout, averaged in linear.

### method `ReDefinition.Raytracing.RtScene.LinearToSrgb(double)`

[line 779](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L779)

The sRGB code whose decoded value is v.

### method `ReDefinition.Raytracing.RtScene.SrgbToLinear`

[line 787](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L787)

An sRGB code's decoded value.

### field `ReDefinition.Raytracing.RtScene.released`

[line 800](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L800)

ReleaseUnseen's lists of what it releases, kept so that a check allocates nothing.

### field `ReDefinition.Raytracing.RtScene.releasedMaterials`

[line 801](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L801)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtScene.ReleaseUnseen`

[line 805](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L805)

Releases the meshes and materials destroyed or not seen for UnseenFrames, their texture layers freed; now and
then forgets the keys of destroyed meshes and the long lists of unusable and failed ones.

### method `ReDefinition.Raytracing.RtScene.Clear`

[line 848](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L848)

Everything handed over let go, as the scene or the camera goes.

### struct `ReDefinition.Raytracing.RtPosition`

[line 887](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L887)

A position in double precision, for the camera in a world KSP moves.

### field `ReDefinition.Raytracing.RtPosition.x, y, z`

[line 890](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L890)

The position in Unity's world.

### constructor `ReDefinition.Raytracing.RtPosition.RtPosition(double,double,double)`

[line 893](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L893)

The position at x, y, z.

### method `ReDefinition.Raytracing.RtPosition.From(Vector3)`

[line 901](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L901)

A Unity position in double precision.

