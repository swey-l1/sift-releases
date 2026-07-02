# Sift — releases

**Instant file search for Windows.** Type a name, see every match on your drives
before you finish typing — powered by a live NTFS master-file-table index.

⬇ **[Download the latest sift.exe](https://github.com/swey-l1/sift-releases/releases/latest/download/sift.exe)**

- Part of a suite of lightweight, native Rust tools: [Marshal](https://marshal.aimbetween.games) · [Quarry](https://quarry.aimbetween.games)
- One ~11 MB binary. No installer, no service, no telemetry.
- Needs administrator rights (it reads the NTFS MFT directly — that's what makes it instant).
- Unsigned: SmartScreen may warn on first run — **More info → Run anyway**. Verify the
  download against the `.sha256` file: `Get-FileHash sift.exe -Algorithm SHA256`.

This repository hosts binaries only; the source is developed privately.
