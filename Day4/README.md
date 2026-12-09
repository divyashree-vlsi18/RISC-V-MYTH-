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





