# Open items

Check items off here as they are done, and add new ones at the bottom of their section.

## Problems

- [ ] Notepad++ on Alpha: menu text shows as `_` and redraws wrongly. Probably the FPGA core's graphics, not confirmed.
- [ ] Notepad++ on PowerPC: some toolbar buttons are blank.
- [ ] Notepad++ on ARM: the standard toolbar shows the wrong icons, so `pint/config.xml` sets the small one.
- [ ] 7-Zip file manager on ARM and PowerPC: toolbar has no text labels; Shift and Ctrl clicks in the file list aren't detected.
- [ ] Notepad++ 3.3 lists user-defined languages under Settings, not Language. This is in the original source.
- [ ] FileZilla with NT 4.0's own comctl32: no rebar (Quickconnect bar under the toolbar), no progress bars in the queue, and the speed limit rules dialog needs comctl32 4.70 for its date picker.
- [ ] FileZilla has no FTP over SSL/TLS (no OpenSSL DLLs for these CPUs), no language DLLs and no help file.

## Not tested yet

- [ ] 7-Zip RAR4 archives on PowerPC (needs a RAR4 sample).
- [ ] 7-Zip Explorer menu (`7-zip.dll`) on all three; needs registering.
- [ ] 7-Zip `7z.sfx` on Alpha and ARM.
- [ ] Notepad++ printing, plugins and most dialogs, everywhere.
- [ ] Any build on a real Raspberry Pi; ARM has only run in QEMU.
- [ ] FileZilla on Alpha and MIPS: built, never run. MIPS needs a machine (MAME's Magnum, or tenox's NT 4.0 MIPS QEMU image).
- [ ] 7-Zip, Notepad++ and UnixBench on MIPS: built with ntsdk, in v1.0, never run. Same machine needed.
- [ ] Neko Project II on Alpha and MIPS: built, never run. Its sound, settings dialogs and hard disk images, everywhere.
- [ ] ScummVM on Alpha and MIPS: built, never run. Its sound, listened to, everywhere (the PowerPC VM has no sound card). Simon the Sorcerer, Beneath a Steel Sky and Broken Sword, everywhere.
- [ ] ScummVM 2.9.1 on a real Raspberry Pi; its sound, saving and loading, and most of its engines. Ctrl+Q doesn't quit a game.
- [ ] ScummVM 1.2.1 on the MiSTer Alpha: listen to its sound; play the games through, not just their intros.
- [ ] ScummVM 1.2.1 on the MiSTer Alpha, started with a game on the command line, sometimes ends at once with no message (not a crash); started again it runs.
- [ ] ScummVM with Sierra's games for MIPS and PowerPC: Visual C++ 4.1 can't build 1.2.1. A late 0.x (0.10 to 0.13) would bring AGI but not SCI; SCI needs 1.2's code rewritten for 4.1, or C through an LLVM C backend.
- [ ] ScummVM 2.9 for Alpha, MIPS and PowerPC: needs another route than Visual C++ 4.1 or 6.0 (C through an LLVM C backend).
- [ ] FileZilla's SFTP (FzSFtp.exe), Site Manager and settings dialogs, everywhere.
- [ ] FileZilla on the real FPGA cores (AlphaStation 200, RS/6000 7248).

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
