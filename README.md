# Hard Hitter 2 (Europe) decompilation

A byte-matching decompilation of **Hard Hitter 2 (Europe)**, PlayStation 2, SLES-51057.
The European version of Hard Hitter Tennis (USA), at 50 frames a second. Both have the same 1,897 functions, 1,823 of them at the same size.

**Progress:** all 1,897 functions of the game's own code compile to the original's bytes (1,231,324 bytes).
The disc shipped unoptimised and with its debug info, so types, names and source files are the originals.

No executable, picture, sound or other file from a disc is in this repository, and neither is a compiler. You need your own copy of the
game. This is an unofficial project, not connected with the game's developer or publishers.

## Setup

1. Put your disc's `SLES_510.57` in `orig/`. SHA-1: `c66060cab507e3a383b902698323b6a651361e2c`
2. Get `ee-gcc2.9-991111` and `ee-gcc2.96` from [decompme/compilers](https://github.com/decompme/compilers), each in a folder of its name
   under `~/ps2-compilers`. For another place, change `config/toolchain.json` or set `HH_COMPILERS`.
   They are Linux programs. On Windows the scripts run them through WSL, so the folder is in WSL, too.
3. Run `python tools/extract.py`, then `python tools/compare.py`.
4. Build the C tools with the host `gcc`: `make -C tools`, on Windows `wsl.exe -e make -C tools`. They go to `build/bin/`.

You need Python 3.9 or later. `pip install capstone` adds instruction text to the listings.

## Commands

Run them from the top of the repository. On Windows, put `wsl.exe -e` in front of the C tools (those in `build/bin/`).

```
python tools/compare.py              the check: build what changed and compare every function; exit code 0 if all are the same
python tools/build.py --types        the size and layout of every type
python tools/show.py NAME            the original's lines, locals and instructions
build/bin/match NAME                 what differs, by statement. FILE.c gives one line for each function
build/bin/draft NAME                 a machine-made draft from the executable's code and debug info
build/bin/near NAME                  similar functions
build/bin/older NAME                 what Hard Hitter 2 (Japan) has on lines that left no code here; needs its SLPS_201.73 in orig/
build/bin/older check                does that game have the tests that config/older-tests.csv lists?
build/bin/rules                      check src/ against the source rules
```

## Compiler

| | |
|---|---|
| Compiler | Sony EE GCC 2.96 (`2.96-ee-001003-1`), C |
| Assembler | the one from `2.9-ee-991111` |
| Compiler flags | `-O0 -g -G8 -fno-common` |
| Assembler flags | `-g -G8` |
| Source encoding | UTF-8 here, converted to Shift-JIS for the compiler |

Two workarounds in `config/toolchain.json` stand in for a 2.96 release that isn't available: `"floats": "nearest"` (the original rounds float
constants, this compiler cuts them off) and `"loops": "9"` (the original pads very short loops to 9 instructions, this one to 7). Each build
changes a temporary copy of the compiler. The [American project](https://github.com/lemiur/hard-hitter-tennis-decomp#compiler) has the evidence.

## Layout

| Path | |
|---|---|
| `src/` | the decompiled C, in the original's folders |
| `include/types.h`, `functions.h`, `globals.h` | generated from the debug info; don't edit |
| `include/library.h` | the library functions the game calls, written by hand from their public interfaces, and the macros |
| `config/` | the compiler settings, and generated lists of every function, variable and symbol |
| `tools/` | the build, the comparison and the drafting tools. The American project has the same ones, with their self-tests |
| `docs/idioms.md` | which C gives which instructions with these compilers |
| `AGENTS.md` | the source rules |

## Open

- 40 functions contain an empty test, or code that can't be reached, that this release's own instructions don't prove. An older release shows that they were there, and `config/older-tests.csv` lists them: see AGENTS.md, R17.
- The game was never run for this project. What the comments say about screens and rules comes from reading the code.
- There is no link step: functions are compared one by one, and no complete executable is built.
- RenderWare, Sony's libraries and the C library are not part of the functions counted here.

## Related releases

| Release | Repository |
|---|---|
| Hard Hitter Tennis, USA (SLUS-20568) | [hard-hitter-tennis-decomp](https://github.com/lemiur/hard-hitter-tennis-decomp) |
| Hard Hitter, Japan (SLPS-20098) | [hard-hitter-japan-decomp](https://github.com/lemiur/hard-hitter-japan-decomp) |
| Hard Hitter 2, Japan (SLPS-20173) | [hard-hitter-2-japan-decomp](https://github.com/lemiur/hard-hitter-2-japan-decomp) |
| Centre Court - Hard Hitter, Europe (SLES-50636) | [centre-court-hard-hitter-decomp](https://github.com/lemiur/centre-court-hard-hitter-decomp) |
| Hard Hitter 2, Europe (SLES-51057) | this one |
| European Tennis Pro, Europe (SLES-51813) | [european-tennis-pro-decomp](https://github.com/lemiur/european-tennis-pro-decomp) |
