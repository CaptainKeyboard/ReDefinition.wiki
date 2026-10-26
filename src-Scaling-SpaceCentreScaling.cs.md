# src/Scaling/SpaceCentreScaling.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs)

### class `ReDefinition.Scaling.SpaceCentreScaling`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L30)

The R&D screen. It lies in its own canvas under the main canvas, so it takes
the UI scale as its panels do, but the tree's nodes and the parts list's
tiles stay small beside the panels (decompiled):
- the tree opens at UIGridArea.zoom 1 and zooms in no further (zoomMax 1);
here it opens at 1.5 and zooms in to 2.5, out to KSP's 0.6;
- RDNode.Setup builds a tree node at the scene's root, at its tech tree's
scale (RDNode.scale, 0.6 in the stock tree) in pixels, then puts it under
RDNodeRoot keeping that size, and takes its width and height, where its
arrows meet it, from the same scale. So a node is as many pixels at any UI
scale and zoom, and the larger either is, the smaller it is beside the
tree. Here the scale is multiplied by RDNodeRoot's scale, the UI scale
times the zoom, so that a node keeps its share of the tree, times
NodeShare: what was set at a UI scale of 1.5, twice the tree's scale at
the opening zoom. For the Setup only, so that a tree saved from the game
keeps its own;
- the parts list's tiles are laid out by a GridLayoutGroup at the prefab's
cell size; here each tile is drawn 1.2 times as large about its centre,
the gaps, padding and columns widened to match.
4kSP Expanded's R&D scaler is turned off (OtherScalers).

### constant `ReDefinition.Scaling.SpaceCentreScaling.ZoomOpen`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L34)

The zoom the tree opens at, and the furthest it zooms in (KSP: 1 for both).

### constant `ReDefinition.Scaling.SpaceCentreScaling.ZoomMax`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L35)

(with the comment of the run above)

### constant `ReDefinition.Scaling.SpaceCentreScaling.NodeShare`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L37)

A node's share of the tree against KSP's at a UI scale and zoom of 1.

### constant `ReDefinition.Scaling.SpaceCentreScaling.TileScale`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Scaling.SpaceCentreScaling.ZoomTo`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Scaling.SpaceCentreScaling.opened`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Scaling.SpaceCentreScaling.tiles`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Scaling.SpaceCentreScaling.noted`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L43)

(with the comment of the run above)

### method `ReDefinition.Scaling.SpaceCentreScaling.LateUpdate`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L47)

After every Update: a click on a node makes the parts list's tiles anew
(RDPartList.SetupParts), and they are scaled before they are drawn.

### method `ReDefinition.Scaling.SpaceCentreScaling.OpenTree(RDController)`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L62)

Opens a new R&D screen's tree at ZoomOpen and lets it zoom in to ZoomMax; the log notes it once.

### method `ReDefinition.Scaling.SpaceCentreScaling.WidenTiles(RDController)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L89)

The grid's gaps and padding grown by what each tile grows, and as many
fewer columns, once per R&D screen: the screen and its grid are made anew
at every opening (RDSceneSpawner), so the prefab's values are the base.

### method `ReDefinition.Scaling.SpaceCentreScaling.ScaleTiles(Transform)`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L109)

Every tile, the parts' and the upgrades' alike, as the list fills.

### class `ReDefinition.Scaling.RnDNodeHooks`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L121)

The tree nodes' scale for RDNode.Setup (SpaceCentreScaling).

### constant `ReDefinition.Scaling.RnDNodeHooks.HarmonyId`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L124)

The id the hook is installed under.

### method `ReDefinition.Scaling.RnDNodeHooks.Target`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L127)

RDNode.Setup, the overload without parameters; also for the tests.

### field `ReDefinition.Scaling.RnDNodeHooks.Installed`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L133)

Whether the hook is in: without it 4kSP's R&D scaling stays (OtherScalers).

### method `ReDefinition.Scaling.RnDNodeHooks.Install`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L136)

Patches RDNode.Setup; from ScalingAddon.

### method `ReDefinition.Scaling.RnDNodeHooks.SetupPrefix(RDNode,bool,float)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L145)

Only a tree node not yet set up; the list of what a tech requires shows
nodes of its own (treeNode false).

### method `ReDefinition.Scaling.RnDNodeHooks.SetupPostfix(RDNode,float)`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L155)

Gives the node back the scale its tech tree set, after Setup sized it.

