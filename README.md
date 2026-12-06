# NOOR — Windows Downloads

**NOOR | نور** is a Windows desktop companion for daily adhkar, Quran reading and recitation, hadith lookup, prayer times and adhan, reminders, and an informational AI assistant.

**Official website:** https://noor-official-seven.vercel.app/

This is the **public binary-distribution repository only**. The application source code and development history remain in the private `NOOR` repository. Do not add source files, `.env` files, API keys, deployment credentials, private screenshots, or development dumps here.

## Latest release

**NOOR v1.0.0 is published.** Download the Windows packages from the release page:

- **Windows 10 x64 and Windows 11 x64 installer:** [NOOR-Setup-x64.exe](https://github.com/alimohmdali2022-ship-it/-NOOR-Releases/releases/latest/download/NOOR-Setup-x64.exe)
- **Windows 10 x64 and Windows 11 x64 portable package:** [NOOR-Windows-x64-portable.zip](https://github.com/alimohmdali2022-ship-it/-NOOR-Releases/releases/latest/download/NOOR-Windows-x64-portable.zip)
- **Integrity file:** [SHA256SUMS.txt](https://github.com/alimohmdali2022-ship-it/-NOOR-Releases/releases/latest/download/SHA256SUMS.txt)
- **All releases:** https://github.com/alimohmdali2022-ship-it/-NOOR-Releases/releases

Windows 11 is 64-bit only. The current NOOR desktop stack uses PySide6/Qt for Windows x86-64; official Qt for Python does not provide a 32-bit x86 Windows build. Therefore, this release does **not** include a 32-bit Windows executable. Do not try to run the x64 package on 32-bit Windows.

## Requirements

- Windows 10 (64-bit) or Windows 11 (64-bit).
- Internet connection for Quran data, streamed recitation, hadith lookup, prayer data, and NOOR AI.
- Working audio output for recitation and adhan playback.

Daily adhkar, tasbeeh counters, clock, and saved settings are available locally. Hadith reminders require NOOR to remain running, including minimised to the Windows notification area; they do not run after a full exit or while Windows is asleep.

## Integrity verification

The release includes `SHA256SUMS.txt`. Compare the SHA-256 hash of each downloaded file with the corresponding entry before running it.

## Important notes

- NOOR AI is an informational aid, not a fatwa service or a replacement for qualified scholars.
- Religious text and API results should be checked against the cited original sources, particularly where accuracy is important.
- This repository distributes compiled Windows binaries; it does not publish the source code.
- No open-source license is granted by this download repository. Redistribution or modification permissions must be stated separately by the project owner.
- Windows 10 reached end of support on October 14, 2025. Using an unsupported Windows installation may expose the device to security risks; keep your system covered by an applicable security update program.

## Contact and issues

For release-specific issues, use the Issues tab in this repository. Include the NOOR version, Windows version, and a description of the problem. Never attach API keys, passwords, or personal data.
