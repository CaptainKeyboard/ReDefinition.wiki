# src/Settings/GraphicsProfile.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/GraphicsProfile.cs)

### class `ReDefinition.Settings.GraphicsProfile`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/GraphicsProfile.cs#L21)

A graphics profile as the chooser shows it, with the values of ReDefinition's
own modules. What it sets for the registered mods stands in their registrations
(ModProfiles). Config nodes loaded through the GameDatabase, so a visual pack can
add or patch profiles with ModuleManager.

GRAPHICS\_PROFILE
{
name = balanced
title = Balanced
order = 3
hardware = RTX 3080 class
summary = ...
description = ...
MODULE { name = upscaler   enabled = True   quality = NativeAA }
}

### constant `ReDefinition.Settings.GraphicsProfile.NodeName`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/GraphicsProfile.cs#L24)

The node a profile is, and the node of a module's values inside it.

### constant `ReDefinition.Settings.GraphicsProfile.ModuleNodeName`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/GraphicsProfile.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Settings.GraphicsProfile.ProfileKeys`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/GraphicsProfile.cs#L28)

The keys a profile's node may hold besides its MODULE nodes.

### field `ReDefinition.Settings.GraphicsProfile.Name`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/GraphicsProfile.cs#L32)

The name blocks and the settings file know it by, the title its button shows, and the description
its tooltip.

### field `ReDefinition.Settings.GraphicsProfile.Title`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/GraphicsProfile.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Settings.GraphicsProfile.Description`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/GraphicsProfile.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Settings.GraphicsProfile.Order`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/GraphicsProfile.cs#L38)

Where it stands among the profiles, lowest first -- Low before Max;
a profile without one comes after those that have one.

### field `ReDefinition.Settings.GraphicsProfile.Hardware`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/GraphicsProfile.cs#L43)

The hardware a pack says it is made for, in a few words, under the
chooser's sentence. ReDefinition's own profiles name none: which tier a
card holds has not been measured.

### field `ReDefinition.Settings.GraphicsProfile.Summary`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/GraphicsProfile.cs#L46)

One sentence under its button; the description is its tooltip.

### field `ReDefinition.Settings.GraphicsProfile.Modules`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/GraphicsProfile.cs#L50)

By module name: a copy of the MODULE node, so that nothing done to a
profile reaches the GameDatabase it was read from.

### method `ReDefinition.Settings.GraphicsProfile.FromConfigNode(ConfigNode,List<string>)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/GraphicsProfile.cs#L55)

Everything wrong with a node goes into problems, with the profile's
name, and the profile is still built from what is usable. Returns null
only when the node has no name at all.

