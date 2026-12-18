<div align="center">

<pre>
██████╗  ███████╗  ██████╗
██╔══██╗ ██╔════╝ ██╔═══██╗
██████╔╝ ███████╗ ██║   ██║
██╔══██╗ ╚════██║ ██║▄▄ ██║
██████╔╝ ███████║ ╚██████╔╝
╚═════╝  ╚══════╝  ╚══▀▀═╝
</pre>

**C** · **grid search** · **brute force with pruning** · **file parsing** · **dynamic memory** · **`open(2)` / `read(2)` / `write(2)`**

![Language](https://img.shields.io/badge/language-C-A8B9CC?style=flat-square)
![42](https://img.shields.io/badge/42-BSQ-000000?style=flat-square)
![Algorithm](https://img.shields.io/badge/algorithm-brute--force%20search-blue?style=flat-square)
![Output](https://img.shields.io/badge/output-map%20with%20largest%20square%20filled-success?style=flat-square)

> Given a **map** of free cells and obstacles, find the **biggest empty square** that fits inside it — and print the map back with that square filled in.

</div>

## Table of Contents

- [Description](#description)
- [Map Format](#map-format)
- [How It Works](#how-it-works)
- [Algorithm and Complexity](#algorithm-and-complexity)
- [Files](#files)
- [Usage](#usage)
- [Generating Test Maps](#generating-test-maps)
- [Edge Cases and Limitations](#edge-cases-and-limitations)
- [Testing](#testing)
- [Resources](#resources)
- [AI Usage](#ai-usage)

## Description

**BSQ** ("Biggest Square") is a classic exercise from the **42 Piscine**: read a rectangular map from a file, locate the **largest axis-aligned square made only of free cells**, fill it with a marker character and print the resulting map to standard output. When several squares share the maximum size, the winner is the **topmost** one, and among those the **leftmost**.

It is a small program, but it touches several fundamentals at once: **file I/O** with raw system calls (`open`, `read`, `close`), **two-pass parsing** (measure the map first, allocate exactly, then fill), **dynamic allocation** of a two-dimensional grid as an array of row pointers, and a **search algorithm** whose pruning rule — never test a square that cannot beat the best one found so far — is what keeps the brute force practical.

## Map Format

The first line of the file is a **header**: the number of rows followed by the three legend characters (empty, obstacle, full). Each following line is one row of the map.

```text
4.ox
....
.oo.
....
....
```

| Character | Meaning |
|---|---|
| `.` | Empty cell |
| `o` | Obstacle |
| `x` | Cell belonging to the biggest square (written into the output) |

In this implementation the legend characters are **fixed in the code** (`.` empty, `o` obstacle, `x` full): the header line is skipped during parsing, not interpreted. Maps must therefore use exactly these characters — which is what the bundled generator `mapa.pl` produces.

## How It Works

```mermaid
flowchart TD
    A["./BSQ map.txt"] --> B{"exactly one<br/>argument?"}
    B -- no --> Z["print 'map error', exit 1"]
    B -- yes --> C["open map (1st pass)"]
    C --> D["ft_flen: skip header,<br/>count columns of first row,<br/>count remaining rows"]
    D --> E{"rows and columns<br/>both non-zero?"}
    E -- no --> Z
    E -- yes --> F["open map again (2nd pass)<br/>ft_create: allocate grid<br/>ft_fill: load rows"]
    F --> G["ft_start: scan cells<br/>in row-major order"]
    G --> H{"cell is '.'?"}
    H -- no --> G
    H -- yes --> I["ft_num_space: count the run<br/>of '.' to the right =<br/>largest candidate side"]
    I --> J{"candidate side ><br/>best size so far?"}
    J -- no --> G
    J -- yes --> K{"square fits vertically<br/>and ft_validate finds<br/>only '.' inside?"}
    K -- no --> L["shrink candidate by 1"]
    L --> J
    K -- yes --> M["record new best<br/>(size, top-left corner)"]
    M --> G
    G -- "scan finished" --> N["ft_sol: fill best square<br/>with 'x', ft_print the map"]
    N --> O["ft_free: release the grid"]
```

Step by step:

1. **Measure** — `main` opens the file and `ft_flen` walks it byte by byte: it skips the header line, counts the columns from the first data row, then counts the remaining rows from their newlines.
2. **Load** — the file is opened a second time; `ft_create` allocates the grid (`char **` with one allocation per row, NUL-terminated) and `ft_fill` copies the map into memory, again skipping the header.
3. **Search** — `ft_start` visits every cell in **row-major order**. For each empty cell, `ft_num_space` measures the horizontal run of `.` starting there: no square with its top-left corner on that cell can be wider than that run, so the run length is the largest candidate side worth testing.
4. **Shrink and validate** — the candidate side is decreased one step at a time while it is still **strictly larger** than the best square found so far. Each candidate is checked by `ft_validate`, which scans the whole `side × side` block and rejects it if any cell is not `.`; candidates that would overflow the bottom edge are rejected without scanning.
5. **Draw** — `ft_sol` overwrites the winning block with `x` and `ft_print` writes the map to stdout, one `write(2)` per character plus a newline per row. `ft_free` then releases every row and the row array.

**Tie-breaking falls out of the scan order**: cells are visited top-to-bottom, left-to-right, and a candidate only replaces the incumbent when it is *strictly* bigger (`candidate.tam > f_free->tam`). The first square of the maximum size encountered — the topmost, then leftmost — is therefore the one kept.

## Algorithm and Complexity

This is a **brute-force search with two prunes**, not a dynamic-programming solution:

- the horizontal `.` run bounds the candidate side at each cell, and
- once a square of side *k* is known, only candidates with side > *k* are validated at all.

| | Cost |
|---|---|
| Memory | **O(rows × columns)** for the grid |
| Time (worst case) | **O(rows × columns × s³)** naive upper bound, where *s* = min(rows, columns): every cell can trigger validation of several candidate sizes, each scanning up to s² cells |
| Time (typical) | Much lower: a large square found early makes the `> best` prune discard almost every later candidate without validating it |

For comparison, the textbook **dynamic-programming** solution (each cell stores `1 + min(top, left, top-left)` for the largest square ending there) solves the same problem in O(rows × columns) time. It is not what this code does — the implementation here favours a direct, easy-to-verify search, and the pruning keeps it fast on the map sizes the exercise targets. Knowing both, and being able to say exactly what the trade-off is, is the point of the exercise.

## Files

| File | Role |
|---|---|
| `main.c` | Argument and file checks, orchestration of the two passes |
| `crear_matriz.c` | `ft_flen` (measure), `ft_create` (allocate), `ft_fill` (load), `ft_free` (release) |
| `start.c` | `ft_start` (scan), `ft_num_space` (candidate sizing), `ft_validate` (block check), `ft_sol` + `ft_print` (draw and output) |
| `library.h` | `T_DIM` / `T_POS` structs and all prototypes |
| `mapa.pl` | Perl map generator for testing |
| `Makefile` | Builds the `BSQ` binary (`all`, `clean`, `fclean`, `re`) |

## Usage

```console
$ make
cc  -c main.c -o main.o
cc  -c crear_matriz.c -o crear_matriz.o
cc  -c start.c -o start.o
cc -Wall -Werror -Wextra -g main.o crear_matriz.o start.o -o BSQ
$ cat map.txt
4.ox
....
.oo.
....
....
$ ./BSQ map.txt
....
.oo.
xx..
xx..
```

The two obstacles in the second row block every 3×3 and 4×4 square, and every 2×2 square touching them; the first valid 2×2 in scan order that survives is the bottom-left one, which is filled with `x`.

> **Makefile note:** the object rule compiles with `$(FLAGS)`, which is never defined, so the `.o` files are built without the `-Wall -Wextra -Werror -g` flags stored in `CFLAGS`; those flags only apply at link time, as the output above shows.

The program takes **exactly one argument**: the path of the map file. It does not read from standard input and does not process several maps in one run.

## Generating Test Maps

`mapa.pl` generates a random map with the fixed `.ox` legend. Its arguments are **width, height and density**, in that order:

```console
$ perl mapa.pl 20 10 2 > random_map.txt
$ ./BSQ random_map.txt
```

Note that the density is not a percentage: a cell becomes an obstacle when `int(rand(height) * 2) < density`, so the effective obstacle rate depends on the map height as well. The generator does not seed `rand`, so each run produces a different map.

## Edge Cases and Limitations

Behaviour taken directly from the source:

| Situation | Behaviour |
|---|---|
| Wrong number of arguments, empty argument, or file cannot be opened | Prints `map error` (to stdout) and exits with status `1` |
| Map with zero rows or zero columns | Prints `map error` and exits with status `1` |
| Allocation failure | Prints `Error de asignacion de memoria` and exits with status `1` |
| Map with no empty cell at all | Best size stays `0`; the map is printed unchanged |
| Several squares of maximum size | The **topmost**, then **leftmost**, wins (scan order + strict `>` comparison) |
| Legend characters in the header | **Ignored** — empty/obstacle/full are hardcoded as `.` / `o` / `x` |
| Input validation | **Minimal** — row lengths, allowed characters and the header's row count are not cross-checked. The parser assumes a rectangular map whose rows end with `\n` (including the last one); malformed maps can be miscounted or misread instead of rejected |
| Multiple maps / stdin | **Not supported** — one file path per run |

## Testing

There is no automated test suite in this repository; validation is done by generating maps and checking the output by hand (or against a second implementation). A minimal battery:

```console
$ printf '1.ox\n.\n' > one.txt && ./BSQ one.txt
x
$ printf '3.ox\nooo\nooo\nooo\n' > full.txt && ./BSQ full.txt
ooo
ooo
ooo
$ printf '5.ox\n.....\n.....\n.....\n.....\n.....\n' > empty.txt && ./BSQ empty.txt
xxxxx
xxxxx
xxxxx
xxxxx
xxxxx
$ ./BSQ missing.txt; echo "exit: $?"
map error
exit: 1
$ perl mapa.pl 100 100 2 > big.txt && time ./BSQ big.txt > /dev/null
```

Cases worth checking: 1×1 maps (empty and obstacle), a single row or single column, obstacles forming a checkerboard (best square is 1×1 at the first empty cell in scan order), a map where the biggest square is not in a corner, tie situations, and large generated maps for timing. Running under **Valgrind** confirms the grid is fully freed on the success path.

## Resources

- [man 2 open](https://man7.org/linux/man-pages/man2/open.2.html), [man 2 read](https://man7.org/linux/man-pages/man2/read.2.html), [man 2 write](https://man7.org/linux/man-pages/man2/write.2.html) — the system calls used for all I/O
- [man 3 malloc](https://man7.org/linux/man-pages/man3/malloc.3.html) — dynamic allocation of the grid
- [Maximal square — LeetCode 221](https://leetcode.com/problems/maximal-square/) — the same problem, and the classic dynamic-programming formulation to compare against
- [42 Norminette](https://github.com/42School/norminette) — the 42 C coding standard

## AI Usage

AI assistance was used to help draft and structure this README. Every claim about the algorithm, the map format and error behaviour was checked against the source code in this repository.

*This project has been created as part of the 42 curriculum by agalvan- and stelescu.*
