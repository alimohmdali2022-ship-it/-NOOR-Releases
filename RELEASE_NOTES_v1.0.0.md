# NOOR v1.0.0 — Windows release

## Compatibility

- Windows 10 x64.
- Windows 11 x64.
- **No 32-bit Windows build is available.** The Qt for Python/PySide6 desktop stack provides Windows x86-64 and ARM64 configurations, not 32-bit x86 Windows packages. Windows 11 itself is 64-bit only.

## Included

- Windows x64 desktop application with Arabic-first interface and six maintained interface languages.
- Dark and light themes, fullscreen controls, global search, and responsive navigation.
- Quran reader with Uthmani text, search, bookmarks, available reciters, audio playback, and optional colour-coded Tajweed presentation.
- Daily adhkar and locally saved tasbeeh counters.
- Hadith search with source and grade metadata where provided by the API.
- Prayer times, next-prayer countdown, attributed adhan recordings, and playback controls.
- Optional timed hadith notifications and system-tray background mode.
- NOOR AI informational assistant using the protected hosted API.

## Release files

- `NOOR-Setup-x64.exe`
- `NOOR-Windows-x64-portable.zip`
- `SHA256SUMS.txt`

## Verification

The Windows GitHub Actions build completed successfully for the release commit. Python syntax and imports, the desktop smoke test, light/dark theme regression checks, PyInstaller packaging, portable ZIP creation, and Inno Setup compilation all passed. The portable ZIP passed archive integrity validation and contains an x86-64 `NOOR.exe`.

Release commit: `bc89806c752d66c38b678d2f4f0f33ec713b10a3`.

## Notes

- Online sections require internet access.
- AI responses are informational and are not religious rulings or fatwas.
- Test the application on the target Windows PC after installation.
