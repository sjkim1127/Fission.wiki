# Repository Map

Orientation map for contributors. Workflow rules live in **`AGENTS.md`** at the repository root and in crate-local **`AGENTS.md`** files—read the nearest child guide before editing specialized directories.

## Instruction semantics / lifting

- **`crates/fission-sleigh/`**: Sleigh-based decode and lift semantics feeding downstream IR consumers.

## Canonical IR / structuring / rendering

- **`crates/fission-pcode/`**: Canonical IR layers (**NIR/HIR**), normalization, structuring algorithms, pseudocode printer.

## Static analysis services

- **`crates/fission-static/`**: Static facts, orchestration helpers, preview routing, postprocess sequencing at the analysis boundary.

## Orchestration

- **`crates/fission-decompiler/`**: Engine routing, workers, Rust-Sleigh bridge; re-exports **`fission-pcode`** IR APIs for CLI/Tauri convenience (`fission_decompiler`).

## Plugins

- **`crates/fission-plugin/`**: Stable traits/metadata in **`contracts`**, plus manager/loader/hooks behind **`interactive_runtime`** (`fission_plugin`).

## Binary loading & data

- **`crates/fission-loader/`**: Binary formats, symbols, sections, strings.
- **`crates/fission-signatures/`**: Signature datasets and lookup helpers.
- **`crates/fission-core/`**, **`fission-disasm/`**, **`fission-dynamic/`**: Shared support layers—confirm ownership before semantic changes; they are not shortcuts for structuring fixes.

## Quality & automation

- **`crates/fission-automation/`**: `nir-check`, quality lanes, reporting artifacts aligned with **`NirBuildStats`**.
- **`benchmark/`**: Corpus manifests, curated binaries, automation + full benchmark runners.

## Product surfaces

- **`crates/fission-cli/`**: Canonical headless CLI (`fission_cli`).
- **`crates/fission-tauri/`**: Desktop UI shell (build details: [Tauri desktop workflow](../User-Guides/Tauri-Desktop-Workflow)).

## Supporting directories

- **`vendor/`**: Reference tooling copies (Ghidra, RetDec, …)—consult licensing constraints before redistribution.
- **`.github/workflows/`**: CI/CD sources of truth—coordinate doc updates when semantics shift.

## Related wiki pages

- [PR checklist](PR-Checklist)
- [CI/CD overview](CI-CD-Overview)

## Related repository docs

- [`README.md`](https://github.com/sjkim1127/Fission/blob/main/README.md)
- [`AGENTS.md`](https://github.com/sjkim1127/Fission/blob/main/AGENTS.md)
