# Open items

Check items off here as they are done, and add new ones at the bottom of their section.

## Problems

- [ ] Notepad++ on Alpha: menu text shows as `_` and redraws wrongly. Probably the FPGA core's graphics, not confirmed.
- [ ] Notepad++ on PowerPC: some toolbar buttons are blank.
- [ ] Notepad++ on ARM: the standard toolbar shows the wrong icons, so `pint/config.xml` sets the small one.
- [ ] 7-Zip file manager on ARM and PowerPC: toolbar has no text labels; Shift and Ctrl clicks in the file list aren't detected.
- [ ] Notepad++ 3.3 lists user-defined languages under Settings, not Language. This is in the original source.

## Not tested yet

- [ ] 7-Zip RAR4 archives on PowerPC (needs a RAR4 sample).
- [ ] 7-Zip Explorer menu (`7-zip.dll`) on all three; needs registering.
- [ ] 7-Zip `7z.sfx` on Alpha and ARM.
- [ ] Notepad++ printing, plugins and most dialogs, everywhere.
- [ ] Any build on a real Raspberry Pi; ARM has only run in QEMU.

## Releases

- [ ] Alpha and ARM 7-Zip zips predate the PowerPC changes to shared code. ARM rebuilds cleanly with the new patch but the new binaries haven't been run; Alpha hasn't been rebuilt.
- [ ] The ARM Notepad++ zip predates the latest patch. The patch builds for ARM, but that binary hasn't been run.
- [ ] Add the Alpha UnixBench builds to the release.
- [ ] `ubench-ppc-winnt4.exe` is the early test build; rebuild from the current source.

## Decisions waiting

- [ ] PINT build pipeline: a GitHub Actions workflow with the PINT SDK image, artifacts only, releases by hand? See [[Releases]].
- [ ] Filemon and Regmon: licence unknown, so they stay out of the repository and public zips.
- [ ] Commit `UnixBench/portable` to byte-unixbench.

## Considered and dropped

- 7-Zip 26.05 ([7zip2605](https://github.com/ages2001/7zip2605)): ARM looked feasible, but Visual C++ 4 failed on 11 of 12 sample files. Staying on 9.20.
