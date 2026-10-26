# src/DxgiProxy/Common/Log.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Log.h)

### function `redefinition::LogOpen`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Log.h#L15)

Opens the log file anew, emptying it; nothing where it is already open.

### function `redefinition::LogClose`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Log.h#L17)

Closes the file; lines after it go nowhere.

### function `redefinition::LogLine(const std string & text)`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Log.h#L20)

One line with the local time in front, flushed at once; nothing while the log is closed.

### function `redefinition::Hr(long hr)`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Log.h#L23)

Formats an HRESULT as 0x........ so failures can be looked up directly.

### function `redefinition::FormatTo(char & buffer N ,const char * format ,)`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Log.h#L28)

Formatted into a fixed buffer and cut to it. sprintf\_s ends the process when the text is
longer than the buffer. That happens with a number the format did not expect, such as a value
of 1e300 printed with %f. No line of a log is worth the game.

