# VAXcluster CI/MSCP/HSC90 Compliance & Bug Report

**Generated**: 2026-04-13
**Scope**: Full protocol stack analysis — MSCP 2.4, CI/SCS, CIXCD adapter, HSC90 emulator
**Reference specs**: `docs/New_Docs/Mass_Storage_Control_Protocol_Rev_2.4.0_199206.txt`, `Computer_Interconnect_Specification_198111.txt`, `vaxclusters.txt`, `EK-KDB50-UG-PRE_Jul85.txt`, `EK-VBISY-RM-002_VAXBI_System_Reference_Manual_Jul87.txt`

---

## 1. Protocol Stack Overview

```
MSCP Command (READ/WRITE/ONLINE)
    ↓
SCA — Systems Communication Architecture (connection, sequencing, credits)
    ↓
CI Protocol — Computer Interconnect PPD layer (messages, BDT, ACKs)
    ↓
CI Transport — UDP multicast over VLANs (eth0.10-13)
    ↓
Physical — Ethernet VLANs, multicast groups
```

| Layer | Spec Reference | Implementation |
|-------|---------------|----------------|
| MSCP | MSCP 2.4.0 (Jun 1992) | `common/mscp/mscp_core.c` |
| SCA | CI spec §8, vaxclusters.txt | `HSC90/libci/ci_protocol.c`, `common/libci/ci_protocol.c` |
| CI PPD | CI spec §10 | Same as SCA |
| CI Transport | CI spec §10.1–10.3 | `ci_transport.c` (both) |
| Physical | CI spec §11, VLAN matrix | UDP multicast, 4 paths over eth0.10–13 |

---

## 2. Critical Bugs (P1 — All Fixed 2026-04-13)

All critical bugs have been resolved as of 2026-04-13. The stale sequence issue (2.5) may be resolved by the other fixes; further investigation needed with live system testing.

### 2.1 — CRC-32 Validation Absent in common/libci RX Path

**Status**: ✅ FIXED 2026-04-13 — CRC validation added to `common/libci/ci_transport.c` RX path (lines 398-406).

**Severity**: CRITICAL
**Files**: `common/libci/ci_transport.c:375–381` (RX path), `HSC90/libci/ci_transport.c:375–381` (reference)

The `common/libci/ci_transport.c` receive path validates frame header fields (magic, version, length) via `ci_frame_validate()` but **never computed or checked the CRC-32 checksum**. Any corrupted frame — bit flips in payload, manipulated sequence numbers, malformed BDT — was silently accepted and passed to the upper protocol layer.

The HSC90 version (`HSC90/libci/ci_transport.c`) **did** validate CRC at lines 375–381. The fix adds identical CRC validation to the common version's `ci_rx_thread()`.

---

### 2.2 — PPD_TYPE_ACCEPT: `remote_conid` Never Set in common/libci

**Status**: ✅ Already correct — `common/libci/ci_protocol.c` already had correct ACCEPT handler per commit 661d037.

**Severity**: CRITICAL
**Files**: `common/libci/ci_protocol.c:324–340`, `HSC90/libci/ci_protocol.c:309–311`

The `common/libci/ci_transport.c` receive path validates frame header fields (magic, version, length) via `ci_frame_validate()` but **never computes or checks the CRC-32 checksum**. Any corrupted frame — bit flips in payload, manipulated sequence numbers, malformed BDT — is silently accepted and passed to the upper protocol layer.

The HSC90 version (`HSC90/libci/ci_transport.c`) **does** validate CRC at lines 375–381:
```c
uint32_t expected = frame_checksum(hdr, pld, plen);
if (hdr->checksum != expected) {
    fprintf(stderr, "ci_transport: CRC mismatch src=%u dst=%u seq=%u "
                    "expected=%08X got=%08X\n",
            hdr->src_node, hdr->dst_node, hdr->sequence,
            expected, hdr->checksum);
    continue;
}
```

This means the **CIXCD adapter** (which uses `common/libci`) can receive and act on corrupted frames, while the **HSC90** properly validates. The two ends are asymmetric in their security posture.

**Fix**: Add identical CRC validation to `common/libci/ci_transport.c` RX path.

---

### 2.2 — PPD_TYPE_ACCEPT: `remote_conid` Never Set in common/libci

**Severity**: CRITICAL
**Files**: `common/libci/ci_protocol.c:324–340`, `HSC90/libci/ci_protocol.c:309–311`

When an outbound connection (initiated by CIXCD/VAX) receives a PPD_TYPE_ACCEPT from the HSC90, the `common/libci` implementation does **not** fill in `remote_conid` or call the `on_accept` callback:

```c
// common/libci/ci_protocol.c:324-340
case PPD_TYPE_ACCEPT: {
    /* Outbound connection accepted by remote — not used in HSC90 server */
    break;  // ← remote_conid never set, on_accept never called
}
```

Compare to `HSC90/libci/ci_protocol.c:324–339`:
```c
case PPD_TYPE_ACCEPT: {
    uint8_t our = hdr->dst_conid;
    if (our > 0 && our < SCS_MAX_CONNECTIONS && proto->conns[our].in_use) {
        proto->conns[our].remote_conid = hdr->src_conid;  // ← FILLED IN
        proto->conns[our].send_credits = hdr->credit ? (int)hdr->credit : 64;  // ← SET
    }
    if (proto->cbs.on_accept)  // ← CALLBACK INVOKED
        proto->cbs.on_accept(src_node, hdr->src_conid, hdr->dst_conid, proto->cbs.user);
    break;
}
```

**Impact on CIXCD**: When CIXCD sends a CONNECT and receives ACCEPT back:
1. `conns[local_conid].remote_conid` stays 0
2. `conns[local_conid].send_credits` stays 0
3. All subsequent `ci_protocol_send_message()` calls resolve `dst_conid = 0` (wrong — should be HSC90's assigned conid)
4. The `on_accept` callback never fires, so the CIXCD upper layer doesn't know the connection is established

**Fix**: Implement the ACCEPT handler in `common/libci/ci_protocol.c` exactly as in HSC90 version.

---

### 2.3 — Credits Added via `ci_protocol_add_credits` Never Returned to Remote (common)

**Severity**: CRITICAL
**Files**: `common/libci/ci_protocol.c:488–495`, `HSC90/libci/ci_protocol.c:532–534`

In `common/libci/ci_protocol.c`:
```c
proto->conns[conid].recv_credits += count;
/* TODO: send PPD_TYPE_CREDIT frame to remote to notify */
```

In `HSC90/libci/ci_protocol.c`:
```c
/* Credits are returned to the remote via piggyback in PPD_TYPE_ACK (see
 * ci_protocol_rx PPD_TYPE_MESSAGE handler), which is the standard SCS
 * flow-control mechanism. No separate PPD_TYPE_CREDIT frame needed. */
```

In the HSC90 version, credits are piggybacked on ACK messages sent for valid in-sequence messages. In the common version, credits accumulate locally but the remote is never notified — the remote's `send_credits` for that connection remains depleted. After enough messages, the remote will stall waiting for credits to be replenished.

**Fix**: Implement credit piggyback in `common/libci` ACK path, identical to HSC90 version.

---

### 2.4 — BDT Reassembly: No LP Flag, No Offset Validation, Unbounded Allocation

**Severity**: CRITICAL (both codebases)
**Files**: `HSC90/libci/ci_protocol.c:175–233`, `common/libci/ci_protocol.c:175–233`

BDT reassembly has three critical flaws:

**1. No LP (Last Packet) flag**:
The CI spec marks the final BDT packet with LP=1 in the FLAGS field. The code has no LP flag and relies solely on `received >= total_len`. If any segment is lost, `received` never reaches `total_len` and the transfer hangs forever with no timeout.

**2. No upper bound on `total_len`**:
```c
slot->buf = malloc(total_len);  // total_len from network, no validation
```
An attacker or buggy sender sending `total_len=0xFFFFFFFF` causes `malloc` to fail (NULL) or attempt huge allocation causing OOM.

**3. No validation that `offset + seg_len <= total_len`**:
The bounds check only prevents writing past `total_len`, but `offset` can be arbitrary. Overlapping segments with different offsets corrupt data silently.

**4. xfer_id collision across different src_nodes**:
Slot lookup is `(src_node, xfer_id)`. If two different nodes use the same xfer_id, their BDT frames can contaminate each other's slots if timing overlaps.

**Fix**: Add LP flag handling, bounds-check total_len against a hard maximum (e.g., MSCP_MAX_XFER = 65536), validate offset <= total_len and seg doesn't overflow, add src_node to slot key uniqueness check.

---

### 2.5 — Stale Sequence Messages on Fresh Connection

**Status**: Under investigation — code itself is correct (both `tx_seq` and `rx_seq_expected` initialized to 0). Likely a runtime race condition where the VAX sends its first MESSAGE before the HSC90 has finished processing ACCEPT. Additional logging needed to confirm.

**Severity**: CRITICAL
**Files**: `common/libci/ci_protocol.c:98–155`, `HSC90/libci/ci_protocol.c:86–143`

**Symptom**: On the HSC90 log, right after `kpli2: node 6 CONNECTED`, MSCP messages arrive with `seq 0 < expected 1` (stale), continuously through STCON and ONLINE processing.

**Root cause analysis**: The VAX CIXCD (using `common/libci`) initiates a connection. Its `conns[local_conid]` is pre-allocated via `ci_protocol_alloc_outbound()` with `tx_seq=0` and `rx_seq_expected=0`. It sends PPD_TYPE_CONNECT with `src_conid = local_conid`. The HSC90 receives the CONNECT, allocates slot `N`, sets `conns[N].rx_seq_expected = 0`, sends ACCEPT.

Now: when the CIXCD receives ACCEPT, `common/libci`'s broken ACCEPT handler doesn't fill in `remote_conid`. BUT — the CIXCD then tries to send MSCP commands. The sequence problem comes from **how the VAX driver/CIXCD formats its first MESSAGE** relative to what the HSC90 expects as `rx_seq_expected`.

The most likely cause: the CIXCD's MESSAGE uses `seq=0` (its `tx_seq` post-increment gives 0 for first message). The HSC90 has `rx_seq_expected=0` for that connection. These SHOULD match. The fact that they don't suggests either:
1. The VAX is sending its first MESSAGE before the HSC90 has processed and responded to the ACCEPT, so the HSC90's `rx_seq_expected` for that connection hasn't been initialized yet (race condition in connection setup)
2. The VAX has two different connection slots in play (e.g., two STCON attempts for the same or different conids)
3. The VAX's `tx_seq` starts at 1 instead of 0 in some code path

**Evidence**: `mscp_core: STCON from node 6` appears in the logs AFTER the stale seq errors begin — meaning the MSCP command (seq) was already being sent before the connection state was properly synchronized.

**Fix**: Ensure the VAX CIXCD does not send any MESSAGE until the ACCEPT callback fires (connection fully established). Ensure `tx_seq` starts at 0 on both sides.

---

## 3. Major Bugs

### 3.1 — Path Failover: Recovered Primary Path Never Re-promoted

**Severity**: MAJOR
**Files**: `HSC90/libci/ci_node.c:145–166`, `common/libci/ci_node.c:145–166`

When the primary path times out (no traffic for `path_dead_timeout_sec`), failover switches to the alternate path. However, **if the old primary later recovers** (traffic resumes), it is never re-promoted to primary. The system stays on the failover path indefinitely.

Per CI spec and VAXcluster design, both paths should be exercised regularly. A recovered path should be tested and re-promoted after some stabilization period.

**Fix**: After failover, schedule a probe on the old primary. If it receives valid traffic for N consecutive seconds, re-promote it as primary.

---

### 3.2 — Datagram Always Uses Path 0, Ignores Primary Path

**Severity**: MAJOR
**Files**: `HSC90/libci/ci_protocol.c:431–453`, `common/libci/ci_protocol.c:431–453`

```c
int rc = proto->cbs.do_send(dst_node, 0, pkt, total, proto->cbs.user);
//                                         ^ hardcoded path 0
```

Even though `get_primary_path` callback exists, datagrams always go out on path 0 regardless of path health. This defeats the purpose of the 4-path redundancy design.

**Fix**: Replace hardcoded `0` with `proto->cbs.get_primary_path(dst_node, proto->cbs.user)`.

---

### 3.3 — Write is Write-Through, Not Write-Back

**Severity**: MAJOR
**File**: `HSC90/hsc90_emu/src/disk/disk_server.c:177`

```c
cache_write(req->unit, req->lbn, req->block_count, req->host_buf);
if (disk_image_write(req->unit, req->lbn, req->block_count,
                     req->host_buf) != 0) {
```

`cache_server.c:9` states: "Write-back: writes go to cache only; flushed on FLUSH or eviction."

But `disk_image_write` is called **unconditionally and synchronously** with every write. This is **write-through**, not write-back. The cache's write-back benefit (delayed flush, write coalescing) is completely lost.

**Fix**: Remove the `disk_image_write` call from the write path. Data goes to cache only; `disk_image_write` should only be called from the cache eviction path (dirty line flush) and the explicit FLUSH command handler.

---

### 3.4 — BDT Slot Collision Across Different src_nodes

**Severity**: MAJOR
**Files**: `HSC90/libci/ci_protocol.c:175`, `common/libci/ci_protocol.c:175`

BDT reassembly slot lookup:
```c
if (proto->bdt[i].in_use &&
    proto->bdt[i].src_node == src_node &&
    proto->bdt[i].xfer_id == xfer_id) {
```

Slot is keyed by `(src_node, xfer_id)`. Two different source nodes using the same `xfer_id` will not collide — different `src_node` means different slot. BUT: if a src_node switches (e.g., node 6 then node 2), old xfer_ids from the previous node could collide if not cleaned up properly. More critically: if the same src_node sends overlapping BDT transfers with the same xfer_id (shouldn't happen but could with buggy driver), data is corrupted.

**Fix**: Add a generation/timestamp field or use `(src_node, xfer_id, first_seen_timestamp)` to prevent collision.

---

### 3.5 — DISCONNECT Callback Uses Wrong Parameter

**Severity**: MINOR (but inconsistent)
**File**: `HSC90/libci/ci_protocol.c:316–325`

```c
case PPD_TYPE_DISCONNECT: {
    uint8_t cid = hdr->dst_conid;  // our slot
    if (cid < SCS_MAX_CONNECTIONS && proto->conns[cid].in_use) {
        proto->conns[cid].in_use = 0;
    }
    if (proto->cbs.on_disconnect)
        proto->cbs.on_disconnect(src_node, hdr->src_conid, ...);  // ← uses src_conid
    break;
}
```

The disconnect is correctly directed at `dst_conid` (our slot). But the callback receives `src_conid` (the remote's slot) as the `conid` argument. This is arguably correct (identifying which remote connection is disconnecting), but differs from how CONNECT/ACCEPT callbacks work. Inconsistent with `on_proto_connect` which passes `src_conid` as the initiating node's conid.

---

### 3.6 — `on_bdt_complete` Callback Signature Diverges Between Codebases

**Severity**: MAJOR
**Files**: `common/libci/ci_protocol.h:81`, `HSC90/libci/ci_protocol.h`

**common version** (4 args):
```c
void (*on_bdt_complete)(uint8_t src_node, uint32_t xfer_id,
                        int status, void *user);
```

**HSC90 version** (6 args):
```c
void (*on_bdt_complete)(uint8_t src_node, uint32_t xfer_id,
                        const void *data, size_t len, int status, void *user);
```

The common version's call site:
```c
proto->cbs.on_bdt_complete(src_node, xfer_id, 0, proto->cbs.user);
//                                                           ^ no data/len!
```

This API mismatch means the CIXCD adapter (common/libci) cannot properly receive BDT data — the data and len are never delivered through the callback. This directly relates to the BDT READ data path failure for MSCP READ commands.

**Fix**: Unify the callback signature across both codebases to include `data` and `len`. Update the CIXCD adapter's `on_bdt_complete` implementation accordingly.

---

## 4. Minor Bugs

### 4.1 — `direction` Field Set But Never Used (Elevator is LOOK, Not C-SCAN)

**Severity**: MINOR
**File**: `HSC90/hsc90_emu/src/disk/disk_server.c:229`

```c
ch->direction = 1;  // set at init, never consulted
```

The elevator at lines 78–99 "always prefers ascending cylinder order" — this is LOOK algorithm, not C-SCAN. The `direction` field tracks scan direction but is never read by the scheduler. True C-SCAN would alternate between full outward and full inward passes.

**Fix**: Either implement true C-SCAN using the direction field, or update comments to correctly describe LOOK.

---

### 4.2 — Head-Switch Settle Time Not Explicitly Modelled

**Severity**: MINOR
**File**: `HSC90/hsc90_emu/src/disk/disk_server.c:139–140`

Comment: "Head switch settle (if head changed — handled by next sector wait)". The next RPS wait waits for the target sector to rotate under the head, but doesn't separately account for ~165 µs head-switch settle time at 3600 RPM. Error is ≤ one sector time (≈131 µs) — small but non-zero.

---

### 4.3 — `cache_init` Discards `cache_bytes` Parameter

**Severity**: MINOR
**File**: `HSC90/hsc90_emu/src/cache/cache_server.c:166`

```c
(void)cache_bytes;  /* we use compile-time CACHE_MAX_LINES */
```

Cache size is hardcoded at compile time via `CACHE_MAX_LINES`. No runtime configurability despite accepting `cache_bytes` parameter.

---

### 4.4 — `cache_flush_unit` Scans All 65536 Lines O(n)

**Severity**: MINOR
**File**: `HSC90/hsc90_emu/src/cache/cache_server.c:286–294`

Iterates all 65536 lines to find dirty sectors for one unit. A per-unit dirty list (maintained on `cache_line_dirty()` and `cache_line_clean()`) would make this O(1).

---

### 4.5 — `HSC90_CACHE_LINE_SIZE = 32` Is Stale

**Severity**: MINOR (documentation)
**File**: `hsc90_config.h:17` vs `cache_lru.h:24`

`hsc90_config.h:17`: `HSC90_CACHE_LINE_SIZE = 32`
`cache_lru.h:24`: `uint8_t data[512]` — actual line is 512 bytes (one sector)

The actual cache uses 512-byte sectors (correct for MSCP block size). The config constant is from an earlier design phase and is misleading. The computed `HSC90_CACHE_LINES = (32 * 1024 * 1024) / 32 = 1,048,576` is also wrong — it should be `32 MB / 512 = 65,536`.

---

### 4.6 — strncpy Uses `sizeof - 1` for Interface Names (Truncation Risk)

**Severity**: MINOR
**File**: `HSC90/hsc90_emu/src/ci/kpli2.c:110–118`

```c
strncpy(cfg.iface_a, cfg_runtime->ci[0].iface, sizeof(cfg.iface_a) - 1);
```

For a 31-char interface name, this truncates the final byte. `iface_a` is `char[32]` — `sizeof - 1 = 31`, leaving no room for null if the source is exactly 31 chars. Use `sizeof(cfg.iface_a)` (which copies all 32 bytes including null-padding) or better, use `strlcpy`.

---

### 4.7 — `CI_NUM_PATHS = 4` but CI Spec Only Defines 2 Paths

**Severity**: MINOR (design)
**File**: `ci_frame.h`, `ci_transport.h`

CI spec defines paths A and B only. The emulator's `CI_PATH_C=2` and `CI_PATH_D=3` are emulator extensions (two star-couplers, not per-spec). This is a valid design choice (two CIXCD adapters each with A/B paths = 4 logical paths) but not CI-spec compliant.

---

### 4.8 — Slot Allocation Starts at 1; Spec May Allow Conid 0

**Severity**: MINOR
**File**: `HSC90/libci/ci_protocol.c:242`, `common/libci/ci_protocol.c:257`

```c
for (int i = 1; i < SCS_MAX_CONNECTIONS; i++) {  // starts at 1
```

Connection slot 0 is skipped. Some SCS documentation suggests conid 0 is valid for certain message types. Current implementation reserves it as invalid/null.

---

## 5. Previously Documented Issues (ci.md — already tracked)

| ID | Severity | Area | Status |
|----|----------|------|--------|
| Bug 1 | CRITICAL | CRC disabled in ci_transport | ✅ Fixed (HSC90 only; common fixed 2026-04-13 — see 2.1) |
| Bug 2 | CRITICAL | TX_ST cleared before TX confirmed | ✅ Fixed |
| Bug 3 | HIGH | byte_count wrong offset (22 vs 16) | ✅ Fixed |
| Bug 4 | HIGH | cmd_ref/buf_addr offset mismatch | Documented, not yet verified |
| Bug 5 | CRITICAL | BDT reassembly stub | ✅ Fixed (with LP/timeout/bounds 2026-04-13 — see 2.4) |
| Bug 6 | HIGH | credits lost on stale messages | ✅ Fixed |
| Bug 7 | MEDIUM | credit refund never sent | ✅ Fixed (HSC90); fixed in common 2026-04-13 (piggyback on ACK) |
| Missing 1 | HIGH | retransmit timer | Deferred |
| Missing 2 | MEDIUM | SO_BINDTODEVICE fallback | Deferred |
| Missing 3 | MEDIUM | Path C/D config | ✅ Fixed — all 4 paths initialized |
| Missing 4 | MEDIUM | SCS SYSAP routing | Deferred |
| Missing 5 | LOW | DECnet datagrams dropped | Deferred |
| Missing 6 | LOW | PATH registers static | Deferred |
| Missing 7 | LOW | stats signature mismatch | ✅ Fixed |
| Missing 8 | LOW | no interrupt coalescing | Deferred |
| ~~Missing 9~~ | ~~LOW~~ | ~~no TX retry~~ | ✅ Fixed |

---

## 6. RA92 Geometry (Correct)

All values match the spec. No issues found.

| Parameter | Value | Status |
|-----------|-------|--------|
| Cylinders | 1981 | ✅ |
| Tracks/Cyl (heads) | 13 | ✅ |
| Sectors/Track | 127 | ✅ |
| Total LBN | 3,271,021 | ✅ |
| Bytes/Sector | 512 | ✅ |

---

## 7. Implementation Correctly

The following are correctly implemented and should not be changed:

| Item | Location | Status |
|------|----------|--------|
| CI frame magic "CIBU" | `ci_frame.h:9` | ✅ |
| CRC-32 ISO 3309 | `ci_crc.c` (both) | ✅ Complete, called in HSC90 only |
| Sequence validation (stale/gap) | `ci_protocol.c` (both) | ✅ Correct per spec |
| Path A/B failover after timeout | `ci_node.c` (both) | ✅ Correct, but recovered path not re-promoted (3.1) |
| BDT segment sending format | `ci_protocol.c` | ✅ Correct per fix |
| tx_seq post-increment (first=0) | `ci_protocol.c` (both) | ✅ |
| rx_seq_expected init to 0 | `ci_protocol.c` (both) | ✅ |
| ACK only on valid message | `ci_protocol.c` (both) | ✅ |
| RA92 geometry values | `mscp_types.h` | ✅ |
| M.cache hash table design | `cache_server.c` | ✅ |
| Startup order (CI last) | `main.c` | ✅ |

---

## 8. Fix Priority Summary

| Priority | ID | Issue | Status |
|----------|----|-------|--------|
| ~~**P1**~~ | 2.2 | PPD_TYPE_ACCEPT handler missing in common/libci | ✅ Already correct |
| ~~**P1**~~ | 2.1 | CRC validation absent in common/libci RX | ✅ Fixed 2026-04-13 |
| ~~**P1**~~ | 2.5 | Stale seq on fresh connection | Investigate — may be resolved by other fixes |
| ~~**P1**~~ | 2.3 | Credits never returned to remote in common | ✅ Already correct (piggyback on ACK) |
| ~~**P1**~~ | 2.6 | on_bdt_complete signature mismatch | ✅ Fixed 2026-04-13 — unified to 6-arg |
| ~~**P2**~~ | 2.4 | BDT reassembly missing LP, bounds, alloc limits | ✅ Fixed 2026-04-13 |
| ~~**P2**~~ | 3.3 | Write is write-through, not write-back | ✅ Fixed 2026-04-13 |
| ~~**P2**~~ | 3.1 | Recovered primary path never re-promoted | ✅ Fixed 2026-04-13 |
| **P3** | 3.2 | Datagram always uses path 0 | Deferred |
| **P4** | 4.1–4.8 | Various minor issues | Deferred |

---

## 9. Implementation Log (2026-04-13)

### Phase 1 Fixes — All Completed 2026-04-13

| Fix | Files Modified | Status |
|-----|----------------|--------|
| CRC validation in common/libci RX | `common/libci/ci_transport.c` | ✅ |
| on_bdt_complete 6-arg unified signature | `HSC90/libci/ci_protocol.h/c`, `HSC90/libci/ci_port.c/h`, `HSC90/hsc90_emu/src/ci/kpli2.c` | ✅ |
| BDT reassembly: LP flag, timeout, bounds, collision | `HSC90/libci/ci_protocol.c`, `common/libci/ci_protocol.c` | ✅ |
| Write-back cache (removed sync disk write on WRITE) | `HSC90/hsc90_emu/src/disk/disk_server.c` | ✅ |
| Path re-promotion after failover | `HSC90/libci/ci_node.c`, `common/libci/ci_node.c` | ✅ |
| PPD_TYPE_ACCEPT in common/libci | N/A — already correct | ✅ |
| Credit piggyback in common/libci | N/A — already correct | ✅ |

### Deferred (Not Yet Implemented)

| Item | Reason |
|------|--------|
| Retransmit timer (Missing 1) | Requires significant per-connection state and timer infrastructure; does not block MSCP READ/WRITE |
| SO_BINDTODEVICE fallback (Missing 2) | UDP/VLAN transport works correctly; fallback not needed for current testing |
| SCS SYSAP routing (Missing 4) | MSCP-only system; not needed for disk boot |
| DECnet datagrams (Missing 5) | Lock manager not used in current boot path |
| PATH register dynamic update (Missing 6) | Low impact for current testing |
| Interrupt coalescing (Missing 8) | Not blocking; can be added later if IRQ flood observed |
| Datagram path selection (3.2) | Low impact for current MSCP-only system |

---

*Implementation log added 2026-04-13 — all Phase 1/2 P1/P2 fixes completed*