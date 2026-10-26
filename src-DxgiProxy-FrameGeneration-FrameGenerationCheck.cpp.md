# src/DxgiProxy/FrameGeneration/FrameGenerationCheck.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationCheck.cpp)

### function `redefinition::TileMark(uint32_t differing ,uint32_t sampled)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationCheck.cpp#L26)

One character per tile of the HUD-less check's map: nothing, tenths,
or all of it.

### function `redefinition::Luminance(uint32_t rgba)`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationCheck.cpp#L40)

The Rec. 709 luminance of an RGBA8 pixel packed red in the low byte, 0 to 1.

### function `redefinition::FrameGeneration::CheckHudLessLocked(bool copied)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationCheck.cpp#L53)

Reading back never blocks: copies the GPU has not finished yet are looked
at again on a later frame, so the check cannot stall the game.

### function `redefinition::FrameGeneration::EvaluateMotionLocked(const D3D11_MAPPED_SUBRESOURCE & presented ,const D3D11_MAPPED_SUBRESOURCE & snapshot ,const D3D11_MAPPED_SUBRESOURCE & previous ,const D3D11_MAPPED_SUBRESOURCE & motionRows ,UINT width ,UINT height ,UINT mvWidth ,UINT mvHeight)`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationCheck.cpp#L201)

The motion vectors, tested. FSR reads a vector as
"where this pixel was in the previous frame", in pixels once scaled. So
for a grid of pixels the previous frame's HUD-less copy is looked up at
the place the vector points to, and the colour there is compared with
this frame's. Done for both signs of each axis and for the texture as
delivered and mirrored: the hypothesis with the smallest error is the
convention FSR is being given. Scene motion only -- UI pixels, where
copy and backbuffer differ, are left out.

### function `redefinition::FrameGeneration::CreateCheckTexturesLocked`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationCheck.cpp#L350)

(documented at its other declaration)

### function `redefinition::FrameGeneration::ReleaseCheckLocked`

[line 423](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationCheck.cpp#L423)

(documented at its other declaration)

### function `redefinition::FrameGeneration::EvaluateCheckLocked(const D3D11_MAPPED_SUBRESOURCE & presented ,const D3D11_MAPPED_SUBRESOURCE & snapshot ,const D3D11_MAPPED_SUBRESOURCE * depthRows ,UINT width ,UINT height ,UINT depthWidth ,UINT depthHeight)`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationCheck.cpp#L441)

What FSR will treat as UI: every pixel where the presented frame and the
HUD-less copy differ. Measured twice -- the copy as it is, and the copy
mirrored vertically -- so a copy that is upside down relative to the
backbuffer shows as "direct large, mirrored small". Colour only; alpha is
never shown. Every fourth pixel in each direction, once every few seconds: on
the render thread inside Present, and the shares it reports are of tiles of
thousands of pixels each.

