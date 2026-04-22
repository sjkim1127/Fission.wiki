# First Decompilation Walkthrough

Welcome to your first Fission decompilation.

## 1. Prepare your binary
Ensure you have a supported binary format (e.g. PE, ELF, Mach-O).

If you want a known-good first run, the repository includes a checked-in sample set (recommended by the canonical external evaluation guide):

```text
benchmark/binary/x86-64/window/small/binary/c/test_functions.exe
```

## 2. Run the CLI
Use the `fission_cli` artifact built in the previous step:

```bash
./target/release/fission_cli info /path/to/your/binary
./target/release/fission_cli list /path/to/your/binary
```

Pick a function address from `list`, then decompile that function:

```bash
./target/release/fission_cli decomp /path/to/your/binary --addr 0x140001000
```

Optional JSON output (recommended for automation and tooling):

```bash
./target/release/fission_cli decomp /path/to/your/binary --addr 0x140001000 --json
```

## 3. Next steps

- For the full command reference and options, read the canonical repo doc: `docs/CLI.md`
- For a complete 30-minute evaluation path (with expected artifacts), read: `docs/EVALUATION.md`
