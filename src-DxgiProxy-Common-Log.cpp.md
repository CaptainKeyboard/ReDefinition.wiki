# src/DxgiProxy/Common/Log.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Log.cpp)

### variable `redefinition::g_mutex`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Log.cpp#L15)

The open log file, null while closed, and the mutex every line and the opening and closing hold.

### variable `redefinition::g_file`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Log.cpp#L16)

(with the comment of the run above)

### function `redefinition::LogPath`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Log.cpp#L20)

Next to the executable, not in the working directory: the working
directory of a Steam launch is not reliably the game folder.

### function `redefinition::LogOpen`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Log.cpp#L26)

(documented at its other declaration)

### function `redefinition::LogClose`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Log.cpp#L35)

(documented at its other declaration)

### function `redefinition::LogLine(const std string & text)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Log.cpp#L45)

(documented at its other declaration)

### function `redefinition::Hr(long hr)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Log.cpp#L61)

(documented at its other declaration)

