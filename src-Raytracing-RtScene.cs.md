# src/Raytracing/RtScene.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs)

## struct `ReDefinition.Raytracing.RtItem`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L13)

One thing the rays see this frame: a submesh of a mesh with its material and
its transform. Sources fill these (IRtSource); the scene hands them over.

### field `ReDefinition.Raytracing.RtItem.Mesh`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L17)

The mesh, its submesh and the material it is drawn with, its transform to the world, and the ray mask
(bits 0-7; 0 for all rays).

### field `ReDefinition.Raytracing.RtItem.SubMesh`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtItem.Material`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtItem.LocalToWorld`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtItem.Mask`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtItem.Flags`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L23)

RtNative.InstanceTerrain for the ground, which Parallax displaces off its mesh.

## interface `ReDefinition.Raytracing.IRtSource`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L28)

Where the rays' scene comes from: KSP's parts, terrain and buildings in the
game (src/Raytracing/Ksp), all renderers of a scene in the test player.

### method `ReDefinition.Raytracing.IRtSource.Collect(List<RtItem>)`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L31)

Adds this frame's items to `into`.

## struct `ReDefinition.Raytracing.RtGpuItem`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L37)

Instances only the GPU knows: an append buffer of transforms (float4x4, the
mesh's to the world, rows 0-2 read), filled for this frame before the camera
draws, as Parallax fills its scatter's (ScatterRenderer.outputLOD0-2).

### field `ReDefinition.Raytracing.RtGpuItem.Transforms`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L41)

The append buffer of transforms, the mesh, its submesh and the material of every instance in it, and the
ray mask (0 for all rays).

### field `ReDefinition.Raytracing.RtGpuItem.Mesh`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtGpuItem.SubMesh`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtGpuItem.Material`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtGpuItem.Mask`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L45)

(with the comment of the run above)

## interface `ReDefinition.Raytracing.IRtGpuSource`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L49)

Where the GPU's instances come from: Parallax's scatter in the game (RtKspMods).

### method `ReDefinition.Raytracing.IRtGpuSource.CollectGpu(List<RtGpuItem>)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L52)

Adds this frame's buffers to `into`.

## class `ReDefinition.Raytracing.RtScene`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L59)

The meshes, materials and instances handed to the proxy. A mesh or material is
handed over once, when first seen, and released when not seen for a while or
destroyed; the instances every frame, relative to the camera. When the proxy's
device changes (its generation), everything is handed over again.

### constant `ReDefinition.Raytracing.RtScene.UnseenFrames`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L62)

Not seen for this many frames: released.

### constant `ReDefinition.Raytracing.RtScene.TexturesPerFrame`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L64)

New material textures drawn a frame, and at most this many on their way back.

### constant `ReDefinition.Raytracing.RtScene.TexturesInFlight`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.MeshEntry.Id`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L72)

Its id, the frame it was last seen in, the mesh and submesh, and whether the mesh was built again since,
to be handed over again.

### field `ReDefinition.Raytracing.RtScene.MeshEntry.LastSeen`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.MeshEntry.Mesh`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.MeshEntry.SubMesh`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L75)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.MeshEntry.Dirty`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L76)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.MaterialEntry.Id`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L83)

The proxy's id of the material, and the frame it was last seen in.

### field `ReDefinition.Raytracing.RtScene.MaterialEntry.LastSeen`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L84)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.MaterialEntry.Scenery`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L86)

The space centre's (RtMaterialIntent).

### field `ReDefinition.Raytracing.RtScene.MaterialEntry.Texture`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L90)

The texture read for it, or waiting to be: a mod may set it later --
Parallax's scatter gets its textures a frame or more after its materials
(ScatterRenderer.SetMaterialTexturesAsync) -- or change it.

### field `ReDefinition.Raytracing.RtScene.MaterialEntry.Queued`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L92)

Waiting to be read, or being read back.

### field `ReDefinition.Raytracing.RtScene.MaterialEntry.Layer`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L93)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.TextureRead.Target`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L102)

The texture drawn into, the material and its entry, the layer of the proxy's texture array it goes to,
and whether it is world-mapped (its average taken).

### field `ReDefinition.Raytracing.RtScene.TextureRead.Material`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.TextureRead.Entry`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.TextureRead.Layer`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L105)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.TextureRead.WorldMapped`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L106)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.TextureRead.Epoch`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L109)

The scene's epoch when asked: a new device or a clear since, and the
material's id and layer mean nothing any more.

### field `ReDefinition.Raytracing.RtScene.TextureRead.Done`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L110)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.meshes`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L114)

The submeshes handed over, by Key.

### field `ReDefinition.Raytracing.RtScene.unusable`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L117)

Submeshes that can never be handed over -- not readable, or not triangles -- not
tried again each frame.

### field `ReDefinition.Raytracing.RtScene.failed`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L121)

Submeshes the last hand-over failed for, empty yet or refused by the proxy,
with the frame it failed in. They are tried again after FailedRetryFrames, not every frame,
as each try reads the whole mesh into new arrays and takes the frame's upload budget.

### constant `ReDefinition.Raytracing.RtScene.FailedRetryFrames`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L122)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.keysOf`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L123)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.materials`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L124)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.items`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L125)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.sources`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L126)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.gpuSources`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L127)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.gpuCollected`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L128)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.gpuGroups`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L129)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.gpuTaken`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L133)

How many places of each GPU buffer were taken lately, as read back (RtCamera).
A buffer's capacity is what its mod may ever need, Parallax's up to hundreds
of thousands, and every place handed over is an instance to build.

### field `ReDefinition.Raytracing.RtScene.gpuGone`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L134)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtScene.GpuFirstPlaces`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L136)

Places for a buffer not read back yet.

### field `ReDefinition.Raytracing.RtScene.instances`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L137)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.texturesToRead`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L138)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.freeLayers`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L140)

Layers of the proxy's texture array that released materials left.

### constant `ReDefinition.Raytracing.RtScene.TextureCheckFrames`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L143)

A material's texture looked at again: every frame while it has none, else
once in this many frames.

### constant `ReDefinition.Raytracing.RtScene.MissingTextureCheckFrames`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L145)

A material without its texture yet: looked at again this often, frames.

### constant `ReDefinition.Raytracing.RtScene.ReleaseCheckFrames`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L147)

Meshes and materials not seen for UnseenFrames: looked for this often, frames.

### field `ReDefinition.Raytracing.RtScene.RtCutoff`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L148)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtScene.MaterialTexturePass`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L150)

The capture shader's pass that makes a material's small texture.

### field `ReDefinition.Raytracing.RtScene.TextureReader`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L152)

The capture shader's material (RtCamera); without it a plain copy.

### field `ReDefinition.Raytracing.RtScene.nextMeshId`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L153)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.nextMaterialId`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L154)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.nextTextureLayer`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L155)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.generation`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L156)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.frame`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L157)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.epoch`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L158)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.idleReads`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L159)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.lostTargets`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L160)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.readsInFlight`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L161)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.textureRead`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L163)

Where AsyncGPUReadback is not supported: read at once into this texture.

### field `ReDefinition.Raytracing.RtScene.texturePixels`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L164)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.srgbToLinear`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L165)

(with the comment of the run above)

### property `ReDefinition.Raytracing.RtScene.InstanceCount`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L168)

How many instances this frame handed over, for the diagnostics.

### field `ReDefinition.Raytracing.RtScene.GpuItems`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L171)

This frame's GPU instances: the items the camera gathers, each run's place, and
their places together.

### field `ReDefinition.Raytracing.RtScene.GpuFirst`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L172)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScene.GpuPlaces`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L174)

Each item's places this frame: what it took lately and a quarter more.

### property `ReDefinition.Raytracing.RtScene.GpuTotal`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L176)

All GPU items' places this frame together: the instances the camera gathers.

### property `ReDefinition.Raytracing.RtScene.Eye`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L178)

Where the camera is this frame, for the sources' range.

### property `ReDefinition.Raytracing.RtScene.MeshCount`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L180)

How many submeshes are handed over, for the diagnostics.

### property `ReDefinition.Raytracing.RtScene.MaterialCount`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L182)

How many materials are handed over, for the diagnostics.

### property `ReDefinition.Raytracing.RtScene.Skipped`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L184)

How many items this frame left out because their mesh could not be handed over (yet).

### property `ReDefinition.Raytracing.RtScene.LastSkip`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L186)

Why the last mesh was left out, for the diagnostics.

### property `ReDefinition.Raytracing.RtScene.GammaSpace`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L196)

In gamma space, as KSP renders, Unity's colours are gamma-space values; the
light transport is linear (RtCommon.hlsli), so the materials' colours are taken
to linear before they go over. Their small textures need nothing: the proxy's
array is sRGB, and its decoding of the bytes Unity renders -- gamma-space
values there, sRGB codes in linear space -- gives the linear value either way.
Read where it is used: RtCamera makes the scene as a field, in its constructor,
where Unity does not allow QualitySettings to be read (a development player
throws there, and the raytracing never starts).

### method `ReDefinition.Raytracing.RtScene.AddSource(IRtSource)`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L202)

Adds a source of items, once.

### method `ReDefinition.Raytracing.RtScene.AddGpuSource(IRtGpuSource)`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L208)

Adds a source of GPU instances, once.

### method `ReDefinition.Raytracing.RtScene.Update(RtPosition,int,uint)`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L215)

Everything this frame, relative to the camera at cameraPosition, for the frame
of that index (RtFramePacket's frameIndex).

### method `ReDefinition.Raytracing.RtScene.UpdateGpu(uint)`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L273)

The GPU's runs, each where it starts among them, and their groups for the proxy.

### method `ReDefinition.Raytracing.RtScene.Places(ComputeBuffer)`

[line 319](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L319)

The places handed over for a buffer: what it took lately, a quarter and 64 more, rounded up to 64; GpuFirstPlaces
before a read-back; never more than its capacity.

### method `ReDefinition.Raytracing.RtScene.NoteGpuTaken(ComputeBuffer,int)`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L327)

A buffer's places taken, as read back a frame or two late.

### method `ReDefinition.Raytracing.RtScene.Key(Mesh,int)`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L333)

A submesh's key: the mesh's instance id in the high half, the submesh in the low.

### constant `ReDefinition.Raytracing.RtScene.UploadBudgetMs`

[line 342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L342)

What reading meshes and handing them over may take of a frame: the rest waits for
the next frames, their instances left out until then. Read all in one frame, a
flight's first frames took up to 27 ms for one mesh and 30 ms for the scene's
update (the perf monitor). The first mesh of a frame is read whatever it takes.

### field `ReDefinition.Raytracing.RtScene.uploadTicks`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L343)

(with the comment of the run above)

### property `ReDefinition.Raytracing.RtScene.UploadAllowed`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L346)

Whether this frame's uploads are still within the budget; the first always is.

### method `ReDefinition.Raytracing.RtScene.TimedUpload(Mesh,int,int,Material)`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L352)

Upload, its time counted against the frame's budget.

### method `ReDefinition.Raytracing.RtScene.MeshId(Mesh,int,Material)`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L364)

The proxy's id of a submesh, handed over when first seen. It is 0 where the submesh cannot
be read, or not yet within this frame's upload budget.
`material` is the one it is drawn with, for the colours KSP's terrain shaders make
of its vertex colours (RtStockTerrain).

### method `ReDefinition.Raytracing.RtScene.Upload(Mesh,int,int,Material)`

[line 412](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L412)

Hands a submesh's vertices, normals (flat ones where it has none), UVs, colours and triangles to the proxy
under `id`; false, with LastSkip saying why, where it is empty or the proxy refuses it.

### method `ReDefinition.Raytracing.RtScene.Invalidate(Mesh)`

[line 467](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L467)

A mesh whose vertices or triangles changed: handed over again when next seen.

### method `ReDefinition.Raytracing.RtScene.FlatNormals(Vector3[],int[])`

[line 479](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L479)

Normals from the triangles, where a mesh brings none.

### method `ReDefinition.Raytracing.RtScene.MaterialId(Material,bool)`

[line 496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L496)

`scenery`: the space centre's, whose untouched defaults are matt (RtMaterialIntent).

### method `ReDefinition.Raytracing.RtScene.MainTexture(Material)`

[line 525](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L525)

The texture the rays take for the material's colour (RtMaterial.MainTexture).

### method `ReDefinition.Raytracing.RtScene.SendMaterial(Material,int,int,bool)`

[line 534](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L534)

Hands the material's values to the proxy under `id`, its texture at `layer` of the proxy's array (-1 for
none). The values are the surface (RtMaterial), its colour from the terrain's where it is terrain, its
shine as meant (RtMaterialIntent), and its diffuse share and highlight for the forward light.

### method `ReDefinition.Raytracing.RtScene.ReadTextures`

[line 599](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L599)

Reads a few material textures a frame. Each is rendered down to 64 pixels, read back without
waiting for the GPU (AsyncGPUReadback; its callback runs on the main thread, in
a later frame) and handed over as a layer of the proxy's array. A synchronous
read would stall the main thread until the GPU caught up.

### method `ReDefinition.Raytracing.RtScene.ReadTexture(Material,MaterialEntry,Texture,bool)`

[line 624](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L624)

Draws one material's texture small and reads it back, without waiting where AsyncGPUReadback is supported.

### method `ReDefinition.Raytracing.RtScene.NewRead`

[line 671](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L671)

A read with its target of MaterialTextureSize and its own callback.

### method `ReDefinition.Raytracing.RtScene.Done(TextureRead,AsyncGPUReadbackRequest)`

[line 690](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L690)

A finished readback, handed over if its material still has the entry and layer
it was read for: released meanwhile, its layer may be another's by now.

### method `ReDefinition.Raytracing.RtScene.Deliver(TextureRead,NativeArray<byte>)`

[line 720](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L720)

The read texture into its layer of the proxy's array, then the material again with that layer; a read
smaller than the size leaves the material without a texture.

### method `ReDefinition.Raytracing.RtScene.Pack(NativeArray<byte>,byte[],int,bool)`

[line 740](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L740)

A small texture as the proxy takes it from Unity's pixels (RGBA, rows from the
bottom): rows from the top, the bytes as they are, which the proxy's sRGB array
decodes to linear values (GammaSpace). A world-mapped one
(RtMaterial.MainTexture) is its average colour throughout, averaged in linear.

### method `ReDefinition.Raytracing.RtScene.LinearToSrgb(double)`

[line 780](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L780)

The sRGB code whose decoded value is v.

### method `ReDefinition.Raytracing.RtScene.SrgbToLinear`

[line 788](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L788)

An sRGB code's decoded value.

### field `ReDefinition.Raytracing.RtScene.released`

[line 801](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L801)

ReleaseUnseen's lists of what it releases, kept so that a check allocates nothing.

### field `ReDefinition.Raytracing.RtScene.releasedMaterials`

[line 802](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L802)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtScene.ReleaseUnseen`

[line 806](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L806)

Releases the meshes and materials destroyed or not seen for UnseenFrames, their texture layers freed; now and
then forgets the keys of destroyed meshes and the long lists of unusable and failed ones.

### method `ReDefinition.Raytracing.RtScene.Clear`

[line 849](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L849)

Everything handed over let go, as the scene or the camera goes.

## class `ReDefinition.Raytracing.RtScene.MeshEntry`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L68)

A submesh handed over.

## class `ReDefinition.Raytracing.RtScene.MaterialEntry`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L80)

A material handed over.

## class `ReDefinition.Raytracing.RtScene.TextureRead`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L98)

A material's small texture on its way back from the GPU (AsyncGPUReadback),
with the render texture it was drawn into; kept and used again.

## struct `ReDefinition.Raytracing.RtPosition`

[line 888](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L888)

A position in double precision, for the camera in a world KSP moves.

### field `ReDefinition.Raytracing.RtPosition.x, y, z`

[line 891](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L891)

The position in Unity's world.

### constructor `ReDefinition.Raytracing.RtPosition.RtPosition(double,double,double)`

[line 894](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L894)

The position at x, y, z.

### method `ReDefinition.Raytracing.RtPosition.From(Vector3)`

[line 902](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtScene.cs#L902)

A Unity position in double precision.

