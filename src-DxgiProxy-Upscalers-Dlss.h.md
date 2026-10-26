# src/DxgiProxy/Upscalers/Dlss.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h)

## struct `redefinition::DlssPacket`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L21)

One frame for DLSS, written by the managed side and sent through Unity's
render thread like the frame generation packet (FrameGeneration.h): the
textures are Unity's own RenderTextures, which DLSS reads and writes on
Unity's D3D11 device. A layout agreement across P/Invoke, checked by size
and magic on every packet and by KspDlssPacketSize before the first.

### field `redefinition::DlssPacket::size`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L25)

The packet's size and magic; Unity's four textures as ID3D11Resource pointers; the render and output
sizes.

### field `redefinition::DlssPacket::magic`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L26)

(with the comment of the run above)

### field `redefinition::DlssPacket::colour`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L27)

(with the comment of the run above)

### field `redefinition::DlssPacket::output`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L28)

(with the comment of the run above)

### field `redefinition::DlssPacket::depth`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L29)

(with the comment of the run above)

### field `redefinition::DlssPacket::motionVectors`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L30)

(with the comment of the run above)

### field `redefinition::DlssPacket::renderWidth`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L31)

(with the comment of the run above)

### field `redefinition::DlssPacket::renderHeight`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L32)

(with the comment of the run above)

### field `redefinition::DlssPacket::outputWidth`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L33)

(with the comment of the run above)

### field `redefinition::DlssPacket::outputHeight`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L34)

(with the comment of the run above)

### field `redefinition::DlssPacket::quality`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L37)

NGX's quality values: 0 performance, 1 balanced, 2 quality,
3 ultra performance, 4 ultra quality, 5 DLAA.

### field `redefinition::DlssPacket::preset`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L40)

NGX's render preset hint: 0 lets DLSS choose, otherwise the preset's
number (J 10, K 11, L 12, M 13).

### field `redefinition::DlssPacket::flags`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L41)

(with the comment of the run above)

### field `redefinition::DlssPacket::jitterX`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L42)

(with the comment of the run above)

### field `redefinition::DlssPacket::jitterY`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L43)

(with the comment of the run above)

### field `redefinition::DlssPacket::motionVectorScaleX`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L44)

(with the comment of the run above)

### field `redefinition::DlssPacket::motionVectorScaleY`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L45)

(with the comment of the run above)

## struct `redefinition::DlssSizeQuery`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L69)

A question for the render sizes of every mode at an output size, sent the
same way before the rig is built (Dlss::OnSizeQuery). The texture is any of
Unity's, for its device.

### field `redefinition::DlssSizeQuery::size`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L72)

The query's size and magic, any of Unity's textures, and the output size asked about.

### field `redefinition::DlssSizeQuery::magic`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L73)

(with the comment of the run above)

### field `redefinition::DlssSizeQuery::texture`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L74)

(with the comment of the run above)

### field `redefinition::DlssSizeQuery::outputWidth`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L75)

(with the comment of the run above)

### field `redefinition::DlssSizeQuery::outputHeight`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L76)

(with the comment of the run above)

## class `redefinition::Dlss`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L101)

DLSS Super Resolution through NVIDIA's NGX, on Unity's D3D11 device.

NGX's core is part of the NVIDIA driver; the DLSS network is
nvngx\_dlss.dll, which the player downloads from NVIDIA's release
(NvidiaDownloader) next to KSP\_x64.exe, or puts into dlssDirectory
(Config.h). The core finds it there.

Everything here runs on Unity's render thread. It runs from the render event of the upscaler's
dispatch buffer, which Unity runs after the frame's drawing has been submitted (measured in a
Unity 2019.4 player with KSP's native graphics jobs). NVIDIA's DLSS Programming Guide says
"The NGX API is not thread safe" (5.2.4). For D3D11 it says "the NGX API preserves the state of
the immediate D3D11 context" (5.2.5), so Unity's state survives the call. Every call
into NGX holds NgxMutex (NgxCore.h), which Ray Reconstruction's calls on the proxy's
Direct3D 12 device take too. Only Status and RenderSizes are read from the main thread.

### function `redefinition::Dlss::Get`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L104)

(documented at its other declaration)

### function `redefinition::Dlss::OnPacket(const void * data)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L108)

Event 2: initialise NGX on the textures' device if needed, create the
feature for the packet's sizes and mode if they changed, evaluate.

### function `redefinition::Dlss::OnRelease`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L111)

Event 3: the rig is gone; the feature goes with it.

### function `redefinition::Dlss::OnSizeQuery(const void * data)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L114)

Event 6: the render sizes of every mode at the query's output size.

### function `redefinition::Dlss::Status(char * buffer ,int size)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L119)

1 while frames are evaluated, -1 once something stopped it, -2 when
that stands until the GPU, driver or DLL changes (failedStable), 0
before the first packet; the text says what and why.

### function `redefinition::Dlss::RenderSizes(uint32_t outputWidth ,uint32_t outputHeight ,int32_t quality ,uint32_t optimal ,uint32_t minimum ,uint32_t maximum)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L124)

The render sizes DLSS asked for at an output size and quality value:
the optimal one, and the range it accepts. False until a feature was
made for them; the last few are kept.

### function `redefinition::Dlss::Dlss`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L129)

Only Get makes it.

### field `redefinition::Dlss::RenderSizeEntry::outputWidth`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L136)

The output size and quality value asked, and the optimal, smallest and largest render size DLSS
gave for them.

### field `redefinition::Dlss::RenderSizeEntry::outputHeight`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L137)

(with the comment of the run above)

### field `redefinition::Dlss::RenderSizeEntry::quality`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L138)

(with the comment of the run above)

### field `redefinition::Dlss::RenderSizeEntry::optimal`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L139)

(with the comment of the run above)

### field `redefinition::Dlss::RenderSizeEntry::minimum`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L140)

(with the comment of the run above)

### field `redefinition::Dlss::RenderSizeEntry::maximum`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L141)

(with the comment of the run above)

### field `redefinition::Dlss::kRenderSizeEntries`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L144)

How many render sizes are kept (StoreRenderSize, the oldest replaced).

### function `redefinition::Dlss::QueryRenderSize(uint32_t outputWidth ,uint32_t outputHeight ,int32_t quality ,RenderSizeEntry & entry ,std string & error)`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L146)

(documented at its other declaration)

### function `redefinition::Dlss::StoreRenderSize(const RenderSizeEntry & entry)`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L148)

(documented at its other declaration)

### function `redefinition::Dlss::EnsureInitialised(ID3D11Device * device)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L151)

NGX started on the textures' device with the folders for nvngx\_dlss.dll, its capability checked and a
parameter map taken; not tried again on a device it failed on until what it searches changes.

### function `redefinition::Dlss::EnsureFeature(ID3D11DeviceContext * context ,const DlssPacket & packet)`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L154)

The feature made for the packet's sizes, quality, preset and creation flags, at the render size DLSS
accepts for them; a failure stands for those settings.

### function `redefinition::Dlss::Evaluate(ID3D11DeviceContext * context ,const DlssPacket & packet)`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L157)

The packet's textures, jitter, motion vector scale and reset into the map, and the feature evaluated on
Unity's context; a failure sets the status, the first one logged.

### function `redefinition::Dlss::ReleaseFeature`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L159)

The feature let go, so that the next packet makes one anew.

### function `redefinition::Dlss::Shutdown`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L161)

The feature released, the parameter map let go where NGX allocated it, and NGX shut down on the device.

### function `redefinition::Dlss::SetStatus(int state ,const std string & text)`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L163)

The state and text Status reports, under mutex; a stop is logged where it changes.

### field `redefinition::Dlss::core`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L166)

The driver's NGX core, and the device NGX was started on.

### field `redefinition::Dlss::device`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L167)

(with the comment of the run above)

### field `redefinition::Dlss::failedDevice`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L170)

The device NGX's start last failed on, and what its search for
nvngx\_dlss.dll looked like then: tried again only once that changed.

### field `redefinition::Dlss::failedSearch`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L171)

(with the comment of the run above)

### field `redefinition::Dlss::failedStable`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L174)

Whether that failure stands until the search changes -- no RTX GPU, an
old driver, no usable DLL -- or a new rig tries again.

### field `redefinition::Dlss::nextSearchCheck`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L176)

When the search may be looked at again after such a failure.

### field `redefinition::Dlss::parameters`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L177)

(with the comment of the run above)

### field `redefinition::Dlss::parametersOwned`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L178)

(with the comment of the run above)

### field `redefinition::Dlss::feature`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L179)

(with the comment of the run above)

### field `redefinition::Dlss::created`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L183)

The settings the feature was created with, and those that last
failed, so a failure is not retried every frame.

### field `redefinition::Dlss::failed`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L184)

(with the comment of the run above)

### field `redefinition::Dlss::hasFailed`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L185)

(with the comment of the run above)

### field `redefinition::Dlss::searchPaths`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L187)

(with the comment of the run above)

### field `redefinition::Dlss::searchPathPointers`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L188)

(with the comment of the run above)

### field `redefinition::Dlss::evaluated`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L189)

(with the comment of the run above)

### field `redefinition::Dlss::renderState`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L191)

The state last set, as the render thread knows it.

### field `redefinition::Dlss::loggedEvaluateFailure`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L192)

(with the comment of the run above)

### field `redefinition::Dlss::mutex`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L194)

(with the comment of the run above)

### field `redefinition::Dlss::state`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L195)

(with the comment of the run above)

### field `redefinition::Dlss::statusText`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L196)

(with the comment of the run above)

### field `redefinition::Dlss::stableSearch`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L198)

NGX's search when a -2 was set (SearchSignature).

### field `redefinition::Dlss::kRenderSizeEntries(#2)`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L199)

(with the comment of the run above)

### field `redefinition::Dlss::nextSize`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L200)

(with the comment of the run above)

## struct `redefinition::Dlss::RenderSizeEntry`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L132)

One answer of DLSS's optimal settings, kept for RenderSizes.

### variable `redefinition::kDlssPacketMagic`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L49)

The packet's magic for DLSS, which OnPacket checks before reading the rest.

### variable `redefinition::kDlssHdr`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L61)

The packet's flags: an HDR colour target, reversed depth and automatic exposure (which the feature is
made with), and a history reset for this frame.

### variable `redefinition::kDlssDepthInverted`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L62)

(with the comment of the run above)

### variable `redefinition::kDlssAutoExposure`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L63)

(with the comment of the run above)

### variable `redefinition::kDlssReset`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L64)

(with the comment of the run above)

### variable `redefinition::kDlssSizeQueryMagic`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h#L80)

The size query's magic, which OnSizeQuery checks before reading the rest.

