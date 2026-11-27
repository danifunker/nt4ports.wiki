# Releases

Every build goes into the [v1.0 release](https://github.com/danifunker/nt4ports/releases/tag/v1.0), with `SHA256SUMS.txt` covering all of it.

## Naming

`<app>-<version>-nt4-<cpu>.zip`, where `<cpu>` is `alpha`, `mips`, `ppc` or `arm`. Each zip has one top folder of the same name, the program's licence files, and `README-PORT.TXT` with what was tested and what wasn't.

## Adding or replacing a build

```sh
gh release upload v1.0 -R danifunker/nt4ports 7zip-9.20-nt4-ppc.zip --clobber
shasum -a 256 *.zip *.exe > SHA256SUMS.txt
gh release upload v1.0 -R danifunker/nt4ports SHA256SUMS.txt --clobber
```

Make the checksum file from the full set of release assets, not just the new one. Then download the release and run `shasum -a 256 -c SHA256SUMS.txt`. Update the download table on [[Home]] (links and sizes), [[Status]] and [[Open Items]].

## What never goes in

- Filemon and Regmon, or anything about them, until their licence is known.
- NT 4.0 headers from the PINT SDK image. They're needed to build, not distributed.
- The full source zip in `~/Downloads/nt-builds/zips` still has Filemon/Regmon files. Upload a stripped copy of `nt4-port-sources.zip`.

## Source

FileZilla is the exception: its source is in the repository, and `filezilla/nt4/package.sh` makes its four zips and `filezilla-2.2.32-nt4-src.zip` from the builds of `filezilla/nt4/build.sh`.

Neko Project II: `np2_gdi/package.sh` makes its four zips and `np2_gdi-0.81a-nt4-src.zip`, upstream's source without its `bin/` (commercial disk images, a font ROM) and other build debris. Never ship upstream's disk images or ROMs.

ScummVM: `scummvm/package.sh` makes its four zips and `scummvm-0.6.1-nt4-src.zip`, ScummVM 0.6.1 and SDL 1.2.15 as released plus the `scummvm` folder. SDL is linked statically, so its source goes with every release. Never ship game data.

ScummVM 1.2.1: `scummvm-1.2/package.sh` makes `scummvm-1.2.1-nt4-alpha.zip` (with ScummVM's engine data files and its two GUI themes) and `scummvm-1.2.1-nt4-src.zip`, ScummVM 1.2.1 and SDL as released plus the port's folders.

ScummVM 2.9.1: `scummvm-2.9/package.sh` makes `scummvm-2.9.1-nt4-arm.zip` (with an empty `scummvm.ini` for portable mode, and `scummvm-nosound.bat`) and `scummvm-2.9.1-nt4-src.zip`, ScummVM 2.9.1, SDL and zlib as released plus the port's folders. ScummVM's source makes it big (265 MB).


`nt4-port-sources.zip` holds the patches, build scripts and the original source packages, so each binary can be rebuilt. The same patches are in the repository.
