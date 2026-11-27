# Build machines

## Alpha

AlphaStation 200 FPGA core on a MiSTer, NT 4.0 build 1381. Visual C++ 6.0 for Alpha and the NT 4.0 DDK. No Win32 SDK. Files go in over FTP, one folder per project.

## PowerPC

IBM RS/6000 7248 FPGA core on a MiSTer: PowerPC 604, NT 4.0 SP2. Visual C++ 4.x (C/C++ 10.10) for PowerPC. Builds use NT 4.0 headers from the PINT SDK image, placed last on the include path. Files go in over FTP, one folder per project, and a batch job runner shows build output on screen.

## ARM (PINT)

No NT machine builds ARM. The `tenox7/pint40sdk` Docker image (`--platform linux/amd64`) holds the SDK and Microsoft C for ARM, which needs a one-time install that accepts the Visual Studio Build Tools licence. Testing is in QEMU `raspi2b`. Copy files onto the disk only after a proper NT shutdown.

## Linux (every app, Alpha, MIPS and PowerPC)

[tenox7/ntsdk](https://github.com/tenox7/ntsdk) runs Microsoft's own compilers with `ntrun`, no VM, so no NT machine is needed to build: Visual C++ 4.1 for Alpha, MIPS and PowerPC. FileZilla's Alpha build and ScummVM 1.2.1 use Visual C++ 6.0 for Alpha from the CD (`msvc60pro_en-us_alpha.iso`) instead. ARM uses the PINT SDK: ntsdk has no ARM target.

| App | Script in the repository |
|---|---|
| 7-Zip | `7zip/ntsdk/build.sh alpha\|mips\|ppc 7z920` |
| Notepad++ | `notepad++/ntsdk/build.sh alpha\|mips\|ppc npp.3.3.src` |
| UnixBench | `unixbench/portable/build-ntsdk.sh [alpha] [mips] [ppc]` |
| FileZilla | `filezilla/nt4/build.sh` (all four CPUs) |
| Neko Project II | `np2_gdi/ntsdk/build.sh alpha\|mips\|ppc np2_gdi`, ARM: `np2_gdi/pint/build.sh` |
| ScummVM | `scummvm/ntsdk/build.sh alpha\|mips\|ppc scummvm-0.6.1 SDL-1.2.15`, ARM: `scummvm/pint/build.sh` |
| ScummVM 1.2.1 | Alpha only: `VC6=... scummvm-1.2/ntsdk/build.sh scummvm-1.2.1 SDL-1.2.15` |
| ScummVM 2.9.1 | ARM only: `scummvm-2.9/pint/build.sh scummvm-2.9.1 SDL-1.2.15` (needs g++ for ScummVM's create_project) |

The v1.0 Alpha and PowerPC builds of 7-Zip, Notepad++ and UnixBench were made on the MiSTer machines above; the ntsdk scripts make the same programs. No machine runs the MIPS builds yet.

Test machines: NT 4.0 SP2 for PowerPC on QEMU's IBM 40P (tenox's image, with the `ntexec` agent for sending files and running programs), and PINT 4.0 on QEMU `raspi2b` (the `pint40-qemu` bundle).

## Shared rules

- Each project keeps to its own folder on each machine.
- Build output stays visible on screen, and a build stops at the first failure.
- Build one component, test it, then start the next.
