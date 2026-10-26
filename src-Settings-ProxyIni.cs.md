# src/Settings/ProxyIni.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProxyIni.cs)

### class `ReDefinition.Settings.ProxyIni`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProxyIni.cs#L12)

ReDefinitionProxy.ini beside KSP\_x64.exe, whose [Proxy] section the proxy reads: at
the start for some keys, within a second of the file being saved for the others
(docs/reference/proxy-settings.md). The profiles' settings that have no row of their own
go in through here.

### constant `ReDefinition.Settings.ProxyIni.Section`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProxyIni.cs#L15)

The section the proxy reads.

### method `ReDefinition.Settings.ProxyIni.GetPrivateProfileString(string,string,string,StringBuilder,uint,string)`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProxyIni.cs#L18)

Windows' own reading and writing of ini files, as the proxy reads the file.

### method `ReDefinition.Settings.ProxyIni.WritePrivateProfileString(string,string,string,string)`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProxyIni.cs#L23)

Writes the key's value into the section, the file made where it is missing.

### property `ReDefinition.Settings.ProxyIni.Path`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProxyIni.cs#L27)

ReDefinitionProxy.ini's full path, beside KSP\_x64.exe.

### method `ReDefinition.Settings.ProxyIni.Get(string)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProxyIni.cs#L38)

The value of a key; null where the file or the key is not there.

### method `ReDefinition.Settings.ProxyIni.Set(string,string)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProxyIni.cs#L50)

Writes the key where the file is there (the proxy writes it at its first start);
true where it holds the value afterwards. A value it holds already is not written
again, since the proxy rereads the file for each write.

