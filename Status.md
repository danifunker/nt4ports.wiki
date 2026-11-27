# Status

Updated 2026-11-27. "Tested" means run on that machine, not just built.

| App | Alpha | MIPS | PowerPC | ARM (PINT) |
|---|---|---|---|---|
| 7-Zip 9.20 | Built and tested | Built | Built and tested | Built, tested in QEMU |
| Notepad++ 3.3 | Built and tested | Built | Built and tested | Built, tested in QEMU |
| UnixBench (CPU tests) | Built | Built | Built | Built, tested in QEMU |
| FileZilla 2.2.32 | Built | Built | Built, tested in QEMU | Built, tested in QEMU |
| Neko Project II (np2_gdi) | Built | Built | Built, tested in QEMU | Built, tested in QEMU |
| ScummVM 0.6.1 | Built | Built | Built, tested in QEMU | Built, tested in QEMU |
| ScummVM 1.2.1 | Built, tested on the MiSTer core | — | — | — |
| ScummVM 2.9.1 | — | — | — | Built, tested in QEMU |

Alpha, MIPS and PowerPC all build on Linux with [tenox7/ntsdk](https://github.com/tenox7/ntsdk) (see [[Build Machines]]). The MIPS builds have no machine to run on; ntsdk's `ntrun` can't stand in: 7-Zip needs `OLEAUT32.DLL`, which it lacks, and UnixBench's timed tests never end there. The ntsdk PowerPC builds of 7za and Notepad++ were also run on the QEMU 40P: 7z and zip archives made, tested and extracted byte for byte; a file opened, edited and saved.

## 7-Zip 9.20

All components: `7zFM`, `7zG`, `7z`, `7z.dll`, `7za`, `7-zip.dll`, `7z.sfx`, `7zCon.sfx`, and `Formats\Rar5.dll` for RAR5.

| | Alpha | PowerPC | ARM |
|---|---|---|---|
| Compiler | Visual C++ 6.0 | Visual C++ 4.x | PINT SDK (MSVC 14) |
| 7za create, test, extract | Yes | Yes | Yes |
| 7z.dll formats (tar, gz, bz2, xz, 7z AES) | Yes | Yes | Yes |
| RAR5 through Rar5.dll | Yes | Yes | Yes |
| RAR4 | | Not tested | |
| File manager | Yes | Yes | Yes |
| 7zG dialogs and benchmark | | Yes | |
| 7zCon.sfx | | Yes | |
| 7z.sfx | Not tested | Yes | Not tested |
| 7-zip.dll (Explorer menu) | Not tested | Loads, not registered | Not tested |

## Notepad++ 3.3

| | Alpha | PowerPC | ARM |
|---|---|---|---|
| Compiler | Visual C++ 6.0 | Visual C++ 4.x | PINT SDK |
| Open, edit, save | Yes | Yes | Yes |
| Find, Style Configurator | | Yes | |
| Printing, plugins, other dialogs | Not tested | Not tested | Not tested |

## UnixBench

The portable CPU tests (Dhrystone, Whetstone, arith, hanoi) in one executable. Alpha also has per-CPU builds (EV4, EV5, EV56, EV6).

## FileZilla 2.2.32

FileZilla.exe and its SFTP helper FzSFtp.exe, built on Linux with [tenox7/ntsdk](https://github.com/tenox7/ntsdk) and the PINT SDK. MFC 6.0 everywhere: VC6's own on Alpha, built from its source for the others.

| | Alpha | MIPS | PowerPC | ARM |
|---|---|---|---|---|
| Compiler | Visual C++ 6.0 | Visual C++ 4.1 | Visual C++ 4.1 | PINT SDK (MSVC 19) |
| Tested on | | | NT 4.0 SP2, QEMU 40P | PINT 4.0, QEMU raspi2b |
| Connect and list | Not run | Not run | Yes | Yes |
| Download, upload (checked byte for byte) | Not run | Not run | Yes | Yes |
| "File already exists" box | | | | Yes |
| SFTP, Site Manager, settings dialogs | Not tested | Not tested | Not tested | Not tested |

## Neko Project II (np2_gdi)

spaztron64's [np2_gdi](https://github.com/spaztron64/np2_gdi) (Neko Project II 0.81a, C version, GDI and `waveOut`), commit `ac36bf2`, built unchanged on Linux by `np2_gdi/` in the repository.

| | Alpha | MIPS | PowerPC | ARM |
|---|---|---|---|---|
| Compiler | Visual C++ 4.1 | Visual C++ 4.1 | Visual C++ 4.1 | PINT SDK |
| Tested on | | | NT 4.0 SP2, QEMU 40P | PINT 4.0, QEMU raspi2b |
| Boots a floppy image and runs | Not run | Not run | Yes, 36 FPS | Yes, 11 FPS |
| Sound, settings dialogs, hard disk images | Not tested | Not tested | Not tested | Not tested |

## ScummVM 0.6.1

ScummVM 0.6.1 with SDL 1.2.15 (GDI and `waveOut`), patched for Visual C++ 4.1 by `scummvm/` in the repository. No MP3, Ogg Vorbis, zlib or mpeg2.

| | Alpha | MIPS | PowerPC | ARM |
|---|---|---|---|---|
| Compiler | Visual C++ 4.1 | Visual C++ 4.1 | Visual C++ 4.1 | PINT SDK |
| Tested on | | | NT 4.0 SP2, QEMU 40P | PINT 4.0, QEMU raspi2b |
| Launcher | Not run | Not run | Yes, and the add-game browser | Yes |
| Day of the Tentacle (SCUMM v6) | Not run | Not run | Plays, saves and loads | Plays |
| Flight of the Amazon Queen | Not run | Not run | Intro and game | Intro and game |
| Sound | Not run | Not run | No sound card in the VM | Mixer starts; not listened to |
| Simon the Sorcerer, Beneath a Steel Sky, Broken Sword | Not tested | Not tested | Not tested | Not tested |

With no sound device, Flight of the Amazon Queen's intro used to wait for ever on its first sound effect (upstream's bug too); the patch makes the mixer drop sounds when it has no device. On the PowerPC VM's 16-colour desktop the colours band; use 65536 colours or more.

## ScummVM 1.2.1 (Alpha)

ScummVM 1.2.1 (2010, the first with SCI) with SDL 1.2.15 and zlib, patched for Visual C++ 6.0 for Alpha by `scummvm-1.2/` in the repository: the engines of its own Visual Studio projects, SCI and AGI among them. No MP3, Ogg Vorbis, FLAC, MT-32 emulator or DOSBox OPL (AdLib plays through MAME's). Visual C++ 4.1 can't build it, so there's no MIPS or PowerPC build.

| | AlphaStation 200 core, MiSTer (NT 4.0 TSE, 256 colours) | ntrun (no screen) |
|---|---|---|
| Launcher, modern theme, game list | Yes | — |
| Detector: Gold Rush!, Longbow, Gobliiins, Flight of the Amazon Queen, Simon the Sorcerer, Day of the Tentacle | — | All detected |
| Day of the Tentacle (SCUMM) | Intro plays through; autosave works | — |
| Conquests of the Longbow (SCI) | Logo to title screen in about 30 s, main menu within 45 s, at 11 kHz | Logo into the intro |
| Gold Rush! (AGI) | Not started | Runs its logic scripts |
| Sound | `waveOut` plays in real time; not listened to | — |

At 22 kHz the core can't emulate AdLib music in real time, and SCI games, timed by their music, crawl (Longbow sat on its logo for minutes at 100% CPU), so the build defaults to 11 kHz. The core's TGA card has only 256 colours. ScummVM 1.2.1 draws in 16-bit, so the patch adds a palettized mode for 8-bit desktops: 8-bit games go straight to an 8-bit window with their own palette (Day of the Tentacle, Longbow and Gold Rush! in their real colours; Gold Rush! at 12% CPU), the launcher and menus through a colour cube. Alt+F4 doesn't close ScummVM; its close button does.

## ScummVM 2.9.1 (ARM)

ScummVM 2.9.1 with SDL 1.2.15 and zlib, built with the PINT SDK by `scummvm-2.9/` in the repository: about 75 engines, every one that needs no library but zlib except Blade Runner, Ultima, mTropolis and Director. Visual C++ 4.1 can't build it, so there's no Alpha, MIPS or PowerPC build.

| | PINT 4.0, QEMU raspi2b |
|---|---|
| Launcher, current theme | Yes |
| Day of the Tentacle (SCUMM), Flight of the Amazon Queen, Simon the Sorcerer (AGOS), Gobliiins (Gob), Gold Rush! (AGI) | Start and play |
| Conquests of the Longbow (SCI) | Reaches its menu with no sound (`scummvm-nosound.bat`); with sound it waits on the Sierra logo |
| Saving and loading | Not tried |
| Sound | Mixer starts; not listened to |
| Real Raspberry Pi | Not tried |

QEMU's Pi has no sound device: `waveOut` takes the sound and never plays it, and SCI games time their scenes by their music. Ctrl+Q doesn't quit; Alt+F4 does.
