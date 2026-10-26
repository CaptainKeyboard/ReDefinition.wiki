# tools/export_rt_scene.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/export_rt_scene.py)

## module `tools/export_rt_scene.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/export_rt_scene.py#L1)

Exports a test scene for the raytracing harness from KSP's own files.

The raytracing harness (docs/development/flow-raytracing.md, "Testing without the game")
renders a scene file when REDEFINITION\_RT\_SCENE names one. This script writes that
file from the meshes of the installed game: the launch pad as the VAB's scenery holds
it (level10) and the SPH's level 3 exterior (sharedassets9), placed beside it. The
file holds Squad's geometry, so it stays on this machine: write it outside the
repository.

    python tools/export\_rt\_scene.py &lt;KSP folder&gt; &lt;output.rtscene&gt;

Needs UnityPy (pip install UnityPy).

The file is little-endian. It starts with 'RTSC', version 1, mesh count and instance
count (uint32 each). Per mesh it holds vertex count and index count (uint32), then
positions and normals (3 floats a vertex), texture coordinates (2 floats a vertex) and
indices (uint32). Per instance it holds the mesh index (uint32), the transform (3x4
floats, rows first, mesh to world), albedo (3 floats) and smoothness (float).

### function `load`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/export_rt_scene.py#L29)

One of the game's asset files under KSP\_x64\_Data, opened with UnityPy.

### function `objects_of`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/export_rt_scene.py#L34)

The objects of the environment's first file, by path id.

### function `quaternion_matrix`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/export_rt_scene.py#L39)

The 3x3 rotation matrix of a unit quaternion.

### function `local_matrix`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/export_rt_scene.py#L49)

A Transform's local rotation, scale and position as a 4x4 matrix, parent from local.

### function `multiply`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/export_rt_scene.py#L59)

The product a b of two 4x4 matrices.

### function `mesh_arrays`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/export_rt_scene.py#L64)

Positions, normals, uvs and indices of a mesh, from UnityPy's OBJ export,
    with the x axis the export mirrors put back.

### function `collect`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/export_rt_scene.py#L98)

Add the meshes and instances below the object of that name, moved by offset; each mesh is added once, its
    instances get a grey albedo from the mesh's name and smoothness 0.3.

### function `main`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/export_rt_scene.py#L157)

Collect the launch pad and the SPH's exterior and write them to the scene file.

