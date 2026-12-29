# Changelog

## v0.6.1 (Windows) · v0.6.0 (Android)

### Windows Companion (`v0.6.1`)
- Added **native Windows 11 top-level right-click menu** (`Share to my phone`) — appears directly without clicking *Show more options*.
- Added **Windows 11 Share panel target** (`Share` / `Share with`).
- Added **Settings** panel inside the Windows app:
  - *Start with Windows*
  - *Send from portal edge*
  - *Portal position* (**Right edge** or **Top edge**)
  - *Windows 11 menu & Share* status + refresh
- Fixed right-click menu launch to reliably trigger the **flying-card portal animation** across the screen toward your chosen edge.
- Rebuilt the custom sharp-box glowing WPF installer (`Rift-Setup-0.6.1-x64.exe`):
  - Fixed Close, Install/Update, and action buttons
  - Sharp rectangular box layout with border-aligned left & right optical glow
  - Added custom **install location picker** (`Browse…` + editable path)
  - Added **Cancel setup** before and during installation

### Android App (`v0.6.0`)
- Added **Android Share Sheet** integration (*Share to my PC*) with a translucent **notch / punch-hole flying animation** — send files from any app without opening Rift.
- 4-stream parallel zero-copy **AES-256-GCM** transfers (`8 MiB` blocks, `4 × 4 MiB` stripes, `71.4 MB/s` loopback benchmark).
- Background foreground service with live MB/s progress notifications.
- Direct **auto-save** to `Downloads/Rift` (no manual Save tap needed).

---

## Earlier Milestones
- **v0.5.2:** 4 MiB chunks with HTTP Keep-Alive, compact bottom-right Windows progress pill for large files, direct auto-save on Android.
- **v0.5.1:** Background Android sync service, notification progress, PC edge drag available even when Android app is not foregrounded, continuous glow suppressed on large files.
- **v0.5.0:** Initial cross-device pairing via QR code, edge drag-and-drop transfer, local UDP discovery, and private encrypted transport.
