# src/DxgiProxy/DlssRayReconstruction.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h)

### struct `redefinition::NgxRrFrame`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L20)

One frame for DLSS Ray Reconstruction through NGX: the proxy's Direct3D 12
copies of the frame's textures and the guides, and the values Streamline's
sl.dlss\_d would hand NGX for the same RtReconstructPacket.

### field `redefinition::NgxRrFrame::colour`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L23)

The colour, the output, depth, motion vectors and the two albedo guides.

### field `redefinition::NgxRrFrame::output`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L24)

(with the comment of the run above)

### field `redefinition::NgxRrFrame::depth`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L25)

(with the comment of the run above)

### field `redefinition::NgxRrFrame::motion`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L26)

(with the comment of the run above)

### field `redefinition::NgxRrFrame::albedo`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L27)

(with the comment of the run above)

### field `redefinition::NgxRrFrame::specularAlbedo`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L28)

(with the comment of the run above)

### field `redefinition::NgxRrFrame::normalRoughness`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L30)

The normals with the roughness in w, NVSDK\_NGX\_DLSS\_Roughness\_Mode\_Packed.

### field `redefinition::NgxRrFrame::specularHitDistance`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L31)

(with the comment of the run above)

### field `redefinition::NgxRrFrame::renderWidth`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L32)

(with the comment of the run above)

### field `redefinition::NgxRrFrame::renderHeight`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L33)

(with the comment of the run above)

### field `redefinition::NgxRrFrame::outputWidth`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L34)

(with the comment of the run above)

### field `redefinition::NgxRrFrame::outputHeight`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L35)

(with the comment of the run above)

### field `redefinition::NgxRrFrame::quality`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L38)

NVSDK\_NGX\_PerfQuality\_Value: 0 performance, 1 balanced, 2 quality, 3 ultra
performance, 4 ultra quality, 5 DLAA.

### field `redefinition::NgxRrFrame::preset`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L40)

NVSDK\_NGX\_RayReconstruction\_Hint\_Render\_Preset: 0 default, 4 to 6 D to F.

### field `redefinition::NgxRrFrame::jitterX`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L42)

In render pixels.

### field `redefinition::NgxRrFrame::jitterY`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L43)

(with the comment of the run above)

### field `redefinition::NgxRrFrame::motionScaleX`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L45)

What turns the motion vectors into render pixels.

### field `redefinition::NgxRrFrame::motionScaleY`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L46)

(with the comment of the run above)

### field `redefinition::NgxRrFrame::reset`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L47)

(with the comment of the run above)

### field `redefinition::NgxRrFrame::worldToView`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L50)

Row-major: "All matrices are Row Major Order and use left multiplication"
(DLSS-RR Integration Guide 3.4.9).

### field `redefinition::NgxRrFrame::viewToClip`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L51)

(with the comment of the run above)

### class `redefinition::DlssRayReconstruction`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L69)

DLSS Ray Reconstruction through NVIDIA's NGX on the proxy's Direct3D 12 device,
where the presenting swapchain is not Streamline's -- beside FSR's or XeSS's
frame generation -- and Streamline is not set up on the device (rrPath,
Config.h). NGX's feature is RayReconstruction ("Set FeatureID to
NVSDK\_NGX\_Feature\_RayReconstruction", DLSS-RR Integration Guide 2.1), its DLL
nvngx\_dlssd.dll, which the core finds in streamlineDirectory, dlssDirectory or
next to KSP\_x64.exe. Under DLSS-G and with frame generation off, Streamline's
sl.dlss\_d runs it instead (Streamline.h), and NGX is started on the device by
Streamline: "Init once per device" (nvsdk\_ngx.h) holds for one of the two.

The NGX calls come from Unity's render thread under the raytracing's lock
(RaytracingReconstruct.cpp) and hold NgxMutex, which DLSS Super Resolution's on
Unity's Direct3D 11 device take too: "The NGX API is not thread safe" (DLSS
Programming Guide 5.2.4). Ready is asked from the main thread and makes no
NGX call.

### function `redefinition::DlssRayReconstruction::Get`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L72)

(undocumented)

### function `redefinition::DlssRayReconstruction::Ready(std string & why)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L77)

Whether a frame may go to NGX: false where the driver has no NGX core, or a
failure stands -- no RTX GPU, a driver too old, no usable nvngx\_dlssd.dll --
until what NGX searches changes or the device goes. Why, either way.

### function `redefinition::DlssRayReconstruction::Evaluate(ID3D12Device * device ,ID3D12GraphicsCommandList * list ,const NgxRrFrame & frame ,const std function void & idle ,std string & problem)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L86)

NGX started on device where it is not yet, the feature made for the frame's
sizes, mode and preset where they changed -- after idle has let the lists
that evaluated the previous one finish -- and the evaluation recorded into
list, which is "open and recording" and runs on a direct queue (nvsdk\_ngx.h,
NVSDK\_NGX\_D3D12\_CreateFeature and \_EvaluateFeature). The inputs in
NON\_PIXEL\_SHADER\_RESOURCE, the output in UNORDERED\_ACCESS, the caller's
barriers. False with the reason in problem.

### function `redefinition::DlssRayReconstruction::ReleaseFeature`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L92)

The feature released, once no list that evaluated it is pending on the GPU
(render event 32): whether there was one. A failure that need not stand is
tried again after it.

### function `redefinition::DlssRayReconstruction::Shutdown(ID3D12Device * device)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L97)

The device goes: the feature, the parameter map and NGX's instance on it,
once the lists that used them finished (NVSDK\_NGX\_D3D12\_Shutdown, not
Shutdown1: DlssRayReconstruction.cpp says why).

### function `redefinition::DlssRayReconstruction::DlssRayReconstruction`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L101)

Only Get makes it.

### struct `redefinition::DlssRayReconstruction::Settings`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L104)

What a feature was made, or failed to be made, for.

### field `redefinition::DlssRayReconstruction::Settings::renderWidth`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L107)

The render and output sizes, the quality value (-1 none) and the preset.

### field `redefinition::DlssRayReconstruction::Settings::renderHeight`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L108)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::Settings::outputWidth`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L109)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::Settings::outputHeight`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L110)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::Settings::quality`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L111)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::Settings::preset`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L112)

(with the comment of the run above)

### function `redefinition::DlssRayReconstruction::EnsureInitialisedLocked(ID3D12Device * device ,std string & problem)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L117)

NGX started on the device and its parameter map taken, Ray Reconstruction's support checked; a failure
stands for the device, or until the search changes where it is stable.

### function `redefinition::DlssRayReconstruction::EnsureFeatureLocked(ID3D12GraphicsCommandList * list ,const NgxRrFrame & frame ,const std function void & idle ,std string & problem)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L120)

The feature made for the frame's sizes, quality and preset at NGX's optimal render size, after idle where an
old one is replaced; a failure stands for those settings.

### function `redefinition::DlssRayReconstruction::ReleaseFeatureLocked`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L123)

The feature let go; whether there was one.

### function `redefinition::DlssRayReconstruction::ShutdownLocked`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L125)

The feature released, the parameter map let go where it is owned, and NGX shut down on the device.

### function `redefinition::DlssRayReconstruction::FailStable(const std string & why)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L127)

A failure that stands, with what NGX's search looked like then.

### function `redefinition::DlssRayReconstruction::SearchSignature`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L130)

The folders NGX searches and the stamp of nvngx\_dlssd.dll in each: a stable failure stands while this
stays the same.

### field `redefinition::DlssRayReconstruction::device`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L134)

The device NGX runs on, its parameter map (owned where GetCapabilityParameters gave it), the feature,
and the folders NGX searches.

### field `redefinition::DlssRayReconstruction::parameters`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L135)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::parametersOwned`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L136)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::feature`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L137)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::search`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L138)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::commonInfo`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L140)

What NGX's start on the device was handed, alive for as long as NGX runs on it.

### field `redefinition::DlssRayReconstruction::dataPath`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L141)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::created`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L142)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::failed`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L145)

The settings whose feature could not be made, and the device NGX's start
failed on, with why: not tried again before ReleaseFeature.

### field `redefinition::DlssRayReconstruction::hasFailed`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L146)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::failedWhy`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L147)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::initFailed`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L148)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::initFailedWhy`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L149)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::evaluated`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L150)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::loggedEvaluateFailure`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L151)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::resetFeature`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L153)

The feature was just made, its history empty: its first evaluation resets.

### field `redefinition::DlssRayReconstruction::worldToView`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L155)

The matrices NGX is handed pointers to, alive past the evaluation.

### field `redefinition::DlssRayReconstruction::viewToClip`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L156)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::stateMutex`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L159)

Shared with Ready on the main thread.

### field `redefinition::DlssRayReconstruction::stableWhy`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L160)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::stableSearch`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L161)

(with the comment of the run above)

### field `redefinition::DlssRayReconstruction::nextSearchCheck`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.h#L162)

(with the comment of the run above)

