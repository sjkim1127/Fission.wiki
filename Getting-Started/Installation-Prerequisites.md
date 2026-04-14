# Installation Prerequisites

## Requirements
- **Rust**: Latest stable toolchain (1.75+ recommended). Install via [rustup](https://rustup.rs/).
- **Git**: Required for cloning the repository and submodules.
- **Node.js & Tauri dependencies**: Required if building the `fission-tauri` desktop application (see Tauri's official setup guide).

## Building from Source
```bash
git clone https://github.com/sjkim1127/Fission.git
cd Fission
# Build the CLI
cargo build -p fission-cli --release
```
