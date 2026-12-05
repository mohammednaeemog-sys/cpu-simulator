# CPU Instruction Cycle Simulator

An interactive, browser-based simulator of a simple accumulator CPU. It shows the **fetch → decode → execute** cycle one clock tick at a time, so you can see how each instruction moves through the registers, buses, ALU and memory.

Built as a Computer Architecture course project.

**Live demo:** [mohammednaeemog-sys.github.io/cpu-simulator](https://mohammednaeemog-sys.github.io/cpu-simulator/)

---

## Features

- **Tick-by-tick execution.** Each tick runs one micro-operation (for example `MAR ← PC`), with a plain-language explanation of what happened.
- **Live datapath diagram.** The active registers, buses and control signals light up on every tick.
- **Timing diagram.** Clock, control signals and bus values are drawn as waveforms.
- **Built-in assembler.** Write programs with labels, comments and data directives; errors are reported by line.
- **Eight sample programs**, from adding two numbers to factorials with a subroutine.
- **Interactive input and output.** `IN` pauses the CPU until you type a value; `OUT` and `OUTC` print to the console.
- **Memory view with breakpoints.** All 256 words are shown with PC, MAR and SP markers. Click a row to set a breakpoint.
- **Guided tour** for first-time users, plus light and dark themes.
- **No installation.** Everything is in one HTML file that runs in any modern browser.

## Getting started

1. Open the [live demo](https://mohammednaeemog-sys.github.io/cpu-simulator/), or download `index.html` and open it in a browser.
2. Pick a sample program and press **Assemble & load**.
3. Press **Tick** to run one micro-operation, **Instruction** to run a whole instruction, or **Run** to execute continuously.
4. For programs that read input, such as *Bigger of two inputs*, type values into the **Input** box.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| `S` | Tick (one micro-operation) |
| `N` | Next instruction |
| `R` | Run / pause |
| `X` | Reset |
| `Ctrl` + `Enter` | Assemble & load |

## Architecture

| Component | Size | Purpose |
| --- | --- | --- |
| Memory | 256 × 16-bit words | Holds both program and data |
| PC | 8-bit | Address of the next instruction |
| IR | 16-bit | Instruction being executed |
| MAR | 8-bit | Address sent to memory |
| MDR | 16-bit | Data read from or written to memory |
| ACC | 16-bit | Accumulator for all arithmetic and logic |
| SP | 8-bit | Stack pointer (starts at `0xFF`) |
| Flags | Z, N, C, V | Zero, negative, carry, overflow |

### Instruction cycle

| Phase | Micro-operations |
| --- | --- |
| Fetch | `MAR ← PC` · `MDR ← M[MAR], PC ← PC + 1` · `IR ← MDR` |
| Decode | Control unit splits `IR` into opcode, mode and operand |
| Execute | Operand fetch (if needed), then ALU, memory, stack or jump steps |

### Instruction format

```
 15        10  9   8  7               0
+------------+-------+-----------------+
|   opcode   | mode  |     operand     |
|   6 bits   | 2 bits|     8 bits      |
+------------+-------+-----------------+
```

| Mode | Syntax | Meaning |
| --- | --- | --- |
| Direct | `ADD X` | Use the value stored at address `X` |
| Immediate | `ADD #5` | Use the number 5 itself |
| Indirect | `ADD @P` | Use the value at the address stored in `P` |

### Instruction set

| Group | Instructions |
| --- | --- |
| Data transfer | `LDA` `STA` |
| Arithmetic | `ADD` `SUB` `MUL` `DIV` `INC` `DEC` `CLR` |
| Logic and shift | `AND` `OR` `XOR` `NOT` `SHL` `SHR` `CMP` |
| Branch | `JMP` `JZ` `JNZ` `JN` `JP` `JC` |
| Subroutine and stack | `CALL` `RET` `PUSH` `POP` |
| Input / output | `IN` `OUT` `OUTC` |
| Control | `HLT` `NOP` |

The full table, with a description of each instruction, is available from the **Instruction set** button in the app.

## Example program

```asm
        LDA A       ; ACC = 5
        ADD B       ; ACC = 5 + 7
        OUT         ; print 12
        HLT
A:      DAT 5
B:      DAT 7
```

Assembler directives: `DAT` (data word or string), `RES` (reserve words), `ORG` (set address). Labels may use offsets, such as `LIST+1`.

## Sample programs

| Program | Shows |
| --- | --- |
| Add two numbers | Basic load, add and output |
| Countdown loop | Loops and conditional jumps |
| Multiply by repeated adding | Counters and loops |
| Sum of a list (indirect) | Indirect addressing with a pointer |
| Fibonacci numbers | Using several variables |
| Bigger of two inputs | `IN`, `CMP` and branching |
| Factorials with a subroutine | `CALL`, `RET` and the stack |
| Print a message | Strings and `OUTC` |

## Project structure

```
index.html    The complete simulator (HTML, CSS and JavaScript in one file)
README.md     This document
```

## Limitations

- Instructions run one at a time; there is no pipelining, cache or interrupts.
- Memory is limited to 256 words and values are 16-bit integers.
- Programs are written in the simulator's own assembly language.
