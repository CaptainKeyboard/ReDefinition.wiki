# src/Scaling/SpaceCentreScaling.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs)

## class `ReDefinition.Scaling.SpaceCentreScaling`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L18)

The R&D screen. It lies in its own canvas under the main canvas, so it takes
the UI scale as its panels do, but the tree's nodes and the parts list's
tiles stay small beside the panels (decompiled).
The tree opens larger and zooms in further (ZoomOpen, ZoomMax).
The tree's nodes keep their share of the tree at any UI scale and zoom (RnDNodeHooks, NodeShare).
The parts list's tiles are drawn larger (TileScale).
4kSP Expanded's R&D scaler is turned off (OtherScalers).

### constant `ReDefinition.Scaling.SpaceCentreScaling.ZoomOpen`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L24)

The zoom the tree opens at, and the furthest it zooms in.
KSP opens the tree at UIGridArea.zoom 1 and zooms in no further (zoomMax 1).
ReDefinition opens it at ZoomOpen and lets it zoom in to ZoomMax; the zoom-out limit stays KSP's.

### constant `ReDefinition.Scaling.SpaceCentreScaling.ZoomMax`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L25)

(with the comment of the run above)

### constant `ReDefinition.Scaling.SpaceCentreScaling.NodeShare`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L28)

A node's share of the tree against KSP's at a UI scale and zoom of 1.
It is what was set at a UI scale of 1.5: twice the tree's scale at the opening zoom.

### constant `ReDefinition.Scaling.SpaceCentreScaling.TileScale`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L32)

How much larger each tile of the parts list is drawn.
A GridLayoutGroup lays the tiles out at the prefab's cell size, so ScaleTiles draws each tile
1.2 times as large about its centre, and WidenTiles widens the gaps, padding and columns to match.

### field `ReDefinition.Scaling.SpaceCentreScaling.ZoomTo`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Scaling.SpaceCentreScaling.opened`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Scaling.SpaceCentreScaling.tiles`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Scaling.SpaceCentreScaling.noted`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L37)

(with the comment of the run above)

### method `ReDefinition.Scaling.SpaceCentreScaling.LateUpdate`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L41)

After every Update: a click on a node makes the parts list's tiles anew
(RDPartList.SetupParts), and they are scaled before they are drawn.

### method `ReDefinition.Scaling.SpaceCentreScaling.OpenTree(RDController)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L56)

Opens a new R&D screen's tree at ZoomOpen and lets it zoom in to ZoomMax; the log notes it once.

### method `ReDefinition.Scaling.SpaceCentreScaling.WidenTiles(RDController)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L83)

The grid's gaps and padding grown by what each tile grows, and as many fewer columns.
It runs once per R&D screen: the screen and its grid are made anew
at every opening (RDSceneSpawner), so the prefab's values are the base.

### method `ReDefinition.Scaling.SpaceCentreScaling.ScaleTiles(Transform)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L103)

Every tile, the parts' and the upgrades' alike, as the list fills.

## class `ReDefinition.Scaling.RnDNodeHooks`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L123)

The tree nodes' scale for RDNode.Setup (SpaceCentreScaling).
RDNode.Setup builds a tree node at the scene's root, at its tech tree's scale
(RDNode.scale, 0.6 in the stock tree) in pixels.
It then puts the node under RDNodeRoot keeping that size, and takes the node's width and height,
where its arrows meet it, from the same scale.
So a node is as many pixels at any UI scale and zoom, and the larger either is, the smaller it is beside the tree.
Here the scale is multiplied by RDNodeRoot's scale, the UI scale times the zoom,
so that a node keeps its share of the tree, times SpaceCentreScaling.NodeShare.
It applies to the Setup only, so that a tree saved from the game keeps its own.

### constant `ReDefinition.Scaling.RnDNodeHooks.HarmonyId`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L126)

The id the hook is installed under.

### method `ReDefinition.Scaling.RnDNodeHooks.Target`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L129)

RDNode.Setup, the overload without parameters; also for the tests.

### field `ReDefinition.Scaling.RnDNodeHooks.Installed`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L135)

Whether the hook is in: without it 4kSP's R&D scaling stays (OtherScalers).

### method `ReDefinition.Scaling.RnDNodeHooks.Install`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L138)

Patches RDNode.Setup; from ScalingAddon.

### method `ReDefinition.Scaling.RnDNodeHooks.SetupPrefix(RDNode,bool,float)`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L147)

Only a tree node not yet set up; the list of what a tech requires shows
nodes of its own (treeNode false).

### method `ReDefinition.Scaling.RnDNodeHooks.SetupPostfix(RDNode,float)`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L157)

Gives the node back the scale its tech tree set, after Setup sized it.

