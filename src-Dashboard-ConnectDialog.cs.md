# src/Dashboard/ConnectDialog.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/ConnectDialog.cs)

## class `ReDefinition.Dashboard.ConnectDialog`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/ConnectDialog.cs#L8)

What the settings window's Connect button shows (OurModules.Dialogs): the QR code of the
dashboard's address, so that a phone on the same network opens it by scanning.

### field `ReDefinition.Dashboard.ConnectDialog.picture`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/ConnectDialog.cs#L11)

The last picture made; one dialog stands at a time, so the one before goes.

### method `ReDefinition.Dashboard.ConnectDialog.Content`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/ConnectDialog.cs#L14)

The dialog's rows: the QR code with the address under it, or a line saying why there is none.

### method `ReDefinition.Dashboard.ConnectDialog.Picture(QrCode)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/ConnectDialog.cs#L34)

Black on white with a four-module quiet zone, scaled up without smoothing.

