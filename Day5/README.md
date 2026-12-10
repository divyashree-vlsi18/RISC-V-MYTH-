# Day 5: Complete Pipelined RISC-V CPU Microarchitecture

[← Back to Main Repository](../README.md) | [← Day 4](../Day4/README.md)

---

## 📌 Topics Covered
1. [Pipelining the CPU (Hazards & 3-Cycle CPU)](#1-pipelining-the-cpu-hazards--3-cycle-cpu)
2. [Solutions to Pipeline Hazards (Register Bypass & Branch Redirect)](#2-solutions-to-pipeline-hazards-register-bypass--branch-redirect)
3. [Load/Store Instructions & Final RV32I CPU](#3-loadstore-instructions--final-rv32i-cpu)

---

## 1. Pipelining the CPU (Hazards & 3-Cycle CPU)

### Waterfall Logic Diagram

<img width="1366" height="768" alt="Screenshot (704)" src="https://github.com/user-attachments/assets/802510ab-fceb-4983-913e-ced3c1bd3b82" />


* **Goal of Pipelining:** In Day 4, Fetch, Decode, Register File Read, ALU, and Register File Write all ran inside one long cycle (`@1`), limiting clock frequency. On Day 5, we split the datapath across **5 pipeline stages** to achieve higher clock frequency:
  * **`P` (PC / Fetch):** Program Counter & Instruction Memory Read (`IMem Rd`)
  * **`D` (Decode):** Instruction type, fields, immediates & control decode (`Dec`)
  * **`R` (RF Read):** Read source operands from Register File (`RF Rd`)
  * **`E` (Execute):** ALU computation & branch target/condition evaluation (`ALU` / Branch)
  * **`W` (RF Write):** Write result back to Register File (`RF Wr`)
* **Waterfall Diagram:** Visualizes successive instructions flowing left-to-right across pipeline stages over consecutive clock cycles, along with `>>1` feedback paths (`PC` redirect and `RF Wr → RF Rd`).

---

### RISC-V Waterfall Diagram & Hazards

<img width="1366" height="768" alt="Screenshot (705)" src="https://github.com/user-attachments/assets/aaa634e3-59fa-4469-a518-039c30ae9f37" />


When instructions overlap across pipeline stages, two classic hazards arise:

1. **Read-After-Write (RAW) Data Hazard** *(Red Arrow in Diagram)*:
   * Example: `addi a3, a3, 1` updates `a3` during **Write (`W`)**, while the dependent `blt a3, a2, loop` needs `a3` earlier at **Register Read (`R`)**.
   * Without handling this dependency, `blt` would read the **old/stale** value of `a3` before `addi` writes it back.

2. **Control Flow Hazard (Branch Hazard)** *(Blue Arrow in Diagram)*:
   * Example: `blt a3, a2, loop` does not know `$taken_br` and the target PC until **Execute (`E`)**.
   * Any instructions fetched in the cycles between `blt`'s **`P`** and **`E`** could be from the wrong sequential path and must not commit.

* **Initial Strategy (`3-Cycle` Valid Pipeline):** Before adding forwarding and squashing hardware, we temporarily issue a valid instruction only **every 3rd cycle** (2 invalid bubble cycles in between). This spaces `W → R` and `E → P` far enough apart so hazards cannot corrupt architectural state while verifying the multi-stage pipeline.

  ### LAB - 3-CYCLE `$valid` & 3-CYCLE RISC-V

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2b4dbf96-2a2a-45d0-adb5-6562b178e948" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1445286a-be61-423f-bff6-85536c5b7103" />

* **What We Did:**
  1. **Created `$start` & 3-Cycle `$valid` (`@0`):** Pulsed `$start = >>1$reset && ! $reset;` on the first non-reset cycle and recirculated `$valid` every 3 cycles (`>>3$valid`).
  2. **Protected Architectural State:** Gated Register File writes (`$rf_wr_en = $rd_valid && ($rd != 5'b0) && $valid;`) and branch redirection (`$valid_taken_br = $valid && $taken_br;`) so invalid bubble cycles cannot modify registers or redirect `$pc`.
  3. **Updated Inter-Instruction Alignment (`>>3`):** Updated the `@0` Next-PC MUX to use `>>3$valid_taken_br`, `>>3$br_tgt_pc`, and `>>3$inc_pc` (`$inc_pc[31:0] = $pc + 32'd4;`).
* **Why It Is Needed:** Spacing valid instructions 3 cycles apart prevents RAW and control-flow hazards while keeping everything functional before splitting logic into `@1`–`@3` pipeline stages.

```tlv
      @0
         $reset = *reset;
         $pc[31:0] = >>1$reset          ? 32'd0 :
                     >>3$valid_taken_br ? >>3$br_tgt_pc :
                                          >>3$inc_pc;

         $start = >>1$reset && ! $reset;
         $valid = $reset ? 1'b0 :
                  $start ? 1'b1 :
                           >>3$valid;
      @1
         $inc_pc[31:0]     = $pc + 32'd4;
         ...
         $rf_wr_en         = $rd_valid && ($rd != 5'b0) && $valid;
         ...
         $valid_taken_br   = $valid && $taken_br;
```

* **Verification:** `$valid` pulses once every 3 cycles, invalid cycles are safely ignored, `x10` accumulates `45` (`0x2d`), and simulation **PASSED**!

  ### LAB - 3-CYCLE `$valid` & 3-CYCLE RISC-V

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e76cd2fa-2929-4b51-ae16-d65c8a8514e2" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/31276802-8be2-4376-b725-0dc4ab1d60b0" />

* **What We Did:**
  1. **Created `$start` & 3-Cycle `$valid` (`@0`):** Pulsed `$start = >>1$reset && ! $reset;` on the first non-reset cycle and recirculated `$valid` every 3 cycles (`>>3$valid`).
  2. **Protected Architectural State:** Gated Register File writes (`$rf_wr_en = $rd_valid && ($rd != 5'b0) && $valid;`) and branch redirection (`$valid_taken_br = $valid && $taken_br;`) so invalid bubble cycles cannot modify registers or redirect `$pc`.
  3. **Updated Inter-Instruction Alignment (`>>3`):** Updated the `@0` Next-PC MUX to use `>>3$valid_taken_br`, `>>3$br_tgt_pc`, and `>>3$inc_pc` (`$inc_pc[31:0] = $pc + 32'd4;`).
* **Why It Is Needed:** Spacing valid instructions 3 cycles apart prevents RAW and control-flow hazards while keeping everything functional before splitting logic into `@1`–`@3` pipeline stages.

```tlv
      @0
         $reset = *reset;
         $pc[31:0] = >>1$reset          ? 32'd0 :
                     >>3$valid_taken_br ? >>3$br_tgt_pc :
                                          >>3$inc_pc;

         $start = >>1$reset && ! $reset;
         $valid = $reset ? 1'b0 :
                  $start ? 1'b1 :
                           >>3$valid;
      @1
         $inc_pc[31:0]     = $pc + 32'd4;
         ...
         $rf_wr_en         = $rd_valid && ($rd != 5'b0) && $valid;
         ...
         $valid_taken_br   = $valid && $taken_br;
```

* **Verification:** `$valid` pulses once every 3 cycles, invalid cycles are safely ignored, `x10` accumulates `45` (`0x2d`), and simulation **PASSED**!


### LAB - PIPELINING ACROSS `@0`–`@3` & REGISTER FILE BYPASS

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a8b00bba-d519-42be-92d3-6b44afcbb99d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ce50267e-5bc3-4a78-927d-a5914a625dba" />

* **What We Did:**
  1. **Distributed Pipeline Stages (`@0`–`@3`):** Moved Instruction Fetch & Decode to `@1`, Register File Read & `$br_tgt_pc` to `@2`, and ALU, Branch Evaluation & Register File Write to `@3` using `m4+rf(@2, @3)`.
  2. **Added Register File Bypass (`@2`):** Added forwarding MUXes on `$src1_value` and `$src2_value` to select `>>1$result` directly from the `@3` ALU output of the immediately preceding instruction whenever `>>1$rf_wr_en && (>>1$rd == $rsX)`.
* **Why It Is Needed:** Moving RF Read to `@2` and RF Write to `@3` breaks the long single-cycle path into shorter clock-period stages, and the `>>1` bypass path resolves **Read-After-Write (RAW)** data hazards once instructions issue every cycle instead of every 3rd cycle.

```tlv
      @2
         $rf_rd_en1         = $rs1_valid;
         $rf_rd_index1[4:0] = $rs1;
         $rf_rd_en2         = $rs2_valid;
         $rf_rd_index2[4:0] = $rs2;

         // Register File Bypass
         $src1_value[31:0] = (>>1$rf_wr_en && (>>1$rd == $rs1)) ? >>1$result : $rf_rd_data1;
         $src2_value[31:0] = (>>1$rf_wr_en && (>>1$rd == $rs2)) ? >>1$result : $rf_rd_data2;

         $br_tgt_pc[31:0] = $pc + $imm;
```

* **Verification:** `DIAGRAM` cleanly renders `@0` through `@3` stages, `x10` still converges to `45` (`0x2d`), and simulation **PASSED** before removing the 3-cycle gap.

### LAB - BRANCHES (SOLVING CONTROL HAZARDS IN 1-CYCLE-PER-INSTRUCTION PIPELINE)

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e7b2301a-f077-4c0f-867b-5517be57b676" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3888860c-ee9f-4edc-9ed6-985da9cbbe53" />


* **What We Did:**
  1. Removed `$start` / `>>3$valid` in `@0` and switched Next-PC increment from `>>3$inc_pc` to **`>>1$inc_pc`**, launching one new instruction every clock cycle.
  2. Computed `$valid` in `@3` as `! (>>1$valid_taken_br || >>2$valid_taken_br)` so the 2 instructions speculatively fetched in the branch shadow are annulled (`$valid = 0`) whenever a taken branch resolves at `@3`.
* **Why It Is Needed:** Eliminates the 3-cycle throughput penalty while solving **Control Flow Hazards** (flushing wrong-path instructions on taken branches) alongside our `@2` Register File Bypass solving **RAW Data Hazards**.

```tlv
      @0
         $reset = *reset;
         $pc[31:0] = >>1$reset          ? 32'd0 :
                     >>3$valid_taken_br ? >>3$br_tgt_pc :
                                          >>1$inc_pc;
      @3
         $valid = ! (>>1$valid_taken_br || >>2$valid_taken_br);
```

* **Verification:** `$pc` advances every cycle, `>>1` RF forwarding activates on back-to-back dependencies, the 2 wrong-path instructions after taken `BLT` are cleanly squashed (`@3$valid = 0`), and `x10` converges to `45` (`0x2d`) with **Simulation PASSED** in significantly fewer cycles.

### LAB - COMPLETE INSTRUCTION DECODE (RV32I BASE SET)

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ba2d1a81-98c3-44a8-93e9-3e1cc69c9a4f" />


* **What We Did:** Expanded `@1` instruction decoding from the initial 8 opcodes (`BEQ`..`BGEU`, `ADDI`, `ADD`) to the complete **RV32I Base Instruction Set** (excluding `FENCE`, `ECALL`, `EBREAK`):
  * **Upper Immediate & Jumps:** `$is_lui`, `$is_auipc`, `$is_jal`, `$is_jalr`
  * **Loads (unified):** `$is_load = $opcode == 7'b0000011;` covering `LB`, `LH`, `LW`, `LBU`, and `LHU`
  * **Stores:** `$is_sb`, `$is_sh`, `$is_sw`
  * **Immediate ALU ops:** `$is_slti`, `$is_sltiu`, `$is_xori`, `$is_ori`, `$is_andi`, `$is_slli`, `$is_srli`, `$is_srai`
  * **Register ALU ops:** `$is_sub`, `$is_sll`, `$is_slt`, `$is_sltu`, `$is_xor`, `$is_srl`, `$is_sra`, `$is_or`, `$is_and`
* **Why It Is Needed:** Every remaining RV32I arithmetic/logic operation, shift, jump, and memory load/store needs its own decoded control bit before we wire up the complete ALU and Data Memory in the upcoming labs.

```tlv
         $dec_bits[10:0] = {$funct7[5], $funct3, $opcode};
         $is_lui   = $dec_bits ==? 11'bx_xxx_0110111;
         $is_auipc = $dec_bits ==? 11'bx_xxx_0010111;
         $is_jal   = $dec_bits ==? 11'bx_xxx_1101111;
         $is_jalr  = $dec_bits ==? 11'bx_000_1100111;
         $is_load  = $opcode == 7'b0000011;
         $is_sb    = $dec_bits ==? 11'bx_000_0100011;
         $is_sh    = $dec_bits ==? 11'bx_001_0100011;
         $is_sw    = $dec_bits ==? 11'bx_010_0100011;
         // Plus SLTI/SLTIU/XORI/ORI/ANDI/SLLI/SRLI/SRAI & SUB/SLL/SLT/SLTU/XOR/SRL/SRA/OR/AND
```

### LAB - COMPLETE ALU

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c8017e18-dd73-4a79-915b-53456ecf8394" />


* **What We Did:** Implemented the full RV32I ALU in `@3`, computing `$sltu_rslt` / `$sltiu_rslt` and expanding `$result[31:0]` across all arithmetic (`ADD`, `SUB`, `ADDI`), logical (`AND`/`ANDI`, `OR`/`ORI`, `XOR`/`XORI`), shift (`SLL`/`SLLI`, `SRL`/`SRLI`, `SRA`/`SRAI`), comparison (`SLT`/`SLTI`, `SLTU`/`SLTIU`), upper-immediate (`LUI`, `AUIPC`), and jump-link (`JAL`, `JALR`) instructions.
* **Key Hardware Insights:**
  * **Arithmetic Right Shift (`SRA`/`SRAI`):** Replicating the sign bit 32 times (`{{32{$src1_value[31]}}, $src1_value}`) creates a 64-bit value before shifting right, preserving sign extension in the lower 32 bits.
  * **Signed Less-Than (`SLT`/`SLTI`):** Compares sign bits first — if signs match, reuses the unsigned `$sltu_rslt` / `$sltiu_rslt`; if signs differ, returns `$src1_value[31]` directly (`1` if negative, `0` if non-negative).
  * **Jump Return Address (`JAL`/`JALR`):** Outputs `$pc + 32'd4` so the return address can be stored in `$rd`.

```tlv
         $sltu_rslt[31:0]  = {31'b0, $src1_value < $src2_value};
         $sltiu_rslt[31:0] = {31'b0, $src1_value < $imm};

         $result[31:0] = $is_andi  ? $src1_value & $imm :
                         $is_ori   ? $src1_value | $imm :
                         $is_xori  ? $src1_value ^ $imm :
                         $is_addi  ? $src1_value + $imm :
                         $is_slli  ? $src1_value << $imm[5:0] :
                         $is_srli  ? $src1_value >> $imm[5:0] :
                         $is_and   ? $src1_value & $src2_value :
                         $is_or    ? $src1_value | $src2_value :
                         $is_xor   ? $src1_value ^ $src2_value :
                         $is_add   ? $src1_value + $src2_value :
                         $is_sub   ? $src1_value - $src2_value :
                         $is_sll   ? $src1_value << $src2_value[4:0] :
                         $is_srl   ? $src1_value >> $src2_value[4:0] :
                         $is_sltu  ? $sltu_rslt :
                         $is_sltiu ? $sltiu_rslt :
                         $is_lui   ? {$imm[31:12], 12'b0} :
                         $is_auipc ? $pc + $imm :
                         $is_jal   ? $pc + 32'd4 :
                         $is_jalr  ? $pc + 32'd4 :
                         $is_srai  ? ({{32{$src1_value[31]}}, $src1_value} >> $imm[4:0]) :
                         $is_slt   ? (($src1_value[31] == $src2_value[31]) ? $sltu_rslt  : {31'b0, $src1_value[31]}) :
                         $is_slti  ? (($src1_value[31] == $imm[31])        ? $sltiu_rslt : {31'b0, $src1_value[31]}) :
                         $is_sra   ? ({{32{$src1_value[31]}}, $src1_value} >> $src2_value[4:0]) :
                                     32'bx;
```
## 3. Load/Store Instructions & Final RV32I CPU

### LAB - LOAD DATA & LOAD-USE HAZARD HANDLING

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d637bb8f-5eaa-4412-8387-10eba4310cd8" />

* **What We Did:**
  1. **Effective Address Calculation (`@3`):** Reused the ALU adder for `$is_load` and `$is_s_instr` (`$src1_value + $imm`), identical to `ADDI`.
  2. **Load-Use Hazard Redirect (`@0` & `@3`):** Added `$valid_load = $valid && $is_load;` and stalled/squashed the next 2 instructions (`!(... || >>1$valid_load || >>2$valid_load)`), rewinding `$pc` to `>>3$inc_pc` once the load reaches `@3`.
  3. **Writeback MUX (`@3`):** Updated Register File Write to accept `>>2$ld_data` into `>>2$rd` two cycles after a valid load (`($rd_valid && ($rd != 5'b0) && $valid) || >>2$valid_load`).
* **Why It Is Needed:** Data Memory (`@4`) returns load data (`$ld_data`) at `@5`, which is 2 cycles later than ALU results (`@3`). Squashing the 2 instructions after a load and routing `>>2$ld_data` back to `@3` RF Write ensures the loaded data writes to `$rd` cleanly before dependent instructions execute.

```tlv
         $rf_wr_en         = ($rd_valid && ($rd != 5'b0) && $valid) || >>2$valid_load;
         $rf_wr_index[4:0] = $valid ? $rd     : >>2$rd;
         $rf_wr_data[31:0] = $valid ? $result : >>2$ld_data;
```
### LAB - INSTANTIATE DATA MEMORY (`m4+dmem(@4)`) & LOAD/STORE TEST PROGRAM

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d52244f2-f00a-4949-a4b2-ef1a54a106c5" />


* **What We Did:**
  1. Instantiated `m4+dmem(@4)` in `@4` and connected `$dmem_wr_en = $is_s_instr && $valid;`, word-aligned `$dmem_addr[3:0] = $result[5:2];`, `$dmem_wr_data[31:0] = $src2_value;`, and `$dmem_rd_en = $valid_load;`.
  2. Routed `$dmem_rd_data` into `@5$ld_data[31:0]` for 2-cycle-delayed `RF Wr` (`>>2$ld_data`).
  3. Updated the *Sum 1 to 9* program with `SW r0, r10, 100` (store `45` to address `4`) and `LW r15, r0, 100` (load from address `4` into `x15`), and updated `*passed` to monitor `|cpu/xreg[15]>>5$value == 45`.

```tlv
      @4
         $dmem_wr_en         = $is_s_instr && $valid;
         $dmem_addr[3:0]     = $result[5:2];
         $dmem_wr_data[31:0] = $src2_value;
         $dmem_rd_en         = $valid_load;

      @5
         $ld_data[31:0] = $dmem_rd_data;
```

* **Verification:** Loop properly falls through after summing `1..9`, stores `0x2d` (`45`) into `dmem` byte address `4` (`word[1]`), loads `0x2d` back into `x15`, and triggers **Simulation PASSED**!

### LAB - JUMPS (`JAL` & `JALR`) — COMPLETE PIPELINED RV32I CORE

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d38e30db-7f3e-4252-b3ba-bb07b5ee6c3f" />


* **What We Did:**
  1. Combined jump decode `$is_jump = $is_jal || $is_jalr;` (`@1`) and `$valid_jump = $valid && $is_jump;` (`@3`).
  2. Squashed the 2 wrong-path instructions following any valid jump (`!(... || >>1$valid_jump || >>2$valid_jump)`).
  3. Computed `$jalr_tgt_pc[31:0] = $src1_value + $imm;` in `@3` and updated the `@0` Next-PC MUX to redirect `JAL` to `>>3$br_tgt_pc` and `JALR` to `>>3$jalr_tgt_pc` (while ALU already stores return address `$pc + 32'd4` into `$rd`).
* **Final Architecture Summary (`|cpu @0`–`@5`):**
  * **`@0`:** Next-PC MUX handling reset, branches, load stalls, `JAL`, `JALR`, and sequential `+4`.
  * **`@1`:** `IMem` Fetch (`m4+imem(@1)`) + complete RV32I base Decode.
  * **`@2`:** Register File Read (`m4+rf(@2, @3)`) + `>>1` ALU-to-RF-Read Forwarding MUX + `$br_tgt_pc`.
  * **`@3`:** Full RV32I ALU, Branch comparator, `$jalr_tgt_pc`, hazard squashing (`$valid`), and Register File Write MUX (`$result` vs `>>2$ld_data`).
  * **`@4` – `@5`:** Data Memory (`m4+dmem(@4)`) Read/Write returning `$ld_data` at `@5`.

```tlv
      @0
         $reset = *reset;
         $pc[31:0] = >>1$reset                       ? 32'd0 :
                     >>3$valid_taken_br              ? >>3$br_tgt_pc :
                     >>3$valid_load                  ? >>3$inc_pc :
                     (>>3$valid_jump && >>3$is_jal)  ? >>3$br_tgt_pc :
                     (>>3$valid_jump && >>3$is_jalr) ? >>3$jalr_tgt_pc :
                                                       >>1$inc_pc;
      @3
         $valid = ! (>>1$valid_taken_br || >>2$valid_taken_br ||
                     >>1$valid_load     || >>2$valid_load     ||
                     >>1$valid_jump     || >>2$valid_jump);
         $valid_load = $valid && $is_load;
         $valid_jump = $valid && $is_jump;
         $jalr_tgt_pc[31:0] = $src1_value + $imm;
```

* **Final Verification:** *Sum 1 to 9* (`45` / `0x2d`) is computed, stored to `dmem[4]` via `SW`, loaded into `x15` via `LW`, reaches `JAL r0, 0` cleanly, and reports **Simulation PASSED**!
