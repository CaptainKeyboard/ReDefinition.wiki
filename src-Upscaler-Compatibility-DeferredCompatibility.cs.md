# src/Upscaler/Compatibility/DeferredCompatibility.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs)

## class `ReDefinition.Upscaler.DeferredCompatibility`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L29)

Deferred's screen-space reflections size their textures and command
buffers once, by their camera, and again only when HDR or VR change
(ScreenSpaceReflections.OnPreRender, "also need to detect width/height
changes here"). The rig changes that size whenever it attaches, detaches
or changes the mode. RecreateTexturesAndBuffers(1, false), which
OnPreRender calls on an HDR change, sizes them anew by
RenderingUtils.GetCameraRenderDimensions: the camera's activeTexture, the
screen where it has none.

A component is sized anew only where its size -- its screenColor, made at
the camera's full size -- is not its camera's any more (pixelWidth, for a
redirected camera the rig texture's): a rebuild throws its history away.
At the end of the frame, after every camera has rendered: OnPreRender adds
the command buffers and OnPostRender takes those same ones off again, so a
rebuild between the two would leave the old ones on the camera. Where
Deferred would not read the camera's size there -- no activeTexture
outside the camera's render -- or the component has not started yet, it
is sized as its camera next culls (Camera.onPreCull), still before its
OnPreRender.

### constant `ReDefinition.Upscaler.DeferredCompatibility.SsrTypeName`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L32)

The full name of Deferred's screen-space reflections component.

### field `ReDefinition.Upscaler.DeferredCompatibility.resolved`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L36)

Deferred's members, looked up once by Resolve: the component's type, its camera and screenColor
history fields, the history's indexer (found on first use), and RecreateTexturesAndBuffers.

### field `ReDefinition.Upscaler.DeferredCompatibility.ssrType`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Upscaler.DeferredCompatibility.targetCamera`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Upscaler.DeferredCompatibility.screenColor`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Upscaler.DeferredCompatibility.historyItem`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Upscaler.DeferredCompatibility.recreate`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Upscaler.DeferredCompatibility.pending`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L45)

The components to size as their camera next culls, whether OnPreCull is subscribed for them, and the
reason of the latest change, for the log.

### field `ReDefinition.Upscaler.DeferredCompatibility.listening`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Upscaler.DeferredCompatibility.pendingReason`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L47)

(with the comment of the run above)

### property `ReDefinition.Upscaler.DeferredCompatibility.Present`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L50)

Whether Deferred is installed with the members this is written against.

### method `ReDefinition.Upscaler.DeferredCompatibility.AfterRenderSizeChange(string)`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L62)

Runs at the end of a frame in which the render size changed (ReDefinitionAddon's follow-up). Every
reflections component whose size is not its camera's any more is sized anew, or as its camera
next culls where Deferred could not read the size now.

### method `ReDefinition.Upscaler.DeferredCompatibility.Defer(Behaviour,string)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L103)

Queues a component to be sized as its camera next culls, subscribing to Camera.onPreCull once.

### method `ReDefinition.Upscaler.DeferredCompatibility.OnPreCull(Camera)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L114)

Sizes the queued components of the camera culling now, where Deferred reads that camera's size (a
warning where not); unsubscribes once the queue is empty.

### method `ReDefinition.Upscaler.DeferredCompatibility.PixelSize(Camera)`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L166)

The size the camera renders at: for a redirected camera the rig texture's.

### method `ReDefinition.Upscaler.DeferredCompatibility.DeferredReads(Camera)`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L172)

What GetCameraRenderDimensions reads now, VR aside.

### method `ReDefinition.Upscaler.DeferredCompatibility.Size(Behaviour,Vector2Int)`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L181)

The size the component was last made for: its screenColor history at
the camera's full size (CreateOrResizeRenderTextures). False before
Start has made it.

### method `ReDefinition.Upscaler.DeferredCompatibility.Resolve`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/DeferredCompatibility.cs#L196)

Looks Deferred's type and members up once; warns where Deferred is there but its members are not.

