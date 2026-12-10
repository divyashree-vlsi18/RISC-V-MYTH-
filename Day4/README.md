# Day 4: BASIC RISC-V CPU MICRO ARCHITECTURE
[← Back to Main Repository](../README.md)

---

## 📌 Topics Coveredo-
1. [Introduction to simple risc-v micro architecture](#1-Introduction-to-simple-risc-v-micro-architecture)
2. [Fetch and Decode](#2-Fetch-and-Decode)
3. [RISC-V Control logic](#3-RISC-V-Control-logic)

---

## 1. Introduction to simple RISC-V micro architecture
example 
<img width="1366" height="768" alt="Screenshot (664)" src="https://github.com/user-attachments/assets/b6688165-23f3-4ae6-88b1-612b9660ac58" />
This is an Example RISC-V Processor Block Diagram. It shows how a RISC-V CPU fetches, decodes and executes instructions.
Main components
PC (Program Counter): Stores the address of the next instruction.
+1: Increments the PC to move to the next instruction.
IMem (Instruction Memory): Stores instructions and provides them to the processor.
Dec (Decoder): Decodes instructions and generates control signals.
RF Rd (Register File Read): Reads data from CPU registers.
ALU: Performs arithmetic and logical operations.
DMem (Data Memory): Reads and writes data during load/store instructions.

### LAB - NEXT PC
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/50cbc325-0d52-4e39-9b75-4d55dd12ebca" />
result:
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b813609b-b2e2-4d8a-9114-f73ce8891821" />
• How it works: In stage @0 of the |cpu pipeline, $pc checks the previous cycle's reset signal (>>1$reset). If reset was active (1), $pc starts at 0; otherwise, it takes the previous cycle's PC (>>1$pc) and adds 4 bytes (32'd4) to point to the next 32-bit instruction.

The Waveform

• During Reset ($reset = 1): $pc holds an unknown (X) or arbitrary value because >>1$reset hasn't cleared yet.
• First Cycle After Reset ($reset drops to 0): Since >>1$reset was 1 in the cycle right before, $pc resets to 0 (00000000).
• Subsequent Cycles ($reset stays 0): On every rising clock edge, $pc increments by 4 in hexadecimal: 0 → 4 → 8 → c → 10 → 14... (which corresponds to 0, 4, 8, 12, 16, 20... in decimal).

### LAB - INSTRUCTION FETCH (IMem)

*(Paste your Makerchip Diagram / Waveform screenshot here)*

* **How It Works:** In stage `@1` of the `|cpu` pipeline, the 9-instruction *Sum 1 to 9* program loaded via `m4_asm(...)` and `m4_define_hier(['M4_IMEM'], M4_NUM_INSTRS)` is read from `m4+imem(@1)`:
  * `$imem_rd_en = ! $reset;` enables instruction memory reads once reset is released.
  * `$imem_rd_addr[M4_IMEM_INDEX_CNT-1:0] = $pc[M4_IMEM_INDEX_CNT+1:2];` drops the lowest 2 byte-offset bits of `$pc` (`[1:0]`) to supply the word-aligned instruction index to `/imem[8:0]`.
  * `$instr[31:0] = $imem_rd_data[31:0];` outputs the fetched 32-bit machine instruction each cycle.

```tlv
      @1
         // Instruction Memory (IMem) connections
         $imem_rd_en = ! $reset;
         $imem_rd_addr[M4_IMEM_INDEX_CNT-1:0] = $pc[M4_IMEM_INDEX_CNT+1:2];
         $instr[31:0] = $imem_rd_data[31:0];
```

---

### LAB - INSTRUCTION TYPES DECODE

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9803d99e-9fe0-42fd-8a50-d2522552aa94" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5956b45e-dc16-440b-ab5c-c28460b1b2a4" />

* **What We Did:** Classified each fetched 32-bit `$instr[31:0]` in stage `@1` into the **6 RV32I base instruction formats** (`I`, `R`, `S`, `B`, `U`, `J`).
* **Why It Is Needed:** Instruction Memory only provides raw 32-bit binary words, and each RISC-V instruction format places its immediate bits, registers (`rs1`, `rs2`, `rd`), and `funct` fields in different positions. Identifying the format first is required for immediate extraction and control decode in the next labs.
* **Key Takeaway:** Standard 32-bit RV32I instructions share `instr[1:0] = 2'b11`, so checking `$instr[6:2]` with wildcard matching (`==?` and don't-care `x`) separates all 6 types cleanly:

```tlv
         // Lab: Instruction Types Decode
         $is_i_instr = $instr[6:2] ==? 5'b0000x || $instr[6:2] ==? 5'b001x0 || $instr[6:2] == 5'b11001;
         $is_r_instr = $instr[6:2] == 5'b01011 || $instr[6:2] ==? 5'b011x0 || $instr[6:2] == 5'b10100;
         $is_s_instr = $instr[6:2] ==? 5'b0100x;
         $is_b_instr = $instr[6:2] == 5'b11000;
         $is_u_instr = $instr[6:2] ==? 5'b0x101;
         $is_j_instr = $instr[6:2] == 5'b11011;
```

* **The Waveform (`Sum 1 to 9` Program across PC `0x00` – `0x20`):**
  * `pc = 0x00` (`OR r0, r0, r0`) → `$is_r_instr = 1`
  * `pc = 0x04` (`ADD r14, r10, r0`) → `$is_r_instr = 1`
  * `pc = 0x08` (`ADDI r12, r10, 1010`) → `$is_i_instr = 1`
  * `pc = 0x0c` (`ADDI r13, r10, 1`) → `$is_i_instr = 1`
  * `pc = 0x10` (`ADD r14, r13, r14`) → `$is_r_instr = 1`
  * `pc = 0x14` (`ADDI r13, r13, 1`) → `$is_i_instr = 1`
  * `pc = 0x18` (`BLT r13, r12, ...`) → `$is_b_instr = 1`
  * `pc = 0x1c` (`ADD r10, r14, r0`) → `$is_r_instr = 1`
  * `pc = 0x20` (`JAL r0, ...`) → `$is_j_instr = 1`

### LAB - RISC-V INSTRUCTION FIELD DECODE

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/09f564ad-347e-4fa1-90aa-3f0f113de1af" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d875eb8e-f2ad-43e5-9543-962a86588e08" />


* **What We Did:** Extracted `$funct7[6:0]`, `$rs2[4:0]`, `$rs1[4:0]`, `$funct3[2:0]`, `$rd[4:0]`, and `$opcode[6:0]` from `$instr[31:0]`, gated with TL-Verilog `when` conditions (`?$..._valid`) based on instruction format.
* **Why It Is Needed:** Not every RISC-V instruction contains every field (for example, `I`-type has no `rs2`/`funct7`, `B`-type has no `rd`, and `J`-type has no `rs1`/`rs2`). Using validity conditions (`?$..._valid`) marks unused fields as don't-care (`X`) in simulation and prevents invalid register reads/writes downstream.
* **Validity Conditions Used:**
  * `$funct7_valid = $is_r_instr;` → `$funct7[6:0] = $instr[31:25];`
  * `$rs2_valid = $is_r_instr || $is_s_instr || $is_b_instr;` → `$rs2[4:0] = $instr[24:20];`
  * `$rs1_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;` → `$rs1[4:0] = $instr[19:15];`
  * `$funct3_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;` → `$funct3[2:0] = $instr[14:12];`
  * `$rd_valid = $is_r_instr || $is_i_instr || $is_u_instr || $is_j_instr;` → `$rd[4:0] = $instr[11:7];`
  * `$opcode[6:0] = $instr[6:0];` *(valid for all formats)*

```tlv
         // Lab: RISC-V Instruction Field Decode
         $funct7_valid = $is_r_instr;
         ?$funct7_valid
            $funct7[6:0] = $instr[31:25];

         $rs2_valid = $is_r_instr || $is_s_instr || $is_b_instr;
         ?$rs2_valid
            $rs2[4:0] = $instr[24:20];

         $rs1_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
         ?$rs1_valid
            $rs1[4:0] = $instr[19:15];

         $funct3_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
         ?$funct3_valid
            $funct3[2:0] = $instr[14:12];

         $rd_valid = $is_r_instr || $is_i_instr || $is_u_instr || $is_j_instr;
         ?$rd_valid
            $rd[4:0] = $instr[11:7];

         $opcode[6:0] = $instr[6:0];
```

* **The Waveform Verification:**
  * `ADD` / `OR` (`R`-type): All 5 field valids (`$funct7_valid`, `$rs2_valid`, `$rs1_valid`, `$funct3_valid`, `$rd_valid`) go `1`.
  * `ADDI` (`I`-type): `$rs2` and `$funct7` turn don't-care (`X`) because `$rs2_valid = 0` and `$funct7_valid = 0`.
  * `BLT` (`B`-type): `$rd` and `$funct7` turn don't-care (`X`).
  * `JAL` (`J`-type): Only `$rd` and `$opcode` remain valid.
### LAB - INSTRUCTION DECODE (SPECIFIC INSTRUCTIONS)

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6d51a4f4-79ba-4198-a009-582e6203a53c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ead8632d-60ae-48f3-b3b4-7e3dd79b2bba" />


* **What We Did:** Combined `{$funct7[5], $funct3, $opcode}` into an 11-bit vector `$dec_bits[10:0]` and decoded the core RV32I instructions needed for our program (`BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`, `ADDI`, `ADD`).
* **Why It Is Needed:** Knowing only the format (`I`, `R`, `B`) is not enough for the ALU and branch unit — control logic needs individual 1-bit flags (like `$is_add` vs `$is_addi` vs `$is_blt`) so it knows which operation or branch condition to execute.
* **Key Takeaway:** Branch instructions and `ADDI` ignore `$funct7[5]` (using `x` in `==?`), whereas `ADD` explicitly checks `funct7[5] == 0` to distinguish it from `SUB` (`funct7[5] == 1`).

```tlv
         // Lab: Instruction Decode (Specific Instructions)
         $dec_bits[10:0] = {$funct7[5], $funct3, $opcode};
         $is_beq  = $dec_bits ==? 11'bx_000_1100011;
         $is_bne  = $dec_bits ==? 11'bx_001_1100011;
         $is_blt  = $dec_bits ==? 11'bx_100_1100011;
         $is_bge  = $dec_bits ==? 11'bx_101_1100011;
         $is_bltu = $dec_bits ==? 11'bx_110_1100011;
         $is_bgeu = $dec_bits ==? 11'bx_111_1100011;
         $is_addi = $dec_bits ==? 11'bx_000_0010011;
         $is_add  = $dec_bits ==? 11'b0_000_0110011;
         `BOGUS_USE($is_beq $is_bne $is_blt $is_bge $is_bltu $is_bgeu $is_addi $is_add)
```

* **The Waveform Verification (`Sum 1 to 9` Program):**
  * `ADD` instructions (`0x04`, `0x10`, `0x1c`) → `$is_add = 1`
  * `ADDI` instructions (`0x08`, `0x0c`, `0x14`) → `$is_addi = 1`
  * `BLT` instruction (`0x18`) → `$is_blt = 1`
### LAB - REGISTER FILE READ

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/85ee4397-35f5-471c-841b-b38537199360" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b7a41934-c0eb-4f1b-96dc-8d7941c84c3c" />

* **What We Did:** Instantiated the 2-read, 1-write Register File macro (`m4+rf(@1, @1)`) in `|cpu` and connected its two read ports to `$rs1_valid`/`$rs1` and `$rs2_valid`/`$rs2`.
* **Why It Is Needed:** Arithmetic instructions (`ADD`, `ADDI`) and branch instructions (`BLT`, `BEQ`, etc.) operate on data stored inside CPU registers `x0`–`x31`, not on the 5-bit register numbers directly. Enabling RF read ports fetches the actual 32-bit operands (`$rf_rd_data1`, `$rf_rd_data2`) needed by the ALU and branch comparator.
* **Key Takeaway:** On reset, `m4+rf` pre-loads every register `x[i]` with its own index (`x10 = 32'd10`, `x13 = 32'd13`, `x14 = 32'd14`), making it easy to verify read-port indexing in simulation before Register File Write is implemented.

```tlv
         // Lab: Register File Read
         $rf_rd_en1         = $rs1_valid;
         $rf_rd_index1[4:0] = $rs1;
         $rf_rd_en2         = $rs2_valid;
         $rf_rd_index2[4:0] = $rs2;
         `BOGUS_USE($rf_rd_data1 $rf_rd_data2)
```
### LAB - REGISTER FILE READ (PART 2)

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1fd140c9-8f79-48aa-a880-d61c392855c8" />


* **What We Did:** Assigned `$src1_value[31:0]` and `$src2_value[31:0]` directly to the register file read outputs `$rf_rd_data1` and `$rf_rd_data2`.
* **Why It Is Needed:** Creating separate source operand signals (`$src1_value`, `$src2_value`) decouples the Register File read ports from the ALU inputs — making it clean to add register-bypass/forwarding MUXes later when pipelining across cycles.

```tlv
         // Lab: Register File Read (part 2)
         $src1_value[31:0] = $rf_rd_data1;
         $src2_value[31:0] = $rf_rd_data2;
         `BOGUS_USE($src1_value $src2_value)
```
### LAB - IMMEDIATE DECODE & ALU

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f7b8f309-7eaf-4d9a-972d-009cf471d9b5" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9c9dda32-9f9c-4199-ab3f-c82d3d8df0d5" />


* **What We Did:**
  1. Constructed the 32-bit sign-extended immediate value (`$imm[31:0]`) from `$instr[31:0]` for `I`, `S`, `B`, `U`, and `J` formats.
  2. Implemented the ALU `$result[31:0]` MUX for `$is_addi` (`$src1_value + $imm`) and `$is_add` (`$src1_value + $src2_value`).
* **Why It Is Needed:** Immediate instructions like `ADDI` combine a register operand (`$src1_value`) with a sign-extended constant (`$imm`), while register instructions like `ADD` add two register operands (`$src1_value + $src2_value`) to compute `$result` before writing back to the Register File.

```tlv
         // Immediate Decode
         $imm[31:0] = $is_i_instr ? { {21{$instr[31]}}, $instr[30:20] } :
                      $is_s_instr ? { {21{$instr[31]}}, $instr[30:25], $instr[11:7] } :
                      $is_b_instr ? { {20{$instr[31]}}, $instr[7], $instr[30:25], $instr[11:8], 1'b0 } :
                      $is_u_instr ? { $instr[31:12], 12'b0 } :
                      $is_j_instr ? { {12{$instr[31]}}, $instr[19:12], $instr[20], $instr[30:21], 1'b0 } :
                                    32'b0;

         // Lab: ALU
         $result[31:0] = $is_addi ? $src1_value + $imm :
                         $is_add  ? $src1_value + $src2_value :
                                    32'bx;
```

* **The Waveform Verification:** Using reset register values (`r10=10`, `r13=13`, `r14=14`), `ADD` produces `0x0a`, `0x1b`, `0x0e` and `ADDI` produces `0x14`, `0x0b`, `0x0e` on `$result[31:0]`.

  ### LAB - REGISTER FILE WRITE

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/361bb06c-605a-4479-8ce8-ec33264f633c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fe205fb8-9457-4588-9ef7-d2b116b2602a" />


* **What We Did:** Enabled Register File writes (`$rf_wr_en`, `$rf_wr_index[4:0]`, `$rf_wr_data[31:0]`) to store the ALU `$result[31:0]` into destination register `$rd` whenever `$rd_valid` is true and `$rd != 5'b0`.
* **Why It Is Needed:** Instructions like `ADD` and `ADDI` must update registers (`x1`–`x31`) so subsequent instructions read the updated results. At the same time, RISC-V hardwires register `x0` to `0`, so gating `$rf_wr_en` with `($rd != 5'b0)` prevents instructions targeting `r0` (such as `OR r0, r0, r0` or `JAL r0, ...`) from overwriting `x0`.

```tlv
         // Lab: Register File Write
         $rf_wr_en         = $rd_valid && ($rd != 5'b0);
         $rf_wr_index[4:0] = $rd;
         $rf_wr_data[31:0] = $result;
```

* **The Waveform Verification:**
  * `pc = 0x00` (`OR r0, r0, r0`): `$rd = 0`, so `$rf_wr_en = 0` (`x0` write ignored).
  * `pc = 0x04`–`0x0c`: Writes `0x0a` (`r14`), `0x14` (`r12`), and `0x0b` (`r13`).
  * `pc = 0x10` (`ADD r14, r13, r14`): Reads back the newly written `r13 = 0x0b` and `r14 = 0x0a`, producing `$result = 0x15` (`21`).
### LAB - BRANCHES (`$taken_br`)

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9e074093-d72b-49e9-838a-37b30800cfd6" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/18c4ec54-95ea-4853-9d9b-a05ae4809c58" />

* **What We Did:** Computed the 1-bit branch decision signal `$taken_br` in `@1` for all 6 RISC-V conditional branch instructions (`BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`), defaulting to `1'b0` for non-branch instructions.
* **Why It Is Needed:** Conditional branches decide whether control flow jumps to a target address or continues sequentially (`$pc + 4`). For signed branches (`BLT`, `BGE`), standard Verilog `<` / `>=` operators treat values as unsigned, so XORing with `($src1_value[31] != $src2_value[31])` flips the comparison whenever the two operands have opposite sign bits.

```tlv
         // Lab: Branches
         $taken_br = $is_beq  ? ($src1_value == $src2_value) :
                     $is_bne  ? ($src1_value != $src2_value) :
                     $is_blt  ? (($src1_value < $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
                     $is_bge  ? (($src1_value >= $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
                     $is_bltu ? ($src1_value < $src2_value) :
                     $is_bgeu ? ($src1_value >= $src2_value) :
                                1'b0;
```

* **The Waveform Verification:** At `BLT r13, r12, ...` (`pc = 0x18`), `$src1_value < $src2_value` evaluates true (`$taken_br = 1`), while all non-branch cycles hold `$taken_br = 0`.


## 3. RISC-V Control Logic (`$br_tgt_pc` & Testbench)

* <img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/cf666487-6b3f-46a5-bc9a-232ba5cdd854" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1ea4f406-ff62-4525-9daf-06505daac2c9" />

* **What We Did:**
  1. Computed the branch target address `$br_tgt_pc[31:0] = $pc + $imm;` in `@1`.
  2. Updated the `@0` Next-PC MUX to redirect `$pc` to `>>1$br_tgt_pc` whenever `>>1$taken_br` was asserted in the previous cycle.
  3. Added the self-checking `*passed` condition monitoring `|cpu/xreg[10]>>5$value == (1+2+3+4+5+6+7+8+9)` (`45` / `0x2d`).
* **Why It Is Needed:** Computing `$br_tgt_pc` and feeding `>>1$taken_br` back into the PC MUX closes the control-flow loop so `BLT` jumps back to the loop body (`0x18` → `0x10`) until the loop completes, allowing the *Sum 1 to 9* program to run end-to-end on our RISC-V CPU core.

```tlv
      @0
         $reset = *reset;
         $pc[31:0] = >>1$reset    ? 32'd0 :
                     >>1$taken_br ? >>1$br_tgt_pc :
                                    >>1$pc + 32'd4;
      @1
         ...
         $br_tgt_pc[31:0] = $pc + $imm;
         *passed = |cpu/xreg[10]>>5$value == (1+2+3+4+5+6+7+8+9);
```

* **Verification:** `r14` accumulates `1, 3, 6, 10, 15, 21, 28, 36, 45` (`0x2d`), copies `0x2d` into `x10`, and Makerchip reports **Simulation PASSED**!
