# 10K Project: VAX 10000 Emulator — Architecture & Implementation Plan

## Status: PLANNING PHASE

This document covers the planning and design for adding VAX 10000 (10K) support
to the existing `/root/v2/emulator/` codebase. The 6K (VAX 6000-660) is the
reference platform already implemented.

---

## 1. Architectural Comparison: 6K vs 10K

### 1.1 Bus Architecture — The Fundamental Difference

```
6K (VAX 6000-660):                    10K (VAX 10000):
─────────────────────                ──────────────────────
[KA66A×6] ──┐                        [KA7AA×6] ──┐
[MS65A×4] ──┼── XMI-2 ──┬── DWMBB ──┼── VAXBI ──┬── KDB50/DEBNK/DMB32
[XMI adapt] ─┘           │           │           │
                         │           └───────────┘
                    XMI slots 11-14   VAXBI cage (12 slots)
                    CIXCD/DEMNA

10K:
───────────────────────────
[KA7AA×6] ─── LSB ──┬── MS7AA memory
[MS7AA×?] ──┤        │
             └── XMI Channel 0 ── DEMFA/DEMNA/CIXCD/KFMSA
             └── XMI Channel 1 ── (redundant adapters)
```

The 10K eliminates the entire VAXBI layer. The LSB IS the system bus.
Everything — CPUs, memory, and I/O — attaches directly to the LSB.
Two XMI I/O channels bridge the LSB to the peripheral world.

### 1.2 Key Specifications

| Parameter | 6K (VAX 6000-660) | 10K (VAX 10000) |
|-----------|-------------------|------------------|
| **System bus** | XMI-2 + VAXBI (dual-bus) | LSB (single-bus) |
| **XMI slots** | 14 (XMI-2) | 9 (LSB nodes) |
| **VAXBI slots** | 12 (separate cage) | None |
| **Data path** | XMI: 128-bit; VAXBI: 32-bit | LSB: 128-bit |
| **Bandwidth** | XMI: 640MB/s; VAXBI: ~50MB/s | LSB: 640MB/s |
| **Clock** | XMI: 83.3 MHz | LSB: 50 MHz (20ns cycle) |
| **CPU** | KA66A (NVAX, 83.3MHz) | KA7AA (NVAX+, 90.9MHz) |
| **B-cache** | 2MB (KA66A) | 4MB (KA7AA) |
| **Memory** | MS65A (VAXBI, 128MB×4) | MS7AA (LSB, 64–512MB) |
| **I/O** | XMI+VAXBI adapters | XMI adapters only |
| **Max CPUs** | 6 KA66A | 6 KA7AA |
| **MP coherency** | None | NEXMI (directory-based) |

### 1.3 LSB vs XMI-2 + VAXBI — What You Gain

The 10K architecture is **simpler** than the 6K:

| 6K complexity | 10K replacement |
|--------------|-----------------|
| XMI-2 arbiter + VAXBI arbiter | Single LSB arbiter |
| DWMBB XMI↔VAXBI bridge (2-process) | None — LSB is unified |
| Separate VAXBI cage SHM | Integrated into LSB SHM |
| KDB50/VAXBI disk controller | KDB50/KFMSA XMI adapter |
| DEBNK/VAXBI Ethernet | DEMNA/XMI Ethernet |
| DMB32/VAXBI terminal | (Not on 10K — IOP module instead) |
| VAXBI doorbell + eventfd | LSB command/response cycles |

### 1.4 LSB Node Mapping (per 7000atm1.txt)

```
LSB card cage: 9 slots, centerplane design

Node 0: First CPU (primary boot processor)
Node 1: Additional CPU
Node 2: Additional CPU
Node 3: Additional CPU
Node 4: Additional CPU
Node 5: Additional CPU
Node 6: Additional Memory
Node 7: First Memory (base memory)
Node 8: IOP Module (fixed position)
```

This is different from 6K where XMI slots 1-6 are CPUs and 7-10 are memory.
On 10K, any slot 0-7 can hold a CPU or memory module (except slot 8 which is
always the IOP). The node number equals the slot number.

---

## 2. LSB Backplane Shared Memory Layout

### 2.1 Header (Nervous System)

Like XMI_Shared.hpp, but for the LSB bus:

```
Offset  0x00: global_tick       (uint64_t) — master heartbeat
Offset  0x08: cpu_ready_mask     (uint16_t) — SMP barrier (LSB has 9 nodes)
Offset  0x0A: halt_requested     (bool)     — freeze all nodes
Offset  0x0B: step_once          (bool)     — single-step
Offset  0x0C: terminate          (bool)     — shutdown signal
Offset  0x10: lsb_req            (uint16_t) — LSB arbitration CMD REQ
Offset  0x12: lsb_res_req        (uint16_t) — LSB RES REQ (memory responding)
Offset  0x14: lsb_gnt            (uint8_t)  — winning node ID
Offset  0x15: lsb_hold           (bool)     — bus busy/stall
Offset  0x18: lsb_bytes_xferred  (uint64_t) — throughput counter
Offset  0x20: lsb_sup_l          (bool)     — SUP L backpressure
Offset  0x21: lsb_resp_q[8]      (uint8_t)  — per-node queue depth (nodes 0-7)
Offset  0x30: address_bus         (uint64_t) — 32-bit LSB address
Offset  0x38: data_bus           (uint64_t) — low 64 bits
Offset  0x40: data_bus_hi         (uint64_t) — high 64 bits (octaword)
Offset  0x48: lsb_command         (uint8_t)  — LSB command opcode
Offset  0x49: lsb_confirm        (uint8_t)  — ACK/NACK/RETRY
Offset  0x4A: active_node        (uint8_t)  — current bus master
Offset  0x4B: interlock          (bool)     — read-lock-write sequence
Offset  0x4C: lsb_ident          (uint8_t)  — IDENT field (split transaction)
Offset  0x50: lsb_irq_mask       (uint16_t) — interrupt enable mask
Offset  0x52: lsb_irq_pending    (uint16_t) — nodes asserting IRQ
Offset  0x80: (pad to node regs)             — pad to 0xC0
Offset  0xC0: node_regs[9][16]   — LSB node registers per slot
Offset  0x? : ram[?]            — LSB memory space (up to 4GB addressable)
```

### 2.2 LSB Node Registers (per 7000atm1.txt §2.2)

Each LSB node has a CSR at its base address (node × 0x2000):

| Reg | Name | Description |
|-----|------|-------------|
| 0 | LDEV | Device type register |
| 1 | LBER | Bus error register |
| 2 | LCNR | Configuration register |
| 3 | LBESR0 | Bus error syndrome 0 |
| 4 | LBESR1 | Bus error syndrome 1 |
| 5 | LBECR0 | Bus error command 0 |
| 6 | LBECR1 | Bus error command 1 |
| 7 | LMMR0-7 | Memory mapping registers |
| 15 | LILID0-3 | Interrupt IDENT registers |
| 16 | LCPUMASK | CPU interrupt mask |
| 17 | LMBPR0-3 | Mailbox pointers |
| 18 | LIOINTR | I/O interrupt register |
| 19 | LIPINTR | Interprocessor interrupt |

### 2.3 LSB Command Opcodes

Similar to XMI but with LSB-specific codes (from 7000atm1.txt):

```
LSB_READ_QUAD    = 0x1  — Read 8 bytes
LSB_READ_OCTA    = 0x2  — Read 16 bytes
LSB_WRITE_QUAD  = 0x5  — Write 8 bytes
LSB_WRITE_OCTA   = 0x6  — Write 16 bytes
LSB_INTR_ACK     = 0xE  — Interrupt acknowledge
LSB_READ_RESPONSE = 0x86 — emulator internal (like XMI)
```

NEXMI commands (KA7AA cache coherency):
```
LSB_OREAD        = 0x3  — Ownership Read (RWITM)
LSB_WDISOWN      = 0x7  — Write Disown (B-cache flush)
LSB_EXCHANGE     = 0x8  — Exchange (B-cache data supply)
```

### 2.4 LSB Memory Space

Per 7000atm1.txt §2.2.3:
- LSB Memory Space: 0x0000_0000 – 0x1FFF_FFFF (512 MB, configurable)
- LSB I/O Space:   0x2000_0000 – 0x3FFF_FFFF (512 MB)
- LSB node space:  base + node × 0x2000 (8 KB per node)

LSB uses byte addressing (like XMI, unlike Q22 which used word addressing).

---

## 3. Component Mapping: 6K → 10K

### 3.1 Backplane

| 6K Component | 10K Replacement | Notes |
|------------|----------------|-------|
| `XMI_Shared.hpp` | `LSB_Shared.hpp` | New — 9 nodes, LSB commands |
| `XMI_Master.cpp` | `LSB_Master.cpp` | LSB arbiter, SMP barrier, I/O routing |
| `/dev/shm/vax_backplane` | `/dev/shm/vax10k_backplane` | Separate SHM for 10K |
| XMI I/O responder (inline) | Same — inline in LSB_Master | — |
| VAXBI cage SHM `/vax_VAXBI_Cage1` | **ELIMINATED** | No VAXBI on 10K |
| DWMBB doorbell | N/A | No DWMBB on 10K |

### 3.2 CPU Module

| 6K Component | 10K Replacement | Notes |
|------------|----------------|-------|
| `KA66A.hpp` | `KA7AA.hpp` | Mostly identical — NVAX+ ≈ NVAX |
| `KA66A_CPU.cpp` | `KA7AA_CPU.cpp` | Boot ROM path differs |
| `KA66A_Ibox.cpp` | **REUSE** `KA66A_Ibox.cpp` | Same instruction set |
| `KA66A_Mbox.cpp` | **REUSE** `KA66A_Mbox.cpp` | MMU/translation identical |
| `KA66A_Cbox.cpp` | **REUSE** `KA66A_Cbox.cpp` | Cache/Bus interface same |
| `KA66A_Boot.cpp` | `KA7AA_Boot.cpp` | LSB ROM → ISL → VMS (not VMB) |
| `KA66A_Console.cpp` | `KA7AA_Console.cpp` | LSB console UART |
| `KA66A_SSC.cpp` | `KA7AA_SSC.cpp` | LSB system clock |
| `ka66a_state.hpp` | `ka7aa_state.hpp` | Added: NEXMI state, larger B-cache tags |
| `NVAX_Regs.hpp` | `KA7AA_Regs.hpp` | Same + NEXMI registers |
| `KA66A_ROM.cpp` | `KA7AA_ROM.cpp` | LSB ROM stub (JMP to ISL loader) |

Key differences KA7AA vs KA66A:
1. **4MB B-cache** (vs 2MB) — larger tag array, more lines
2. **NEXMI** — directory-based cache coherence (B-map/P-map per line)
3. **5-box internal** — separate LEVI-A/B gate arrays vs single-chip NVAX
4. **Higher clock** — 90.9 MHz vs 83.3 MHz (microcode timing adjust)
5. **Boot** — LSB ROM → ISL (vs VAXBI/VMB)

### 3.3 Memory Controller

| 6K Component | 10K Replacement | Notes |
|------------|----------------|-------|
| `MS65A_Controller.cpp` | `MS7AA_Controller.cpp` | LSB bus protocol |
| `MS65A_Regs.hpp` | `MS7AA_Regs.hpp` | LSB node registers |
| MS65A probes VAXBI SHM | MS7AA probes LSB SHM | Different bus |
| MS65A snoop XMI cycles | MS7AA snoop LSB cycles | Different bus |

MS7AA supports 64MB–512MB modules (MS7AA-AA through MS7AA-DA).

### 3.4 I/O Adapters — XMI Side (Reuse from 6K)

These adapters already exist and work on XMI. On 10K they attach to the same
XMI bus but via the dual XMI channels on the LSB. The adapter processes
themselves need no changes — only the backplane they attach to changes.

| Adapter | 6K slot | 10K channel | Notes |
|---------|---------|-------------|-------|
| CIXCD | XMI 11-12 | XMI Ch 0/1 | CI VMScluster — major test target |
| DEMNA | XMI 13 | XMI Ch 0 | Ethernet/LANCE — reuse existing code |
| DEMFA | N/A | XMI Ch 0 | FDDI — new adapter |
| KDM70 | N/A | XMI Ch 0 | DSSI controller — new adapter |
| KFMSA | N/A | XMI Ch 0/1 | SCSI adapter — new adapter |

### 3.5 I/O Adapters — ELIMINATED (no VAXBI)

| 6K Adapter | Reason eliminated |
|-----------|------------------|
| KDB50 (VAXBI) | VAXBI gone — use KDM70 (DSSI) or KFMSA (SCSI) instead |
| DEBNK (VAXBI) | Ethernet now via DEMNA on XMI |
| DMB32 (VAXBI) | Terminal mux via IOP module slot 8 |
| TUK50 (VAXBI) | Tape via KFMSA or DSSI |
| DWMBB | Bridge gone — LSB is unified |

### 3.6 Storage Path

6K: VAX → XMI → DWMBB → VAXBI → KDB50 → RA92 disks
10K: VAX → LSB → XMI Channel → KDM70/KFMSA → disks

The MSCP protocol is identical. Only the transport path differs:
- **DSSI**: Different protocol (DSSI replaces MSCP over VAXBI)
- **KFMSA**: SCSI adapter
- **HSC90 via CI**: Same CI path as 6K (CIXCD → CI → HSC90)

---

## 4. Directory Structure

```
/root/v2/emulator/
├── hardware.ini           ← 6K configuration (unchanged)
├── hardware_10k.ini       ← 10K configuration (NEW)
├── CMakeLists.txt         ← Updated: 10K targets
│
├── include/
│   ├── LSB_Shared.hpp    ← NEW: LSB backplane SHM layout
│   ├── LSB_Master.hpp     ← NEW: LSB_Master header
│   ├── LSB_Regs.hpp      ← NEW: LSB register definitions (LDEV/LBER/etc.)
│   ├── LSB_Types.hpp     ← NEW: LSB command codes, node structures
│   ├── KA7AA.hpp         ← NEW (or renamed from KA66A.hpp)
│   ├── KA7AA_Regs.hpp    ← NEW: NEXMI + KA7AA-specific IPRs
│   ├── KA7AA_Console.hpp ← NEW: LSB console interface
│   ├── MS7AA_Regs.hpp    ← NEW: MS7AA register definitions
│   ├── HardwareConfig.hpp ← Updated: detect 10K config
│   ├── 10K/
│   │   └── (10K-specific types and constants)
│   └── (existing headers unchanged)
│
├── src/
│   ├── LSB_Master.cpp    ← NEW: LSB arbiter, SMP barrier, I/O routing
│   ├── MS7AA_Controller.cpp ← NEW: LSB memory controller
│   ├── ka7aa/            ← NEW: 10K CPU module
│   │   ├── KA7AA_CPU.cpp
│   │   ├── KA7AA_Ibox.cpp     (link/copy from ka66a/KA66A_Ibox.cpp)
│   │   ├── KA7AA_Mbox.cpp     (link/copy from ka66a/KA66A_Mbox.cpp)
│   │   ├── KA7AA_Cbox.cpp     (link/copy from ka66a/KA66A_Cbox.cpp)
│   │   ├── KA7AA_SSC.cpp
│   │   ├── KA7AA_Boot.cpp
│   │   ├── KA7AA_Console.cpp
│   │   ├── KA7AA_ROM.cpp
│   │   ├── KA7AA_Trace.cpp
│   │   └── ka7aa_state.hpp
│   │
│   │   (reuse ka66a/KA66A_Ibox.cpp — same instruction set)
│   │   (reuse ka66a/KA66A_Mbox.cpp — same MMU)
│   │   (reuse ka66a/KA66A_Cbox.cpp — same cache model, extended)
│   │
│   ├── demfa/            ← NEW: DEMFA FDDI adapter
│   │   ├── DEMFA_Adapter.cpp
│   │   └── DEMFA_Regs.hpp
│   ├── kdm70/            ← NEW: KDM70 DSSI controller
│   │   ├── KDM70_Controller.cpp
│   │   └── KDM70_Regs.hpp
│   ├── kfmsa/            ← NEW: KFMSA SCSI adapter
│   │   ├── KFMSA_Adapter.cpp
│   │   └── KFMSA_Regs.hpp
│   │
│   └── (existing adapters: CIXCD, DEMNA, etc. — unchanged)
│
├── common/               ← Shared libraries (unchanged)
│   ├── libci/            ← CI transport
│   ├── mscp/             ← MSCP protocol
│   └── decnet/           ← MOP/Ethernet
│
└── docs/
    └── 10K/              ← Existing 10K docs (reuse)
```

---

## 5. Implementation Phases

### Phase 1: LSB Backplane Foundation ⚙️

**Goal**: Get the LSB backplane and master process running.

| Task | File | Description |
|------|------|-------------|
| LSB SHM layout | `include/LSB_Shared.hpp` | 9-node layout, LSB commands, node regs at 0xC0 |
| LSB header | `include/LSB_Regs.hpp` | LDEV/LBER/LCNR/LIOINTR etc. bit definitions |
| LSB types | `include/LSB_Types.hpp` | Command opcodes, confirm codes |
| LSB master | `src/LSB_Master.cpp` | Parse `hardware_10k.ini`, fork children, arbiter loop |
| 10K config | `hardware_10k.ini` | 6×KA7AA, MS7AA, XMI channels 0–1 |
| CMakeLists | `CMakeLists.txt` | Add `lsb_master` target |

**LSB_Master.cpp design** (pattern-matched to `XMI_Master.cpp`):
```cpp
// Parse hardware_10k.ini — detect LSB system
// Create /dev/shm/vax10k_backplane SHM
// Fork: ka7aa_core (×6), ms7aa_controller (×N), xmi_channel_* (×2)
// Arbiter loop per tick:
//   1. global_tick++
//   2. SMP barrier (cpu_ready_mask — 9 nodes)
//   3. Interrupt delivery (lsb_irq_pending → vector lookup)
//   4. LSB I/O responder (node register reads)
//   5. Wait for cpu_ready_mask=0
```

### Phase 2: KA7AA CPU Module ⚙️

**Goal**: KA7AA running with LSB ROM → boots to >>> console prompt.

| Task | File | Description |
|------|------|-------------|
| KA7AA state | `src/ka7aa/ka7aa_state.hpp` | CPU state: GPRs, PSL, B-cache tags, NEXMI |
| KA7AA CPU | `src/ka7aa/KA7AA_CPU.cpp` | Entry point, sched_setaffinity, tick loop |
| Link reused code | `src/ka7aa/KA7AA_*.cpp` | Symlink or copy ka66a files |
| KA7AA ROM | `src/ka7aa/KA7AA_ROM.cpp` | LSB ROM stub: POST, boot, ISL loader |
| KA7AA boot | `src/ka7aa/KA7AA_Boot.cpp` | MOP boot via XMI/DEMNA |
| KA7AA console | `src/ka7aa/KA7AA_Console.cpp` | LSB console UART |
| KA7AA SSC | `src/ka7aa/KA7AA_SSC.cpp` | LSB system clock |
| CMakeLists | | Add `ka7aa_core` target |

**Key difference from KA66A**: The boot ROM on 10K loads the **ISL** (Initial System Loader)
from an InfoServer, not VMB. The LSB ROM shim probes Ethernet adapters on the XMI channels
and issues MOP REQUEST PROGRAM. ISL is then loaded and executed.

### Phase 3: MS7AA Memory Controller

| Task | File | Description |
|------|------|-------------|
| MS7AA regs | `include/MS7AA_Regs.hpp` | MS7AA-specific LSB node registers |
| MS7AA ctrl | `src/MS7AA_Controller.cpp` | LSB memory responder, ECC |

### Phase 4: XMI Channels (Reuse Adapters)

| Task | File | Description |
|------|------|-------------|
| DEMFA FDDI | `src/demfa/DEMFA_Adapter.cpp` | XMI→FDDI (ESP gate array, RMC/MAC/ELM chip set) |
| KDM70 DSSI | `src/kdm70/KDM70_Controller.cpp` | DSSI controller |
| KFMSA SCSI | `src/kfmsa/KFMSA_Adapter.cpp` | XMI→SCSI adapter |
| XMI channel master | `LSB_Master.cpp` | Routes LSB→XMI for I/O cycles |

### Phase 5: Storage & CI Path

| Task | Description |
|------|-------------|
| DSSI disks | DSSI protocol (different from MSCP/VAXBI) |
| KFMSA SCSI | SCSI command set |
| CI path | CIXCD on XMI Ch 0 → CI → HSC90 (same as 6K) |
| MOP boot | LSB ROM → DEMNA → InfoServer → ISL → VMS |

### Phase 6: Console & Monitor

| Task | Description |
|------|-------------|
| `10k_monitor` | TUI for 10K (pattern-matched to `VAX_Monitor.cpp`) |
| LSB console | Serial console on LSB UART |

### Phase 7: NEXMI Cache Coherency

| Task | Description |
|------|-------------|
| Directory protocol | B-map/P-map per B-cache line |
| OREAD/WDISOWN | Cache intervention on cross-CPU access |
| SHARED/DIRTY signals | LSB bus cache coherence |

---

## 6. Build System

### 6K vs 10K Build Targets

```bash
# 6K build (existing)
cd /root/v2/emulator/build
cmake -DPLATFORM=6K ..
make -j4

# 10K build (new)
mkdir -p /root/v2/emulator/build-10k
cd /root/v2/emulator/build-10k
cmake -DPLATFORM=10K ..
make -j4
```

The `PLATFORM` CMake variable selects `hardware.ini` vs `hardware_10k.ini`.

### New CMake Targets

```cmake
# 10K LSB system
add_executable(lsb_master    src/LSB_Master.cpp)
add_executable(ka7aa_core     src/ka7aa/KA7AA_CPU.cpp ...)
add_executable(ms7aa_controller src/MS7AA_Controller.cpp)

# 10K XMI adapters
add_executable(demfa_adapter src/demfa/DEMFA_Adapter.cpp)
add_executable(kdm70_controller src/kdm70/KDM70_Controller.cpp)
add_executable(kfmsa_adapter src/kfmsa/KFMSA_Adapter.cpp)

# 10K monitor
add_executable(10k_monitor  src/VAX_10K_Monitor.cpp)
```

---

## 7. Key Technical Decisions

### 7.1 Code Reuse Strategy

**Option A — Separate directories**: Copy `ka66a/` to `ka7aa/`, modify for NVAX+.
- Pros: Clean separation, easy to maintain differences
- Cons: Diverges from each other over time; double the code to maintain

**Option B — Single directory, PLATFORM ifdefs**: `#ifdef KA7AA` throughout.
- Pros: Changes propagate automatically, single source of truth
- Cons: #ifdef pollution throughout code

**Recommended — Option A for CPU, Option B for reused modules**:
- `ka66a/KA66A_Ibox.cpp` → `ka7aa/KA7AA_Ibox.cpp` (copy, identical for now)
- `ka66a/KA66A_Mbox.cpp` → `ka7aa/KA7AA_Mbox.cpp` (copy, same MMU)
- `ka66a/KA66A_Cbox.cpp` → `ka7aa/KA7AA_Cbox.cpp` (copy, extended cache)
- `ka66a/ka66a_state.hpp` → `ka7aa/ka7aa_state.hpp` (copy, extended)
- New files only for: boot ROM, console, SSC, NEXMI-specific IPRs

This allows the instruction set (Ibox) to be maintained as a single file that
both CPU variants inherit. When the instruction set diverges (e.g., NEXMI
IPR access), the divergence is localized.

### 7.2 SHM Segments

| Name | Purpose | Used by |
|------|---------|---------|
| `/dev/shm/vax_backplane` | 6K XMI backplane | Existing 6K system |
| `/dev/shm/vax_VAXBI_Cage1` | 6K VAXBI cage | Existing 6K system |
| `/dev/shm/vax10k_backplane` | 10K LSB backplane | New 10K system |
| `/dev/shm/vax10k_xmi_io` | 10K XMI I/O space | New 10K system |

Both systems can run simultaneously (different SHM segments).

### 7.3 Clock Domain

The 6K runs at 83.3 MHz XMI clock. The 10K LSB runs at 50 MHz (20ns cycle).
The tick loop in `LSB_Master.cpp` should use:
```cpp
constexpr uint64_t LSB_TICK_FS = 20'000'000; // 20ns = 50 MHz
// sleep_until(next_tick = now + LSB_TICK_FS)
```

### 7.4 Boot ROM Architecture

The 6K uses VMB (VAX Master Bootstrap) loaded via MOP over Ethernet from InfoServer.
VMB then performs device probing and boots VMS.

The 10K uses **ISL** (Initial System Loader) from an InfoServer. The LSB ROM:
1. Runs POST (Power-On Self-Test)
2. Probes LSB and XMI channels
3. Loads ISL via MOP over Ethernet
4. ISL performs system-specific initialization
5. ISL loads the VMS system root

The ROM shim for 10K is similar to 6K but:
- Probes XMI channels instead of VAXBI devices
- Loads ISL instead of VMB
- ISL path: `ISL_LVAX_V01` from InfoServer on DEBNK/DEMNA VLAN

### 7.5 CI Path (CIXCD)

The CIXCD adapter code is identical between 6K and 10K. The difference is:
- 6K: CIXCD attached to XMI-2 slots 11-12
- 10K: CIXCD attached to XMI channels 0-1 (which are on the LSB)

The adapter process `cixcd_adapter` reads its slot number from argv and attaches
to the correct backplane. Both `XMI_Master` and `LSB_Master` support spawning
child processes with slot numbers.

### 7.6 NEXMI (KA7AA Cache Coherency)

The 10K's KA7AA supports directory-based cache coherence via the NEXMI ASIC.
This is the most complex feature to implement. It involves:

1. **B-cache tags** — 4MB direct-mapped, 64-byte lines = 65,536 lines
2. **Directory** — B-map (bitmap of sharers) + P-map (sharing list) per line
3. **LSB coherency transactions**:
   - `OREAD` (0x3): Read with intent to modify — RWITM other sharers
   - `WDISOWN` (0x7): Write-disown — flush line to memory
   - `EXCHANGE` (0x8): Cache-to-cache data transfer
4. **SHARED/DIRTY signals** on LSB bus
5. **Intervention** — one CPU can intervene on another's cache line

For initial implementation, NEXMI can be a stub. Boot and basic operation
work without it. It can be added in a later phase.

---

## 8. Boot Flow

```
10K Boot Sequence:

1. LSB Master starts
   ├── Creates /dev/shm/vax10k_backplane
   ├── Forks: ka7aa_core × 6 (slots 0-5)
   ├── Forks: ms7aa_controller × N (slots 6-7)
   ├── Forks: xmi_channel_0 (DEMFA, DEMNA, CIXCD, KDM70, KFMSA)
   └── Forks: xmi_channel_1 (redundant adapters)
   └── Arbiter loop starts ticking

2. Primary KA7AA (slot 0) starts executing
   └── PC = LSB ROM entry (E0040000, in XMI I/O space)
   └── ROM shim runs POST
   └── ROM probes LSB nodes, discovers adapters

3. LSB ROM → MOP boot
   └── Probe Ethernet adapters on XMI channels
   └── Issue MOP REQUEST PROGRAM over DEMNA
   └── InfoServer responds with ISL binary
   └── Load ISL to RAM at transfer address
   └── Transfer to ISL

4. ISL executes
   └── Probe DSSI/KFMSA storage adapters
   └── Load VMS from DSSI disk or磁带
   └── OR load VMS from CI via CIXCD → HSC90

5. VMS boots
   └── MP aware, sees all 6 KA7AA CPUs
   └── NEXMI directory initialized
   └── Full VMScluster support via CI
```

---

## 9. Testing Strategy

### 9.1 Phase 1 Tests (LSB Backplane)

```bash
# Test 1: LSB_Master starts and creates SHM
./lsb_master --config hardware_10k.ini
# Expected: /dev/shm/vax10k_backplane created, no crash

# Test 2: SMP barrier works
# All 6 KA7AA + 2 MS7AA + 2 XMI channels = 10 processes
# cpu_ready_mask should reach 0 within reasonable time
```

### 9.2 Phase 2 Tests (KA7AA)

```bash
# Test 3: KA7AA reaches console prompt
./ka7aa_core --core 0 --backplane /dev/shm/vax10k_backplane
# Expected: ">>>" prompt on console port 1234

# Test 4: MOP boot loads ISL
# ka7aa_core --boot mop
# Expected: ISL loads from InfoServer, ISL prompt appears
```

### 9.3 Phase 3 Tests (Full System)

```bash
# Test 5: CI path
./cixcd_adapter --slot 0 --xmi-channel 0
# CI node appears on CI VLANs 10-13
# HSC90 sees 10K as CI node

# Test 6: Storage
# ISL loads VMS from DSSI disk via KDM70
# MSCP commands flow via CI to HSC90
```

---

## 10. Existing Codebase Assets (Reuse)

The following existing code is directly reusable on 10K:

| Component | File | Reuse method |
|-----------|------|-------------|
| CI transport | `common/libci/` | Already works on UDP — same for 10K |
| MSCP protocol | `common/mscp/` | Same MSCP regardless of bus |
| MOP/Ethernet | `common/decnet/` | Same MOP over DEMNA |
| DEBNK Ethernet | `src/DEBNK_Adapter.cpp` | Reuse via DEMNA on XMI Ch |
| CIXCD CI | `src/CIXCD_Adapter.cpp` | Same adapter on XMI Ch |
| LANCE ring | `common/lance/` | Reuse for DEMNA |
| RA92 disk | `common/src/ra92.c` | Same disk model |
| VAX logging | `common/src/vax_logging.c` | Same logging |
| Hardware config | `include/HardwareConfig.hpp` | Add 10K detection |
| VAX instruction set | `src/ka66a/KA66A_Ibox.cpp` | Copy to ka7aa/ |

---

## 11. Priority Order

| Phase | Task | Why priority |
|-------|------|-------------|
| **0** | Design doc + SHM layout + types | Everything builds on this |
| **1** | `LSB_Shared.hpp` + `LSB_Master.cpp` | Backplane skeleton |
| **1** | `hardware_10k.ini` | Configuration |
| **1** | Fork/schedule 6×KA7AA + memory | LSB nodes alive |
| **2** | Copy KA66A → KA7AA, boot to `>>>` | 10K reaches console |
| **2** | LSB ROM stub (JMP to ISL) | First boot milestone |
| **3** | DEMNA reuse + MOP boot | ISL loads |
| **4** | MS7AA memory | Memory responding |
| **5** | CIXCD CI → HSC90 | Cluster connectivity |
| **6** | NEXMI (stub initially) | MP coherence |
| **7** | DEMFA FDDI, KDM70, KFMSA | Full I/O |

---

## 12. Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|----------|--------|-----------|
| LSB arbitration complexity | Medium | High | Use XMI_Master as reference; LSB arbiter is simpler (9 nodes, no split VAXBI) |
| KA7AA boot ROM undocumented | Medium | Medium | Use 6K VMB as model; ISL loader is similar to VMB loader |
| NEXMI timing bugs | High | Medium | Implement as stub initially; add in Phase 7 |
| FDDI/DSSI protocol complexity | Medium | Low | DEMNA reuse handles Ethernet; DSSI is well-documented |
| diverging KA66A/KA7AA code | High | Medium | Keep instruction set in shared file; only diverge for NEXMI/IPRs |

---

*Document version 1.0 — planning phase*
*Last updated: 2026-04-20*
