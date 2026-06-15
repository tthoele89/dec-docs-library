# Analysis of hscraina.txt - HSC95 Controller Installation Manual

## Document Identification

**File:** `/root/v2/docs/VAX 10000/hscraina.txt`
**Title:** HSR95 Cabinet and Rackmount HSC95 Controller Installation Manual
**Order Number:** EK-HSCRA-IN. A01
**Date:** December 1993
**Vendor:** Digital Equipment Corporation

## 1. Document Title and Purpose

**Title:** HSR95 Cabinet and HSC95 Controller Installation Manual

**Purpose:** This is an **installation and configuration manual**, NOT a RAID documentation as the filename might suggest. The filename "hscraina" stands for "HSC RA Installation" (HSC Rack Assembly Installation). The document provides:
- Installation procedures for the HSR95 cabinet
- Installation procedures for the rackmount HSC95 controller
- Device integrity testing procedures
- System configuration and parameter setting
- Add-on component installation
- Maintenance position procedures

## 2. Hardware Architecture

### HSR95 Cabinet
- **Dimensions:** 170.0 cm (66.93") H x 80.0 cm (31.50") W x 87.25 cm (34.35") D
- **Weight:** 228 kg (500 lb) minimum to 635 kg (1400 lb) maximum configuration
- **Capacity:** Up to two rackmount HSC95-SX/ZX controllers + up to 8 SBB shelves
- **Power:** 120/208V 3-phase Y 24A or 380-415V 3-phase Y 16A

### HSC95 Controller Module Configuration (HSC95-SX/ZX)

| Component | Module Part |
|-----------|-------------|
| Port processor | L0124-AA |
| Port link | L0118-YA |
| Port buffer | L0125-AA |
| I/O control processor | L0142-YC |
| Memory standard (M.std4/M.std5) | L0123-BA |
| 64-Mbyte cache (M.cache) | L0121-BA |
| Disk data channel | L0108-YA |
| Tape data channel | L0108-YB |
| Disk/tape data channel | L0119-YA |
| 8-port disk data channel | L0119-YB |
| SCSI data channel | L0131-AA |

**Maximum Configuration:**
- 8 disk or tape requestors
- Up to 56 available ports
- RX33 floppy disk drive
- Auxiliary power supply

### Controller Architecture
- **CI Bus Interface:** Connects to host systems (VAX 6000, VAX 9000, VAXcluster) via CI cables
- **SCSI Interface:** Connects to mass storage devices via SDI/STI/SCSI cables
- **EIA Interface:** Connects to terminals
- **Requestor System:** Each requestor handles I/O operations for a SCSI bus
- **Port Slots:** 4 slots (0, 1, 2, 3) per port, each with identical performance characteristics

## 3. RAID Functionality

**IMPORTANT:** This document does NOT describe RAID functionality. This is a storage controller that supports:

### Storage Features (NOT RAID):
- **Dual-Path Configuration:** Two HSC controllers can be paired for path redundancy
- **SBB (StorageWorks Building Block) Shelves:** Modular SCSI disk/tape storage enclosures
- **64MB Cache Memory:** For I/O buffering
- **Hot-Swap capable:** SBB shelves can be serviced without shutting down the system

### What This IS NOT:
- No RAID levels (0, 1, 5, etc.) are mentioned
- No disk mirroring or striping functionality
- No RAID-specific diagnostics
- This is a pure SCSI storage controller, not a RAID controller

## 4. Technical Specifications

### Rackmount HSC95 Controller Environmental Specs

| Parameter | Operating | Non-Operating |
|-----------|-----------|---------------|
| Temperature | +15C to +32C | -40C to +66C |
| Humidity | 20% to 80% | <96% |
| Altitude | 2,400m (8,000 ft) | 9,100m (30,000 ft) |
| Heat Dissipation | 5,310 Btu/hr | - |
| Vibration (5-22 Hz) | 0.01" double amplitude | - |
| Vibration (22-500 Hz) | 0.25g peak | - |

### Power Requirements
- Steady state @100-120Vac: 11.7A
- Steady state @220-240Vac: 9.0A
- Surge current: 350A/16-20ms

### Physical Dimensions
| Item | Height | Width | Depth | Weight |
|------|--------|-------|-------|--------|
| Chassis | 44.5cm (17.5") | 41.9cm (16.5") | 66.1cm (26.0") | 56.8kg (125lb) |
| Chassis with slides/bezel | 44.5cm | 48.3cm (19.0") | 67.3cm (26.5") | 65.9kg (145lb) |

### Acoustic Levels
- Sound power level (LwAd): 7.9 B (idle and operate)
- Sound pressure level (LpAm): 60 dBA (idle and operate)

### SCSI Specifications
- Single-ended SCSI-2 bus: 5 MB/s transfer rate
- Single-ended bus max length: 6 meters (19.7 feet)
- Differential bus max length: 20 meters (65.6 feet)
- SBB shelf configurations: Single SCSI-2 bus (max 7 SBBs) or Dual SCSI-2 buses (3+4 SBBs)

## 5. VAX 7000/10000 Integration Details

### Host Compatibility
The document explicitly references compatibility with:
- **VAX 6000 series**
- **VAX 9000 series**
- **VAXcluster configurations**

### CI Bus Integration
- CI (Computer Interconnect) bus connects HSC95 to host systems
- Both CI bus paths must be connected to each HSC95 controller
- Slot count timing switch configurable for various VAXcluster configurations
- Supports direct connection or star coupler topology

### VAXcluster Support
- LINK module switches for node address and slot count timing
- Guidelines provided for VAX 88x0, VAX 6000, VAX 9000 cluster configurations
- Dual-path support for VAXclusterHA configurations

## 6. Unique or Notable Design Elements

### Maintenance Positions
The rackmount HSC95 features three maintenance positions:
1. **Position 1:** Chassis extended on slides for basic access
2. **Position 2:** Chassis tilted for circuit board access
3. **Position 3:** Bottom cover removed for full chassis access

### SBB Shelf Configuration Rules
- **Single SCSI-2 Bus:** Terminator board (BA35X-MB) at slot 1, jumper board (BA35X-MC) at slot 5
- **Dual SCSI-2 Buses:** Terminator board at slot 5, jumper optional at slot 1
- **Hybrid Configurations:** First shelf must be single-bus with HSC connected to JA-1
- **SCSI Signal Converters (DWZZA-VA):** Installed in slot 0

### Diagnostic System
- Inline diagnostic tests (IL* programs):
  - ILRX33: RX33 disk drive test
  - ILMEMY: Memory integrity test
  - ILCACH: Cache memory test
  - ILDISK: Disk drive integrity test
  - ILTAPE: Tape device tests
  - ILTCOM: Tape compatibility test
  - ILEXER: Multidrive exerciser
- Cache memory has ECC protection with automatic error threshold monitoring
- M.cache module self-test on power-up

### Dual-Path Architecture
- Tri-link connector blocks (H885-AA) for multi-path SCSI connections
- Y-cable configurations between TCB and I/O bulkhead
- DWZZA-VA SCSI signal converters for signal conversion
- Path failover requires both paths to be connected

### Module Naming Convention
- L0124-AA: Port processor
- L0118-YA/L0118-YA: LINK module
- L0125-AA: Port buffer
- L0142-YC: I/O control processor (P.ioj2)
- L0123-BA: Memory module (M.std4/M.std5)
- L0121-BA: Cache module (M.cache)
- L0108-YA/YB: Disk/tape data channels
- L0119-YA/YB: Combined disk/tape or 8-port disk channels
- L0131-AA: SCSI data channel

## Summary

This document (hscraina.txt) is a comprehensive installation manual for Digital Equipment Corporation's HSC95 storage controller system from 1993. It covers the HSR95 cabinet, rackmount HSC95 controller hardware, SCSI storage connectivity, and integration with VAXcluster systems. **It does NOT describe RAID functionality** despite the filename suggesting otherwise. The system provides dual-path storage connectivity with redundant paths but this is host-level failover, not hardware RAID.
