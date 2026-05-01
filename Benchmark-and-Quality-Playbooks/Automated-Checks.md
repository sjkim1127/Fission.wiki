# Automated Checks (Overview)

This page introduces **quality automation** surfaces for Fission. Deep dives live in sibling wiki pages linked below.

## Quick commands

Run the primary Rust automation lane locally:

```bash
cargo run -p fission-automation -- nir-check --lane nir
```

Corpus-scale comparisons vs Ghidra-hosted baselines:

```bash
python3 benchmark/full_benchmark/full_decomp_benchmark.py --help
```

## What belongs here vs elsewhere

| Topic | Wiki page |
|-------|-----------|
| What `nir-check` does locally | This page (overview) |
| How CI runs `nir-check` | [NIR-check and CI](NIR-Check-In-CI) |
| Where JSON/markdown artifacts land | [Automation artifacts layout](Automation-Artifacts-Layout) |
| Reading benchmark outputs | [Full benchmark interpretation](Full-Benchmark-Interpretation) |

## What `nir-check` is (and is not)

- **`nir-check`** is the **fast structural / regression-oriented lane** driven by `fission-automation`. It catches many unintended IR/output-shape regressions early.
- It is **not** the full corpus benchmark runner (`benchmark/full_benchmark/`).

## Artifact roots (short pointer)

Checked-in conventions:

```text
benchmark/artifacts/automation/
benchmark/artifacts/full_benchmark/
```

See [Automation artifacts layout](Automation-Artifacts-Layout) for layout guidance.

## Related wiki pages

- [NIR-check and CI](NIR-Check-In-CI)
- [Automation artifacts layout](Automation-Artifacts-Layout)
- [Full benchmark interpretation](Full-Benchmark-Interpretation)
- [Comparing with Ghidra](../Reverse-Engineering-Workflows/Comparing-To-Ghidra)

## Related repository docs

- [`crates/fission-automation/AGENTS.md`](https://github.com/sjkim1127/Fission/blob/main/crates/fission-automation/AGENTS.md)
- [`benchmark/full_benchmark/README.md`](https://github.com/sjkim1127/Fission/blob/main/benchmark/full_benchmark/README.md)
