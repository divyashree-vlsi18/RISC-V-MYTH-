# RISC-V based MYTH (Microprocessor for You in Thirty Hours)

This repository documents the labs, assembly/C programs, simulation results, and hardware architecture concepts from the **5-Day RISC-V based MYTH Workshop**, conducted by **VLSI System Design (VSD)** and **Redwood EDA**.

---

## 📂 Repository Structure (Day-Wise Organization)

Each workshop day has its own dedicated folder containing structured technical notes (`README.md`), source files (`code/`), and screenshots (`images/`):

```text
RISC-V-MYTH-/
├── README.md                    # Main workshop overview & navigation index
├── Day1/
│   ├── README.md                # Day 1 notes: RISC-V ISA, GCC/objdump, Spike, 64-bit numbers
│   ├── code/
│   │   ├── sum1ton.c
│   │   ├── unsignedHighest.c
│   │   └── signedHighest.c
│   └── images/
└── Day2/
    ├── README.md                # Day 2 notes: ABI, Instruction Formats, load.S + C, PicoRV32
    ├── code/
    │   ├── 1to9_custom.c
    │   └── load.S
    └── images/
```

---

## 📅 Workshop Index

| Day | Topic | Detailed Notes | Status |
| :---: | :--- | :--- | :---: |
| **Day 1** | **Introduction to RISC-V ISA & GNU Compiler Toolchain** (`sum1ton.c`, `objdump`, `spike`, `unsigned`/`signed` 64-bit) | 👉 **[Day 1 Documentation](Day1/README.md)** | ✅ Complete |
| **Day 2** | **Application Binary Interface (ABI) & Basic Verification Flow** (`ld`/`add`/`sd`, I/R/S formats, `1to9_custom.c` + `load.S`, `picorv32`) | 👉 **[Day 2 Documentation](Day2/README.md)** | ✅ Complete |
| **Day 3** | **Digital Logic with TL-Verilog & Makerchip** *(In Progress)* | *Coming next* | 🔄 In Progress |
| **Day 4** | **Basic RISC-V CPU Microarchitecture** | *Upcoming* | ⏳ Pending |
| **Day 5** | **Complete Pipelined RISC-V CPU Microarchitecture** | *Upcoming* | ⏳ Pending |

---

## 🛠️ Tools & Environment

* **OS:** Ubuntu 22.04 LTS (WSL2)
* **Native & RISC-V Cross-Compilers:** `gcc`, `riscv64-unknown-elf-gcc` (prebuilt Newlib & xPack `v10.2.0-1.2` multilib for `rv32i` / `rv32im` / `rv64i` / `rv64gc`)
* **Disassembler & Binary Utilities:** `riscv64-unknown-elf-objdump`, `riscv64-unknown-elf-objcopy`
* **ISA Simulator & Proxy Kernel:** `spike` (`riscv-isa-sim`) & `pk` (`riscv-pk`)
* **RTL Simulator & Waveform Viewer:** Icarus Verilog (`iverilog`), GTKWave
* **HDL / Platform:** Verilog (`picorv32.v`), TL-Verilog (Makerchip)

---

## 🚀 Quick Command Reference

| Task | Command |
| :--- | :--- |
| **Native C Compile & Run** | `gcc <file>.c -lm && ./a.out` |
| **RISC-V Compile (`RV64GC`)** | `riscv64-unknown-elf-gcc -Ofast -mabi=lp64d -march=rv64gc -o <out>.o <file>.c` |
| **RISC-V Compile (`RV64I`)** | `riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o <out>.o <file>.c` |
| **Disassemble ELF** | `riscv64-unknown-elf-objdump -d <out>.o \| less` |
| **Run on Spike Simulator** | `spike pk <out>.o` |
| **Debug on Spike Interactive** | `spike -d pk <out>.o` |

---

## 🙌 Acknowledgements

* **Mentors:** Kunal Ghosh ([VLSI System Design](https://www.vlsisystemdesign.com/)) & Steve Hoover ([Redwood EDA](https://www.redwoodeda.com/))
* **Workshop Collateral Repository:** [`kunalg123/riscv_workshop_collaterals`](https://github.com/kunalg123/riscv_workshop_collaterals)
* **Author:** Divyashree (`divyashree-vlsi18`)
