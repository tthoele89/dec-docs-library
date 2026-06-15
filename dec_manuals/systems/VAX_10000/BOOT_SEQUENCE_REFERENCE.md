# VAX 7000/10000 Boot Sequence and Memory Diagnostic Reference

*Source: EY-Q755E-SG-0001 (Student Workbook) and EK-7001A-TS-001 (Troubleshooting Guide)*

---

## 1. Boot Sequence Overview

### Phase 1: SROM (Startup ROM)
- Processor loads instructions from SROM into VIC (Virtual Instruction Cache) on power-on
- SROM initializes processor, runs initial tests, initializes B-cache
- SROM loads GROM instructions from six GBus Flash ROMs into B-cache
- SROM performs checksum on the six Flash ROMs

### Phase 2: GROM (GBus Flash ROM Self-Tests)
- **After SROM completes**, processor starts executing GROM self-tests from B-cache
- GROM self-tests verify parts of the processor module NOT tested by SROM
- Tests numbered 1-11 for SROM, 12-56 for GROM (per-node LED codes)
- If GROM tests fail, LED shows failing test number

### Phase 3: Memory Configuration (CRITICAL)
- **After GROM tests complete successfully**, primary processor configures LSB memory
- Primary processor creates HWRPB (Hardware Restart Parameter Block) in memory
- Loads copy of console code and data from Flash ROMs into **LSB memory** (not just B-cache)
- Console cluster memory size ≈ 1 MB
- Then primary processor starts executing console code from LSB memory

### Phase 4: Console Ready
- Primary processor prints console prompt (>>>) on console terminal
- Console is multitasking, uses interrupts Priority 0-7

---

## 2. Self-Test Display (ST1, ST2, ST3)

Self-test results displayed as 16-character grid (nodes 0-F):

| Line | Name | What's Tested |
|------|------|--------------|
| **ST1** | Initial Self-Test | CPU on-board logic, register file, ALU, cache control |
| **ST2** | CPU/Memory Tests | Memory array tests + CPU-specific logic NOT tested during ST1 |
| **ST3** | Multiprocessor Tests | Inter-CPU communication, IOP module, multiprocessor coherence |

**Key**: ST2 is the CPU/memory test — this is where MS7AA gets tested. A minus sign at ST2 or ST3 means memory or CPU/memory tests failed.

Example display (successful):
```
F E D C B A 9 8 7 6 5 4 3 2 1 0
+ + + + + + + +   + + + +   + +
BPD: (boot processor designation lines)
ST1: + + +
ST2: + + +   + + + +
ST3: + + +   + + + +
```

---

## 3. GROM Memory Tests (What GROM Does)

From the workbook (line 5505-5509):
> "The GROM instructions run the remaining self-tests, including memory tests over the LSB. The primary processor, still running console instructions, sets up console software structures, including the HWRPB, in memory."

**Critical insight**: Memory tests happen BEFORE LMMR registers are configured. The memory test uses a different addressing mechanism than the post-configuration LMMR-based routing.

### How GROM Identifies Memory Modules
From the console interleave algorithm (line 11040-11041):
> "Checks the LDEV registers and finds out which are LMEM modules (4000 in LDEV <15:00>)"

LDEV register format:
- LDEV<15:0> = DTYPE (Device Type)
  - Bit 15: processor node (1=CPU)
  - Bit 14: memory node (1=MEM) — **0x4000 for MS7AA**
  - Bit 13: I/O node (1=I/O) — **0x2000 for IOP**
- LDEV<31:16> = DREV (Device Revision)

Known DTYPE values:
- 0x8001 = KN7AA (Alpha processor)
- 0x8002 = KA7AA (VAX processor)
- **0x4000 = MS7AA (memory)**
- 0x4002 = MS7BB (memory variant)
- 0x2000 = IOP

### LMMR (Local Memory Mapping Register) Setup
- Each CPU and IOP has 8 LMMR registers (LMMR0-7), one per node slot
- LMMRs are COPIES of AMR (Address Mapping Register) on memory modules
- LMMR<0> = **ENABLE bit** — if 0, that node's LMMR is disabled
- When slot n does NOT contain memory, LMMRn ENABLE bit = 0
- LMMR loaded by console AFTER GROM memory tests pass
- Before LMMR setup, memory routing uses different mechanism

---

## 4. Memory Interleave Configuration

### Default Algorithm
1. Size memory to find total amount
2. Order large to small, like-sized nodes ascending
3. Divide remaining total by largest of remaining group
4. Get number of ways to interleave (1, 2, or 4) by rounding down
5. Group sets from ordered list until total is reached

### Example: 4×64MB at nodes 3,4,5,6 and 1×128MB at node 7
- Nodes 7, 6, 5, 4 interleave in 4-way configuration
- Node 3 gets remaining 64MB

### Memory String
- A memory string is the smallest part of memory capable of reading/writing 64 bytes in one operation
- LSB memory modules organize DRAM into banks and strings

---

## 5. MS7AA Device Register (LDEV)

Located at **node base + 0x00** (e.g., MS7AA node 4 LDEV at 0x4C0):
- R/W register
- Loaded during initialization to identify the module

| Field | Bits | Access | Description |
|-------|------|--------|-------------|
| DREV | 31:16 | R/W | Device revision level |
| DTYPE | 15:0 | R/W | Device type identifier |

**MS7AA DTYPE = 0x4000** (bit 14 = memory node)

---

## 6. Diagnosis: Why GROM Loops on addr=0x0

### Observations from emulator trace:
1. GROM starts executing from B-cache after SROM (PC=0x40A0C0D0)
2. CPU writes `0x808f52` to `addr=0x0` via `WRITE_QW` command
3. MS7AA sees the write (`MEM WRITE: addr=0x0 data=0x808f52`)
4. MS7AA **NACKs** — `handle_memory_write` returns false
5. CPU retries infinitely

### Analysis

**0x808f52 decoded**:
- DREV = 0x808f (bits 31:16)
- DTYPE = 0x4052 (bits 15:0) — NOT a standard MS7AA DTYPE

This doesn't match MS7AA's expected LDEV value of 0x4000. So either:
1. GROM is writing to a different register (not LDEV)
2. The address 0x0 is NOT a node register address, it's a memory address
3. The MS7AA's memory write handler has a bug

**The key question**: Is MS7AA supposed to claim PA 0x0?

The MS7AA node 4's memory array is addressed via LMMR-based routing. The base address and range depend on the interleave configuration. Before LMMR is set up (during GROM memory tests), the addressing might be different.

**Possibility**: GROM uses a simpler address decoding during memory tests — it writes to what it BELIEVES is MS7AA memory space at offset 0x0. The MS7AA might need to acknowledge ALL writes in its address range, even before LMMR is configured.

**Another possibility**: The write to 0x0 with data 0x808f52 is a command to MS7AA, not a memory write. The value might be a sub-address or command code that MS7AA is supposed to interpret and respond to.

### Next Steps for Investigation

1. **Verify MS7AA memory address range**: Confirm which PA range MS7AA node 4 should claim for its DRAM
2. **Check if GROM is writing to LDEV in node register space**: If so, the access should go through the node register path (offset 0x4C0 for node 4), not PA 0x0
3. **Understand 0x808f52 encoding**: What register/command does this value represent?
4. **Check MS7AA memory test response**: When GROM reads back from addr 0x0 after writing 0x808f52, what should MS7AA return?

---

## 7. From the Student Workbook: GROM Boot Flow

> "then load GROM instructions from the other six Flash ROMs (GBus) into backup cache.
> The GROM instructions run the remaining self-tests, including memory tests over the LSB.
> The primary processor, still running console instructions, sets up console software structures,
> including the HWRPB, in memory. The console and diagnostic programs from the other six Flash ROMs
> are then loaded into memory. The console then loads PALcode into memory and puts PALcode
> pointers into the HWRPB.
> The primary processor prints the console prompt on the console terminal"

---

## 8. Console Architecture

Processes (Priority 7 down to 0):
- **Priority 7**: Timer process (wakes sleeping processes)
- **Priority 6**: Power on process (gone before >>> prompt)
- **Priority 5**: Entry process (from reset or error)
- **Priority 3**: Shell process (parses commands, creates new processes)
- **Priority 0**: Idle process (runs when nothing else ready)

The console is multitasking and uses interrupts. Diagnostic tests are processes created by the shell.

---

*Last updated: 2026-05-01*
*Source: EY-Q755E-SG-0001 DEC 7000/10000 Diagnostics and Module Level Repair Student Workbook, EK-7001A-TS-001 VAX 7000 Advanced Troubleshooting*
