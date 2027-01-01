<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg">
  <img src="docs/readme/banner-light.svg" alt="MTV Music Generator 2. Europe, 2001. Nine days before the other. With the share of its functions and code matched so far." width="100%">
</picture>

<div align="center">

*A byte-matching decompilation of MTV Music Generator 2 (Europe)*<br>
*(PlayStation 2): C that the original compiler turns back*<br>
*into the game's own instructions, function by function.*

</div>

<div align="center">

<sub>[status](docs/status.svg) &nbsp;·&nbsp; [what the code revealed](NOTES.md) &nbsp;·&nbsp; [which C gives which code](docs/idioms.md) &nbsp;·&nbsp; [the source rules](AGENTS.md)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-how-it-works-dark.svg">
  <img src="docs/readme/heading-how-it-works-light.svg" alt="How it works" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/how-it-works-dark.svg">
  <img src="docs/readme/how-it-works-light.svg" alt="The source in src/ is compiled again with the original compiler and options, and compared with the original, function by function." width="100%">
</picture>

A byte-matching decompilation of **MTV Music Generator 2 (Europe)**, PlayStation 2, SLES-50182, 1 May 2001. Its source started as that of the finished American release (https://github.com/Byrgenwerth-Labs/mtv-music-generator-2-decomp), which was built nine days later.
47 of its 50 source files were built unoptimised, and all with debug info, so types, names, source files and lines are the originals.

**Progress: done.** All 1,268 functions of the game's own code (882,524 bytes, 50 files) compile to the original's bytes. In file.c a macro of ours stands for 18 messages that the release doesn't have:
NOTES.md, "The trace of the removed messages", says what is known about them and what isn't.

NOTES.md says what differs from the American release, how the compiler settings were tested, and what isn't known.

<a id="setup"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-setup-dark.svg">
  <img src="docs/readme/heading-setup-light.svg" alt="Setup" width="100%">
</picture>

1. Put the disc's `SLES_501.82` in `orig/`. SHA-1: `108ce236432d7a5c9552f727686eb6280ad934f8`. With the American `SLUS_202.22` beside it (SHA-1 `ba317f690d3256c0988164c4493c0bf20cda26f8`), `near` can compare the two; nothing else needs it.
2. Get `ee-gcc2.9-991111` and `ee-gcc2.9-990721` from [decompme/compilers](https://github.com/decompme/compilers), each in a folder of its name under `~/ps2-compilers`. For another place, change
   `config/toolchain.json` or set `HH_COMPILERS`. They are Linux programs. The scripts are written for Windows and run them in WSL; plain Linux isn't tested.
3. `python tools/extract.py`, then `python tools/build.py --types`: all 2,279 layout checks must pass.
4. Build the C tools with the host `gcc` in WSL: `wsl.exe -e make -C tools`. They go to `build/bin/`.
5. `bash tools/draft_measure.sh` from Git Bash (about 10 seconds). It writes the drafts to `build/draft/src`, compares them and prints the score.

You need Python 3.9 or later. `pip install capstone` adds instruction text to the listings.

<a id="working-on-a-function"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-working-dark.svg">
  <img src="docs/readme/heading-working-light.svg" alt="Working on a function" width="100%">
</picture>

```
python tools/show.py dec_objects                        # prototype, locals, original source lines and instructions with names
python tools/show.py autogen.c                          # a file's variables and functions, in order
python tools/compare.py --todo 20                       # the smallest functions still to do
python tools/compare.py                                 # the gate: build what changed and compare everything
```

The C tools run in WSL. From PowerShell, put `wsl.exe -e` in front:

```
build/bin/draft dec_objects                             # a first draft in C; also FILE.c, or all -o DIR
build/bin/match dec_objects                             # compile, compare, and show what differs by statement (-a: every instruction)
build/bin/match autogen.c                               # one line for each function in the file
build/bin/near dec_objects                              # near-twins in this game, and in the releases of tools/near.conf
build/bin/rules                                         # check src/ against the source rules (exit code 1: a [match] rule is broken)
```

- Below a MATCH, `structure:` means that the bytes are right but the original was written in another form. Settle these before a function is finished.
- `CONSTANTS` lines, only from `compare.py`, are about the constants of a file as a whole.
- In a draft, `??` marks something it doesn't express.
- To use another source folder: `match -s DIR`; `HH_SRC` for `near` and `rules`; `HH_SRC` and `HH_BUILD` for `compare.py`. `HH_JOBS` is the number of files that are compiled at once.

A function counts as matched when its length and every instruction are identical, every address points at the same function, variable or constant as in the original, and it declares
the same static variables. It must also pass the [match] rules (`rules`); until then it is MATCH-PENDING.

<table>
<tr>
<td>
<details>
<summary><b>The progress map</b></summary>

<img src="docs/status.svg" alt="Progress map" width="780">

<sub>Left: every function in address order; green is matched, yellow-green is open. Right: every source file, sized by its functions, filled from the bottom with its matched share. `python tools/status_chart.py` redraws it from `config/functions.csv` and `notes/open/`. `python tools/progress_report.py FILE` writes an objdiff report for [ByteMatch](https://bytematch.dev); it counts every function, the libraries included.</sub>

<!-- status:figures -->1,268 of 1,268 functions matched (100%), 882,524 of 882,524 bytes (100%).

<!-- whole:figures -->With the libraries that the program contains: 1,965 of 2,135 functions (92.04%), 998,520 of 1,040,288 bytes (95.98%). [ByteMatch](https://bytematch.dev/Byrgenwerth-Labs/mtv-music-generator-2-europe-decomp) shows these.

<!-- linked:figures -->Linked: 27 of 50 files, 207,528 of 882,524 bytes (23.52%), come out of the linker as they are in the original, with their constants and variables. [`config/linked.csv`](config/linked.csv) says why the others don't yet: a function is open, or variables stand in another order. `python tools/link.py --write` repeats it, after `tools/compare.py`. What this project doesn't have is known to the linker only by its address.

</details>
<details>
<summary><b>What is missing</b></summary>

The map and the first line of figures count the code of `src/`: 882,524 of the 1,045,180 bytes of code in the executable (84%). The rest isn't here:

| What | Functions | Bytes | |
|---|---|---|---|
| Libraries that come with the tools: Sony's, the C library, GCC's | 97 | 13,180 | part of every PS2 game |
| Without a name: the space between functions, and small pieces of the libraries |  | 3,936 |  |

More of the program's code is in [`named/`](named), compared by the functions' names alone, because it has no debug info or isn't the studio's: part of Sony's libraries; and those parts of Sony's libraries, of the C library (newlib) and of GCC's own functions that are solved in one of these projects and have exactly the same instructions here (`named/shared/`). Of its 770 functions 697 match (115,996 bytes), with everything they refer to; 73 still differ. `python tools/named.py` compiles and compares them, and [`config/named.csv`](config/named.csv) lists each with its state. These are first versions; the names of types, members, parameters and of some files are ours. Some files are still in several pieces, with a number at the end of the name (`graphdev_2.c`). The map doesn't count them; the figures with the libraries do. newlib and GCC's library are other people's work under their own licences: `named/shared/newlib/COPYING.NEWLIB`, `named/shared/newlib/COPYING.GCC` and the heads of the files.

[`config/left_out.csv`](config/left_out.csv) names every function of it.

**Before any code is left out of this project, for whatever reason, the project's owner has to be asked.** That goes for people and for AI agents alike.

</details>
<details>
<summary><b>Compiler</b></summary>

| | |
|---|---|
| Compiler, assembler | Sony `ee-gcc 2.9-991111`, C |
| Flags | `-O0 -g -G8 -fno-common`; assembler `-g -G8` |
| `render.c`, `rendfunc.c`, `file.c` | `ee-gcc 2.9-990721` ("optcc" in `config/toolchain.json`), and `-O2` in place of `-O0` ("optimised") |
| these three and `main.c` | `-G0` in place of `-G8`, for the assembler, too ("nosmall") |

The same settings as for the American release, and each was tested again with this one. 2.9-991111 is the closest release that is available for the 47 files, not the exact one: one setting stands in for a difference,
`"ints": "call"`. The older compiler is used as it is. NOTES.md, "The compiler", has the evidence.

</details>
<details>
<summary><b>Layout</b></summary>

| Path | |
|---|---|
| `src/` | the decompiled C, in one folder like the original's `C:\work\ps2\music3` |
| `include/types.h`, `functions.h`, `globals.h` | generated from the debug info; don't edit |
| `include/library.h` | the library functions that the game calls, and our macros. Written by hand |
| `config/` | the compiler settings, and generated lists of functions, variables and symbols |
| `tools/` | extraction, build, comparison, drafts and the rule checker. `tools/game.h` and the top of `tools/stabs.py` have what is particular to this game |
| `docs/idioms.md` | which C gives which instructions |
| `NOTES.md`, `AGENTS.md` | what is known and what isn't; the source rules |

</details>
<details>
<summary><b>Is the comparison to be trusted?</b></summary>

`build/bin/mutate` plants a mistake in the matching functions and compares again. NOTES.md has the rounds on the finished source (2026-12-25) and each mistake that still matched. They compile to the same code, or stand in a test in
front of a removed message, which the comparison can't see.

The self-tests of the tools are in [Hard Hitter Tennis](https://github.com/Byrgenwerth-Labs/hard-hitter-tennis-decomp), where the tools come from.

</details>
<details>
<summary><b>Not done yet</b></summary>

- The game was never run for this project. What the comments say about it comes from reading the code.
- There is no link step: functions are compared one by one, and no complete executable is built.
- Many offsets and counts are still plain numbers: the debug info has no names for constants.

</details>
<details>
<summary><b>Licence</b></summary>

The project's own work is dedicated to the public domain under [CC0 1.0](LICENSE). That isn't every file: [LICENSE](LICENSE) names what it doesn't cover, among it code and libraries by others, which keep their own licences (some the GNU General Public License), the pictures of this page, and the game itself.

</details>
<details>
<summary><b>Disclaimer</b></summary>

No executable, picture, sound or other file of the game is in this repository, and neither is a compiler. You need your own copy of the game. The texts that stand in its code are here, because the
source doesn't match without them: the menus, and in `legal.c` the credits and notes about the artists. They belong to their owners. This is an unofficial project, not connected with the game's
developer or publishers.

Rights holders who have a concern about this repository can write to the e-mail address on
[the organization's GitHub profile](https://github.com/Byrgenwerth-Labs).

</details>
</td>
</tr>
</table>
