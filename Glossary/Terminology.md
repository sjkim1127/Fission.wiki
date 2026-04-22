# Glossary

- **Sleigh**: The instruction semantics/lifting system (spec-driven) used to produce p-code-like semantics.
- **P-code**: A low-level, architecture-neutral intermediate language used in lifting/semantics (commonly associated with Ghidra).
- **NIR (Normalized IR)**: Fission’s normalized, SSA-oriented IR layer used for deterministic transforms and structuring.
- **HIR (High-Level IR)**: A higher-level structured representation intended to map to C-like constructs.
- **CFG (Control-Flow Graph)**: The graph of basic blocks and directed edges representing possible execution flow.
- **Varnode**: A contiguous sequence of bytes representing a value (register or memory) in p-code style semantics.
