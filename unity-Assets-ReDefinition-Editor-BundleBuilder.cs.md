# unity/Assets/ReDefinition/Editor/BundleBuilder.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/BundleBuilder.cs)

## class `ReDefinition.EditorTools.BundleBuilder`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/BundleBuilder.cs#L27)

Builds the compute shaders into an AssetBundle and puts it next to the
plugin.

A Unity player cannot compile shaders at run time: they come from the editor
of exactly the version the game was built with -- KSP 1.12.5 is Unity
2019.4.18f1. The player rejects a bundle from another version without a
word.

The KSP folder is -kspRoot, else the KspRoot environment variable as the build
takes it, else the Steam location. The option -output writes the bundle to that file
instead of into the game's GameData.

Two ways to run it:
\* In the editor: menu "ReDefinition / Build AssetBundle"
\* Headless:      Unity.exe -batchmode -quit -projectPath &lt;unity&gt;
-executeMethod ReDefinition.EditorTools.BundleBuilder.BuildFromCommandLine
[-kspRoot "&lt;path to KSP&gt;"] [-output "&lt;bundle file&gt;"]

### constant `ReDefinition.EditorTools.BundleBuilder.BundleName`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/BundleBuilder.cs#L30)

The bundle's file name, which the mod's ShaderBundle loads; the shader sources; the Steam install.

### constant `ReDefinition.EditorTools.BundleBuilder.ShaderFolder`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/BundleBuilder.cs#L31)

(with the comment of the run above)

### constant `ReDefinition.EditorTools.BundleBuilder.DefaultKspRoot`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/BundleBuilder.cs#L32)

(with the comment of the run above)

### method `ReDefinition.EditorTools.BundleBuilder.BuildFromMenu`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/BundleBuilder.cs#L36)

Menu entry: builds into the KSP folder chosen with "Set KSP path" and shows the result in a dialog.

### method `ReDefinition.EditorTools.BundleBuilder.ChooseKspRoot`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/BundleBuilder.cs#L50)

Menu entry: asks for the KSP root folder, checks it has a GameData, and keeps it in EditorPrefs.

### method `ReDefinition.EditorTools.BundleBuilder.BuildFromCommandLine`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/BundleBuilder.cs#L70)

Entry point for batch mode. Sets the process exit code so a script can
tell whether it worked.

### method `ReDefinition.EditorTools.BundleBuilder.Build(string,string)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/BundleBuilder.cs#L89)

Builds into the GameData of kspRoot; message says what was written, or why it failed.

### method `ReDefinition.EditorTools.BundleBuilder.Build(string,string,string)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/BundleBuilder.cs#L95)

output: the bundle file to write; null for the game's GameData.

### method `ReDefinition.EditorTools.BundleBuilder.EnsureGraphicsApis`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/BundleBuilder.cs#L182)

A compute shader in an AssetBundle carries compiled kernels only for
the graphics APIs configured for the build target. Build with D3D11
alone and the bundle has no D3D12 kernels at all. The player then
loads the shader, reports zero kernels, and every Dispatch fails with
"Invalid kernelIndex (0) passed, must be non-negative less than 0".
ParallaxContinued's do too where KSP is started with -force-d3d12. The
bundle carries D3D11 and D3D12 kernels. The D3D12 ones add 51 KB to a
128 KB bundle.

### method `ReDefinition.EditorTools.BundleBuilder.ArgumentValue(string)`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/BundleBuilder.cs#L206)

The command-line argument after the one named, compared without case; null when it is not given.

