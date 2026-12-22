# jai-zig-cc
Jai ❤️ Zig. Making Jai better with Zig cc

This Proof-Of-Concept project modifies the Jai's linker step to use zig cc instead, which allows Jai to easily cross-compile and compile C/C++ code

## Cross-Compilation support table. 
Tested on x86_64 arch linux, X - Doesn't compile, O - compiles

### Jacket Jaic:
| CPU Arch | Windows | Linux | MacOS |
|----------|---------|-------|-------|
| x64      | X       | O     | O     |
| arm64    | X       | O     | O     |

### Jai 0.2.009
| CPU Arch | Windows | Linux | MacOS |
|----------|---------|-------|-------|
| x64      | O       | O     | X     |
| arm64    | O       | X     | X     |
