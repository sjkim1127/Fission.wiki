# First Decompilation Walkthrough

Welcome to your first Fission decompilation.

## 1. Prepare your binary
Ensure you have a supported binary format (e.g., ELF, PE, Mach-O). 

## 2. Run the CLI
Use the `fission_cli` artifact built in the previous step:
```bash
./target/release/fission_cli decompile /path/to/your/binary --function main
```

## 3. Analyze the Output
Fission will output the structuring in its generic format.
