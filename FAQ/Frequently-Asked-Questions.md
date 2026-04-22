# Frequently Asked Questions

**Q: Why a Rust-first Decompiler?**
A: Rust provides strong memory safety guarantees and fearless concurrency, which is ideal for the heavy algorithms required in CFG structuring and data-flow analysis.

**Q: How does Fission use Ghidra?**
A: Fission uses Sleigh-based semantics to lift instructions into a p-code-like IR, then runs a Rust-native pipeline (NIR/HIR normalization, structuring, rendering). Ghidra remains a useful reference/benchmark surface, but the canonical decompilation pipeline is Rust-owned after lifting.
