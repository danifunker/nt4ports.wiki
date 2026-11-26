# Toolchain notes

## Visual C++ 4 (PowerPC)

Forced headers (`notepad++/compat/npp_vc4.h`, `7zip/ppc/p7_vc4.h`) cover the missing language features.

- No `bool`, `explicit` or `mutable`. `bool` is an `int` for Notepad++ and a `long` for 7-Zip. Code that takes `sizeof` of a `bool` array overruns it.
- No member templates, and every member of a class template is compiled even when unused.
- `string + number` picks `operator+(string, char)`, not pointer arithmetic, with no warning.
- An aggregate entry using a named constant or a non-constant pointer can shift every later entry, with no warning.
- `throw` as the last statement doesn't count as returning a value.
- An implicit destructor of a class inside a nested namespace can fail to compile. Moving the type, or using its vector first at global scope, gets round it.
- `nmake` limits the command line, so links use a response file.
- A fault inside a window procedure ends the process with no message. Wrap the call in `__try`/`__except` and log the address to find it. FileZilla's `nt4/debughooks.c` traces every message and logs who ends the process.
- No `template<>`, `__declspec(selectany)` or `__declspec(nothrow)`, no local classes with member functions, no dependent default template arguments; it treats `pair<const K, V>` and `pair<K, V>` as one type, and hides a class's protected nested types from templates.
- Visual C++ 4.1 for PowerPC crashes in its code generator (`mdmisc.c`, line 654) on many files compiled with a precompiled header.
- It compiles VC6's MFC once those are rewritten (`filezilla/nt4/mfc/prepare.py`).

## tenox7/ntsdk

- `docker run --rm -v DIR:/src tenox7/ntsdk nt40 alpha|mips|ppc|x86 COMMAND`. Inside, `INCLUDE` is `C:\mstools\include;C:\msdev\include;C:\msdev\mfc\include` and `/src` is `Z:\src`.
- The Alpha, MIPS and PowerPC SDKs have no `rc`. Run `ntsdk nt40 x86 rc` from the shell: `nmake` can't start it, so compile the `.rc` files before calling `nmake`.
- Their `commctrl.h` and `prsht.h` predate Internet Explorer 3 (no `TCITEM`, `LVCOLUMN`, `COMBOBOXEXITEM`, `PBS_SMOOTH`). The x86 SDK's copies (`/opt/nt40/x86/msdev/include`) are CPU-neutral: put them first on the include path, and pass the folder to `rc` with `-i`.
- No `NTSecAPI.h`. The Windows 2000 SDK's (`/opt/nt50/axp64/mssdk/include`) compiles with Visual C++ 4.1 once `ULONG_PTR` is defined.
- `STRICT` isn't the default, as it is in later SDKs: `CallWindowProc` then takes a `FARPROC`. Define it.
- A precompiled header left from another CPU's build gives syntax errors in unrelated headers. Clear the object folder first.
- `ntrun` runs console programs of any CPU, slowly, so command-line tools can be tested without the machine. It has no `OLEAUT32.DLL`, so not 7-Zip, and a program timing itself with a second thread (UnixBench) never finishes.

## NT 4.0

- `comctl32` can't add icons to 32-bit image lists, and `InitCommonControlsEx` may be missing. Fall back to `InitCommonControls`.
- No `shlwapi.dll`.
- The original comctl32 has no rebar, and crashes painting a list that is both virtual (`LVS_OWNERDATA`) and owner-drawn.

## PINT SDK

- No STL. Notepad++ uses the small one in `notepad++/compat`, FileZilla the one in `filezilla/nt4/stl`.
- Its `cl`, `link` and `rc` set `INCLUDE` and `LIB` themselves: extra folders go in through `CL` and `LINK`.
- MSVC 14 needs `__std_terminate`, which the old runtime lacks.
