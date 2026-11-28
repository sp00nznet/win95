# Roadmap

Milestones 1 and 2 are done ([docs/survey.md](docs/survey.md), "Where milestone
2 stands").

- [x] Survey: Win95 against Win98 SE (kernel32, the boot, the VxD services)
- [x] Milestone 1: `xcopy32` on Win95's own kernel32 (`tools/check_m1.sh`)
- [x] Milestone 2: KRNL386/USER/GDI boot; Calculator, Notepad, Solitaire,
      Minesweeper; Explorer as the shell with Start, Run, Programs shortcuts and
      My Computer; windows move, minimize, restore and close (ten gates)
- [x] An installer (v0.1.0) and a setup that works from a clean clone

## Next
- **Explorer's rare far-call miss into USER 4:1AF1** (survey, step 19): seen
  once, not in the runs since.
- **Beyond milestone 2**: Control Panel, Find and Help, each a new DLL to
  lift.
- **check_w16 on Win95**: the Win98 chunk-1 test, ported to Win95's USER
  addresses, as an eleventh gate.

## Out of scope
- Sound, network, printing and real devices: the guest is muted and has no
  devices, by design.
- Shipping Windows 95's files, or anything generated from them (lifted C,
  disassembly, catalogs, symbol maps): you build from your own CD.
