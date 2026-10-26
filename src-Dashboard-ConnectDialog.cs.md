# src/Dashboard/ConnectDialog.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/ConnectDialog.cs)

### class `ReDefinition.Dashboard.ConnectDialog`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/ConnectDialog.cs#L7)

What the settings window's Connect button shows (OurModules.Dialogs): the QR code of the
dashboard's address, so that a phone on the same network opens it by scanning.

### field `ReDefinition.Dashboard.ConnectDialog.picture`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/ConnectDialog.cs#L10)

The last picture made; one dialog stands at a time, so the one before goes.

### method `ReDefinition.Dashboard.ConnectDialog.Content`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/ConnectDialog.cs#L13)

The dialog's rows: the QR code with the address under it, or a line saying why there is none.

### method `ReDefinition.Dashboard.ConnectDialog.Picture(QrCode)`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/ConnectDialog.cs#L33)

Black on white with a four-module quiet zone, scaled up without smoothing.

