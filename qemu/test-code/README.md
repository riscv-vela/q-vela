# Test Programs

Guest programs that exercise the q-vela custom instructions.

| Path | Contents |
|------|----------|
| `test_*.c`, `vfrope_precision.c` | Custom vector ISA tests (RoPE, tokenizer, PID). See [docs/isa.md](../../docs/isa.md) for the instructions each test covers. |
| `gemmini_test_code/` | VelaNPU (Gemmini) tests. See the [Gemmini README](../hw/misc/gemmini/README.md). |

Only sources are kept in the repository; build the binaries yourself as below.

## Build

The tests need a RISC-V GCC 13 or later with the vector extension (`-march=rv64gcv`).
GCC 12 and older reject vector registers in inline-asm clobber lists.

Inside the q-vela guest (Ubuntu 24.04 riscv64 ships GCC 13):

```bash
cd qemu/test-code
make            # builds every test_*.c and vfrope_precision.c
make clean
```

Cross-compiling on the host:

```bash
make CC=riscv64-unknown-linux-gnu-gcc
```

A single test can be built by name, e.g. `make test_vfrope64_fvx`.

## Run

Run the binaries in the q-vela guest, for example:

```bash
./test_vfrope64_fvx
```

Each test prints the input state, executes the custom instruction through inline assembly, and prints the result.
When cross-compiling, copy the binaries into the guest first (e.g. over `scp` or a 9p shared folder).
