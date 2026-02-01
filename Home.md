<html><head></head><body><h1>RISC-V Single-Cycle Processor — Wiki</h1>
<p>A 32-bit single-cycle RISC-V processor implemented in Verilog. Supports a subset of the RV32I ISA including R-type, I-type, S-type, B-type, U-type, and J-type instructions.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="#project-structure">Project Structure</a></li>
<li><a href="#architecture-overview">Architecture Overview</a></li>
<li><a href="#datapath-signal-flow">Datapath Signal Flow</a></li>
<li><a href="#module-reference">Module Reference</a>
<ul>
<li><a href="#top-level--top_riscv">Top Level — <code>top_riscv</code></a></li>
<li><a href="#program-counter--program_counter">Program Counter — <code>program_counter</code></a></li>
<li><a href="#pc-logic--pc_logic">PC Logic — <code>pc_logic</code></a></li>
<li><a href="#instruction-memory--instruction_memory">Instruction Memory — <code>instruction_memory</code></a></li>
<li><a href="#control-unit--control_signal">Control Unit — <code>control_signal</code></a></li>
<li><a href="#register-file--register_file">Register File — <code>register_file</code></a></li>
<li><a href="#immediate-generator--immediate_generator">Immediate Generator — <code>immediate_generator</code></a></li>
<li><a href="#alu--alu">ALU — <code>ALU</code></a></li>
<li><a href="#branch-unit--branch_unit">Branch Unit — <code>branch_unit</code></a></li>
<li><a href="#data-memory--data_memory">Data Memory — <code>data_memory</code></a></li>
</ul>
</li>
<li><a href="#supported-instructions">Supported Instructions</a></li>
<li><a href="#control-signal-encoding">Control Signal Encoding</a></li>
<li><a href="#known-bugs-and-fixes">Known Bugs and Fixes</a></li>
<li><a href="#how-to-simulate">How to Simulate</a></li>
</ol>
<hr>
<h2>Project Structure</h2>
<pre><code>.
├── Top_risc-v_processor.v      # Top-level module, wires everything together
├── Program_counter.v           # PC register (clocked)
├── PC_logic.v                  # Next-PC mux logic (combinational)
├── Instruction_memory.v        # ROM, loads from .hex file
├── control_signal.v            # Opcode decoder → control signals
├── Register_file.v             # 32×32 register bank
├── immediate_genetator.v       # Sign-extends immediates per format
├── ALU.v                       # 32-bit arithmetic/logic unit
├── branch_unit.v               # Branch condition evaluator
├── data_memory.v               # Read/write data RAM
├── instruction.hex             # Flat hex encoding of the test program
└── instruction_assembly.s      # Corresponding assembly source
</code></pre>
<hr>
<h2>Architecture Overview</h2>
<pre><code>                        ┌─────────────┐
          ┌────────────►│  Instruction │
          │             │   Memory     │──► instruction[31:0]
          │             └─────────────┘            │
          │                                        ▼
     ┌────┴────┐     ┌────────────┐    ┌──────────────────┐
     │   PC    │     │  Immediate │    │   Control Unit   │
     │ register│     │ Generator  │◄───│  (control_signal)│◄──┐
     └────┬────┘     └─────┬──────┘    └──────────────────┘   │
          │                │ imm                │               │
          ▼                ▼                    ▼               │
     ┌─────────┐    ┌────────────┐     ┌──────────────┐        │
     │ PC Logic│    │ Register   │     │  ALU src mux │        │
     │         │◄───│   File     │────►│  (alu_src)   │        │
     └─────────┘    └────────────┘     └──────┬───────┘        │
                           │                   ▼                │
                           │            ┌──────────┐            │
                           │            │   ALU    │            │
                           │            └────┬─────┘            │
                           │                 │ alu_result       │
                           ▼                 ▼                  │
                    ┌─────────────┐   ┌─────────────┐           │
                    │ Branch Unit │   │ Data Memory │           │
                    └──────┬──────┘   └──────┬──────┘           │
                           │                 │                  │
                           ▼                 ▼                  │
                    branch_taken      ┌────────────┐            │
                                      │ Write-back │────────────┘
                                      │   Mux      │
                                      └────────────┘
</code></pre>
<p>All logic except the PC register and data memory write is combinational — everything settles within one clock cycle.</p>
<hr>
<h2>Datapath Signal Flow</h2>

Stage | What Happens
-- | --
Fetch | PC feeds instruction_memory. Instruction is available combinationally.
Decode | Instruction fields (opcode, rs1, rs2, rd, func3, func7) are extracted by simple bit-slicing in the top module. control_signal decodes them into control signals. register_file reads rs1 and rs2 simultaneously. immediate_generator sign-extends the immediate.
Execute | alu_src mux picks register value or immediate as operand B. ALU computes result. branch_unit evaluates the branch condition in parallel.
Memory | If memory_write is set, ALU result is the address and rs2 value is written. If memory_read is set, the word at that address is read out.
Write-back | The write-back mux selects: pc_plus4 (for JAL/JALR return address), memory_read_data (for loads), or alu_result (default). Result is written to rd if reg_write is asserted.
Next PC | pc_logic selects the next PC: sequential (PC+4), branch (PC+imm if taken), JAL (PC+imm), or JALR (alu_result with bit 0 cleared).


<hr>
<h2>Known Bugs and Fixes</h2>
<h3>Bug 1 — B-type immediate produces 33 bits (Critical)</h3>
<p><strong>File:</strong> <code>immediate_genetator.v</code><br>
<strong>Impact:</strong> All branch instructions compute wrong target addresses. The extra bit silently truncates and shifts the sign-extension, corrupting the offset.</p>
<p>The B-type case includes <code>instruction[31]</code> both inside the sign-extension replication (<code>{20{instruction[31]}}</code>) and again as an explicit bit. This totals 33 bits assigned into a 32-bit register.</p>
<pre><code class="language-verilog">// ❌ BUGGY — 33 bits total (20 + 1 + 1 + 6 + 4 + 1)
imm_out = {{20{instruction[31]}}, instruction[31], instruction[7],
            instruction[30:25], instruction[11:8], 1'b0};

// ✅ FIXED — 32 bits total (20 + 1 + 6 + 4 + 1)
imm_out = {{20{instruction[31]}}, instruction[7],
            instruction[30:25], instruction[11:8], 1'b0};
</code></pre>
<hr>
<h3>Bug 2 — SLTU / SLTIU not decoded (Medium)</h3>
<p><strong>File:</strong> <code>control_signal.v</code><br>
<strong>Impact:</strong> Any <code>sltu</code> or <code>sltiu</code> instruction silently executes as <code>add</code> (the default fallthrough).</p>
<p>The R-type and I-type <code>func3</code> case statements are both missing the <code>3'b011</code> entry for SLTU/SLTIU. The ALU already implements <code>alu_SLTU</code>; only the decoder is missing.</p>
<pre><code class="language-verilog">// Add this case to BOTH the R-type and I-type func3 blocks:
3'b011 : alu_opcode = alu_SLTU;
</code></pre>
<hr>
<h3>Bug 3 — <code>sw</code> offset mismatch between assembly and hex (Medium)</h3>
<p><strong>Files:</strong> <code>instruction_assembly.s</code>, <code>instruction.hex</code><br>
<strong>Impact:</strong> The store writes to the wrong address. One of the two files is wrong.</p>
<p>The assembly comment says <code>sw x20, 0(x22)</code> (offset 0), but the hex encoding <code>014b2023</code> decodes to <code>sw x20, 20(x22)</code> (offset 20). Decide which offset is correct and update the other file to match.</p>
<pre><code># If offset 0 is intended, re-assemble or replace the hex line with:
0140a023    # sw x20, 0(x21)  — example, re-encode with your assembler

# If offset 20 is intended, fix the assembly comment:
sw x20, 20(x22)
</code></pre>
<hr>
<h3>Bug 4 — Hex file path mismatch (Low — simulation will fail to load program)</h3>
<p><strong>File:</strong> <code>Instruction_memory.v</code><br>
<strong>Impact:</strong> <code>$readmemh</code> fails silently or with an error; memory stays filled with NOPs.</p>
<p>The parameter points to <code>"hex/instruction.hex"</code> but the file is provided as <code>instruction.hex</code> at the project root.</p>
<pre><code class="language-verilog">// ❌ Points to nonexistent subdirectory
parameter HEX_FILE = "hex/instruction.hex";

// ✅ Points to project root
parameter HEX_FILE = "instruction.hex";
</code></pre>
<p>Alternatively, create a <code>hex/</code> directory and move <code>instruction.hex</code> into it.</p>
<hr>
<h2>How to Simulate</h2>
<ol>
<li>Place all <code>.v</code> files and <code>instruction.hex</code> in the same directory (or follow the path convention in <code>Instruction_memory.v</code>).</li>
<li>Write a simple testbench that instantiates <code>top_riscv</code>, drives <code>clk</code> and <code>reset</code>, and runs for enough cycles:</li>
</ol>
<pre><code class="language-verilog">module tb;
    reg clk, reset;

    top_riscv dut (
        .clk(clk),
        .reset(reset)
    );

    initial begin
        clk = 0;
        reset = 1;
        #10;
        reset = 0;
        #1000;
        $finish;
    end

    always #5 clk = ~clk;
endmodule
</code></pre>
<ol start="3">
<li>Compile and run with any Verilog simulator (ModelSim, Vivado, Icarus Verilog, etc.):</li>
</ol>
<pre><code class="language-bash"># Icarus Verilog example
iverilog -o sim tb.v Top_risc-v_processor.v Program_counter.v PC_logic.v \
    Instruction_memory.v control_signal.v Register_file.v \
    immediate_genetator.v ALU.v branch_unit.v data_memory.v
./sim
</code></pre>
<ol start="4">
<li>Add <code>$monitor</code> or <code>$display</code> statements in the testbench to observe register and memory values during execution.</li>
</ol></body></html># RISC-V Single-Cycle Processor — Wiki

A 32-bit single-cycle RISC-V processor implemented in Verilog. Supports a subset of the RV32I ISA including R-type, I-type, S-type, B-type, U-type, and J-type instructions.

---

## Table of Contents

1. [[Project Structure](https://github.com/rahul-shahtp/Single-cycle-RISC-V/wiki/_new#project-structure)](#project-structure)
2. [[Architecture Overview](https://github.com/rahul-shahtp/Single-cycle-RISC-V/wiki/_new#architecture-overview)](#architecture-overview)
3. [[Datapath Signal Flow](https://github.com/rahul-shahtp/Single-cycle-RISC-V/wiki/_new#datapath-signal-flow)](#datapath-signal-flow)
4. [[Module Reference](https://github.com/rahul-shahtp/Single-cycle-RISC-V/wiki/_new#module-reference)](#module-reference)
   - [Top Level — `top_riscv`](#top-level--top_riscv)
   - [Program Counter — `program_counter`](#program-counter--program_counter)
   - [PC Logic — `pc_logic`](#pc-logic--pc_logic)
   - [Instruction Memory — `instruction_memory`](#instruction-memory--instruction_memory)
   - [Control Unit — `control_signal`](#control-unit--control_signal)
   - [Register File — `register_file`](#register-file--register_file)
   - [Immediate Generator — `immediate_generator`](#immediate-generator--immediate_generator)
   - [ALU — `ALU`](#alu--alu)
   - [Branch Unit — `branch_unit`](#branch-unit--branch_unit)
   - [Data Memory — `data_memory`](#data-memory--data_memory)
5. [[Supported Instructions](https://github.com/rahul-shahtp/Single-cycle-RISC-V/wiki/_new#supported-instructions)](#supported-instructions)
6. [[Control Signal Encoding](https://github.com/rahul-shahtp/Single-cycle-RISC-V/wiki/_new#control-signal-encoding)](#control-signal-encoding)
7. [[Known Bugs and Fixes](https://github.com/rahul-shahtp/Single-cycle-RISC-V/wiki/_new#known-bugs-and-fixes)](#known-bugs-and-fixes)
8. [[How to Simulate](https://github.com/rahul-shahtp/Single-cycle-RISC-V/wiki/_new#how-to-simulate)](#how-to-simulate)

---

## Project Structure

```
.
├── Top_risc-v_processor.v      # Top-level module, wires everything together
├── Program_counter.v           # PC register (clocked)
├── PC_logic.v                  # Next-PC mux logic (combinational)
├── Instruction_memory.v        # ROM, loads from .hex file
├── control_signal.v            # Opcode decoder → control signals
├── Register_file.v             # 32×32 register bank
├── immediate_genetator.v       # Sign-extends immediates per format
├── ALU.v                       # 32-bit arithmetic/logic unit
├── branch_unit.v               # Branch condition evaluator
├── data_memory.v               # Read/write data RAM
├── instruction.hex             # Flat hex encoding of the test program
└── instruction_assembly.s      # Corresponding assembly source
```

---

## Architecture Overview

```
                        ┌─────────────┐
          ┌────────────►│  Instruction│
          │             │   Memory    │──► instruction[31:0]
          │             └─────────────┘            │
          │                                        ▼
     ┌────┴────┐     ┌────────────┐    ┌──────────────────┐
     │   PC    │     │  Immediate │    │   Control Unit   │
     │ register│     │ Generator  │◄───│  (control_signal)│◄──┐
     └────┬────┘     └─────┬──────┘    └──────────────────┘   │
          │                │ imm                │             │
          ▼                ▼                    ▼             │
     ┌─────────┐    ┌────────────┐     ┌──────────────┐       │
     │ PC Logic│    │ Register   │     │  ALU src mux │       │
     │         │◄───│   File     │────►│  (alu_src)   │       │
     └─────────┘    └────────────┘     └──────┬───────┘       │
                           │                   ▼              │
                           │            ┌──────────┐          │
                           │            │   ALU    │          │
                           │            └────┬─────┘          │
                           │                 │ alu_result     │
                           ▼                 ▼                │
                    ┌─────────────┐   ┌─────────────┐         │
                    │ Branch Unit │   │ Data Memory │         │
                    └──────┬──────┘   └──────┬──────┘         │
                           │                 │                │
                           ▼                 ▼                │
                    branch_taken      ┌────────────┐          │
                                      │ Write-back │──────────┘
                                      │   Mux      │
                                      └────────────┘
```

All logic except the PC register and data memory write is combinational — everything settles within one clock cycle.

---

## Datapath Signal Flow

| Stage | What Happens |
|---|---|
| **Fetch** | PC feeds `instruction_memory`. Instruction is available combinationally. |
| **Decode** | Instruction fields (opcode, rs1, rs2, rd, func3, func7) are extracted by simple bit-slicing in the top module. `control_signal` decodes them into control signals. `register_file` reads rs1 and rs2 simultaneously. `immediate_generator` sign-extends the immediate. |
| **Execute** | `alu_src` mux picks register value or immediate as operand B. ALU computes result. `branch_unit` evaluates the branch condition in parallel. |
| **Memory** | If `memory_write` is set, ALU result is the address and rs2 value is written. If `memory_read` is set, the word at that address is read out. |
| **Write-back** | The write-back mux selects: `pc_plus4` (for JAL/JALR return address), `memory_read_data` (for loads), or `alu_result` (default). Result is written to rd if `reg_write` is asserted. |
| **Next PC** | `pc_logic` selects the next PC: sequential (`PC+4`), branch (`PC+imm` if taken), JAL (`PC+imm`), or JALR (`alu_result` with bit 0 cleared). |

---

## Module Reference

### Top Level — `top_riscv`

**File:** `Top_risc-v_processor.v`

The top module instantiates every other module and connects them with `wire` signals. It also contains the three inline combinational muxes:

| Mux | Select | Description |
|---|---|---|
| `alu_operand_b` | `alu_src` | `1` → immediate, `0` → `read_data2` |
| `write_data` | `jump`, `memory_to_reg` | Priority: jump return addr → load data → ALU result |
| Instruction field extraction | — | `opcode`, `rd`, `func3`, `rs1`, `rs2`, `func7` sliced directly from `instruction` |

---

### Program Counter — `program_counter`

**File:** `Program_counter.v`

A single 32-bit register. Loads `pc_next` on every rising clock edge. Resets to `0x00000000` on asynchronous active-high reset.

| Port | Direction | Width | Description |
|---|---|---|---|
| `clk` | In | 1 | Clock |
| `reset` | In | 1 | Asynchronous reset |
| `pc_next` | In | 32 | Value computed by `pc_logic` |
| `pc_current` | Out | 32 | Current instruction address |

---

### PC Logic — `pc_logic`

**File:** `PC_logic.v`

Combinational mux that decides the next PC value based on the 2-bit `pc_src` control signal.

| `pc_src` | Encoding | Next PC |
|---|---|---|
| `pc_plus4` | `2'b00` | `pc_current + 4` |
| `pc_branch` | `2'b01` | `pc_current + imm` if `branch_taken`, else `pc_current + 4` |
| `pc_JAL` | `2'b10` | `pc_current + imm` |
| `pc_JALR` | `2'b11` | `{alu_result[31:1], 1'b0}` (bit 0 forced to 0 per spec) |

---

### Instruction Memory — `instruction_memory`

**File:** `Instruction_memory.v`

A 1024-word ROM array. Initialized at simulation start: first filled entirely with NOPs (`0x00000013 = addi x0, x0, 0`), then overwritten by `$readmemh` from the hex file. Read is combinational — address bits `[9:2]` select the word (ignoring the lower 2 byte-offset bits).

| Port | Direction | Width | Description |
|---|---|---|---|
| `address` | In | 32 | Byte address from PC |
| `instruction` | Out | 32 | Fetched 32-bit instruction |

> **Note:** The default hex file path is `"hex/instruction.hex"`. Make sure your file lives in that subdirectory relative to the simulator working directory, or change the `HEX_FILE` parameter.

---

### Control Unit — `control_signal`

**File:** `control_signal.v`

Purely combinational decoder. Takes `opcode`, `func3`, and `func7` and asserts the correct control signals for every supported instruction.

**Outputs:**

| Signal | Width | Purpose |
|---|---|---|
| `reg_write` | 1 | Enable write to register file |
| `memory_read` | 1 | Enable data memory read |
| `memory_write` | 1 | Enable data memory write |
| `memory_to_reg` | 1 | Select memory data (vs ALU result) for write-back |
| `alu_src` | 1 | Select immediate (vs rs2) as ALU operand B |
| `branch` | 1 | Tells branch unit to evaluate condition |
| `jump` | 1 | Asserted for JAL and JALR |
| `alu_opcode` | 4 | Selects ALU operation |
| `pc_src` | 2 | Selects next-PC source |

**Opcode decoding table:**

| Instruction Type | Opcode | Key Signals |
|---|---|---|
| R-type | `0110011` | `reg_write=1`, `alu_src=0`, `alu_opcode` from func3/func7 |
| I-type (ALU) | `0010011` | `reg_write=1`, `alu_src=1`, `alu_opcode` from func3 |
| Load (LW) | `0000011` | `reg_write=1`, `memory_read=1`, `memory_to_reg=1`, `alu_src=1` |
| Store (SW) | `0100011` | `memory_write=1`, `alu_src=1` |
| Branch | `1100011` | `branch=1`, `pc_src=pc_branch` |
| JAL | `1101111` | `reg_write=1`, `jump=1`, `pc_src=pc_JAL` |
| JALR | `1100111` | `reg_write=1`, `jump=1`, `alu_src=1`, `pc_src=pc_JALR` |
| LUI | `0110111` | `reg_write=1`, `alu_src=1`, `alu_opcode=add` |

---

### Register File — `register_file`

**File:** `Register_file.v`

32 registers, each 32 bits. Two independent combinational read ports and one synchronous (clocked) write port.

- **x0 is hardwired to zero:** both read ports return `0` when the address is `5'b00000`, and writes to x0 are silently ignored.
- All registers reset to `0` on active-high reset.

| Port | Direction | Width | Description |
|---|---|---|---|
| `clk` | In | 1 | Clock |
| `reset` | In | 1 | Asynchronous reset |
| `reg_write` | In | 1 | Write enable |
| `read_reg1` | In | 5 | rs1 address |
| `read_reg2` | In | 5 | rs2 address |
| `write_reg` | In | 5 | rd address |
| `write_data` | In | 32 | Data to write |
| `read_data1` | Out | 32 | Value of rs1 |
| `read_data2` | Out | 32 | Value of rs2 |

---

### Immediate Generator — `immediate_generator`

**File:** `immediate_genetator.v`

Extracts and sign-extends the immediate value from the instruction based on its format. All outputs are 32 bits.

| Format | Opcode(s) | Bit Fields Concatenated | Result |
|---|---|---|---|
| I-type | `0010011`, `0000011`, `1100111` | `inst[31:20]` sign-extended to 32 bits | 12-bit signed immediate |
| S-type | `0100011` | `inst[31:25]` ∥ `inst[11:7]`, sign-extended | 12-bit signed offset |
| B-type | `1100011` | `inst[7]` ∥ `inst[30:25]` ∥ `inst[11:8]` ∥ `1'b0`, sign-extended | 13-bit signed offset (LSB always 0) |
| U-type | `0110111` | `inst[31:12]` ∥ `12'b0` | Upper 20 bits, lower 12 zeroed |
| J-type | `1101111` | `inst[19:12]` ∥ `inst[20]` ∥ `inst[30:21]` ∥ `1'b0`, sign-extended | 21-bit signed offset (LSB always 0) |

---

### ALU — `ALU`

**File:** `ALU.v`

Fully combinational. Operates on two 32-bit operands and produces a 32-bit result plus a zero flag.

| `alu_opcode` | Encoding | Operation |
|---|---|---|
| `alu_add` | `4'b0000` | `A + B` |
| `alu_sub` | `4'b0001` | `A - B` |
| `alu_and` | `4'b0010` | `A & B` |
| `alu_or` | `4'b0011` | `A \| B` |
| `alu_xor` | `4'b0100` | `A ^ B` |
| `alu_SLT` | `4'b0101` | `1` if `$signed(A) < $signed(B)`, else `0` |
| `alu_SLTU` | `4'b0110` | `1` if `A < B` (unsigned), else `0` |

`zero_flag` is asserted whenever `alu_result == 0`. (Not actively used by the current design — branch conditions are evaluated independently by the branch unit.)

---

### Branch Unit — `branch_unit`

**File:** `branch_unit.v`

Compares `operand_a` (rs1) and `operand_b` (rs2) and sets `branch_taken` based on `func3`, but only when the `branch` control signal is high.

| func3 | Mnemonic | Condition |
|---|---|---|
| `3'b000` | BEQ | `A == B` |
| `3'b001` | BNE | `A != B` |
| `3'b100` | BLT | `$signed(A) < $signed(B)` |
| `3'b101` | BGE | `$signed(A) >= $signed(B)` |

> BLTU and BGEU are not implemented.

---

### Data Memory — `data_memory`

**File:** `data_memory.v`

1024-word synchronous-write, combinational-read RAM.

- **Read:** Combinational. Returns `memory[address[11:2]]` when `memory_read` is high, otherwise `0`.
- **Write:** Synchronous. On rising clock edge, if `memory_write` is high, writes `write_data` to `memory[address[11:2]]`.
- Address bits `[1:0]` are ignored (word-aligned access only).

| Port | Direction | Width | Description |
|---|---|---|---|
| `clk` | In | 1 | Clock |
| `memory_read` | In | 1 | Read enable |
| `memory_write` | In | 1 | Write enable |
| `address` | In | 32 | Byte address (only bits [11:2] used) |
| `write_data` | In | 32 | Data to store |
| `read_data` | Out | 32 | Loaded data |

---

## Supported Instructions

| Category | Instructions |
|---|---|
| R-type | `add`, `sub`, `and`, `or`, `xor`, `slt` |
| I-type (ALU) | `addi`, `andi`, `ori`, `xori`, `slti` |
| Load | `lw` |
| Store | `sw` |
| Branch | `beq`, `bne`, `blt`, `bge` |
| Jump | `jal`, `jalr` |
| Upper Immediate | `lui` |

**Not supported:** `sltu`, `sltiu`, `sll`, `srl`, `sra`, `slli`, `srli`, `srai`, `lb`, `lh`, `lbu`, `lhu`, `sb`, `sh`, `bltu`, `bgeu`, `auipc`, `ecall`, `ebreak`, and all other RV32I instructions.

---

## Control Signal Encoding

### ALU Opcode Map

| Mnemonic | Binary | Operation |
|---|---|---|
| `alu_add` | `0000` | Addition |
| `alu_sub` | `0001` | Subtraction |
| `alu_and` | `0010` | Bitwise AND |
| `alu_or` | `0011` | Bitwise OR |
| `alu_xor` | `0100` | Bitwise XOR |
| `alu_SLT` | `0101` | Set less than (signed) |
| `alu_SLTU` | `0110` | Set less than (unsigned) |

### PC Source Map

| Mnemonic | Binary | Next PC |
|---|---|---|
| `pc_plus4` | `00` | Sequential |
| `pc_branch` | `01` | Conditional branch |
| `pc_JAL` | `10` | JAL (PC-relative) |
| `pc_JALR` | `11` | JALR (register indirect) |

---

## Known Bugs and Fixes

### Bug 1 — B-type immediate produces 33 bits (Critical)

**File:** `immediate_genetator.v`  
**Impact:** All branch instructions compute wrong target addresses. The extra bit silently truncates and shifts the sign-extension, corrupting the offset.

The B-type case includes `instruction[31]` both inside the sign-extension replication (`{20{instruction[31]}}`) and again as an explicit bit. This totals 33 bits assigned into a 32-bit register.

```verilog
// ❌ BUGGY — 33 bits total (20 + 1 + 1 + 6 + 4 + 1)
imm_out = {{20{instruction[31]}}, instruction[31], instruction[7],
            instruction[30:25], instruction[11:8], 1'b0};

// ✅ FIXED — 32 bits total (20 + 1 + 6 + 4 + 1)
imm_out = {{20{instruction[31]}}, instruction[7],
            instruction[30:25], instruction[11:8], 1'b0};
```

---

### Bug 2 — SLTU / SLTIU not decoded (Medium)

**File:** `control_signal.v`  
**Impact:** Any `sltu` or `sltiu` instruction silently executes as `add` (the default fallthrough).

The R-type and I-type `func3` case statements are both missing the `3'b011` entry for SLTU/SLTIU. The ALU already implements `alu_SLTU`; only the decoder is missing.

```verilog
// Add this case to BOTH the R-type and I-type func3 blocks:
3'b011 : alu_opcode = alu_SLTU;
```

---

### Bug 3 — `sw` offset mismatch between assembly and hex (Medium)

**Files:** `instruction_assembly.s`, `instruction.hex`  
**Impact:** The store writes to the wrong address. One of the two files is wrong.

The assembly comment says `sw x20, 0(x22)` (offset 0), but the hex encoding `014b2023` decodes to `sw x20, 20(x22)` (offset 20). Decide which offset is correct and update the other file to match.

```
# If offset 0 is intended, re-assemble or replace the hex line with:
0140a023    # sw x20, 0(x21)  — example, re-encode with your assembler

# If offset 20 is intended, fix the assembly comment:
sw x20, 20(x22)
```

---

### Bug 4 — Hex file path mismatch (Low — simulation will fail to load program)

**File:** `Instruction_memory.v`  
**Impact:** `$readmemh` fails silently or with an error; memory stays filled with NOPs.

The parameter points to `"hex/instruction.hex"` but the file is provided as `instruction.hex` at the project root.

```verilog
// ❌ Points to nonexistent subdirectory
parameter HEX_FILE = "hex/instruction.hex";

// ✅ Points to project root
parameter HEX_FILE = "instruction.hex";
```

Alternatively, create a `hex/` directory and move `instruction.hex` into it.

---

## How to Simulate

1. Place all `.v` files and `instruction.hex` in the same directory (or follow the path convention in `Instruction_memory.v`).
2. Write a simple testbench that instantiates `top_riscv`, drives `clk` and `reset`, and runs for enough cycles:

```verilog
module tb;
    reg clk, reset;

    top_riscv dut (
        .clk(clk),
        .reset(reset)
    );

    initial begin
        clk = 0;
        reset = 1;
        #10;
        reset = 0;
        #1000;
        $finish;
    end

    always #5 clk = ~clk;
endmodule
```

3. Compile and run with any Verilog simulator (ModelSim, Vivado, Icarus Verilog, etc.):

```bash
# Icarus Verilog example
iverilog -o sim tb.v Top_risc-v_processor.v Program_counter.v PC_logic.v \
    Instruction_memory.v control_signal.v Register_file.v \
    immediate_genetator.v ALU.v branch_unit.v data_memory.v
./sim
```

4. Add `$monitor` or `$display` statements in the testbench to observe register and memory values during execution.