# Privacy & Security

Rift is built to move files directly between your own devices over a **private, trusted local Wi-Fi network**.

## What Rift Does NOT Do
- No cloud uploads or relay servers
- No user accounts or sign-ins
- No analytics, ads, or telemetry

## How Transfers Are Protected
- **One-time QR pairing:** Pairing establishes a permanent 256-bit shared key stored locally (protected by Windows DPAPI via Electron `safeStorage` on PC, and private app preferences with backup disabled on Android). Anyone who scans your QR code can transfer files until you revoke it with **Forget phone** or **New code** on Windows.
- **Encrypted transport:** All transfer frames are encrypted with **AES-256-GCM** over local IPv4. Automatic reconnection uses HMAC-authenticated UDP broadcasts on port `41387`.
- **Safe filenames:** Potentially executable incoming filenames may receive a `.download` suffix.
- **Unsigned development builds:** These releases do not yet carry paid code-signing certificates. Always compare downloads against `SHA256SUMS.txt` on the GitHub Release page.
- **No independent audit:** Pair only on trusted networks you control.

## Verifying Downloads (PowerShell)
```powershell
Get-FileHash .\Rift-Setup-0.6.1-x64.exe -Algorithm SHA256
Get-FileHash .\Rift-Android-0.6.0.apk -Algorithm SHA256
```
Match the output against `SHA256SUMS.txt` attached to the release.
