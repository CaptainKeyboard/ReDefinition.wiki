# unity/Assets/ReDefinition/Editor/IncludeCheck.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/IncludeCheck.cs)

### class `ReDefinition.EditorTools.IncludeCheck`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/IncludeCheck.cs#L15)

Compiles Include/ReDefinitionIncludeCheck.shader, which calls every function of
ReDefinition.cginc, for the player KSP runs, in a bundle of its own that is thrown
away. Fails on any shader error or warning Unity logs while it does.

Unity.exe -batchmode -quit -projectPath &lt;unity&gt;
-executeMethod ReDefinition.EditorTools.IncludeCheck.RunFromCommandLine
-logFile build/include-check.log

### constant `ReDefinition.EditorTools.IncludeCheck.CheckShader`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/IncludeCheck.cs#L18)

The shader that calls every function of ReDefinition.cginc.

### method `ReDefinition.EditorTools.IncludeCheck.RunFromCommandLine`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/IncludeCheck.cs#L21)

Entry point for batch mode: imports and bundles the check shader, exits 1 on any shader error or warning.

