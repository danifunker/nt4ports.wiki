# Build machines

## Alpha

AlphaStation 200 FPGA core on a MiSTer, NT 4.0 build 1381. Visual C++ 6.0 for Alpha and the NT 4.0 DDK. No Win32 SDK. Files go in over FTP, one folder per project.

## PowerPC

IBM RS/6000 7248 FPGA core on a MiSTer: PowerPC 604, NT 4.0 SP2. Visual C++ 4.x (C/C++ 10.10) for PowerPC. Builds use NT 4.0 headers from the PINT SDK image, placed last on the include path. Files go in over FTP, one folder per project, and a batch job runner shows build output on screen.

## ARM (PINT)

No NT machine builds ARM. The `tenox7/pint40sdk` Docker image (`--platform linux/amd64`) holds the SDK and Microsoft C for ARM, which needs a one-time install that accepts the Visual Studio Build Tools licence. Testing is in QEMU `raspi2b`. Copy files onto the disk only after a proper NT shutdown.

## Linux (FileZilla, all four CPUs)

[tenox7/ntsdk](https://github.com/tenox7/ntsdk) runs Microsoft's own compilers with `ntrun`, no VM: its Visual C++ 4.1 for MIPS and PowerPC, and Visual C++ 6.0 for Alpha from the CD (`msvc60pro_en-us_alpha.iso`). ARM uses the PINT SDK. See the repository's `filezilla/README.md`.

Test machines: NT 4.0 SP2 for PowerPC on QEMU's IBM 40P (tenox's image, with the `ntexec` agent for sending files and running programs), and PINT 4.0 on QEMU `raspi2b` (the `pint40-qemu` bundle).

## Shared rules

- Each project keeps to its own folder on each machine.
- Build output stays visible on screen, and a build stops at the first failure.
- Build one component, test it, then start the next.
