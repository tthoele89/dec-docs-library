# Analysis of EK-100EB-IN-002.txt - DEC 10000 AXP/VAX 10000 Installation Guide

## Document Identification

- **Title**: DEC 10000 AXP System / VAX 10000 Installation Guide
- **Order Number**: EK-100EB-IN-002
- **Version**: Second Edition (first printed November 1992)
- **Publisher**: Digital Equipment Corporation, Maynard, Massachusetts
- **Document Type**: Hardware Installation Guide

## 1. Document Purpose

This manual is intended for Digital customer service engineers and self-maintenance customers installing a DEC 10000 AXP system or a VAX 10000 system. It provides comprehensive installation procedures covering:

- Unpacking and assembling system cabinets
- Making console, Ethernet, and FDDI connections
- Connecting to DSSI subsystems (VAX 10000 only)
- Connecting to CI VMSclusters
- Powering up the system
- Running system self-test
- Verification using diagnostics and utilities

## 2. Hardware Architecture

### 2.1 Cabinet Configuration

The VAX 10000/DEC 10000 systems use a multi-cabinet architecture:

**3-Cabinet System:**
- One system cabinet (contains CPU, memory, I/O)
- One expander cabinet (additional I/O and storage)
- One battery cabinet (backup power)

**5-Cabinet System:**
- One system cabinet
- Two expander cabinets
- Two battery cabinets

Cabinets are positioned left-to-right (from front view): battery, expander, system (3-cabinet) or battery, expander, system, expander, battery (5-cabinet).

### 2.2 System Architecture Block

The VAX 10000 system architecture consists of:

```
Processors <-> Memory <-> LSB <-> IOP <-> DWLMA <-> CLOCK
                                                      |
                                                      XMI
                                                      |
                          +--------+--------+--------+--------+
                          |        |        |        |        |
                        DEMNA   DEMFA   CIXCD   KFMSA   KDM70
                        (Eth)   (FDDI)   (CI)   (DSSI)  (Disk)
```

Key architectural components:
- **LSB**: Local System Bus - internal processor/memory interconnect
- **IOP**: I/O Processor
- **DWLMA**: VAX 10000 to XMI adapter (DWMBB based)
- **XMI**: Extended Memory Interconnect - system I/O bus

### 2.3 CPU Modules

Two CPU architectures are supported in this system family:

| CPU Module | System | Architecture |
|------------|--------|--------------|
| KA7AA | DEC 10000 AXP | Alpha AXP |
| KN7AA | VAX 10000 | VAX |

Technical documentation references:
- KA7AA CPU Technical Manual (EK-KA7AA-TM)
- KN7AA CPU Technical Manual (EK-KN7AA-TM)
- MS7AA Memory Technical Manual (EK-MS7AA-TM)

## 3. Technical Specifications

### 3.1 Power Specifications

**AC Input Voltage (Table 6-1):**
| Voltage | Type | Range |
|---------|------|-------|
| 208V A | Nominal phase-phase | 180-220V |
| 202V B | Nominal phase-phase | 180-220V |
| 380V C | Nominal phase-phase | 331-407V |
| 415V C | Nominal phase-neutral | 360-443V |
| 208V A | Nominal phase-neutral | 190-235V |
| 208-256V | Operating range | - |

**Power System Features:**
- Circuit breaker protection
- Power regulators (3 slots per cabinet representing phases)
- Battery backup system with DC power distribution
- Power regulators can be moved to balance AC load among phases
- 50-60 Hz operation

### 3.2 Physical Dimensions

The system uses standard equipment racks/cabinets:
- Leveler feet with adjustment capability
- Wheeled cabinets for positioning
- Side spacers, top spacers, bottom spacers for cabinet joining
- Cabinet skirts for aesthetic finish

### 3.3 Bus Architecture

**XMI (Extended Memory Interconnect):**
- Primary I/O bus for the system
- 29-pin backplane with configurable segments (D and E)
- Node numbers correspond to physical slot numbers
- Supports multiple adapter types

**LSB (Local System Bus):**
- Processor/memory interconnect
- Modules include green LEDs for self-test status indication
- Self-test ST2/ST3 lines indicate LSB module status

## 4. I/O Adapters and Configuration Limits

The VAX 10000 supports multiple I/O adapter types via XMI:

| Adapter | Maximum Per XMI | Maximum Per System | Purpose |
|---------|-----------------|-------------------|---------|
| CIXCD | 6 | 10 | CI VMScluster interconnect |
| DEMFA | 4 | 8 | FDDI (XMI-to-FDDI controller) |
| DEMNA | 4 | 16* | Ethernet LAN controller |
| KDM70 | 3 | 12 | Disk controller |
| KFMSA | 6 | 12** | DSSI storage adapter |

*System can deliver transceiver power for 4 DEMNAs per PIU
**Maximum derived as: (25 - number of CIXCDs) / 2

## 5. Storage Architecture

### 5.1 DSSI (Digital Storage System Interconnect)

The VAX 10000 supports DSSI using the KFMSA-BA adapter:

- **Bus Topology**: Daisy-chained multi-drop bus
- **Nodes per Bus**: Up to 8 nodes
- **Configuration**: 1-3 KFMSA-BA adapters + 1-7 ISEs per bus
- **Host Configurations**: Single, dual, tri, or quad-host support
- **Each KFMSA-BA**: Has two separate DSSI buses (ports)
- **Termination**: DC-coupled, requires electrical terminators at both ends

### 5.2 ISEs (Integrated Storage Elements)

- **RF Series**: Disk drives (RF72D and others)
- **TF Series**: Tape drives (TF85)
- ISEs contain both controller and storage drive
- Use MSCP (Mass Storage Control Protocol) for communication
- Can be shared among multiple hosts in multi-host configurations

### 5.3 CI VMScluster Support

- CIXCD adapter connects VAX 10000 through XMI to CI VMScluster
- Supports star coupler topologies
- Configurable parameters:
  - VMScluster node address (mandatory)
  - Quiet Slot DELTA time (must be 10)
  - Boot time (optional)
  - Extend Header, Extend ACK Timeout, Disable Arbitration (optional)
  - Cluster size (optional)

## 6. Network and Communications

### 6.1 Ethernet

- **Adapter**: DEMNA (DEC LANcontroller 400)
- **Connection**: Via XMI I/O panel bulkhead
- **Transceiver Power**: 4 DEMNAs per PIU supported

### 6.2 FDDI

- **Adapter**: DEMFA (XMI-to-FDDI controller)
- **Connection**: Connects to FDDI ring via XMI I/O panel

### 6.3 CI (Computer Interconnect)

- Via CIXCD adapter
- Connects to star coupler for VMScluster configuration

## 7. Self-Test and Diagnostics

### 7.1 Power-Up Self-Test

System runs automatic self-test on power-up:
- **CPU Self-Test**: Processor validation
- **XMI Device Adapter Self-Test**: All XMI adapter validation
- **CPU/Memory Interaction Tests**: Bus and memory integrity
- **LED Indicators**: Green LED on processor/memory modules indicates self-test completion (not pass/fail)

### 7.2 Self-Test Display

Console shows test results with status lines:
- C0 XMI / C1 XMI lines show XMI channel status
- ST1 line: CPU and memory module status
- ST2/ST3 lines: LSB and XMI module status
- Node numbers displayed in hexadecimal

### 7.3 Verification Commands

Console commands available:
- `show device` - I/O device configuration (polls XMI bus)
- `show network` - Ethernet and FDDI controller info
- `show configuration` - System configuration overview

## 8. Notable Design Elements

### 8.1 Cabinet Interconnection

- Cabinets joined with spacers (top, bottom, side)
- Intercabinet bolting through door hinges
- Leveling feet for alignment
- Cable routing channels for power control cables

### 8.2 Battery System

- Six large diameter battery power cables per battery cabinet
- Grouped as three pairs of orange (+) and blue (-) connections
- Each pair connects to corresponding power regulator in expander cabinet
- Battery PIU (Power Interface Unit) modules

### 8.3 DSSI Multi-Host Features

- **Split-bus Mode**: Different DSSI buses for system cabinet ISEs vs expander cabinet ISEs
- **Throughbus Mode**: All ISEs on same DSSI bus
- **Multi-host Sharing**: ISEs shared among 2-4 host systems
- Node names: 6-character maximum, must be unique across topology

### 8.4 I/O Cabling

- I/O cables connect to XMI PIU bulkhead connectors
- DSSI cables: BC21Q-06 or BC21Q-09 types
- Separate XMI backplane sections for bus 1 (section D) and bus 2 (section E)

## 9. Related Documentation

The document references an extensive documentation set:

| Document | Order Number |
|----------|-------------|
| Installation Kit | EK-1000B-DK |
| Site Preparation Guide | EK-1000B-SP |
| Operations Manual | EK-1000B-OP |
| Basic Troubleshooting | EK-1000B-TS |
| Console Reference Manual | EK-70C0B-TM |
| Platform Technical Manual | EK-7000A-TM |
| I/O System Technical Manual | EK-70I0A-TM |
| Service Information Kit - VAX 10000 | EK-1002A-DK |
| Service Information Kit - DEC 10000 | EK-1002B-DK |

## 10. Summary

The DEC 10000/VAX 10000 is a modular, multi-cabinet enterprise server system featuring:

- **Dual Architecture Support**: Both Alpha AXP (DEC 10000) and VAX (VAX 10000) processors
- **Scalable Storage**: DSSI-based storage with up to quad-host configurations
- **Flexible I/O**: Multiple adapter types (Ethernet, FDDI, CI, SCSI/DSSI) via XMI bus
- **High Availability**: Multi-host storage sharing, redundant power options
- **Professional Serviceability**: Comprehensive self-test, diagnostics, and LED status indicators
- **Power**: 208V 3-phase AC input with battery backup

This installation guide provides all procedures necessary to physically install, configure, and bring up the system, including cabinet assembly, cable connections, storage subsystem integration, and initial power-on verification.
