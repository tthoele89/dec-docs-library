# Analysis of dtj-v04-03-1992.txt

## Document Identification

**Title:** NVAX-microprocessor VAX Systems
**Source:** Digital Technical Journal, Volume 4 Number 3, Summer 1992
**Publisher:** Digital Equipment Corporation
**Document Number:** EY-j884E-DP

---

## 1. Document Title and Purpose

This is the **Summer 1992 issue of the Digital Technical Journal** devoted entirely to the **NVAX microprocessor** and systems based on it. The NVAX (and its variant NVAX+) was Digital Equipment Corporation's fastest VAX microprocessor implementation and served as the common theme connecting all papers in this issue. The journal documents the complete story of NVAX development from architecture through verification to systems implementation.

---

## 2. Hardware Architecture Details

### NVAX/NVAX+ Microprocessor Chip

The NVAX is a **single-chip, high-performance VAX microprocessor** implemented in Digital's **CMOS-4 technology** (0.75-micrometer process, 3.3-volt operation).

**Key Chip Specifications:**
- **Transistors:** 1.3 million
- **Die size:** 16.2 mm x 14.6 mm
- **Cycle time:** 12 ns typical (83.3 MHz), with variants at 74.4 MHz (14 ns) and 62.5 MHz (16 ns)
- **NVAX+ frequency:** 90.9 MHz (11 ns cycle)
- **Power dissipation:** 14 watts average at 12 ns cycle
- **Package:** 339-pin through-hole pin grid array (NVAX), 431-pin PGA (NVAX+)

**Functional Units (5-box architecture):**
- **I-box:** Instruction fetch, decode, and branch prediction (2KB virtual instruction cache)
- **E-box:** Integer/logical instruction execution, microcode control (1,600-word control store)
- **F-box:** Floating-point and integer multiply execution (4-stage pipeline)
- **M-box:** Address translation, primary cache interface (96-entry translation buffer)
- **C-box:** External cache and system bus interface

### Cache Hierarchy
- **Level 1 - VIC (Virtual Instruction Cache):** 2KB, direct-mapped, 32-byte blocks
- **Level 2 - P-cache (Primary Cache):** 8KB, two-way set-associative, 32-byte blocks
- **Level 3 - B-cache (Backup Cache):** 128KB to 8MB, external write-back cache

### CMOS-4 Process Technology
Fourth-generation CMOS featuring:
- Three layers of metal interconnect
- Salicide processing
- Precision resistors
- Local interconnect
- Deep diffusion ring

---

## 3. Specific Features Related to VAX 7000/10000

The NVAX+ chip variant was specifically designed for use in **VAX 7000 Model 600** and **VAX 10000 Model 600 systems**. This variant provides compatibility with the DECchip 21064 microprocessor interface through the **EDAL (External Data and Address Lines) bus**.

**VAX 7000/10000 Integration:**
- The **NEXMI chip** serves as the routing and control interface between NDAL (NVAX external bus), XMI2 system bus, and ROMBUS
- **XMI2 corner bus interface** connects processor modules to the system interconnect
- Directory-based broadcast coherence protocol for multiprocessing support
- NDAL operates at 36 ns cycle time (one-third CPU frequency)

**Performance Benchmarks (VAX 6000 Model 600 vs Model 500):**
| Benchmark | Model 600 | Model 500 |
|-----------|-----------|-----------|
| SPECmark  | 40.5      | 15.3      |
| SPECint   | 30.9      | 14.2      |
| SPECfp    | 48.6      | 16.1      |
| VUPs      | 30.2      | 12.4      |

---

## 4. Technical Specifications

### Pipeline Organization (Macropipeline)

The NVAX implements a **macropipeline architecture** where:
- The I-box acts as a load/store engine, dynamically prefetching operands
- Multiple VAX macroinstructions are processed in parallel by autonomous functional units
- Each functional unit has an internal micropipeline allowing new operations to start each cycle
- Result: **one basic CISC macroinstruction retired per cycle** (similar to simple RISC designs)

**Pipeline Segments (S0-S8):**
- S0: Instruction fetch from VIC
- S1: Instruction decode, specifier parsing
- S2: Specifier evaluation, translation buffer access
- S3: Memory request initiation
- S4: Integer/logical execution, floating-point pipeline start
- S5: Address translation, PA queue access
- S6: P-cache access
- S7: Result store / register write
- S8: Instruction completion

### Branch Prediction
- **512-entry x 4-bit branch prediction array**
- 2-cycle penalty for any conditional/unconditional branch
- 4-cycle penalty for branch mispredict (taken)
- 6-cycle penalty for branch mispredict (not taken)

### Floating-Point Pipeline
Four-stage pipeline with dynamic bypass:
- Stage 1: Exponent difference, fraction multiplication recoding
- Stage 2: Alignment, fraction multiplication, zero/leading-one detection
- Stage 3: Normalization, fraction addition, miniround
- Stage 4: Rounding, exception detection, condition code evaluation
- Dynamically bypassed when full round not required (effective 3-stage pipeline)

### External Cache (B-cache)
- Configurable sizes: 128KB, 256KB, 512KB, 2MB
- 32-byte block size (NVAX); 64-byte on NVAX+ in VAX 7000/10000
- ECC protection on tags and data (single-bit correction, double-bit detection)
- Write packing for consecutive quadword writes
- Software-programmable clock ratios (1/2, 1/3, 1/4 of CPU frequency)

---

## 5. System Architecture Details

### VAX 6000 Model 600 Processor Module

The processor module contains:
- **NVAX microprocessor**
- **NEXMI ASIC** (250,000 transistors, 0.595" x 0.586" die)
- Backup cache SRAMs
- XMI2 corner bus interface

**Module Specifications:**
- Size: 11.024" x 9.18"
- 10-layer module (4 signal, 4 power/ground, 2 component)
- 0.010" vias
- Signal minimums: 5-mil etch / 75-mil space
- Clock minimums: 10-mil etch / 40-mil space

### NEXMI Chip Functions
The NEXMI provides interface between NVAX and VAX 6000 system:
- NDAL bus arbitration
- NDAL receive and transmit logic
- NDAL/XMI2 queues (write-back queue, non-write-back queue, responder queue)
- XMI2 bus control logic
- System support control (SSC) logic

### Multiprocessing Support
- **Symmetric multiprocessing** architecture
- **Directory-based coherence protocol** for cache consistency
- NDAL supports multiple outstanding read and write requests
- Snoopy and directory-based protocols both investigated (directory chosen for performance in existing platforms)
- NVAX+ allows external cache coherence policy configuration via system support logic

---

## 6. Unique or Notable Design Elements

### Patchable Control Store (PCS)
- **20-entry PCS** supplementing the 1,600-word microcode ROM
- CAM/RAM pairs for patch address and patch microword
- Accessed in parallel with main control store
- **Critical for debug:** Used to identify and work around bugs in first-pass silicon
- Example: Microcode patch injected synchronization primitive into M-box to correct design error
- Enabled VMS boot on first-pass chips within 16 days of wafer receipt

### Performance Monitoring Environment
- **Two 64-bit performance counters** per CPU
- Hardware counters implemented in CPU, memory-resident quadword counters
- Microcode-serviced interrupt when counters reach half-full state
- Can correlate counts with process context, CPU modes (interrupt, kernel, exec, supervisor, user)
- Used for system behavior analysis and performance tuning

### CAD Tools Developed for NVAX
Several proprietary tools were created specifically for this 1.3M-transistor chip:

| Tool | Purpose |
|------|---------|
| **CHANGO** | Two-state, compiled, straight-line gate-level simulator (8x faster than event-driven simulators) |
| **NTV** | Static timing verifier, processed 350,000 circuits and 42,000 timing constraints |
| **HI LEX** | Hierarchical netlist extractor for layouts with 1M+ transistors |
| **REX** | Interconnect resistance extractor |
| **CUP** | Capacitance extractor handling fringing and lateral capacitances |
| **WAWOTH** | RC delay, IR noise, and electromigration analyzer |
| **SEGUE** | Text generation/expansion tool for pseudorandom test generation |
| **WLC** | Netlist comparison utility |

### Design Verification Strategy
- **15 logical bugs** found in first-pass design (none "show stoppers")
- **Pseudorandom exercisers** core verification methodology
- Approximately **75 million CPU cycles** simulated on CHANGO model
- VMS boot process simulated (25 million cycles)
- First-pass chips booted VMS within 10 days of prototype receipt

### Migration Path
NVAX provides both:
1. **Upgrade path** for existing VAX systems (chip-level compatibility)
2. **Migration path** to Alpha AXP systems (NVAX+ with DECchip 21064 interface)

---

## Key Statistics Summary

| Metric | Value |
|--------|-------|
| NVAX transistor count | 1.3 million |
| NVAX die size | 16.2 mm x 14.6 mm |
| NVAX cycle time | 12 ns (83.3 MHz) |
| NVAX+ cycle time | 11 ns (90.9 MHz) |
| Performance vs VAX-11/780 | >25x |
| SPECmark (VAX 6000 Model 600) | 40.5 |
| First-pass logical bugs | 15 |
| Days from wafers to VMS boot | 16 |
| Control store size | 1,600 words + 20-word PCS |
| Translation buffer entries | 96 |
| Branch prediction entries | 512 x 4 bits |
| NEXMI transistor count | 250,000 |

---

*Analysis compiled from Digital Technical Journal, Volume 4, Number 3, Summer 1992*
*Document ID: dtj-v04-03-1992.txt (424KB, ~7700 lines)*
