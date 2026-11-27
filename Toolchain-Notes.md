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
- `friend class X;` before `X` is declared makes `X` a global class, but only in files that haven't seen the real one: callers and definitions then mangle the type differently, and the link fails with unresolved externals naming `class X` for `class NS::X`. Declare the class first. An elaborated `struct X` return type does the same.
- Function template parameters must be deducible from the arguments (`f<565>(a)` doesn't compile). ScummVM's scalers take the pixel format as a function parameter instead.
- No declarations in `if` or `while` conditions, no `__forceinline` and no `__declspec(noreturn)`; `typename` can be `#define`d to `class`.
- `-vmg` is needed to take pointers to members of a class that isn't complete yet (`Debugger<T>` in ScummVM). Use it for every file of a program.
- Without `-GX`, it won't make a temporary class object from a string literal for a `const String &` parameter; ScummVM also needed `-D_WINDOWS` for the same error in some files, cause unknown.
- A pointer to an `extern "C"` function is a different type from a C++ one with the same signature: cast it.

## Visual C++ 6.0 (Alpha)

From the Visual C++ 6.0 CD for Alpha, run by ntsdk. Much nearer the C++ standard than 4.1, but ScummVM 1.2.1 still needed `scummvm-1.2/compat/svm_vc6.h` and a 113-file patch.

- A function template whose template arguments aren't in its parameter types gets one name for every instantiation, and the linker keeps one: `f<1>()` and `f<2>()` both run `f<2>`, with no warning. Give it an unused, defaulted parameter that carries the argument (`const VC6Int<N> * = 0`); `dumpbin -symbols` then shows one name each. Taking the address of `f<1>` doesn't compile.
- No `return` of a void expression in a template, no in-class `static const` initialisers, no partial ordering of function templates, no argument-dependent lookup, no template friends, no covariant return types.
- Member templates defined outside their class fail or crash the compiler; define them in the class or make them free functions.
- No aggregate initialiser for a structure with a member of a class type (`Common::Rect`) or a reference, and no empty `{ }`.
- `delete` won't take a pointer to const.
- `NS::Base::f()` from a derived class in another namespace is taken for a static call (C2352): write `Base::f()`. A base class's own namespace isn't searched through the base.
- It crashes (C1001) on a class template with a non-type parameter after a global function declared with a namespace's type, even in a five-line file. A typedef for that type avoids it.
- `-Zm500` for big files; `-Zm1800` and more fail on others (C1063).
- No `INVALID_FILE_ATTRIBUTES` or `DWORD_PTR` in its headers, and SDL's `Uint8` (`unsigned __int8`) isn't `unsigned char` in function pointer types.

## tenox7/ntsdk

- `docker run --rm -v DIR:/src tenox7/ntsdk nt40 alpha|mips|ppc|x86 COMMAND`. Inside, `INCLUDE` is `C:\mstools\include;C:\msdev\include;C:\msdev\mfc\include` and `/src` is `Z:\src`.
- The Alpha, MIPS and PowerPC SDKs have no `rc`. Run `ntsdk nt40 x86 rc` from the shell: `nmake` can't start it, so compile the `.rc` files before calling `nmake`.
- Their `commctrl.h` and `prsht.h` predate Internet Explorer 3 (no `TCITEM`, `LVCOLUMN`, `COMBOBOXEXITEM`, `PBS_SMOOTH`). The x86 SDK's copies (`/opt/nt40/x86/msdev/include`) are CPU-neutral: put them first on the include path, and pass the folder to `rc` with `-i`.
- No `NTSecAPI.h`. The Windows 2000 SDK's (`/opt/nt50/axp64/mssdk/include`) compiles with Visual C++ 4.1 once `ULONG_PTR` is defined.
- `STRICT` isn't the default, as it is in later SDKs: `CallWindowProc` then takes a `FARPROC`. Define it.
- A precompiled header left from another CPU's build gives syntax errors in unrelated headers. Clear the object folder first.
- `ntrun` runs console programs of any CPU, slowly, so command-line tools can be tested without the machine. It has no `OLEAUT32.DLL`, so not 7-Zip, and a program timing itself with a second thread (UnixBench) never finishes. It can't start NT's own `winmm.dll`; `scummvm-1.2/test/winmm.c` stands in for it. It doesn't set `USERPROFILE`, which NT 4.0 always does.

## NT 4.0

- `comctl32` can't add icons to 32-bit image lists, and `InitCommonControlsEx` may be missing. Fall back to `InitCommonControls`.
- No `shlwapi.dll`.
- The original comctl32 has no rebar, and crashes painting a list that is both virtual (`LVS_OWNERDATA`) and owner-drawn.

## PINT SDK

- No STL. Notepad++ uses the small one in `notepad++/compat`, FileZilla the one in `filezilla/nt4/stl`.
- Its `cl`, `link` and `rc` set `INCLUDE` and `LIB` themselves: extra folders go in through `CL` and `LINK`.
- MSVC 14 needs `__std_terminate`, which the old runtime lacks.
- Its headers are NT 4.0's: no `stdint.h`, `inttypes.h`, `<new>`, `<limits>`, `<initializer_list>` or `<cxxx>` headers, no float math functions on ARM (only on MIPS), no C99 math, `snprintf` or `strtoll`, no `ULONG_PTR` or other Windows 2000 types. `scummvm-2.9/pint/include` has small versions of each.
- MSVC 14 knows the float math functions as intrinsics: they can be declared but not defined inline. Defined in a C++ file, optimised, `(float)tan((double)x)` compiles to `tanf(x)`, so a `tanf` written that way calls itself: build such wrappers with `-Od -Oi-`.
- The runtime has `_ftelli64` and `_fseeki64`, undeclared; its `fgetpos` calls them, so defining your own on top of `fgetpos` recurses.
- No exception support worth having: build with `-EHs-c-` where the code throws nothing (otherwise it wants `eh vector copy constructor iterator`). Also `-GS- -Zc:sizedDealloc- -Zc:threadSafeInit- -Zc:tlsGuards-`.
- A link of thousands of objects overflows the command line with no message: use a response file.
- Dr. Watson on PINT writes only its banner, no stack. A thread that suspends the main one, logs `GetThreadContext` and the stack's code addresses, plus the link map, finds a hang.
