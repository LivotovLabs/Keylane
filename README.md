# Keylane downloads

Release files for [Keylane](https://keylane.app), the private messenger, and its tools. This
repository holds downloads only, no source code. The download page is
[keylane.app/download](https://keylane.app/download).

## Keylane Console

The admin console for Keylane servers. Its releases are tagged `console-v<version>`; the
[latest one](https://github.com/LivotovLabs/Keylane/releases/latest) has:

| File | For |
|---|---|
| `KeylaneConsole-<version>-macos-arm64.dmg` | Macs with Apple silicon (M1 or later), macOS 12 or later. Signed and notarized. |
| `KeylaneConsole-<version>-windows-x64.msi` | 64-bit Windows. Not signed yet, so Windows SmartScreen warns before installing. |
| `keylane-console_<version>_amd64.deb` | 64-bit Ubuntu 24.04 or later, Debian 13 or later, and their derivatives. |
| `KeylaneConsole-<version>-web.zip` | The web console, to serve from your own web server. `README.txt` inside says what the server needs. |
| `SHA256SUMS.txt` | SHA-256 checksums of the files above. |

The console is also on the web at [console.keylane.app](https://console.keylane.app), on the
[App Store](https://apps.apple.com/app/keylane-console/id6843663043) for iPhone and iPad, and on
[Google Play](https://play.google.com/store/apps/details?id=app.keylane.console) for Android.
How to set it up: [keylane.app/docs/web-console](https://keylane.app/docs/web-console).
