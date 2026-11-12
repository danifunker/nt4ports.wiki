# Releases

Every build goes into the [v1.0 release](https://github.com/danifunker/nt4ports/releases/tag/v1.0), with `SHA256SUMS.txt` covering all of it.

## Naming

`<app>-<version>-nt4-<cpu>.zip`, where `<cpu>` is `alpha`, `ppc` or `arm`. Each zip has one top folder of the same name, the program's licence files, and `README-PORT.TXT` with what was tested and what wasn't.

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

`nt4-port-sources.zip` holds the patches, build scripts and the original source packages, so each binary can be rebuilt. The same patches are in the repository.
