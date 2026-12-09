# Naviro

Naviro is a free, clean web browser for Windows, macOS and Android. It has Google search by default (DuckDuckGo optional), built-in ad and tracker blocking, private windows, reader view, tab groups and the Nova AI sidebar. It has no telemetry.

## Downloads (v1.0.0)

Get the files from the [v1.0.0 release](https://github.com/vedant184/naviro-releases/releases/tag/v1.0.0):

| Platform | File |
|---|---|
| Windows (installer) | `Naviro-Setup-1.0.0-x64.exe` |
| Windows (portable) | `Naviro-1.0.0-win-x64.zip` |
| macOS (Intel) | `Naviro-1.0.0-mac-x64.zip` |
| macOS (Apple silicon) | `Naviro-1.0.0-mac-arm64.zip` |
| Android | `naviro-android-1.0.3.apk` |
| iPhone / iPad | Web app at https://naviro.vedantnova.com/app/ |

## Verify your download

Compare the file's SHA-256 with `SHA256SUMS.txt` in the release.

- Windows (PowerShell): `Get-FileHash .\Naviro-Setup-1.0.0-x64.exe -Algorithm SHA256`
- macOS / Linux: `shasum -a 256 Naviro-1.0.0-mac-arm64.zip`

If the values don't match, don't open the file.

## Unsigned builds

Naviro is free and its builds aren't signed with a paid certificate, so your system will warn you the first time.

- **Windows SmartScreen:** "Windows protected your PC". Click **More info**, then **Run anyway**.
- **macOS Gatekeeper:** unzip, move Naviro to Applications, then right-click (or Control-click) Naviro and choose **Open**, then **Open** again. On recent macOS: System Settings → Privacy & Security → **Open Anyway**.
- **Android:** allow "Install unknown apps" for your browser or file manager when asked.

Only download Naviro from this page or https://naviro.vedantnova.com.
