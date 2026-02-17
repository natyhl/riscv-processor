
## 2) `riscv-processor` — README.md
```md
# RISC-V Single-Cycle Processor (Digital Logic)

A single-cycle RISC-V processor designed in a digital circuit simulator. Includes key datapath components (register file, ALU, branch logic, memory) and test programs in `.hex`.

## Highlights
- Modular datapath components (ALU, register file, branch unit, RAM)
- Instruction execution using `.hex` test programs
- Clear separation of subcircuits for debugging and reuse

## Files
- `project06.dig`: top-level CPU
- `alu.dig`, `register_file.dig`, `branch_unit.dig`, `digital_ram.dig`: core components
- `*.hex`: test programs

## Running / Testing
1. Open `project06.dig` in the simulator
2. Load a `.hex` program into instruction memory
3. Step the clock and observe registers/memory
