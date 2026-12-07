# Day 1: Introduction to RISC-V ISA and GNU Compiler Toolchain

[← Back to Main Repository](../README.md)

---

## 📌 Topics Covered
1. [From High-Level Program to Hardware Execution](#1-from-high-level-program-to-hardware-execution)
2. [Introduction to RISC-V ISA & Extensions](#2-introduction-to-risc-v-isa--extensions)
3. [Lab 1: Compiling C Code (`sum1ton.c`) & Disassembly (`objdump`)](#3-lab-1-compiling-c-code-sum1tonc--disassembly-objdump)
4. [Comparing `-O1` vs `-Ofast` & Hex Instruction Counting](#4-comparing--o1-vs--ofast--hex-instruction-counting)
5. [Lab 2: Running & Interactive Debugging on Spike Simulator](#5-lab-2-running--interactive-debugging-on-spike-simulator)
6. [Lab 3: 64-Bit Number Representation (Unsigned & Signed)](#6-lab-3-64-bit-number-representation-unsigned--signed)

---

## 1. From High-Level Program to Hardware Execution

A CPU only understands binary machine instructions (`0`s and `1`s). Converting an application into silicon execution flows through clear abstraction layers:

```text
  C Program (.c)
        │   [Compiler: gcc / riscv64-unknown-elf-gcc]
        ▼
  RISC-V Assembly (.S / .s)
        │   [Assembler]
        ▼
  Machine Code / ELF Object (.o)
        │   [Linker]
        ▼
  Hardware Execution (Spike ISA Simulator / Verilog RTL CPU)
```

* **Instruction Set Architecture (ISA):** The formal contract between software and hardware (registers, instructions, addressing modes, and data types).

---

## 2. Introduction to RISC-V ISA & Extensions

| ISA Variant | Width | Meaning |
| :--- | :---: | :--- |
| **`RV32I`** | 32-bit | Base 32-bit Integer ISA |
| **`RV64I`** | 64-bit | Base 64-bit Integer ISA (`XLEN = 64`) |
| **`M`** | — | Integer Multiplication & Division |
| **`A`** | — | Atomic Memory Operations |
| **`F` / `D`** | — | Single-Precision (`32-bit`) / Double-Precision (`64-bit`) Floating Point |
| **`C`** | — | Compressed 16-bit Instructions (reduces code size) |
| **`G`** | — | General-purpose shortcut representing **`IMAFD`** (`RV64GC` = `RV64IMAFDC`) |

---

## 3. Lab 1: Compiling C Code (`sum1ton.c`) & Disassembly (`objdump`)

Source file: [`code/sum1ton.c`](code/sum1ton.c)

### Step 1: Native x86 Compilation & Execution
```bash
gcc sum1ton.c
./a.out
# Output: Sum of numbers from 1 to 5 is 15
```
<img width="1366" height="768" alt="Screenshot (500)" src="https://github.com/user-attachments/assets/287cbac7-67b9-4a96-8d54-c5282a6e0163" />
example2: sum of number from 1 to 100 is 5050
<img width="1366" height="768" alt="Screenshot (501)" src="https://github.com/user-attachments/assets/87d5f5a9-aa7c-482f-a0ad-db033606ab1a" />

### Step 2: RISC-V Cross-Compilation (`-O1` and `-Ofast`)
* For pure 64-bit integer ISA (`RV64I`):
  ```bash
  riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
  ```
* For general-purpose compressed 64-bit ISA (`RV64GC`):
  ```bash
  riscv64-unknown-elf-gcc -O1 -mabi=lp64d -march=rv64gc -o sum1ton.o sum1ton.c
  ```

### Step 3: Disassembling `<main>` with `objdump`
```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
# Inside less: type /main and press Enter (press q to quit)
```
Or print `<main>` directly:
```bash
riscv64-unknown-elf-objdump -d sum1ton.o | grep -A 20 "<main>:"
```

<!-- Add your -O1 objdump screenshot below -->
<!-- ![sum1ton -O1 objdump](images/sum1ton_objdump_o1.png) -->

---

## 4. Comparing `-O1` vs `-Ofast` & Hex Instruction Counting

Because RISC-V memory is **byte-addressable**, we can compute exact function size and instruction count directly from the hex start and end addresses:

### A. `-O1` vs `-Ofast` Optimization Impact (`RV64I`)
* **At `-O1` (`15` instructions, `60` bytes):**
  * Start of `<main>`: `10184`, next function `<atexit>`: `101c0`
  * Size: $101\text{c}0_{\text{hex}} - 10184_{\text{hex}} = 3\text{C}_{\text{hex}} = 60\text{ bytes}$
  * Every `RV64I` instruction is `4` bytes (`32` bits): $60 \div 4 = \mathbf{15\text{ instructions}}$.
  * Notice GCC precomputed the sum `5050` (`0x1000 + 954 = 0x13ba` loaded into `a2` via `lui`/`addi`), yet still kept `3` loop countdown instructions (`li a5,100`, `addiw a5,a5,-1`, `bnez`).
* **At `-Ofast` (`12` instructions, `48` bytes):**
  ```bash
  riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
  ```
  * Start of `<main>`: `100b0`, next function `<register_fini>`: `100e0`
  * Size: $100\text{e}0_{\text{hex}} - 100\text{b}0_{\text{hex}} = 30_{\text{hex}} = 48\text{ bytes} \Rightarrow \mathbf{12\text{ instructions}}$.
  * Dead loop instructions are completely eliminated!

### B. Code Size Comparison: `RV64I` vs `RV64GC` (Compressed `C` Extension)
Running the exact same `sum1ton.c` with `-march=rv64gc -mabi=lp64d`:
* At **`-O1`**: `<main>` (`101d8` to `10200`) still has **`15` instructions** (`10` compressed 2-byte instructions + `5` 4-byte instructions), taking **only `40` bytes (`0x28`)** instead of `60` bytes!
* At **`-Ofast`**: `<main>` (`1013c` to `1015c`) shrinks to **`12` instructions** in **only `32` bytes (`0x20`)**!

<!-- Add your -Ofast objdump screenshot below -->
<!-- ![sum1ton -Ofast objdump](images/sum1ton_objdump_ofast.png) -->

---
<img width="1366" height="768" alt="Screenshot (516)" src="https://github.com/user-attachments/assets/3acceb7d-31a1-412f-81dd-979e2597203e" />

## 5. Lab 2: Running & Interactive Debugging on Spike Simulator

### Normal Execution via Proxy Kernel (`pk`)
```bash
spike pk sum1ton.o
# Output: Sum of numbers from 1 to 100 is 5050
```

### Interactive Single-Step Debugging (`spike -d`)
```bash
spike -d pk sum1ton.o
```

Inside the `(spike)` debugger prompt (using your `<main>` start address, e.g. `1013c`):
```text
(spike) until pc 0 1013c   # Run until start of <main> (pauses before executing 1013c)
(spike)                    # Press Enter to single-step (executes lui a2, 0x1)
(spike) reg 0 a2           # Inspect register a2 -> 0x0000000000001000 (4096)
(spike) reg 0 sp           # Check stack pointer before & after addi sp, -16 (drops by 0x10)
(spike) reg 0 a1           # Check n = 100 (0x64) before jal <printf>
(spike) q                  # Exit Spike debugger
```

#### Key Observations from Live Stepping:
* `c.lui a2, 0x1` loads `0x1000` (`4096`), followed by `addi a2, a2, 954` giving `0x13ba` (`5050`).
* `c.addi sp, -16` moves stack pointer `sp` down by 16 bytes (`0x3ffffffb50` $\rightarrow$ `0x3ffffffb40`) to allocate stack frame space for `ra`.
* `jal` jumps directly to `<printf>` (`0x1050e`), passing arguments in `a0` (string pointer), `a1` (`100`), and `a2` (`5050`).

<!-- Add your Spike interactive debug screenshot below -->
<!-- ![Spike Debugging](images/spike_debug.png) -->

---

## 6. Lab 3: 64-Bit Number Representation (Unsigned & Signed)

### A. Unsigned 64-Bit Integer (`unsignedHighest.c`)
Source file: [`code/unsignedHighest.c`](code/unsignedHighest.c)

* Range of `unsigned long long int` (`64` bits): $0$ to $2^{64} - 1 = \mathbf{18446744073709551615}$.
```bash
gcc unsignedHighest.c -lm && ./a.out
riscv64-unknown-elf-gcc -Ofast -mabi=lp64d -march=rv64gc -o unsignedHighest.o unsignedHighest.c -lm
spike pk unsignedHighest.o
```
<img width="1366" height="768" alt="Screenshot (531)" src="https://github.com/user-attachments/assets/3d844c15-fea6-4284-96ff-c099f277f24f" />

#### Important Type-Casting Observation (`pow(2, 10) * -1`):
| C Expression | Behavior | Output (`%llu`) |
| :--- | :--- | :--- |
| `(unsigned long long int)(pow(2,10) * -1)` | Converting negative float (`-1024.0`) **directly** to `unsigned` clamps to `0` | **`0`** |
| `(signed long long int)(pow(2,10) * -1)` | Converts `-1024.0` to 64-bit two's complement (`-1024`), then read as unsigned ($2^{64} - 1024$) | **`18446744073709550592`** |

<img width="1366" height="768" alt="Screenshot (534)" src="https://github.com/user-attachments/assets/839162d1-e525-420a-8fa2-4d7d108797bc" />

### B. Signed 64-Bit Integer (`signedHighest.c`)
Source file: [`code/signedHighest.c`](code/signedHighest.c)

* Range of `signed long long int` (`64` bits, MSB is sign bit, two's complement):
  * **Maximum positive:** $2^{63} - 1 = \mathbf{9223372036854775807}$
  * **Minimum negative:** $-2^{63} = \mathbf{-9223372036854775808}$
```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64d -march=rv64gc -o signedHighest.o signedHighest.c -lm
spike pk signedHighest.o
```
<img width="1366" height="768" alt="Screenshot (539)" src="https://github.com/user-attachments/assets/4edb6e16-e8d4-4bc7-857d-aad296a8e241" />
<img width="1366" height="768" alt="Screenshot (541)" src="https://github.com/user-attachments/assets/7fb6c7e2-9b94-41a8-9d62-ad32792246d8" />

<!-- Add your unsigned/signed lab screenshot below -->
<!-- ![Unsigned and Signed 64-bit Output](images/unsigned_signed_output.png) -->
