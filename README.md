# DavkaWriter to Word Converter — Official Windows Releases

Public distribution repository for compiled Windows releases of **DavkaWriter to Word Converter** (`.dwd` / `.dbk` to Microsoft Word `.docx`).

## Download Latest Version
Go to the **[Latest Release](https://github.com/aharonhakohen/davka-converter-releases/releases/latest)** page to download:
- **`DavkaConverterSetup.exe`** — Recommended Windows installer (per-user install, no admin rights required, optional Explorer right-click *"Convert to Word (.docx)"* menu).
- **`DavkaConverter.exe`** — Standalone portable app (no installation required).

## Embedded Legacy `.CMP` Clipart Support
When running the Windows Desktop App on a PC that has **DavkaWriter** installed, legacy LEADTOOLS `.CMP` illustrations embedded in `.dwd` files are decoded automatically at full fidelity.

## Online Converter
For `.dwd` files without legacy `.CMP` graphics, you can also convert directly in your browser at:
https://davka-converter-dp5en5zirq-ue.a.run.app/

## Windows SmartScreen Notice
Because the installer is independently published without a paid code-signing certificate, Windows SmartScreen may display *"Windows protected your PC"* on first run. Click **More info → Run anyway**, and feel free to verify the file's `SHA-256` checksum against the digest published on each release page and in [`public/version.json`](public/version.json).
