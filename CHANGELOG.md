# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[SemVer](https://semver.org/).

## Unreleased

### Changed
- README in the house order (Getting Started with the installer, Status,
  Screenshots, Documentation, License); CHANGELOG.md, ROADMAP.md,
  CONTRIBUTING.md and NOTICE added.

### Fixed
- The installer workflow builds on pushes to master, the default branch; it
  listened for pushes to main, so only tags and manual runs built one.

## [0.1.0] - 2026-11-20

### Added
- An installer for recomp-launcher (`launcher/launcher.json`, the installer
  workflow), on the release.
- Milestone 2: Windows 95 OSR2's own KRNL386/USER/GDI (16-bit) and
  kernel32/user32/gdi32/shell32/Explorer (32-bit), all lifted, run Explorer as
  the shell: the Start menu and its shortcuts (linkinfo.dll lifted, so a .lnk
  is read), Run, Notepad, Calculator, Solitaire and Minesweeper, My Computer
  opening C: (`work/root`), and windows that move, minimize, restore and
  close. Ten gates (`tools/check_*.sh`) pass.
- Milestone 1: a console program on Windows 95's own kernel32, booted the way
  VWIN32 boots it, with every VxD service answered by pcrecomp: `xcopy32 /?`
  prints exactly its string resources and `/S /I` copies a tree
  byte-identically (`tools/check_m1.sh`).
- `Setup.cmd` and `setup.sh`: from a clean clone to the desktop, extracting the
  main CABs first and PRECOPY and MINI without overwriting.
- `docs/survey.md`: Windows 95 against Windows 98 SE (kernel32, the boot, the
  VxD services), and the log of every milestone's walls and fixes.
