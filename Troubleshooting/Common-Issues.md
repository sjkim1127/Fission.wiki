# Troubleshooting

## Build Failures
- **Missing Linker Flags**: On macOS or Linux, ensure native C++ tooling (like `clang` or `gcc`) is installed if compiling any C-ABI dependencies.
- **Tauri/Frontend**: Make sure `npm install` is executed before `cargo tauri dev`.

## Analysis Mismatches
If the decompilation output looks incorrect, ensure you are testing against the latest `vendor/ghidra` reference definitions.
