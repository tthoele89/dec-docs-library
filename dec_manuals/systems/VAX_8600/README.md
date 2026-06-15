# VAX 8600 Documentation

**Path:** `dec_manuals/systems/VAX_8600`

## Documents in this directory

### SBIA_Technical_Description (48 MB PDF, 44K words extracted)
- **Type:** Technical Manual
- **DEC Part Number:** EK-DB86X-TD-002
- **Date:** January 1986 (2nd Edition)
- **Pages:** 144
- **Key sections:**
  - VAX 8600/8650 SBIA Technical Description
  - SBIA (Synchronous Backplane Interconnect Adapter) architecture
  - CI780-to-SBI interface logic
- **Relevance:** CRITICAL
- **Key finding:** The SBIA is the bridging layer between the CI780 adapter and the VAX 8600's SBI bus. This document explains why CI780 behaves differently on the 8600 vs the 780 — the SBIA implements a different register interface and interrupt path than the native SBI on the VAX 780.
- **Search terms:** SBIA, CI780, VAX 8600, VAX 8650, SBI, backplane, adapter, register, interrupt, EK-DB86X-TD-002

---

## Related library documents
- [`dec_manuals/adapters/CI780/README.md`](../adapters/CI780/README.md) — CI780 adapter docs
- [`dec_manuals/buses/XMI/XMI_CVAX_Rigel_Memory_Interconnect.pdf`](../buses/XMI/XMI_CVAX_Rigel_Memory_Interconnect.pdf) — CVAX bus reference
