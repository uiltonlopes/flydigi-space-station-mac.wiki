# Share Codes

Space Station users exchange profiles as short codes. Space Station for Mac speaks the same format, so codes work in both directions.

- **Share:** profile menu → **Share as code…** → *Get a share code*. The profile you are editing — buttons, sticks, triggers, gyro, vibration, macros and lighting — is uploaded to Flydigi's share service and you get a code to copy. Anyone with the code can import it.
- **Import:** profile menu → **Import from code…**, paste the code, *Import*. The profile lands in your library; *Load into editor* puts it in the draft so you can apply it to a slot.

Codes are 32 hexadecimal characters. If Space Station on Windows shows `分享码：` before the code, that prefix is not part of it.

The same works from the command line: `apex4 config share-code --upload` and `apex4 config import-code <code>`.
