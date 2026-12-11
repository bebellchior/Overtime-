# Overtime — Changelog

## [0.9.10 — Engine Refinement](https://github.com/bebellchior/Overtime-/releases/tag/v0.9.10)

Public beta.

- Input hooks and scheduling run on a dedicated thread, independent of the WPF interface.
- Revised interruption handling, output ownership and engine shutdown.
- F6, OFF and focus-loss cancellation preserved.
- Nominal 15 ms timer, action intervals and profiles retained.
- Packages include CSInputs, .NET and Inno Setup license notices.
- Same RC1 executable approved in practical desktop validation; the RC1 label remains.

Known limitations: unsigned packages; timing depends on Windows; compatibility varies by application; upgrades and uninstallation are still being validated. The CSInputs dependency uses an API without output delivery acknowledgment. The high-resolution timer is experimental and not included in this release.

## [0.9.9 — Update Center](https://github.com/bebellchior/Overtime-/releases/tag/v0.9.9)

- New version discovery and official release page navigation after confirmation.
- Manual download and installation.

## 0.9.8 — Closed beta distribution

- Windows installer and portable package.

## 0.9.7.4 — Editor Polish

- Direct bind capture and drag-and-drop action reordering.
- Custom title bar, editing existing profiles and credits.
