# src/Probe/ShaderInventory.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs)

## class `ReDefinition.Probe.ShaderInventory`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L19)

With -redefinitionShaderInventory, six seconds into each scene, the probe writes every renderer's
materials grouped by shader. It writes what each says about its shine: specular colour,
shininess, smoothness, metallic, their maps, a reflection cube. It writes where the
renderers stand (a vessel's part, the space centre's buildings, the terrain). The file is
shader-inventory-&lt;scene&gt;.txt in the session's capture folder. What the shine of a
surface is meant to be is read from these, per shader family.

### constant `ReDefinition.Probe.ShaderInventory.Argument`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L23)

The command-line switch, and the scenes already written this session (each scene once).

### field `ReDefinition.Probe.ShaderInventory.Done`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Probe.ShaderInventory.Floats`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L27)

The material properties read: numbers as they are, colours by their largest channel, textures by whether set.

### field `ReDefinition.Probe.ShaderInventory.Colours`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Probe.ShaderInventory.Textures`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Probe.ShaderInventory.Group.Shader`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L39)

The shader's name, its distinct materials, its renderers by kind (vessel, scenery, terrain ...), each
property's values over the materials, how many set each texture, up to six examples, and its renderer count.

### field `ReDefinition.Probe.ShaderInventory.Group.Materials`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Probe.ShaderInventory.Group.Kinds`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Probe.ShaderInventory.Group.Values`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Probe.ShaderInventory.Group.TextureSet`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Probe.ShaderInventory.Group.Examples`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Probe.ShaderInventory.Group.Renderers`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L45)

(with the comment of the run above)

### method `ReDefinition.Probe.ShaderInventory.Start`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L49)

Six seconds into a scene not yet written, with the switch, its inventory into the capture folder.

### method `ReDefinition.Probe.ShaderInventory.Kind(Renderer)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L67)

Where a renderer stands: a vessel's part, the space centre's scenery, the terrain, or else its layer.

### method `ReDefinition.Probe.ShaderInventory.Write(GameScenes)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L77)

Gathers the scene's materials by shader and writes them, the space centre's and vessels' materials one by one,
the transparent renderers near the vessel and the launch pad's and runway's levels into shader-inventory-&lt;scene&gt;.txt.

### method `ReDefinition.Probe.ShaderInventory.Add(Group,string,float)`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L225)

One value of a property added to the group's list for it.

### method `ReDefinition.Probe.ShaderInventory.F(float)`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L233)

A number with up to three decimals, for the file.

## class `ReDefinition.Probe.ShaderInventory.Group`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L35)

One shader's materials and what they hold.

