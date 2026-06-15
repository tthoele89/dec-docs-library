# Analysis of dtj-v04-04-1992.txt

## Document Identification

**Title:** Digital Technical Journal, Volume 4, Number 4 (Special Issue)
**Date:** April 1992
**Publisher:** Digital Equipment Corporation, Maynard, Massachusetts
**Document Number:** EY.J886E-DP
**ISSN:** 0898-901X

This is a special issue focused entirely on **Alpha AXP Architecture and Systems** - Digital Equipment Corporation's first 64-bit RISC architecture. The issue documents the engineering efforts behind the Alpha AXP architecture, including the DECchip 21064 microprocessor, system implementations (DEC 7000, DEC 10000, DEC 3000, DEC 4000), and the software ecosystem (OpenVMS AXP, compilers, binary translation).

---

## 1. Document Title and Purpose

The journal serves as a comprehensive technical record of Digital's Alpha AXP program - described as "a significant milestone in the company's history" and an architecture Digital believed would become "the universal platform for computing over the next 25 years."

**Primary Goals of Alpha AXP Architecture:**
- High performance
- Longevity
- Easy migration from the 32-bit VAX/VMS line

The issue contains papers covering:
- Alpha AXP Architecture (Richard L. Sites)
- 200-MHz 64-bit Dual-issue CMOS Microprocessor (DECchip 21064)
- Alpha Demonstration Unit (ADU) - prototype multiprocessor
- DEC 3000 AXP workstations
- DEC 4000 AXP departmental servers
- DEC 7000 and DEC 10000 AXP family (mid-range and mainframe)
- OpenVMS port from VAX to Alpha AXP
- GEM optimizing compiler system
- Binary translation (VEST for VAX->Alpha, mx for MIPS->Alpha)
- Database product porting
- DECnet for OpenVMS AXP
- Software simulators
- Program management

---

## 2. CPU/Microprocessor Architecture Details

### DECchip 21064 (First Alpha AXP Implementation)

**Key Specifications:**
- **Process:** 0.75-micrometer CMOS-4 (n-well, 3.3V)
- **Die Size:** 16.8 mm x 13.9 mm
- **Transistor Count:** 1.68 million
- **Power Dissipation:** 30 watts at 200 MHz from 3.3V supply
- **Package:** 431-pin Pin Grid Array (PGA)
- **Operating Speed:** Up to 200 MHz
- **Performance:** 400 MIPS / 200 MFLOPS (peak)

**Process Technology Details:**
| Feature | Specification |
|--------|---------------|
| Feature size | 0.75 micrometer |
| Channel length | 0.51 micrometer |
| Gate oxide | 10.5 nm |
| Vtn/Vtp | 0.5V / -0.5V |
| Power supply | 3.3V |
| Metal layers | 3 (AlCu) |
| Metal 1 pitch | 2.25 micrometer |
| Metal 2 pitch | 2.625 micrometer |
| Metal 3 pitch | 7.5 micrometer |

**On-Chip Caches:**
- **Instruction Cache (I-cache):** 8 KB
- **Data Cache (D-cache):** 8 KB
- **Translation Buffers:** 2 (associated with caches)
- **Write Buffer:** 4-entry, 32 bytes per entry

**Register Files:**
- **Integer Register File:** 32 entries x 64 bits (2 read, 1 write ports dedicated; additional shared ports for branch/load-store)
- **Floating-Point Register File:** 32 entries x 64 bits (2 read, 1 write ports dedicated; additional shared ports for branch/load-store)

**External Cache Support:** Integral support for external secondary cache interface

---

## 3. VAX 7000/10000 and DEC 7000/10000 AXP Specific Features

### Relationship Between VAX and Alpha AXP Systems

The DEC 7000 and DEC 10000 systems were designed as **common platform systems** capable of supporting either VAX processors (VAX 7000, VAX 10000 - introduced July 1992) or Alpha AXP processors (DEC 7000, DEC 10000).

A VAX microprocessor called **VAX+** was designed to be **pin-compatible** with the DECchip 21064, allowing users to upgrade from VAX to Alpha AXP by "a simple swap of CPU modules."

### DEC 7000 System Architecture
- 9 slots total (1 fixed for I/O port controller, 8 for CPUs/memory)
- Initial offering: up to 6 CPUs; architectural maximum: 16 CPUs
- Memory capacity: up to 14 GB (with single CPU module)
- Clock speed: 182 MHz DECchip 21064 (Model 610)

### DEC 10000 System Architecture
- Uses 200 MHz DECchip 21064
- More fully configured system with 12+ hour UPS
- Additional I/O subsystems and I/O expansion cabinets

### System Interconnect (LSB - Limited Short Bus)
- Limited-length, non-pended, pipelined, synchronous 128-bit bus
- 40-bit physical addresses (1 terabyte address space)
- Cycle time: 20 ns; Data rate: 800 MB/s; Utilized bandwidth: 640 MB/s
- Up to 3 pipelined transactions; all memory transfers are 64 bytes
- Distributed arbitration with LRU rotating priority for CPUs

### I/O Subsystem
- 4 I/O ports per system (XMI, Futurebus+, or custom interfaces)
- I/O port controller arbitrates at higher priority than CPUs for improved DMA latency

---

## 4. Technical Specifications Summary

### DECchip 21064 Microprocessor

| Specification | Value |
|--------------|-------|
| Architecture | 64-bit load/store RISC |
| Instruction Set | 168 instructions, all 32 bits wide |
| Virtual Address | 64 bits |
| Clock Speed | Up to 200 MHz |
| MIPS (peak) | 400 |
| MFLOPS (peak) | 200 |
| Die Size | 16.8 mm x 13.9 mm |
| Transistors | 1.68 million |
| Power | 30W @ 200 MHz, 3.3V |
| I-cache | 8 KB |
| D-cache | 8 KB |
| Integer Registers | 32 x 64-bit |
| FP Registers | 32 x 64-bit |

### DEC 7000/10000 System Comparison

| Specification | DEC 7000 | DEC 10000 |
|--------------|----------|-----------|
| CPU Speed | 182 MHz | 200 MHz |
| Max CPUs | 16 (6 initial) | 16 |
| Max Memory | 14 GB | 14 GB |
| Bus Bandwidth | 640 MB/s | 640 MB/s |
| Bus Cycle Time | 20 ns | 20 ns |
| Address Space | 1 TB (40-bit) | 1 TB (40-bit) |
| I/O Ports | 4 | 4 |

---

## 5. Instruction Set and Execution Pipeline Details

### Alpha AXP Architecture Principles

The architecture was designed to support **aggressive multiple instruction issue** implementations. Features eliminated to enable this:
- Condition codes, global exception enables
- Multiplier-quotient registers, string registers
- Branch delay slots, suppressed/skipped instructions
- Precise arithmetic exceptions, single-byte writes to memory

**Rationale:** These "hidden state" features create complexity that limits clock rate - with a 4-cycle pipeline at dual-issue, up to 6 prior instructions with pending writes plus the next 2 instructions create 36 register comparisons and 12 side-effect comparisons per issue decision.

### Integer Pipeline (7 stages, 5 ns each)

| Stage | Function |
|-------|----------|
| 0 | Instruction fetch |
| 1 | Icache access |
| 2 | Decode, swap, branch predict |
| 3 | Issue, RF read |
| 4 | ALU1 |
| 5 | ALU2, PC Gen |
| 6 | Write |

- Most ALU operations: single-cycle latency (complete in cycle 4)
- Cache latency: 3 cycles (access complete in cycle 6)

### Floating-Point Pipeline
- Shares stages 0-3 with integer pipeline
- Execution phase 3 cycles longer than integer
- 64-bit result every cycle (except divide)
- Supports both VAX and IEEE floating-point formats

### Dual-Issue Rules
1. Any load/store in parallel with any operate
2. Integer operate in parallel with floating operate
3. Floating operate in parallel with floating branch
4. Integer operate in parallel with integer branch

**Disallowed:** Integer store + floating operate; Floating store + integer operate

### Branch Handling
- Branch history table, subroutine return stack
- Compiler-based branch prediction
- Branch mispredict penalty: 4 cycles

---

## 6. Unique or Notable Design Elements

- **Cache coherence protocol** for multiprocessing (ADU prototype)
- **Bus-based interconnect** (vs. switch-based in previous ECL mainframes) - chosen for lower cost and simpler node design with CMOS
- **LSB non-pended pipelined bus** with stall function for precise timing
- **I/O atomic operations** via read-at-scheduled-priority + write-at-highest-priority scheme
- **64-bit virtual / 40-bit physical address** (1 TB space, 8-10 year life expectancy)
- **Binary translation tools:** VEST (VAX->Alpha) and mx (MIPS->Alpha) for software migration
- **Simulation environment:** Four simulators (Mannequin, ISP, AUD) for concurrent hardware/software development
- **Performance:** DEC 7000 Model 610 showed ~10% improvement over VAX 7000 Model 610

---

## Key Papers in This Issue

1. Alpha AXP Architecture - Richard L. Sites
2. A 200-MHz 64-bit Dual-issue CMOS Microprocessor - Daniel W. Dobberpuhl et al.
3. The Alpha Demonstration Unit - Charles P. Thacker et al.
4. Technical Description of the DEC 7000 and DEC 10000 AXP Family - Brian R. Allison & Catharine van Ingen
5. Porting OpenVMS from VAX to Alpha AXP - Nancy P. Kronenberg et al.
6. Binary Translation - Richard L. Sites et al.

---

*Analysis completed: 2026-04-18*
*Source: Digital Technical Journal, Volume 4, Number 4, April 1992*
