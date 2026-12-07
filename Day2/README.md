# Day 2: Application Binary Interface (ABI) and Basic Verification Flow

[← Back to Main Repository](../README.md) | [← Day 1](../Day1/README.md)

---

## 📌 Topics Covered
1. [Registers, `XLEN`, and Little-Endian Byte-Addressable Memory](#1-registers-xlen-and-little-endian-byte-addressable-memory)
2. [Load-Modify-Store Cycle (`ld`, `add`, `sd`)](#2-load-modify-store-cycle-ld-add-sd)
3. [32-Bit Instruction Encodings (`I-Type`, `R-Type`, `S-Type`)](#3-32-bit-instruction-encodings-i-type-r-type-s-type)
4. [Application Binary Interface (ABI) Register Table](#4-application-binary-interface-abi-register-table)
5. [Lab 1: Calling RISC-V Assembly from C (`1to9_custom.c` + `load.S`)](#5-lab-1-calling-risc-v-assembly-from-c-1to9_customc--loads)
6. [Lab 2: Running C Program on Verilog `picorv32` CPU (`RV32IM`)](#6-lab-2-running-c-program-on-verilog-picorv32-cpu-rv32im)

---

## 1. Registers, `XLEN`, and Little-Endian Byte-Addressable Memory

* **32 General-Purpose Integer Registers:** Hardware names **`x0`** through **`x31`**.
* **`XLEN`:** Width of each integer register:
  * **`RV64`:** `XLEN = 64` bits (`8` bytes), indexed from `63` (`XLEN - 1`) down to `0`.
  * **`RV32`:** `XLEN = 32` bits (`4` bytes), indexed from `31` down to `0`.
* **Byte-Addressable Memory & Little-Endian Storage:**
  * Each memory address holds **`1` byte (`8` bits)**, so storing a 64-bit doubleword requires **8 consecutive memory addresses** (e.g., `16` to `23`, or `08` to `15`).
  * In **Little-Endian** format:
    * **Lowest address** (e.g., `16`) stores the **Least Significant Byte (LSB)**.
    * **Highest address** (e.g., `23`) stores the **Most Significant Byte (MSB)** (e.g., `01110010` at address `23`).

---
<img width="1366" height="768" alt="Screenshot (544)" src="https://github.com/user-attachments/assets/7677bad7-a9fe-4865-a7d1-814ad3fc55d6" />

## 2. Load-Modify-Store Cycle (`ld`, `add`, `sd`)

RISC-V is a **Load-Store Architecture**: arithmetic operations (`add`) operate **only** on registers, never directly on memory. Given base register `x23 = 0`:

```assembly
ld   x8,  16(x23)      # 1. Load 64-bit doubleword from addresses [x23+16]..[x23+23] (16..23) into x8
add  x8,  x24, x8      # 2. Add 64-bit registers x24 and x8, store result back into x8
sd   x8,  8(x23)       # 3. Store 64-bit doubleword from x8 into addresses [x23+8]..[x23+15] (08..15)
```
<img width="1366" height="768" alt="Screenshot (547)" src="https://github.com/user-attachments/assets/7bc10c02-4e70-49f7-a947-aa7ee001aa48" />

### Breakdown of `sd x8, 8(x23)`:
| Token | Role | Description |
| :--- | :--- | :--- |
| **`sd`** | Mnemonic | Store Doubleword (`64` bits = `8` bytes) to memory |
| **`x8`** | Data Register (`rs2`) | Source register holding the 64-bit data value to write |
| **`8`** | Offset (`imm`) | 12-bit signed immediate byte offset added to base address |
| **`(x23)`** | Source Register (`rs1`) | Base address register (`0`); effective address = `x23 + 8 = 8` |

---
<img width="1366" height="768" alt="Screenshot (550)" src="https://github.com/user-attachments/assets/d3b13e75-7518-48a4-aab8-b5067d854243" />

## 3. 32-Bit Instruction Encodings (`I-Type`, `R-Type`, `S-Type`)

Even on a 64-bit `RV64` processor, base instructions are **32 bits (`[31:0]`)** wide:

| Instruction | Type | `[31:25]` | `[24:20]` | `[19:15]` | `[14:12]` | `[11:7]` | `[6:0]` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`ld x8, 16(x23)`** | **I-Type** | `immediate[11:0]` (`31:20`) | ← | `rs1` (`x23`) | `funct3` | `rd` (`x8`) | `opcode` |
| **`add x8, x24, x8`** | **R-Type** | `funct7` | `rs2` (`x8`) | `rs1` (`x24`) | `funct3` | `rd` (`x8`) | `opcode` |
| **`sd x8, 8(x23)`** | **S-Type** | `immediate[11:5]` | `rs2` (`x8`) | `rs1` (`x23`) | `funct3` | `immediate[4:0]` | `opcode` |

### Key Hardware Design Insights:
1. **5-bit Register Fields (`rs1`, `rs2`, `rd`):** $2^5 = 32$, matching registers `x0`–`x31`.
2. **Why `immediate` is Split in S-Type (`sd`):**  
   Notice vertically across all formats that **`opcode` `[6:0]`**, **`funct3` `[14:12]`**, **`rs1` `[19:15]`**, and **`rs2` `[24:20]`** remain in **fixed bit positions**. Because `sd` writes to memory rather than a destination register (`rd`), RISC-V places `immediate[4:0]` into the unused `rd` slot `[11:7]` and `immediate[11:5]` into `[31:25]`. This allows the CPU hardware to read `rs1` and `rs2` from the register file in parallel with opcode decoding.

<!-- Add your ABI / Instruction Formats slide screenshot below -->
<!-- ![ABI and Instruction Formats](images/abi_instruction_formats.png) -->

---


## 4. Application Binary Interface (ABI) Register Table

The **ABI** assigns standardized software names and calling conventions to the `32` hardware registers `x0`–`x31`:

| Register | ABI Name | Description | Saver |
| :--- | :--- | :--- | :---: |
| `x0` | `zero` | Hardwired zero | — |
| `x1` | `ra` | Return address | Caller |
| `x2` | `sp` | Stack pointer | Callee |
| `x3` | `gp` | Global pointer | — |
| `x4` | `tp` | Thread pointer | — |
| `x5`–`x7` | `t0`–`t2` | Temporaries | Caller |
| `x8` | `s0` / `fp` | Saved register / Frame pointer | Callee |
| `x9` | `s1` | Saved register | Callee |
| `x10`–`x11` | `a0`–`a1` | Function arguments / Return values | Caller |
| `x12`–`x17` | `a2`–`a7` | Function arguments | Caller |
| `x18`–`x27` | `s2`–`s11` | Saved registers | Callee |
| `x28`–`x31` | `t3`–`t6` | Temporaries | Caller |

---
<img width="1366" height="768" alt="Screenshot (551)" src="https://github.com/user-attachments/assets/4a311a8a-9e59-4b2a-8f24-41ce53abfe87" />


## 5. Lab 1: Calling RISC-V Assembly from C (`1to9_custom.c` + `load.S`)

Source files: [`code/1to9_custom.c`](code/1to9_custom.c) and [`code/load.S`](code/load.S)

### How C and Assembly Communicate via the ABI:
1. `main()` in `1to9_custom.c` calls `load(0x0, count + 1)` with `count = 9`:
   * Argument 1 (`0x0`) is passed in **`a0`**.
   * Argument 2 (`10`) is passed in **`a1`**.
   * Jumps via **`jal`** into `load`.
2. `load` in `load.S` initializes `a4 = 0`, `a2 = a0 + a1 = 10`, `a3 = 0`, loops from `0` to `9` accumulating the sum (`45`) into `a4`, copies the return value into **`a0`** (`add a0, a4, zero`), and returns (`ret`).
3. `main()` reads `45` back from **`a0`** and prints the result.

### Compile, Simulate on Spike, and Verify with `objdump`:
```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64d -march=rv64gc -o 1to9_custom.o 1to9_custom.c load.S
spike pk 1to9_custom.o
# Output: Sum of numbers from 1 to 9 is 45

# Inspect <main> and <load>
riscv64-unknown-elf-objdump -d 1to9_custom.o | grep -A 20 "<main>:"
riscv64-unknown-elf-objdump -d 1to9_custom.o | grep -A 15 "<load>:"
```

<!-- Add your 1to9_custom Spike & objdump screenshots below -->
<!-- ![1to9_custom Spike Execution](images/1to9_custom_spike.png) -->
<!-- ![1to9_custom objdump](images/1to9_custom_objdump.png) -->

---
<img width="1366" height="768" alt="Screenshot (554)" src="https://github.com/user-attachments/assets/1643a6c5-e0bb-4fbc-a012-e81b20174925" />

## 6. Lab 2: Running C Program on Verilog `picorv32` CPU (`RV32IM`)

Using the workshop collateral repository ([`kunalg123/riscv_workshop_collaterals`](https://github.com/kunalg123/riscv_workshop_collaterals)), the compiled firmware runs directly on the **`picorv32.v`** 32-bit `RV32IM` Verilog processor core simulated via Icarus Verilog (`iverilog`).

### Verification Flow (`labs/rv32im.sh`):
```text
  [1to9_custom.c + load.S + start.S + syscalls.c + riscv.ld]
             │   [riscv64-unknown-elf-gcc -march=rv32im -mabi=ilp32]
             ▼
       firmware.elf
             │   [riscv64-unknown-elf-objcopy -O verilog]
             ▼
       firmware.tmp  ──▶  [hex8tohex32.py]  ──▶  firmware32.hex
                                                      │   [$readmemh inside testbench.v]
                                                      ▼
                                         [iverilog testbench.v picorv32.v]
                                                      │
                                                      ▼
                                          Hardware Simulation Output
```

### Commands:
```bash
cd ~
git clone https://github.com/kunalg123/riscv_workshop_collaterals.git
cd riscv_workshop_collaterals/labs
chmod +x rv32im.sh
./rv32im.sh
```

> **Toolchain Note on Ubuntu 22.04:** Because `picorv32.v` targets 32-bit `RV32IM` (`-march=rv32im -mabi=ilp32`), a multilib RISC-V toolchain (such as xPack GNU RISC-V Embedded GCC `v10.2.0-1.2` with `riscv64-unknown-elf-*` symlinks and `python-is-python3`) is used alongside the `~/riscv` Spike/PK toolchain.

<!-- Add your picorv32 simulation screenshot below -->
<!-- ![PicoRV32 Simulation](images/picorv32_sim.png) -->



<img width="1366" height="768" alt="Screenshot (561)" src="https://github.com/user-attachments/assets/f2c36955-724a-44cb-beed-9f7318723ba7" />

<img width="1366" height="768" alt="Screenshot (564)" src="https://github.com/user-attachments/assets/a68666c2-749a-424b-8cdc-800c9175f8d8" />

