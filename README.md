AC6502-BAS
==========

BASIC program listings for the AC6502 family of homebrew 65C02 computers. Each listing is a plain-text file in a
directory of its own, ready to type in, and `make` turns it into a program file and a CompactFlash card image.

**[Website](https://ac6502.org)** · **[Docs](https://docs.ac6502.org/crossdev/basic)** · **[The listings](#the-listings)**

## The listings

| Listing | What it is |
|---|---|
| [RKPAPSC](RKPAPSC/README.md) | Rock, Paper, Scissors against the computer, from the book *BASIC Fun* |

Each listing is written in the dialect of the BASIC built into the BIOS, which
[the BASIC guide](https://docs.ac6502.org/basic/) teaches.

## Build and run

The `.txt` source in each directory is a plain-text BASIC listing and can also be typed directly into the interpreter
by hand if you'd rather not build it. To build it instead, install the tools:

```bash
npm install -g bastok cffs-image-tool
```

[bastok](https://github.com/AC6502/AC6502-BASTOK) tokenizes a listing into the `.prg` the interpreter loads, and
[cffs](https://github.com/AC6502/AC6502-CFFS) makes the CompactFlash image. `make run` needs the `6502` command,
installed from the [AC6502-EMULATOR](https://github.com/AC6502/AC6502-EMULATOR) app's Settings → Command Line →
Install. Then, in a listing's directory:

```bash
make            # tokenize the listing, and build a CompactFlash image holding it
make build      # tokenize it into a .prg only
make view       # show the .prg as a hexdump
make run        # run it in the emulator
make clean      # remove what make built
```

On the machine, put the `.prg` on the CompactFlash card and type `LOAD "RKPAPSC.PRG"`, then `RUN`. Program listings
load at `$0800`, matching the system's `PROGRAM_START`.

## More in this repository

- **[docs/CONTRIBUTING.md](docs/CONTRIBUTING.md):** adding a listing of your own, and the checks before sending it.

[AC6502-ASM](https://github.com/AC6502/AC6502-ASM) and [AC6502-C](https://github.com/AC6502/AC6502-C) are the same
kind of collection for assembly and for C, and where a listing goes when the interpreter turns out to be too slow for
it. Three templates start a program there: [AC6502-PRG](https://github.com/AC6502/AC6502-PRG) for a program loaded
from BASIC, [AC6502-CRT](https://github.com/AC6502/AC6502-CRT) for a cartridge or a Flash Cart, and
[AC6502-BIN](https://github.com/AC6502/AC6502-BIN) for raw machine code with no BASIC stub.

AC6502 is a family of five 65C02 computers: see [ac6502.org](https://ac6502.org) and
[the family in the docs](https://docs.ac6502.org/family/).

## License

MIT License — see [LICENSE](LICENSE).
