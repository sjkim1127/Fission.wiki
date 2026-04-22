# Benchmark & Quality Playbooks

## Running `nir-check`
Use the automation lane to verify that no structural regressions have occurred:
```bash
cargo run -p fission-automation -- nir-check --lane nir
```

## What this check is (and is not)

- `nir-check` is the fast quality lane intended to catch structuring and output-shape regressions.
- It is not the corpus benchmark runner.

## Where artifacts live

The repository stores benchmark and automation artifacts under:

```text
benchmark/artifacts/automation/
benchmark/artifacts/full_benchmark/
```

## Next: full benchmark (when needed)

For corpus-scale comparison against Ghidra reference output, use the canonical benchmark runner:

```bash
python3 benchmark/full_benchmark/full_decomp_benchmark.py --help
```
