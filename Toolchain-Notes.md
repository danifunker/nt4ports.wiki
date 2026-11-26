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

## NT 4.0

- `comctl32` can't add icons to 32-bit image lists, and `InitCommonControlsEx` may be missing. Fall back to `InitCommonControls`.
- No `shlwapi.dll`.
- The original comctl32 has no rebar, and crashes painting a list that is both virtual (`LVS_OWNERDATA`) and owner-drawn.

## PINT SDK

- No STL. Notepad++ uses the small one in `notepad++/compat`, FileZilla the one in `filezilla/nt4/stl`.
- Its `cl`, `link` and `rc` set `INCLUDE` and `LIB` themselves: extra folders go in through `CL` and `LINK`.
- MSVC 14 needs `__std_terminate`, which the old runtime lacks.
