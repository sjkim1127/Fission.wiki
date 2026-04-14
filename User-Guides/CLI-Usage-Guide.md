# CLI Usage Guide

The `fission-cli` crate provides the headless interface to the decompiler.

## Common Commands

**Decompile a specific function:**
```bash
fission_cli decompile ./binary --function "main"
```

**Generate Control Flow Graph (CFG):**
```bash
fission_cli cfg ./binary --export dot
```
