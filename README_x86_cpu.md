# 16-Bit x86-Like CPU -- Verilog RTL

## 1. Project Overview

This project implements a small **16-bit processor core** using Verilog
HDL. The module is named `x86_cpu` and uses a finite-state machine (FSM)
to fetch, decode, and execute instructions.

The processor is inspired by a subset of x86-style operations, but it is
**not an implementation of the x86 instruction-set architecture**. It
uses a custom 16-bit instruction format and a simplified register and
memory model.

### Main features

-   16-bit data path
-   16-bit memory address bus
-   Eight 16-bit general-purpose registers
-   16-bit instruction pointer and instruction register
-   Zero and sign flags are updated by selected arithmetic instructions
-   Arithmetic and logical operations
-   Unconditional and conditional jumps
-   Stack-related `PUSH` and `POP` operations
-   Five-state control FSM

------------------------------------------------------------------------

## 2. Processor Block-Level Architecture

The processor can be understood as the following functional blocks:

``` text
                 +----------------------+
       clk ----->|                      |
     reset ----->|     Control FSM      |
                 | FETCH / DECODE /     |
                 | EXEC / MEM_RD /      |
                 | MEM_WR               |
                 +----------+-----------+
                            |
                            | control signals
                            v
+----------------+    +------------------+    +----------------+
| Instruction    |--->| Instruction      |--->| Instruction    |
| Memory         |    | Register (IR)    |    | Decoder        |
|                |    +------------------+    +-------+--------+
+-------+--------+                                    |
        ^                                             v
        |                                    +------------------+
        |                                    | Register Bank    |
        |                                    | AX BX CX DX      |
        |                                    | SP BP SI DI      |
        |                                    +--------+---------+
        |                                             |
        |                                             v
        |                                    +------------------+
        |                                    | ALU / Result     |
        |                                    | ADD SUB AND OR   |
        |                                    | XOR CMP          |
        |                                    +--------+---------+
        |                                             |
        |                                             v
        |                                    +------------------+
        +------------------------------------| Memory Interface |
                                             | Address / Data   |
                                             | Write Enable     |
                                             +------------------+
```

This is a conceptual organization of the supplied RTL. The code does not
instantiate separate ALU, register-file, instruction-memory, or
data-memory modules; these functions are implemented or interfaced
within the `x86_cpu` module.

------------------------------------------------------------------------

## 3. Module Interface

``` verilog
module x86_cpu(
    input clk,
    input reset,
    output reg [15:0] mem_addr,
    output reg [15:0] mem_wdata,
    output reg mem_we,
    input [15:0] mem_rdata
);
```

  ------------------------------------------------------------------------
  Signal           Direction                        Width Description
  ---------------- ---------------- --------------------- ----------------
  `clk`            Input                            1 bit Clock signal;
                                                          state and
                                                          registers update
                                                          on its rising
                                                          edge

  `reset`          Input                            1 bit Synchronous
                                                          active-high
                                                          reset

  `mem_addr`       Output                         16 bits Address
                                                          presented to the
                                                          memory

  `mem_wdata`      Output                         16 bits Data sent to
                                                          memory during a
                                                          write

  `mem_we`         Output                           1 bit Memory
                                                          write-enable
                                                          signal

  `mem_rdata`      Input                          16 bits Data returned by
                                                          the memory
  ------------------------------------------------------------------------

### Memory-interface assumption

The RTL does not include a memory module or a memory-ready/wait signal.
Its `FETCH` and `DECODE` sequence assumes that the memory presents the
requested word on `mem_rdata` by the time the `DECODE` state captures
it. This is suitable for a simple combinational/asynchronous-read memory
model, but a synchronous or wait-state memory requires additional
control logic.

------------------------------------------------------------------------

## 4. Register Organization

The processor contains eight 16-bit registers.

  Register       Width Intended role
  ---------- --------- --------------------------
  `AX`         16 bits General-purpose register
  `BX`         16 bits General-purpose register
  `CX`         16 bits General-purpose register
  `DX`         16 bits General-purpose register
  `SP`         16 bits Stack pointer
  `BP`         16 bits Base pointer
  `SI`         16 bits Source index
  `DI`         16 bits Destination index

Additional processor registers:

  ------------------------------------------------------------------------
  Register                                     Width Description
  --------------------- ---------------------------- ---------------------
  `IP`                                       16 bits Instruction pointer;
                                                     holds the address of
                                                     the next instruction

  `IR`                                       16 bits Instruction register;
                                                     holds the fetched
                                                     instruction
  ------------------------------------------------------------------------

On reset, the general-purpose registers and `IP` are cleared. `SP` is
initialized to `16'hFFFE`.

### Register selection encoding

The three-bit source-register field `IR[2:0]` selects a register:

  Encoding   Register
  ---------- ----------
  `000`      AX
  `001`      BX
  `010`      CX
  `011`      DX
  `100`      SP
  `101`      BP
  `110`      SI
  `111`      DI

The destination-register field `IR[11:9]` uses the same encoding for
instructions that write a register.

------------------------------------------------------------------------

## 5. Status Flags

  -----------------------------------------------------------------------
  Flag                    Meaning                 Implemented behavior in
                                                  the supplied RTL
  ----------------------- ----------------------- -----------------------
  `ZF`                    Zero Flag               Set when the selected
                                                  `ADD`, `SUB`, or `CMP`
                                                  result is zero

  `SF`                    Sign Flag               Set from bit 15 of the
                                                  selected `ADD`, `SUB`,
                                                  or `CMP` result

  `CF`                    Carry Flag              Declared and reset, but
                                                  not updated by the
                                                  current instruction
                                                  logic

  `OF`                    Overflow Flag           Declared and reset, but
                                                  not updated by the
                                                  current instruction
                                                  logic
  -----------------------------------------------------------------------

`JZ` and `JNZ` test `ZF`. The current implementation does not calculate
carry, borrow, or signed overflow.

------------------------------------------------------------------------

## 6. Instruction Format

Every instruction is 16 bits wide.

``` text
 15             12 11       9 8                 3 2          0
+-----------------+-----------+-------------------+------------+
|    OPCODE       | DEST REG  |    UNUSED         | SOURCE REG |
+-----------------+-----------+-------------------+------------+
      4 bits         3 bits       6 bits              3 bits
```

-   `IR[15:12]`: operation code
-   `IR[11:9]`: destination register or instruction-specific field
-   `IR[8:3]`: unused in the current implementation
-   `IR[2:0]`: source-register selector for register-based instructions

For jump instructions, `IR[11:0]` is used as the target address. Thus,
the upper four bits of the 16-bit target are zero-extended.

### Opcode table

  -----------------------------------------------------------------------
  Opcode                  Instruction             Description
  ----------------------- ----------------------- -----------------------
  `4'h0`                  `NOP`                   Performs no operation

  `4'h1`                  `MOV`                   Copies source register
                                                  to destination register

  `4'h2`                  `ADD`                   Adds source register to
                                                  destination register

  `4'h3`                  `SUB`                   Subtracts source
                                                  register from
                                                  destination register

  `4'h4`                  `AND`                   Bitwise AND

  `4'h5`                  `OR`                    Bitwise OR

  `4'h6`                  `XOR`                   Bitwise XOR

  `4'h7`                  `CMP`                   Compares registers by
                                                  subtraction and updates
                                                  selected flags

  `4'h8`                  `JMP`                   Unconditional jump

  `4'h9`                  `JZ`                    Jump if zero flag is
                                                  set

  `4'hA`                  `JNZ`                   Jump if zero flag is
                                                  clear

  `4'hB`                  `PUSH`                  Writes a selected
                                                  register to the stack

  `4'hC`                  `POP`                   Reads a stack word into
                                                  a selected register

  `4'hF`                  `HLT`                   Enters a repeated
                                                  execute-state behavior
                                                  in the current RTL
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 7. FSM Architecture

The processor uses a five-state FSM.

  State        Encoding Main operation
  ---------- ---------- -------------------------------------------------
  `FETCH`        `3'd0` Places `IP` on the memory address bus
  `DECODE`       `3'd1` Captures `mem_rdata` into `IR`
  `EXEC`         `3'd2` Decodes the opcode and performs the instruction
  `MEM_RD`       `3'd3` Captures memory data for a `POP`
  `MEM_WR`       `3'd4` Completes a `PUSH` write cycle

### State transition flow

``` text
       +-------+
       | FETCH |
       +---+---+
           |
           v
      +---------+
      | DECODE  |
      +----+----+
           |
           v
       +-------+
       | EXEC  |
       +---+---+
           |
      +----+-------------------+
      |                        |
      | normal instruction     | POP
      v                        v
   +-------+               +--------+
   | FETCH |               | MEM_RD |
   +-------+               +---+----+
                               |
                               v
                            +-------+
                            | FETCH |
                            +-------+

   PUSH path:
       EXEC -> MEM_WR -> FETCH
```

### State operation details

**1. FETCH**

-   Deasserts `mem_we`.
-   Places the current `IP` value on `mem_addr`.
-   Moves to `DECODE`.

**2. DECODE**

-   Copies `mem_rdata` into `IR`.
-   Moves to `EXEC`.

**3. EXEC**

-   Checks `IR[15:12]`.
-   Performs the selected arithmetic, logical, branch, or stack
    operation.
-   Most ordinary instructions increment `IP` and return to `FETCH`.
-   `PUSH` moves to `MEM_WR`; `POP` moves to `MEM_RD`.

**4. MEM_WR**

-   Deasserts `mem_we`.
-   Returns to `FETCH`.

**5. MEM_RD**

-   Copies `mem_rdata` into the register selected by `IR[11:9]`.
-   Increments `SP` and `IP`.
-   Returns to `FETCH`.

------------------------------------------------------------------------

## 8. Instruction Operation

### 8.1 NOP

`NOP` does not modify a general-purpose register. It increments `IP` and
returns to `FETCH`.

### 8.2 MOV

Copies the selected source register into the selected destination
register.

Conceptually:

``` text
DEST = SOURCE
```

Example: `MOV AX, BX` copies the contents of `BX` into `AX`.

### 8.3 ADD

Adds the selected source register to the selected destination register.

``` text
DEST = DEST + SOURCE
```

The current RTL updates `ZF` and `SF` from the result.

### 8.4 SUB

Subtracts the selected source register from the selected destination
register.

``` text
DEST = DEST - SOURCE
```

The current RTL updates `ZF` and `SF` from the result.

### 8.5 AND, OR, XOR

These instructions perform bitwise logical operations on the destination
and source registers.

``` text
AND: DEST = DEST & SOURCE
OR:  DEST = DEST | SOURCE
XOR: DEST = DEST ^ SOURCE
```

The current implementation does not update status flags for these
logical operations.

### 8.6 CMP

Subtracts the source value from the destination value for flag
calculation, without writing the subtraction result into the destination
register.

``` text
TEMP = DEST - SOURCE
ZF   = (TEMP == 0)
SF   = TEMP[15]
```

### 8.7 JMP, JZ, JNZ

The jump target is formed from the 12-bit field `IR[11:0]`.

``` text
JMP: IP = {4'b0000, IR[11:0]}
JZ:  if (ZF)  IP = {4'b0000, IR[11:0]}
JNZ: if (!ZF) IP = {4'b0000, IR[11:0]}
```

If a conditional jump is not taken, `IP` is incremented by one.

### 8.8 PUSH

The current implementation decrements `SP`, places the new stack address
on `mem_addr`, places the selected source register on `mem_wdata`, and
asserts `mem_we`.

``` text
SP        = SP - 1
mem_addr  = SP - 1
mem_wdata = SOURCE
mem_we    = 1
```

It then enters `MEM_WR`, where `mem_we` is deasserted.

### 8.9 POP

The current implementation places `SP` on `mem_addr` and enters
`MEM_RD`. In `MEM_RD`, it loads `mem_rdata` into the register selected
by `IR[11:9]`, increments `SP`, increments `IP`, and returns to `FETCH`.

------------------------------------------------------------------------

## 9. Reset Operation

The reset is synchronous and active-high because it is checked inside
the `posedge clk` process.

When `reset` is asserted at a rising clock edge:

-   `AX`, `BX`, `CX`, `DX`, `BP`, `SI`, and `DI` become zero.
-   `SP` becomes `16'hFFFE`.
-   `IP` and `IR` become zero.
-   `ZF`, `CF`, `SF`, and `OF` become zero.
-   Memory outputs are cleared.
-   FSM state becomes `FETCH`.

------------------------------------------------------------------------

## 10. Example Instruction Encodings

The following examples show how the custom instruction fields are
arranged. They are illustrative encodings based on the RTL field
definitions.

### Example 1: MOV AX, BX

-   Opcode: `0001`
-   Destination AX: `000`
-   Source BX: `001`

``` text
0001_000_000000_001
```

### Example 2: ADD AX, BX

-   Opcode: `0010`
-   Destination AX: `000`
-   Source BX: `001`

``` text
0010_000_000000_001
```

### Example 3: JMP to address 12

-   Opcode: `1000`
-   Target field: `000000001100`

``` text
1000_000000001100
```

The jump target is loaded into `IP` as a zero-extended 16-bit value.

------------------------------------------------------------------------

## 11. Suggested Simulation Setup

The supplied RTL is a CPU module only. A complete simulation should also
provide a memory model and a testbench.

### Required simulation components

1.  `x86_cpu.v` -- processor RTL.
2.  `memory.v` -- instruction/data memory model connected to `mem_addr`,
    `mem_wdata`, `mem_we`, and `mem_rdata`.
3.  `x86_cpu_tb.v` -- testbench to generate clock and reset, load
    program words into memory, and check register/memory behavior.

### Example compile command using Icarus Verilog

``` bash
iverilog -g2012 -o cpu_sim x86_cpu.v memory.v x86_cpu_tb.v
vvp cpu_sim
```

To generate a VCD waveform, add `$dumpfile` and `$dumpvars` in the
testbench:

``` verilog
initial begin
    $dumpfile("x86_cpu.vcd");
    $dumpvars(0, x86_cpu_tb);
end
```

Open the waveform with GTKWave:

``` bash
gtkwave x86_cpu.vcd
```

These commands are a suggested workflow; they have not been run against
the supplied RTL.

------------------------------------------------------------------------

## 12. Important RTL Limitations and Verification Notes

The following points should be considered before treating this design as
a complete or fully x86-compatible processor.

1.  **Not x86 compatible:** The design implements a custom instruction
    encoding and a small subset of operations. It does not implement the
    full x86 ISA, byte addressing, prefixes, interrupts, or
    x86-compatible execution behavior.

2.  **Memory timing assumption:** There is no `mem_ready` or wait-state
    input. The design assumes memory data is available in time for the
    `DECODE` or `MEM_RD` capture edge. A synchronous block RAM may need
    an extra wait state.

3.  **HLT behavior:** The `HLT` branch assigns `state <= EXEC`. The
    processor therefore remains in `EXEC` and repeatedly processes the
    same halt instruction. A dedicated `HALT` state would make the stop
    behavior explicit.

4.  **POP when destination is SP:** In `MEM_RD`, the selected
    destination register is assigned `mem_rdata`, but `SP <= SP + 1` is
    also assigned later in the same clocked block. If the destination
    encoding selects `SP`, the later nonblocking assignment takes
    priority. The loaded memory value will not become the final `SP`
    value.

5.  **Flags are incomplete:** `CF` and `OF` are reset but not
    calculated. `ZF` and `SF` are updated only by `ADD`, `SUB`, and
    `CMP`. Logical operations do not currently update flags.

6.  **Arithmetic width:** `result` is 16 bits, so carry-out from
    addition and borrow information from subtraction are not retained.
    Wider intermediate arithmetic is needed to calculate carry/borrow
    correctly.

7.  **Unused instruction bits:** `IR[8:3]` are not used by the current
    instruction implementation.

8.  **No invalid-instruction exception:** Unrecognized opcodes follow
    the default path, incrementing `IP` and returning to `FETCH`.

9.  **No memory protection or bounds checking:** The CPU can generate
    any 16-bit memory address. The memory system must define behavior
    for invalid or unmapped addresses.

10. **No verified test results included:** No testbench, memory
    implementation, simulation log, or synthesis report was supplied
    with this RTL. Functional correctness and synthesis results
    therefore remain to be verified.

------------------------------------------------------------------------

## 13. Recommended Improvements

  -----------------------------------------------------------------------
  Area                                Suggested improvement
  ----------------------------------- -----------------------------------
  FSM                                 Add a dedicated `HALT` state

  Memory interface                    Add `mem_valid` / `mem_ready` or an
                                      equivalent wait-state protocol

  ALU                                 Use a dedicated combinational ALU
                                      block

  Flags                               Implement carry, borrow, and signed
                                      overflow calculations

  Register writes                     Centralize destination-register
                                      write control

  Stack                               Define stack direction, address
                                      units, and exact PUSH/POP timing

  Verification                        Create directed tests for every
                                      opcode and corner cases

  Testbench                           Add assertions and self-checking
                                      expected results

  Documentation                       Document the custom instruction
                                      encoding and memory timing contract
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 14. Conclusion

This project is a useful educational starting point for understanding a
processor's basic instruction cycle and control logic. It demonstrates
instruction fetching, decoding, register selection, arithmetic and
logical operations, conditional branching, and simple stack access using
a finite-state machine.

The current RTL should be treated as a **small educational 16-bit CPU
prototype**, not as a complete x86 processor. The memory timing
contract, halt behavior, flag logic, stack corner cases, and
verification environment should be improved before relying on it for
more advanced use.
