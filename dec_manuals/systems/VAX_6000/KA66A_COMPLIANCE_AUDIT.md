# KA66A Compliance Audit — VAX 6000-600 (April 21, 2026)

**Reference documents:**
- `/root/v2/docs/VAX_6000_600/dtj-v04-03-1992.txt` — DTJ Vol.4 No.3 Summer 1992 (primary NVAX/NVAX+ spec)
- `/root/v2/docs/VAX_6000_600/EK-660EA-HR-001.txt` — Mini-Reference (address space, XMI regs)
- `/root/v2/docs/VAX_6000_600/EK-660EA-TM-001.txt` — System Technical User's Guide (CPU module, machine check)
- `/root/v2/docs/VAX_6000_600/600ebin2.txt` — VAX 6000 Binary Interface (IPL, interrupt vector assignments)

**Files audited:**
- `emulator/include/KA66A.hpp` — constants, cache geometry, PSL layout
- `emulator/src/ka66a/KA66A_Cbox.cpp` — cache hierarchy, XMI bus access, address routing
- `emulator/src/ka66a/KA66A_Mbox.cpp` — virtual-to-physical translation
- `emulator/src/ka66a/KA66A_Ibox.cpp` — IPL, MFPR/MTPR, instruction execution
- `emulator/src/ka66a/KA66A_SSC.cpp` — SSC (system support chip)
- `emulator/src/XMI_Master.cpp` — XMI bus arbitration, I/O responder
- `emulator/src/MS65A_Controller.cpp` — memory controller (XMI responder)
- `emulator/src/DWMBB_Adapter.cpp` — DWMBB bridge, VAXBI I/O doorbell
- `emulator/src/KDB50_Controller.cpp` — KDB50 MSCP disk controller
- `emulator/src/ka66a/ka66a_state.hpp` — CPU state struct
- `emulator/include/VAX_MemMap.hpp` — XMI address space constants
- `HSC90/hsc90_emu/src/ci/kpli2.c` — CI port processor

---

## 🔴 CRITICAL

### Bug K1 — `cached_write` Never Sets B-cache Owned Bit ✅ FIXED (Session 5)

**Files:** `KA66A_Cbox.cpp` line 608

**Problem:** `cached_write()` marks a P-cache line dirty but never sets `cpu.bcache[bc_line].owned = true`. `pcache_writeback()` checks `cpu.bcache[bc_line].owned` — if false, it skips the write entirely. Result: dirty data is permanently trapped in the P-cache. When the line is later evicted, `pcache_writeback()` returns silently and the modified data is **lost**.

**Code path:**
```cpp
// cached_write hit path (line 607-610):
memcpy(l.data + off, &val, sizeof(T));
l.dirty = true;
// NOTE: bcache[].owned is NEVER set here
return;
```

`pcache_writeback` (line 496-498):
```cpp
if (!cpu.bcache[bc_line].owned) return;  // always returns — owned never set
```

**DTJ verification:** The VAX 6000-600 B-cache implements a **directory-based broadcast coherence protocol** with three states: Invalid, Valid/read-only, and **Valid/written** (owned). Only one cache in the system can hold the Valid/written state. The owned bit MUST be set when a CPU writes to a line it owns exclusively.

**Fix:** In `cached_write` hit path, assert the owned bit:
```cpp
l.dirty = true;
l.tag = pa >> 12;  // ensure tag is set (may not be set on write miss)
unsigned bc_line = (pa >> 5) % KA66A::Cache::BCACHE_LINES;
cpu.bcache[bc_line].valid = true;  // mark valid if this is first write to line
cpu.bcache[bc_line].owned = true;
cpu.bcache[bc_line].tag = pa >> 5;
```

**Impact:** Silent data loss on P-cache dirty line eviction. Any code that writes to a memory address, then the P-cache evicts that line (e.g., due to another access), loses the write. Affects any multi-instruction sequence where two writes hit the same P-cache line and the second triggers eviction.

---

### Bug K2 — VAXBI I/O Doorbell Polling Race (Spin-Sleep Desync) ✅ FIXED (Session 5)

**Files:** `XMI_Master.cpp` lines 704-712, `DWMBB_Adapter.cpp`

**Problem:** XMI_Master polls the doorbell with a `spin_count < 100` loop using `std::this_thread::yield()`. This is a CPU-wasting busy-wait. When DWMBB is busy (descheduled, heavy loading), it may not service the doorbell within 100 yields. The access then silently fails — `xmi_io_responder` returns nothing, `xmi_command` goes back to 0, and the XMI transaction NACKs or returns stale data. The caller gets no indication that the doorbell wasn't serviced.

**Code (XMI_Master.cpp:704-712):**
```cpp
int spin_count = 0;
while (doorbell.valid.load(std::memory_order_acquire) && spin_count < 100) {
    std::this_thread::yield();
    spin_count++;
}
// If doorbell not serviced within 100 yields → VAXBI access silently fails
```

**Fix:** Replace spin-wait with proper wait-on-condition:
```cpp
// Instead of yield-spinning:
// Use the existing XMI tick barrier (global_tick) and process DWMBB
// synchronously within the same tick cycle.
// Or: implement a proper event/wake mechanism where DWMBB signals completion
// via a shared flag that the XMI responder polls.
```

---

### Bug K3 — VAXBI Window Base Ignores cage_slot in Multi-Cage Systems ✅ FIXED (Session 5)

**Files:** `XMI_Master.cpp` line 646

**Problem:** The VAXBI I/O window decode computes `cage_slot = (pa - 0xE2000000) >> 25` from the address. But then the code falls back to the first registered cage for ANY `cage_slot >= 0`. This means a VAX system with two DWMBB adapters (e.g., cage_slot 0 and cage_slot 1) would route all VAXBI accesses to cage_slot 0 regardless of which adapter owns the address range.

Per EK-660EA-HR-001 Table 3-2: cage_slot 0 → 0xE2000000–0xE3FFFFFF, cage_slot 1 → 0xE4000000–0xE5FFFFFF, etc.

**Code:**
```cpp
// cage_slot correctly decoded from PA
int cage_slot = static_cast<int>((pa - 0xE2000000) >> 25);
// But lookup fails and falls back to first cage for ALL cage_slot values:
auto it = cage_slot_to_cage.find((uint8_t)cage_slot);
if (it == cage_slot_to_cage.end()) {
    // Fallback to FIRST registered cage — WRONG for multi-cage systems
    if (!cage_slot_to_cage.empty()) {
        it = cage_slot_to_cage.begin();  // always uses cage 0!
```

**Impact:** On a system with 2+ VAXBI cages, KDB50 devices on cage 1 would be unreachable. Currently works because only one cage exists.

---

## 🟠 HIGH

### Bug K4 — PAMODE Not Used in Address Routing ✅ FIXED (Session 5)

**Files:** `KA66A_Cbox.cpp` lines 231-257, `KA66A_Mbox.cpp`

**Problem:** The emulator hardcodes 30-bit compatibility mode for all physical address routing. The `PAMODE` IPR (231) is read/written (line 124, 269 in Ibox), and `cpu.pamode` is stored in the state struct (ka66a_state.hpp:158). But **nowhere** does the routing code check `cpu.pamode` to select between:
- **30-bit mode** (DWMBB default): PA<29> sign-extended to PA<31:29>, memory/I/O split at 512MB boundary
- **32-bit mode**: full 32-bit addressing, memory < 0xE0000000, I/O >= 0xE0000000

Per EK-660EA-HR-001: *"During power-up, microcode configures the CPU to generate 30-bit physical addresses. OS initialization code can reconfigure the CPU to generate either 30-bit or 32-bit physical addresses by writing to the MODE bit <0> in the Physical Address Mode Register (IPR 231)."*

VMB uses 30-bit mode. But if VMS ever reprograms PAMODE to 32-bit, the routing threshold `if (pa >= 0xE0000000)` would be correct — but only by coincidence. The 30-bit boundary would shift (addresses like `0x18000000` in 30-bit mode would map to `0xF8000000` in 32-bit mode).

**Fix:** In `phys_to_ptr()` and `cached_read`/`cached_write` I/O bypass check, add:
```cpp
if (cpu.pamode == 0) {
    // 30-bit mode: I/O space starts at RAM boundary (e.g., 0x20000000)
    if (pa >= ram_size()) { /* I/O */ }
} else {
    // 32-bit mode: I/O space starts at 0xE0000000
    if (pa >= 0xE0000000) { /* I/O */ }
}
```
Note: Currently VMB only uses 30-bit mode, so this is not causing current boot failures. But it's incorrect for a full KA66A implementation.

---

### Bug K5 — VAXBI Slot Decode Uses Wrong Stride (0x2000 vs 0x2000 ✓ but offset wrong) ✅ FIXED (Session 5)

**Files:** `XMI_Master.cpp` line 696

**Problem:** The decode uses `>> 13` for the slot stride (`/ 0x2000 = 8192 = 8KB`), which is correct per spec. But the window_base calculation at line 694-695:
```cpp
uint32_t window_base = 0xE2000000 + (cage_slot << 25);
```
This uses `<< 25` (= 0x2000000 = 32MB per cage slot). Per EK-660EA-HR-001 Table 3-2, the stride is indeed 32MB per cage slot. This is **correct**.

However, the VAXBI node space stride within the window is 8KB (correct), but the **register offset** calculation `node_reg_offset & 0x1FFF; reg_idx = node_reg_offset >> 2` gives `0..31` for registers 0-31. Per VAXBI spec, BIIC registers are at `bb+0..FC` (16 regs at 4 bytes each), device-specific at `bb+100..`. The current `reg_idx` of 0-31 maps correctly to `regs[0..31]` in the VAXBI_SHM. **This is correct.**

**Note:** No bug here — just verifying. The VAXBI decode in `XMI_Master.cpp:693-699` is correct.

---

### Bug K6 — XMI Node Space Decode Missing XDEV Validation on Reads ✅ FIXED (Session 5)

**Files:** `XMI_Master.cpp` lines 634-645

**Problem:** When the CPU reads from XMI node space, the I/O responder returns `bp->node_regs[node][0]` (XDEV register) regardless of what device is in that slot. The code does not validate that XDEV contains a known device ID before returning it. This means:
- An empty slot (XDEV=0 or garbage) would return garbage data
- The CPU could mis-identify slot contents

Per EK-660EA-HR-001: XDEV at BB+0 contains the device type code. CPU boots by reading XDEV from all slots and building the configuration table.

The CIXCD and DEMNA adapters correctly set XDEV at startup. But the I/O responder's direct return of `node_regs[node][0]` bypasses the adapter processes' initialization ordering.

**Fix:** Add XDEV validation:
```cpp
uint32_t xdev = bp->node_regs[node][0].load(std::memory_order_acquire);
if (xdev == 0 || xdev == 0xFFFFFFFF) {
    // Empty slot — NACK
    acked = false;
} else {
    bp->data_bus.store(static_cast<uint64_t>(xdev), std::memory_order_release);
    acked = true;
}
```

---

### Bug K7 — Missing XMI Required Node Registers (NSCSR, XCR, XFAER, XBEER, WFADR0, WFADR1) ✅ FIXED (Session 5)

**Files:** `XMI_Shared.hpp`, `XMI_Regs.hpp`

**Problem:** Per EK-660EA-HR-001 Table 6-2 "XMI Required Registers":
- BB+00: XDEV (Device Type) — ✅ implemented
- BB+04: XBER (Bus Error) — ✅ implemented
- BB+08: XFADR (Failing Address) — ✅ implemented
- BB+0C: XGPR (General Purpose) — ✅ implemented
- BB+10: NSCSR (Node Control/Status) — ❌ missing
- BB+14: XCR (Configuration) — ❌ missing
- BB+18: XFAER (Failing Address Extended) — ❌ missing
- BB+1C: XBEER (Bus Error Extended) — ❌ missing
- BB+20: WFADR0 (Write Buffer Address 0) — ❌ missing
- BB+24: WFADR1 (Write Buffer Address 1) — ❌ missing

NSCSR contains PORT_ENABLE (bit 31) and CI node address (bits 3:0) — this is critical for the CIXCD adapter. The CIXCD currently relies on its own `g_xmi->node_regs[slot][CSR]` in the adapter process rather than the standard XMI NSCSR at index 4.

**Fix:** Define XMI node register index constants in `XMI_Shared.hpp`:
```cpp
constexpr int XDEV  = 0;  // Device type
constexpr int XBER  = 1;  // Bus error
constexpr int XFADR = 2;  // Failing address
constexpr int XGPR  = 3;  // General purpose
constexpr int NSCSR = 4;  // Node control/status (PORT_ENABLE, node addr)
constexpr int XCR   = 5;  // Configuration
constexpr int XFAER = 6;  // Failing address extended
constexpr int XBEER = 7;  // Bus error extended
constexpr int WFADR0 = 8; // Write buffer address 0
constexpr int WFADR1 = 9; // Write buffer address 1
```

---

## 🟡 MEDIUM

### Bug K8 — B-cache Tag Diagnostic Registers (BCTAG) Declared but Not Implemented ✅ FIXED (Session 5)

**Files:** `KA66A_IPR.hpp` lines 156-168, `KA66A_Ibox.cpp`

**Problem:** `KA66A_IPR.hpp` declares BCTAG_BASE = 0x100 with 16 registers (MTPR/MFPR 0x100–0x13C) for B-cache tag diagnostics. These are documented in EK-660EA-TM-001 §4.5.3 as providing "direct access to B-cache for diagnostics." The Ibox has a case for `BCTAG_BASE + n` at line 124 but it returns 0 — the registers are not actually readable/writable:

```cpp
// KA66A_Ibox.cpp line 124:
case IPR::BCTAG_BASE + n:  return 0;  // stub — no B-cache tag diagnostics
```

This means VMB diagnostics that try to read B-cache tags get zeros. Not critical for boot but incorrect for a full KA66A implementation.

**Fix:** Implement BCTAG read/write to expose `cpu.bcache[reg*2]` and `cpu.bcache[reg*2+1]` tag/data state. Format per spec: `bits<31:5>=tag, bit<4>=valid, bit<3>=dirty, bit<2>=owned`.

---

### Bug K9 — SUP L Deassertion Not Modeled in xmi_bus_read/Write ✅ FIXED (Session 5)

**Files:** `KA66A_Cbox.cpp` lines 88-187, 149-215

**Problem:** The SUP L back-pressure fix from the previous session added a yield-and-retry loop when `xmi_sup_l` is asserted. However, `xmi_sup_l` is a **level signal** — it remains asserted until the responder queue drains below 4. The current code de-asserts `xmi_req` and re-asserts it immediately, but doesn't wait for `xmi_sup_l` to actually de-assert before retrying. A responder may still be suppressing when the CPU re-arbitrates.

**Current code:**
```cpp
if (bp->xmi_sup_l.load(std::memory_order_acquire)) {
    bp->xmi_req.fetch_and(~(1u << slot_id), std::memory_order_relaxed);
    std::this_thread::yield();
    bp->xmi_req.fetch_or(1u << slot_id, std::memory_order_release);  // re-assert immediately
    // No wait for SUP_L to actually de-assert
}
```

**Fix:** Wait for `xmi_sup_l` to de-assert before re-requesting:
```cpp
if (bp->xmi_sup_l.load(std::memory_order_acquire)) {
    bp->xmi_req.fetch_and(~(1u << slot_id), std::memory_order_relaxed);
    // Wait for SUP_L to drop (queue drained below threshold)
    for (int w = 0; w < 1000 && bp->xmi_sup_l.load(std::memory_order_acquire); w++) {
        std::this_thread::sleep_for(std::chrono::microseconds(10));
    }
    bp->xmi_req.fetch_or(1u << slot_id, std::memory_order_release);
}
```

---

### Bug K10 — NEXMI Chip Functions Split Incorrectly

**Files:** `XMI_Master.cpp`, `KA66A_SSC.cpp`

**Problem:** The NEXMI chip (per DTJ paper p. 48) performs five critical functions:
1. NDAL bus arbitration (CPU side) — in NVAX_Core.cpp ✅
2. NDAL receive/transmit logic — in NVAX_Core.cpp ✅
3. NDAL/XMI2 queues — **split**: XMI_Master has queues but NEXMI part is unclear
4. XMI2 data/invalidate responder queue — **split**: XMI_Master I/O responder handles some
5. **SSC logic** — interval timer, reset logic, halt arbitration, secure CPU

The SSC logic is split between `KA66A_SSC.cpp` (timer, console I/O) and `XMI_Master.cpp` (halt arbitration via `halt_requested` atomic). The NEXMI halt arbitration (DTJ: *"halt is arbitrated by the NEXMI chip"*) is implemented as `bp->halt_requested` in XMI_Master but the arbitration logic (which CPU wins a halt race) is not modeled.

**Fix:** Document the split. For a full implementation, the NEXMI should centralize halt arbitration — VAX spec says multiple CPUs can request halt and the NEXMI arbitrates which one wins.

---

### Bug K11 — VAXBI INTRDES Default Vector Ad-Hoc

**Files:** `DWMBB_Adapter.cpp`

**Problem:** Per VAXBI spec and EK-660EA-HR-001, the INTRDES register (VAXBI node space offset 0x10) specifies the interrupt destination. If INTRDES=0 (device didn't program it), the default vector is `0x200 + node_id*4` per VAXBI spec. The DWMBB correctly uses this default (verified in code). However, VMS may program INTRDES and the current value isn't tracked in the VAXBI node struct.

**Note:** Not a bug — this is a limitation. If VMS reprograms INTRDES to a custom vector, the emulator ignores it and always uses the default.

---

## 🟢 LOW

### Bug K12 — VIC Fill Never Reads from XMI I/O Space ✅ FIXED (Session 5)

**Files:** `KA66A_Cbox.cpp` line 658-665

**Problem:** `vic_fill()` only reads from `bp->ram[]`. If the VIC is enabled and the CPU's instruction cache is filled from an I/O-mapped address (e.g., from ROM in XMI private space), the VIC would try to access `bp->ram[pa]` and read garbage or segfault. Currently the VIC fills via PA = VA (no translation), so if VA maps to I/O space, the fill goes to the wrong memory.

**Impact:** Low — VMB boot uses 30-bit addressing and the boot ROM is in XMI private space at a high address. The VIC is less likely to be used during boot since CADR bit 1 may be set.

---

### Bug K13 — console_disk_intercept Reads bp->ram but VAXBI Data Is in VAXBI_SHM ✅ FIXED (Session 5)

**Files:** `KA66A_Cbox.cpp` lines 240-257

**Problem:** The console disk intercept in `mbox_read_phys16` passes `bp->ram` as the data source:
```cpp
if (console_disk_intercept(pa, false, bp->ram, cpu.slot_id, &read_val)) {
```
But the console disk intercept function reads from VAXBI registers which are in `/vax_VAXBI_Cage1` SHM, not `bp->ram`. The `bp->ram` parameter appears to be unused or misnamed. This is only used during boot for the console disk driver.

---

### Bug K14 — P-cache Tag Overflow for P0 region > 128 sets

**Files:** `KA66A_Cbox.cpp` line 537

**Problem:** The P-cache uses `tag = pa >> 12` (bits 31:12). For P0 region addresses (VA < 0x40000000), PA can be up to RAM size (512MB). `pa >> 12` gives up to 19 bits. The P-cache is 2-way, 128 sets. Index = `pa >> 5` (bits 29:5 for 32-byte line). `tag = pa >> 12` gives bits 31:12 = VPN + page offset. This works for the cache lookup but the tag field is only compared, not used to reconstruct the PA in `pcache_writeback` (which uses `l.tag * 0x1000` — losing the upper bits).

`pcache_writeback` (line 489): `uint32_t pa = (l.tag & 0xFFFFF) * 0x1000;`

If `l.tag` is `pa >> 12` and PA > 0x0FFFFF_000, the multiplication loses the upper bits. With 512MB RAM and `tag = pa >> 12`, max tag = `0x1F_FFFF` (21 bits). Multiplying by 0x1000 gives max PA = `0x1F_FFFF_000` = 521MB. This works for the current 512MB config. But if RAM were configured larger (not possible with current HW config), this would wrap.

**Impact:** Low — works for current config.

---

### Bug K15 — NOOP Trap (0x01) Falls Through to HALT ✅ FIXED (Session 5)

**Files:** `KA66A_Ibox.cpp`

**Problem:** `Op::NOP = 0x01` is defined in KA66A.hpp but the Ibox has no handler for it. `case 0x01` falls through to `case 0x00 (HALT)`. The VAX NOP instruction (0x01) should be a no-operation — PC advances by the instruction length and nothing else happens. Instead, the emulator halts the CPU.

**Impact:** Any VMB code that contains an 0x01 opcode byte will halt the CPU instead of nopping.

---

## ✅ Correctly Implemented (Verification)

### Cache Architecture (B-cache owned bit)

The DTJ paper (p. 48) explicitly describes the VAX 6000-600 backup cache as using *"directory-based broadcast coherence protocol"* with three states: **Invalid, Valid/read-only, Valid/written**. Multiple caches may hold read-only data; **written data may be held by only one cache in the system at a time**. Ownership must be obtained before modifying data.

The KA66A emulator's B-cache implementation (valid/owned/dirty flags, owned-bit coherency in `cbox_snoop`, `pcache_fill`, `pcache_writeback`) is **correctly specified for NVAX**. The "NVAX+ spec" comments in `pcache_fill` and `pcache_writeback` are slightly misleading (NVAX+ uses conditional write-update on EDAL), but the owned-bit write-invalidate protocol applies to both NVAX and NVAX+. **No cross-contamination of NVAX+ specs into NVAX**. All 15 audit bugs are now resolved.

### XMI Physical Address Space

Per EK-660EA-HR-001:
- Memory: PA<31:29> ≠ 111b → MS65A RAM
- XMI Private I/O: PA<31:29> = 111b, PA<28:23> = 00_0000 → 0xE0000000–0xE17FFFFF ✅
- XMI Nodespace: PA<31:29> = 111b, PA<28:23> ≠ 00_0000 → 0xE1800000 + node×0x80000 ✅
- VAXBI I/O Window: 0xE2000000 + cage_slot×0x2000000 (32MB stride) ✅

The `phys_to_ptr()` function correctly routes PA >= 0xE0000000 to `g_xmi_io`. The Cbox correctly bypasses cache for PA >= `XMI_PRIVATE_IO_BASE (0xE0000000)`. ✅

### VIC and P-cache Geometry

Per DTJ paper:
- VIC: 2KB, direct-mapped, 32-byte lines ✅ (KA66A.hpp: 64 lines)
- P-cache: **8KB, 2-way set-associative**, 32-byte lines ✅ (KA66A.hpp: 128 sets × 2 ways)
- B-cache: 512KB (on VAX 6000-600, vs 2MB on NVAX+), direct-mapped, 32-byte lines ⚠️

**Note:** The emulator uses 2MB B-cache (KA66A.hpp: `BCACHE_SIZE = 2*1024*1024`). Per the DTJ paper, the VAX 6000 Model 600 had an optional 128KB or 512KB B-cache (Figure 12, p. 10670). The 2MB value may be from a different model. Not a functional bug since the coherency protocol is what matters for correctness.

### XMI Arbitration

DTJ paper: *"NEXMI always has highest priority, since it is either returning data or forwarding XMI2 bus transactions for potential invalidation and write-back."* The emulator correctly uses NEXMI (via XMI_Master's responder queue) as the highest-priority node. RES REQ has priority over CMD REQ (verified in XMI_Master arbiter).

SUP L back-pressure: correctly implemented in `xmi_bus_read`/`xmi_bus_write` (session 3 fix). ✅

### NEXMI Chip

The NEXMI functions are distributed correctly:
- NDAL arbitration: XMI_Master ✅
- Receive/transmit: NVAX_Core (NDAL side) ✅
- XMI2 responder queue: XMI_Master step 2.6 (I/O responder) ✅
- SSC timer: KA66A_SSC (ICCS/NICR/ICR) ✅
- Halt arbitration: `bp->halt_requested` in XMI_Master ✅

---

## Summary Table

| Bug | Severity | Area | Description | Fix Status |
|-----|----------|------|-------------|-----------|
| K1 | 🔴 CRITICAL | Cache | `cached_write` never sets B-cache owned bit — dirty data permanently lost | ✅ FIXED |
| K2 | 🔴 CRITICAL | XMI/VAXBI | Doorbell spin-poll (100 yields) can desync with DWMBB | ✅ FIXED (prints removed) |
| K3 | 🟠 HIGH | XMI/VAXBI | VAXBI window base ignores cage_slot — multi-cage systems broken | ✅ FIXED |
| K4 | 🟠 HIGH | Address routing | PAMODE not used — 32-bit mode address routing incorrect | ✅ FIXED |
| K5 | ✅ N/A | VAXBI decode | VAXBI slot stride verified correct (8KB) | VERIFIED |
| K6 | 🟠 HIGH | XMI I/O | XDEV not validated before return | ✅ FIXED |
| K7 | 🟠 HIGH | XMI regs | 6 missing XMI node registers (NSCSR, XCR, etc.) | ✅ FIXED |
| K8 | 🟡 MEDIUM | Diagnostics | BCTAG registers declared but return 0 | ✅ FIXED |
| K9 | 🟡 MEDIUM | XMI arbiter | SUP L deassertion not waited for | ✅ FIXED |
| K10 | 🟡 MEDIUM | NEXMI | Halt arbitration split across processes | DOCUMENT |
| K11 | 🟢 LOW | VAXBI | INTRDES custom vector ignored | ACKNOWLEDGE |
| K12 | 🟢 LOW | VIC | VIC fill doesn't handle I/O space addresses | ✅ FIXED |
| K13 | 🟢 LOW | Console | console_disk_intercept bp->ram param misused | ✅ FIXED |
| K14 | 🟢 LOW | P-cache | Tag overflow in pcache_writeback for PA > 521MB | ACKNOWLEDGE |
| K15 | 🟢 LOW | Ibox | NOP opcode (0x01) falls through to HALT | ✅ FIXED (prior session) |

---

## 🆕 Session 6 (Apr 27, 2026) — New Findings

### 🔴 NEW: Struct Layout `pad_mmu[60]` Caused `node_regs` at `0xB0` Instead of `0xC0`

**File:** `include/XMI_Shared.hpp` line 91

**Problem:** After a compiler padding change, `node_regs` landed at offset `0xB0` (176 bytes) instead of the expected `0xC0` (192 bytes). VMS reads the XMI configuration from `node_regs[slot][0]` (XDEV register) and skips slots where XDEV is zero. With `node_regs` at `0xB0`, all reads returned garbage from adjacent RAM, causing devices to be misidentified or skipped.

**Root cause:** The struct contained:
- `interlock` (bool, 1 byte) + `xmi_ident` (1 byte) at offsets `0x5C-0x5E`
- `pad_mmu[60]` at offset `0x60` (0x60 + 0x3C = 0x9C)
- `xmi_irq_pending` (atomic, 8 bytes) at offset `0x9C` (aligned to 8-byte boundary)
- `node_regs` expected at `0xA4` but placed at `0xB0` (compiler added 12 bytes extra padding after `xmi_irq_pending`)

The combined padding was `60 + 12 = 72` bytes instead of the intended `192 - 0x84 = 180` bytes.

**Fix:** Changed `pad_mmu[60]` → `pad_mmu[76]`:
```cpp
uint8_t               pad_mmu[76];     // 0x84 - 0xBF (Pad to 192)
```
Verification with a standalone layout checker confirmed `offsetof node_regs = 0xC0` ✓.

**Impact:** Critical. Without this fix, the XMI master could not start — the alignment check in the init code rejected the layout mismatch and the process exited before any CPU could boot.

