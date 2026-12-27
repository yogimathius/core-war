# Core War

A Core War virtual machine and assembler written in C. Core War is a programming
game: small programs, called champions, are loaded into one shared block of memory
and run in turns, each trying to be the last one still reporting that it is alive.

This was a team project for a master's course in computer science. The project brief
is not included here.

## What is here

| Folder | What it holds |
| --- | --- |
| `src/` | The virtual machine: loading champions, scheduling their processes, the game loop |
| `src/operations/` | One file per instruction (`live`, `ld`, `st`, `add`, `sub`, `and`, `or`, `xor`, `zjmp`, `ldi`, `sti`, `fork`, `lld`, `lldi`, `lfork`, `aff`) |
| `assembler/` | Turns a champion's assembly source (`.s`) into a binary the machine can load (`.cor`) |
| `include/` | Shared headers |
| `players/` | Example champions, as source and as compiled binaries |
| `tests/` | Unit tests for the machine, champion loading and each instruction (cmocka) |

Two documents describe a planned rewrite in Rust: `RUST_REWRITE_SPEC.md` and
`TECHNICAL_IMPLEMENTATION_GUIDE.md`.

## Build

You need `gcc` and `make`. The tests also need [cmocka](https://cmocka.org/).

```bash
make -C src          # builds build/corewar
make -C assembler    # builds assembler/build/compiler
```

## Run

Give the machine up to four compiled champions:

```bash
./build/corewar players/zork.cor players/bigzork.cor
```

- `-dump <cycles>` stops after that many cycles and prints the memory.
- `-n <number>` before a champion sets its player number.

Compile a champion of your own:

```bash
./assembler/build/compiler my_champion.s my_champion.cor
```

## Test

```bash
make        # builds the machine and the tests, then runs the tests
```

## License

MIT. See `LICENSE`.
