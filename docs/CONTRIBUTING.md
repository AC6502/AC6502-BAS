# Contributing

For anyone changing this repository's files. To build or run a listing, the [README](../README.md) is all you need.

## What you need

- [bastok](https://github.com/AC6502/AC6502-BASTOK) and [cffs](https://github.com/AC6502/AC6502-CFFS):
  `npm install -g bastok cffs-image-tool`.
- The `6502` command, for `make run`: [Build and run](../README.md#build-and-run) says where it comes from.

## Adding a listing

A listing here is a directory: the top-level Makefile picks up anything with a
`Makefile` in it, so adding one is the whole of the mechanism.

1. **Name the directory after the program**, in the upper case the machine
   shows it in: `RKPAPSC`. The `.txt` source and the `.prg` it tokenizes to
   take the same name.
2. **Keep the name to 8.3.** CompactFlash directory entries are 8.3, so the
   name that goes onto the image is at most eight characters plus `.PRG`. The
   Makefile keeps it in its own `EIGHTTHREE` variable, which is there for the
   case where the directory name is longer and the on-disk name has to be an
   abbreviation of it.
3. **Copy the nearest existing Makefile** and change those two names. Every
   directory answers `make`, `make build`, `make view`, `make cf`, `make run`
   and `make clean`.
4. **Write the listing the way you would type it in** — line numbers, the
   dialect's own keywords, plain text. `bastok` tokenizes it, and anything it
   refuses is a line the interpreter would have refused too. The
   [BASIC guide](https://docs.ac6502.org/basic/) is what the
   dialect actually is.
5. **Write a README for the directory** — what the program does, where it came
   from if you did not write it, and anything it needs beyond a bare machine.
   See [RKPAPSC](../RKPAPSC/README.md) for the shape.
6. **Commit the `.txt` and the `.prg`**, so a reader can see both without
   installing anything. The CompactFlash image is in `.gitignore`; `make cf`
   rebuilds it.

## Files you don't edit by hand

Each listing's `.prg` is made from its `.txt` by `make build`. Change the `.txt` and rebuild.

## Checks

- **`make`** at the top level tokenizes every listing. A line `bastok` refuses fails the build.
- **`make run`** in a listing's directory runs it in the emulator.

## Conventions

- **Commit what the source builds:** the `.txt` and its `.prg`. The `.img` is ignored.
- US English, and the names: AC6502 (the family), A.C. Wright (the author), A.C. Wright Design (the copyright holder).

## Sending a change

Open a pull request, one listing per request. If the program turned into something with a life of its own while you
were writing it, give it a repository of its own instead and
[add it to the software list](https://docs.ac6502.org/software/) on the documentation site.
