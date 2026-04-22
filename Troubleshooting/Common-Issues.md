# Troubleshooting

## Build Failures
- **Native toolchain missing**: On macOS or Linux, ensure a C/C++ toolchain is installed (e.g. `clang` on macOS; `gcc`/`clang` on Linux).
- **Tauri/Frontend**: Only relevant for the desktop UI (`crates/fission-tauri`). Make sure the Node/Tauri prerequisites are installed and dependencies are set up before running `cargo tauri dev`.

## Analysis Mismatches
If the decompilation output looks surprising:

- Confirm you are using the canonical CLI subcommands (`info`, `list`, `disasm`, `decomp`) and not a deprecated legacy flat invocation.
- Try JSON output (`--json`) to capture engine/fallback metadata for debugging.
- If you are doing a comparative evaluation, use the canonical benchmark runner under `benchmark/full_benchmark/` rather than manually “syncing” vendor tools.

Canonical references:

- `docs/CLI.md` (CLI options and workflow boundaries)
- `docs/architecture/ARCHITECTURE.md` (ownership boundaries and structuring model)
