# src/DxgiProxy/ProjectIdentity.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProjectIdentity.h)

### variable `redefinition::kNvidiaProjectId`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProjectIdentity.h#L9)

What ReDefinition tells NVIDIA's libraries it is, DLSS (Dlss.cpp) and DLSS
frame generation (Streamline.cpp) alike: a custom engine with a project ID
of its own -- GUID-like, as NGX requires of a CUSTOM engine's project ID
(guide 5.2.1) -- and the Unity version KSP runs on.

### variable `redefinition::kEngineVersion`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProjectIdentity.h#L10)

(with the comment of the run above)

