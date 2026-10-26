# src/DxgiProxy/Raytracing.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp)

### function `redefinition::Raytracing::Get`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L21)

Never destroyed, like D3d12Compute: at process exit the devices it holds may be
gone.

### function `redefinition::Raytracing::Attach(const void * newOwner ,ID3D11Device5 * newDevice11 ,ID3D11DeviceContext4 * newContext11 ,ID3D12Device * newDevice12 ,ID3D12CommandQueue * newQueue)`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L27)

(undocumented)

### function `redefinition::Raytracing::Detach(const void * detaching)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L91)

(undocumented)

### function `redefinition::Raytracing::Available(char * buffer ,int size)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L110)

(undocumented)

### function `redefinition::Raytracing::SetMesh(const RtMeshDesc * desc)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L123)

(undocumented)

### function `redefinition::Raytracing::ReleaseMesh(int32_t mesh)`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L175)

(undocumented)

### function `redefinition::Raytracing::SetMaterial(const RtMaterialDesc * desc)`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L184)

(undocumented)

### function `redefinition::Raytracing::ReleaseMaterial(int32_t material)`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L216)

(undocumented)

### function `redefinition::SceneFor(std deque Scene & scenes ,uint32_t frameIndex)`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L228)

The scene for a frame among the last few, newest last, made where there is none:
the service's own (frameScenes) and the hand-over's alike.

### function `redefinition::Raytracing::SetInstances(const RtInstance * given ,int count ,uint32_t frameIndex)`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L255)

(undocumented)

### function `redefinition::Raytracing::SetGpuGroups(const RtGpuInstanceGroup * given ,int count ,uint32_t frameIndex)`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L269)

(undocumented)

### function `redefinition::Raytracing::SetMaterialTexture(int layer ,const uint8_t * pixels ,int size)`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L283)

(undocumented)

### function `redefinition::Raytracing::HandOverFor(uint32_t managedGeneration)`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L302)

(undocumented)

### function `redefinition::Raytracing::TakeHandOverLocked`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L308)

(undocumented)

### function `redefinition::Raytracing::OnFrame(const void * data)`

[line 356](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L356)

(undocumented)

### function `redefinition::Raytracing::EvictTexturesLocked`

[line 429](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L429)

(undocumented)

### function `redefinition::Raytracing::TakeTexturesLocked(FrameWork & frame)`

[line 440](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L440)

(undocumented)

### function `redefinition::Raytracing::BeginListLocked(FrameWork & frame)`

[line 482](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L482)

(undocumented)

### function `redefinition::Raytracing::TakeNoisyTargetsLocked(FrameWork & frame)`

[line 503](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L503)

(undocumented)

### function `redefinition::Raytracing::WriteFrameViewsLocked(FrameWork & frame)`

[line 530](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L530)

(undocumented)

### function `redefinition::Raytracing::WriteConstantsLocked(const FrameWork & frame)`

[line 563](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L563)

(undocumented)

### function `redefinition::Raytracing::TransitionTexturesLocked(FrameWork & frame)`

[line 598](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L598)

(undocumented)

### function `redefinition::Raytracing::ReuseSceneLocked(FrameWork & frame)`

[line 634](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L634)

(undocumented)

### function `redefinition::Raytracing::BindFrameLocked(const FrameWork & frame)`

[line 653](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L653)

(undocumented)

### function `redefinition::Raytracing::RunPassesLocked(FrameWork & frame)`

[line 681](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L681)

(undocumented)

### function `redefinition::Raytracing::DispatchPassLocked(FrameWork & frame ,uint32_t signal ,ID3D12PipelineState * pipeline)`

[line 707](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L707)

(undocumented)

### function `redefinition::Raytracing::RunDenoisersLocked(FrameWork & frame)`

[line 743](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L743)

(undocumented)

### function `redefinition::Raytracing::WriteFrameGuidesLocked(FrameWork & frame)`

[line 767](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L767)

(undocumented)

### function `redefinition::Raytracing::FinishFrameLocked(FrameWork & frame)`

[line 804](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L804)

(undocumented)

### function `redefinition::Raytracing::Status(char * buffer ,int size)`

[line 840](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L840)

(undocumented)

### function `redefinition::Raytracing::Timings(float & build ,float & trace)`

[line 906](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L906)

(undocumented)

### function `redefinition::Raytracing::PassTimings(float * out ,int count)`

[line 913](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L913)

(undocumented)

### function `redefinition::Raytracing::SetProblem(const std string & text)`

[line 920](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.cpp#L920)

(undocumented)

