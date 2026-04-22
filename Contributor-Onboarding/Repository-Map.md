# Repository Map

This page is a short orientation map. For contributor workflow and “owner vs consumer” rules, see `AGENTS.md` at the repository root and the crate-local `AGENTS.md` files.

## Core decompiler crates

- `crates/fission-sleigh/`: Sleigh-based instruction decode and lift (semantics + CFG skeleton).
- `crates/fission-pcode/`: Canonical IR (p-code/NIR/HIR), normalization, structuring, and printing.
- `crates/fission-static/`: Static fact generation and native preparation helpers (service/provider).
- `crates/fission-decompiler-core/`: Orchestration (engine selection, routing, worker execution, postprocess sequencing).

## Quality / automation

- `crates/fission-automation/`: Quality lanes, regression checks, reporting artifacts (e.g. `nir-check`).
- `benchmark/`: Corpus configs and benchmark runner (`benchmark/full_benchmark/`), plus checked-in sample binaries.

## Product surfaces

- `crates/fission-cli/`: CLI product surface (`fission_cli`), subcommand model (`info`, `list`, `disasm`, `decomp`, `strings`, `inventory`).
- `crates/fission-tauri/`: Desktop UI.

## Supporting crates (selected)

- `crates/fission-loader/`: Binary parsing/loading, symbols, sections, strings.
- `crates/fission-signatures/`: Signature data and lookup.
- `crates/fission-core/`, `crates/fission-analysis/`, `crates/fission-disasm/`, `crates/fission-dynamic/`: Shared support layers (not the semantic owner of structuring legality).
