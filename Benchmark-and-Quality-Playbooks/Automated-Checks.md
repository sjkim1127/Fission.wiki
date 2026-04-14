# Benchmark & Quality Playbooks

## Running `nir-check`
Use the automation lane to verify that no structural regressions have occurred:
```bash
cargo run -p fission-automation -- nir-check --lane nir
```

Ensure all deltas remain unchanged before submitting a Pull Request.
