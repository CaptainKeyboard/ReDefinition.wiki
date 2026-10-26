# src/Upscaler/Rig/CameraRedirect.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs)

## class `ReDefinition.Upscaler.CameraRedirect`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L19)

Redirects a camera into a shared RenderTexture and puts everything back
the way it was afterwards.

A smaller viewport (camera.rect) cannot scale KSP's image. KSP composes it
from several cameras, and with an image effect on one camera Unity renders
that camera into a temporary texture at camera size, which loses what the
cameras before it drew into the frame buffer. Camera 00 clears only depth,
so the result stays black and Unity reports "Dimensions of color surface
does not match dimensions of depth surface".

So all 3D cameras get the same targetTexture at render resolution. They
compose there in their usual order, and the upscaler writes the result into
the frame buffer (docs/development/flow-frame.md).

### field `ReDefinition.Upscaler.CameraRedirect.JitterNdc`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L25)

The jitter has to reach every participating camera, not just the near
one: otherwise the starfield moves differently from the rocket and the
upscaler sees contradictory subpixel motion. The value applies to one
frame and is set by the rig.

### field `ReDefinition.Upscaler.CameraRedirect.JitterActive`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L26)

(with the comment of the run above)

### method `ReDefinition.Upscaler.CameraRedirect.Jittered(Matrix4x4)`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L30)

`projection` shifted by this frame's jitter, as the redirected cameras
render with it.

### field `ReDefinition.Upscaler.CameraRedirect.cam`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L44)

The camera, its target before the redirect and the rig's texture it draws into instead; whether the
screen is lent back for Unity's mouse events; the projection ApplyJitter found and whether Unity computed it.

### field `ReDefinition.Upscaler.CameraRedirect.previousTarget`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CameraRedirect.target`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CameraRedirect.screenLent`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CameraRedirect.previousProjection`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CameraRedirect.projectionWasUnitys`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CameraRedirect.touchedCameras`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L55)

Cameras whose nonJitteredProjectionMatrix a redirect ever assigned. Unity no
longer computes it then, for the camera's whole life. It is kept in step with
the projection in every frame without jitter, by the camera's redirect or
by KeepInStep where it has none any more (a rig torn down or rebuilt).

### field `ReDefinition.Upscaler.CameraRedirect.keepInStepInstalled`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L56)

(with the comment of the run above)

### method `ReDefinition.Upscaler.CameraRedirect.KeepInStep(Camera)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L60)

Unity's onPreRender for every camera: keeps nonJitteredProjectionMatrix equal to the projection on a touched
camera that no longer has a redirect.

### method `ReDefinition.Upscaler.CameraRedirect.Touch(Camera)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L70)

Records that a redirect assigned the camera's nonJitteredProjectionMatrix, drops destroyed cameras from the set
and installs KeepInStep once.

### field `ReDefinition.Upscaler.CameraRedirect.previousJitteredTransparents`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L80)

The camera's useJitteredProjectionMatrixForTransparentRendering before the first jitter and whether it is saved;
whether the projection is jittered now, waiting for ReleaseJitter; whether the camera draws into the rig's texture.

### field `ReDefinition.Upscaler.CameraRedirect.transparentFlagSaved`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CameraRedirect.projectionOverridden`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CameraRedirect.redirected`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L83)

(with the comment of the run above)

### property `ReDefinition.Upscaler.CameraRedirect.CapturedProjection`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L86)

For diagnostics: what was found and what was set while rendering.

### property `ReDefinition.Upscaler.CameraRedirect.AppliedProjection`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L88)

The jittered projection ApplyJitter set this frame.

### property `ReDefinition.Upscaler.CameraRedirect.AppliedJitter`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L90)

The jitter in AppliedProjection, in normalized device coordinates.

### property `ReDefinition.Upscaler.CameraRedirect.DidJitter`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L92)

Whether ApplyJitter jittered the camera in this render; cleared in OnPreCull.

### property `ReDefinition.Upscaler.CameraRedirect.RenderedProjection`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L98)

The matrix the camera had when rendering finished. Other code writes
camera.projectionMatrix too; where it overwrote the jitter, the upscaler
gets an image without subpixel offset while DidJitter still reports
true.

### property `ReDefinition.Upscaler.CameraRedirect.CapturedRendered`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L100)

Whether RenderedProjection was read in this render.

### property `ReDefinition.Upscaler.CameraRedirect.ApplyCount`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L105)

How often the jitter was applied and released within one frame. Catches
a camera rendering more than once per frame and a second CameraRedirect
on the same camera, either of which would confuse the reading above.

### property `ReDefinition.Upscaler.CameraRedirect.ReleaseCount`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L107)

How often the jitter was released within one frame (see ApplyCount).

### field `ReDefinition.Upscaler.CameraRedirect.countedFrame`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L109)

The frame ApplyCount and ReleaseCount belong to.

### property `ReDefinition.Upscaler.CameraRedirect.Camera`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L112)

The camera this redirect sits on, looked up on first use when Awake has not run yet.

### method `ReDefinition.Upscaler.CameraRedirect.Awake`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L115)

Looks up the camera on the same object.

### method `ReDefinition.Upscaler.CameraRedirect.Redirect(RenderTexture)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L123)

The camera keeps the rig's texture for as long as it is redirected.
Unity's mouse events, which skip cameras with a texture, reach it through
UnityMouseEvents.

### method `ReDefinition.Upscaler.CameraRedirect.LendScreen`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L138)

For UnityMouseEvents: the camera's own target back for the length of
Unity's mouse event pass. False when there is nothing to lend -- a
camera that rendered into a texture of its own before the redirect is
skipped by that pass anyway.

### method `ReDefinition.Upscaler.CameraRedirect.TakeBackScreen`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L148)

Ends LendScreen: the rig's texture back on the camera.

### method `ReDefinition.Upscaler.CameraRedirect.OnPreCull`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L160)

Cleared each frame, so the diagnostics show this frame's values.

### method `ReDefinition.Upscaler.CameraRedirect.OnPreRender`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L169)

Immediately before rendering: KSP sets the projection matrices anew every
frame, and Unity recomputes the projection matrix between OnPreCull and
OnPreRender.

### method `ReDefinition.Upscaler.CameraRedirect.EnsureJitter`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L178)

The jitter for this render, applied now if it is not yet: for a component
that reads the projection in its own OnPreRender, which Unity may call
before this one's (EveCloudMotion). Once per render -- OnPreCull clears
DidJitter. True when the camera is jittered.

### method `ReDefinition.Upscaler.CameraRedirect.ApplyJitter`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L186)

Shifts the camera's projection by JitterNdc for this render and records what it found, for ReleaseJitter and the
diagnostics. Without jitter, keeps a touched camera's nonJitteredProjectionMatrix in step instead.

### method `ReDefinition.Upscaler.CameraRedirect.OnPostRender`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L229)

After rendering: records the matrix the frame was rendered with and releases the jitter.

### method `ReDefinition.Upscaler.CameraRedirect.ReleaseJitter`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L250)

Puts back what ApplyJitter found. Unity on Camera.projectionMatrix: "If
you change this matrix, the camera no longer updates its rendering based
on its fieldOfView. This lasts until you call ResetProjectionMatrix." A
saved matrix written back would freeze the camera at that projection --
the mouse wheel's zoom in IVA, which KSP makes through fieldOfView
(InternalCamera.UpdateState), would not arrive. So a projection Unity
computed is reset to Unity's, and one a script set is written back: KSP's
CameraOffCenter sets one in the editors every LateUpdate.

### method `ReDefinition.Upscaler.CameraRedirect.ProjectionIsUnitys(Camera,Matrix4x4)`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L274)

Whether a projection is the one Unity computes from the camera's
field of view, aspect and clipping planes, or one a script set.
Unity has no getter for that; the matrix it would compute is the
test -- Matrix4x4's == allows 1e-5 per column (decompiled).

### method `ReDefinition.Upscaler.CameraRedirect.CountFrame`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L285)

Resets ApplyCount and ReleaseCount at the first apply or release of a new frame.

### method `ReDefinition.Upscaler.CameraRedirect.Restore`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L294)

Ends the redirect: the jitter released, the transparent-rendering flag and the camera's own target put back.

### field `ReDefinition.Upscaler.CameraRedirect.inScreensPlace`

[line 326](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L326)

The redirects whose camera drew into the screen before.

### method `ReDefinition.Upscaler.CameraRedirect.RenderPerScreen(Camera,float,float)`

[line 331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L331)

For ScreenCoordinates: render pixels per screen pixel, in x and y, where `camera`
draws into the rig's texture in place of the screen; false otherwise, and while
the screen is lent.

### method `ReDefinition.Upscaler.CameraRedirect.InScreensPlace(Camera)`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L348)

Whether `camera` is one of those.

### method `ReDefinition.Upscaler.CameraRedirect.OnDisable`

[line 356](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs#L356)

A disabled component leaves the camera as it found it.

