# Custom 8-bit Harvard-Architecture CPU (Digital)

A custom **8-bit Harvard-architecture CPU** (`1,095` components, `575` wires) designed and simulated in **Digital**, verified against **26 automated testcases** across **13 programs**.

## Architecture Overview
- **Harvard Memory Organization:** Separate `256 × 14-bit` dual-port program RAM (`pRAM`) and `256 × 8-bit` data/stack RAM (`rRAM`) with reset-clear and memory arbitration.
- **14-bit Instruction Set (ISA):** `6-bit` opcode (up to 64 instructions) + `8-bit` immediate/address operand.
- **Core Datapath & Control:** 8-bit `PC`, 14-bit `IR`, 2-bit main Control ASM (`IDLE`, `FETCH`, `EXECUTE`, `STOPPED`), general-purpose registers (`accA`, `accB`, `regC`, `regD`), 8-bit `SP`, `DJNZ` loop support, and `CALL`/`RET` subroutines.
- **ALU & Flags:** `Add`, `Sub`, `Mul`, `Div`, bitwise `AND`/`OR`/`XOR`/`NOT`, 4 single-cycle barrel shifters (`SHL`, `SHR`, `ROL`, `ROR`), and comparison flags (`eq`, `gr`, `ls`).
- **Hardware Coprocessor ASMs:** Multi-cycle units for `isPrime`, 8-bit Euclidean `GCD`, 16-bit `Fibonacci`, and 16-bit `SSUM`.

## My Contributions
- **6-bit Opcode Decoder (`00-0000`–`11-1111`):** Designed the 64-line instruction decoder driving control and datapath enable signals.
- **Stack Pointer (`SP`) & Memory Control:** Implemented the 8-bit `SP` register (`SP-INC`, `SP-DEC`, `SPreset`) and stack addressing for stack operations and `CALL`/`RET`.
- **Hardware GCD ASM:** Built the multi-cycle Euclidean subtraction state machine (`gcdX`, `gcdY`, `gcdBusy`) with CPU stall handshaking (`gcdHold`).
- **Hardware SSUM ASM (16-bit Accumulator):** Built a 4-state summation unit (`ssumState`, 16-bit `ssumTotal`, 8-bit `ssumAddr`) with `rRAM` arbitration (`ssumRAMsel`, `ssumHold`) and high/low byte writes.

## Team (4 Members)
- **Opcode Decoder, `SP`, `GCD` ASM, `SSUM` ASM:** จตุรวิทย์ ประจักษ์วิทย์ (Jaturawit Prajakwit)
- **Control Unit, Main ASM, PC, IR, `pRAM`:** พรหมพิริยะ หาญประเสริฐ
- **`rRAM`, Register Bank, ALU, Presentation:** อภิวิชญ์ ส่งศรี
- **`FIB` ASM, Flags, `isPrime`, Report:** กิตติพิชญ์ อนุดวง

## How to Run
1. Open [Digital](https://github.com/hneemann/Digital).
2. Load `DigLo69_Project-6933036121-2460839.dig`.
3. Run the 26 built-in `Testcase` blocks (`01_P01T01` – `26_P13T02`) via **Simulation → Run Tests**.
