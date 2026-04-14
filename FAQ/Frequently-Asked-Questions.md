# Frequently Asked Questions

**Q: Why a Rust-first Decompiler?**
A: Rust provides strong memory safety guarantees and fearless concurrency, which is ideal for the heavy algorithms required in CFG structuring and data-flow analysis.

**Q: How does Fission use Ghidra?**
A: Fission utilizes Ghidra's SLEIGH lifter to generate raw P-Code, which is then lifted into Fission's own robust Rust-based Intermediate Representations (NIR/HIR).
