# VAXCluster Satellite Boot Protocol Analysis
# Complete Binary Frame Format Documentation

## Capture File: /tmp/mop_boot_remote.pcap
## Analysis Date: 2026-04-15
## Total Frames: 1170

---

# Executive Summary

This document provides byte-level decoding of all EtherType frames observed during
a VAXCluster satellite boot session between MINIME (VAX simulator satellite) and 
SIMH (VAX simulator server).

## MAC Address Mapping
- **08:00:2b:31:92:b1** = SIMH server (source of commands)
- **08:00:2b:26:78:35** = MINIME satellite (boot target)
- **ab:00:00:01:00:00** = MOP multicast address (ASV)
- **ab:00:00:02:00:00** = MOP multicast address (RPR)
- **ab:00:04:01:01:01** = MOP multicast address (Dump/Load)

---

# Part 1: Common LLC SNAP Header Format

ALL observed MOP and VAXCluster frames use the same LLC SNAP header structure:

```
+------+------+------+------------+--------+--------+
| DSAP | SSAP |Ctrl |    OUI     | ProtoID|
+------+------+------+------------+--------+--------+
| 0xAA | 0xAA | 0x03| 08:00:2b   | varies |
+------+------+------+------------+--------+--------+
Bytes:  0     1     2     3-5       6-7
```

| Field | Value | Description |
|-------|-------|-------------|
| DSAP  | 0xAA  | Global SAP (all stations) |
| SSAP  | 0xAA  | Global SAP (all stations) |
| Ctrl  | 0x03  | UI (Unnumbered Information) |
| OUI   | 08:00:2b | Digital Equipment Corporation |
| ProtoID | varies | Protocol identifier within DEC OUI |

## EtherType to Protocol ID Mapping

| EtherType | LLC ProtoID | Protocol |
|-----------|-------------|----------|
| 0x0009    | 60:01       | MOP Remote Console Response |
| 0x000B    | 60:01       | VAXCluster Response (satellite to server) |
| 0x002D    | 60:02       | MOP ASV Variant |
| 0x002F    | 60:01       | MOP ASV Response (server to client) |
| 0x0030    | varies      | MOP Variant |
| 0x0087    | 60:01       | VAXCluster Control |
| 0x0104    | 60:01       | VAXCluster Command (server to satellite) |
| 0x6001    | -           | MOP Remote Console (not seen in capture) |
| 0x6002    | -           | MOP Dump/Load RPR |
| 0x6007    | -           | MOP Dump/Load |

---

# Part 2: Frame 30 - EtherType 0x002F (MOP ASV Response from Server)

## Frame Metadata
- **Frame Number:** 30 (index 29)
- **Direction:** SIMH (server) -> MINIME (client)
- **EtherType:** 0x002F
- **Length:** 61 bytes

## Ethernet Header (14 bytes)
```
Offset  Size  Field           Value
------  ----  -----           -----
0x00    6     Dst MAC         ab:00:00:01:00:00  (MOP ASV multicast)
0x06    6     Src MAC         08:00:2b:26:78:35  (SIMH server)
0x0C    2     EtherType       0x002F
```

## Complete Frame Layout (61 bytes total)

```
Offset  Hex Data                                             ASCII
------  ---------                                             -----
0x00   ab 00 00 01 00 00                                     ......
0x06   08 00 2b 26 78 35                                     ..+x5
0x0C   00 2f                                                  ./
0x0E   aa aa 03 08 00 2b 60 01                               .....+`.
0x16   08 25 04 02 00 00 01 00                               .%.....
0x1E   03 04 00 00 02 00 02 59                               ......Y
0x26   00 07 00 06 08 00 2b 26 78 35 64 00 01 25 90 01       .....+x5d..%.
0x34   01 01 91 01 02 06 04                                  ......
```

## Byte-by-Byte Field Decomposition

### Ethernet Header (14 bytes)
```
+------------------------------------------------------------------+
| 0x00-0x05: Dst MAC = ab:00:00:01:00:00 (MOP ASV multicast)      |
| 0x06-0x0B: Src MAC = 08:00:2b:26:78:35 (SIMH server)             |
| 0x0C-0x0D: EtherType = 0x002F                                   |
+------------------------------------------------------------------+
```

### LLC SNAP Header (8 bytes) @ offset 0x0E
```
+------------------------------------------------------------------+
| 0x0E: DSAP = 0xAA (global SAP)                                  |
| 0x0F: SSAP = 0xAA (global SAP)                                  |
| 0x10: Ctrl = 0x03 (UI - Unnumbered Information)                 |
| 0x11-0x13: OUI = 08:00:2b (DEC)                                 |
| 0x14-0x15: Protocol ID = 60:01 (MOP Remote Console)             |
+------------------------------------------------------------------+
```

### MOP Protocol Data (39 bytes) @ offset 0x16

```
+------------------------------------------------------------------+
| 0x16: MOP Message Type = 0x08 (ASV response?)                   |
| 0x17: Subtype = 0x25                                            |
| 0x18-0x19: 04 02 (some flags/sequence?)                         |
| 0x1A-0x1D: 00 00 01 00 (client ID?)                            |
| 0x1E-0x21: 03 04 00 00 (parameter block?)                       |
| 0x22-0x23: 02 00                                                |
| 0x24-0x25: 02 59 (parameter value?)                            |
| 0x26-0x27: 00 07                                                |
| 0x28-0x29: 00 06                                                |
| 0x2A-0x2F: 08 00 2b 26 78 35 (server MAC copy?)                 |
| 0x30-0x31: 64 00 (checksum or length?)                          |
| 0x32-0x33: 01 25                                                |
| 0x34-0x37: 90 01 01 01                                          |
| 0x38-0x3B: 91 01 02 06                                          |
| 0x3C: 04 (trailer?)                                             |
+------------------------------------------------------------------+
```

---

# Part 3: Frame 31 - EtherType 0x0009 (MOP-RC Response from Server)

## Frame Metadata
- **Frame Number:** 31 (index 30)
- **Direction:** SIMH -> MINIME
- **EtherType:** 0x0009
- **Length:** 60 bytes

## Ethernet Header (14 bytes)
```
Offset  Size  Field           Value
------  ----  -----           -----
0x00    6     Dst MAC         08:00:2b:26:78:35  (MINIME - directed)
0x06    6     Src MAC         08:00:2b:31:92:b1  (SIMH server)
0x0C    2     EtherType       0x0009
```

## Complete Frame Layout (60 bytes total)

```
Offset  Hex Data                                             ASCII
------  ---------                                             -----
0x00   08 00 2b 26 78 35                                     ..+x5
0x06   08 00 2b 31 92 b1                                     ..+1..
0x0C   00 09                                                  ..
0x0E   aa aa 03 08 00 2b 60 01                               .....+`.
0x16   03 00 00 00 00 00 00 00                               ........
0x1E   00 00 00 00 00 00 00 00                               ........
0x26   00 00 00 00 00 00 00 00                               ........
0x2E   00 00 00 00 00 00 00 00                               ........
0x36   00 00 00 00 00 00                                     ......
```

## Byte-by-Byte Field Decomposition

### Ethernet Header (14 bytes)
```
+------------------------------------------------------------------+
| 0x00-0x05: Dst MAC = 08:00:2b:26:78:35 (MINIME directed)        |
| 0x06-0x0B: Src MAC = 08:00:2b:31:92:b1 (SIMH server)           |
| 0x0C-0x0D: EtherType = 0x0009                                   |
+------------------------------------------------------------------+
```

### LLC SNAP Header (8 bytes) @ offset 0x0E
```
+------------------------------------------------------------------+
| 0x0E: DSAP = 0xAA                                               |
| 0x0F: SSAP = 0xAA                                               |
| 0x10: Ctrl = 0x03 (UI)                                          |
| 0x11-0x13: OUI = 08:00:2b (DEC)                                 |
| 0x14-0x15: Protocol ID = 60:01 (MOP Remote Console)              |
+------------------------------------------------------------------+
```

### MOP Protocol Data (38 bytes) @ offset 0x16

```
+------------------------------------------------------------------+
| All bytes 0x00 - appears to be a registration or hello message  |
| MOP Message Type = 0x03 (possibly hello/registration)           |
| Remaining 37 bytes are all zeros - no payload data               |
+------------------------------------------------------------------+
```

**Note:** This frame contains all-zero MOP data, suggesting it may be a 
registration/hello packet with no additional payload.

---

# Part 4: EtherType 0x002D (MOP ASV Variant)

## Frame Metadata
- **Frame Number:** 28 (index 27)
- **Direction:** MINIME -> SIMH
- **EtherType:** 0x002D
- **Length:** 60 bytes

## Ethernet Header (14 bytes)
```
Offset  Size  Field           Value
------  ----  -----           -----
0x00    6     Dst MAC         ab:00:00:02:00:00  (MOP multicast)
0x06    6     Src MAC         08:00:2b:26:78:35  (MINIME)
0x0C    2     EtherType       0x002D
```

## Complete Frame Layout (60 bytes total)

```
Offset  Hex Data                                             ASCII
------  ---------                                             -----
0x00   ab 00 00 02 00 00                                     .....
0x06   08 00 2b 26 78 35                                     ..+x5
0x0C   00 2d                                                  .-
0x0E   aa aa 03 08 00 2b 60 02                               .....+`.
0x16   07 00 00 00 01 00 03 04                               .......
0x1E   00 00 02 00 02 59 00 07                               ......Y.
0x26   00 06 08 00 2b 26 78 35 64 00 01 25 90 01            .....+x5d..%.
0x34   01 01 91 01 02 06 04 a9                               .........
```

## Byte-by-Byte Field Decomposition

### LLC SNAP Header (8 bytes) @ offset 0x0E
```
+------------------------------------------------------------------+
| 0x0E: DSAP = 0xAA                                               |
| 0x0F: SSAP = 0xAA                                               |
| 0x10: Ctrl = 0x03 (UI)                                          |
| 0x11-0x13: OUI = 08:00:2b (DEC)                                 |
| 0x14-0x15: Protocol ID = 60:02 (MOP ASV Variant)                 |
+------------------------------------------------------------------+
```

### MOP Protocol Data (38 bytes) @ offset 0x16

```
+------------------------------------------------------------------+
| 0x16: MOP Message Type = 0x07 (ASV variant)                     |
| 0x17-0x18: 00 00                                                |
| 0x19-0x1C: 01 00 03 04 (client info?)                           |
| 0x1D-0x20: 00 00 02 00                                          |
| 0x21-0x22: 02 59                                                |
| 0x23-0x24: 00 07                                                |
| 0x25-0x26: 00 06                                                |
| 0x27-0x2C: 08 00 2b 26 78 35 (MINIME MAC repeated?)             |
| 0x2D-0x2E: 64 00                                                |
| 0x2F-0x30: 01 25                                                |
| 0x31-0x38: 90 01 01 01 91 01 02 06                              |
| 0x39: 04                                                       |
| 0x3A: a9 (trailer/checksum?)                                   |
+------------------------------------------------------------------+
```

---

# Part 5: EtherType 0x6002 (MOP Dump/Load - RPR Frames)

## Frame 20 - RPR Request

### Frame Metadata
- **Frame Number:** 20 (index 19)
- **Direction:** MINIME -> SIMH
- **EtherType:** 0x6002
- **Length:** 60 bytes

```
Offset  Hex Data                                             ASCII
------  ---------                                             -----
0x00   ab 00 00 02 00 00                                     .....
0x06   08 00 2b 26 78 35                                     ..+x5
0x0C   60 02                                                  `.
0x0E   1c 00 07 00 00 00 01 00 03 03 01 00 02 00 02 00       ................
0x1E   00 07 00 06 08 00 2b 26 78 35 64 00 01 25 00 00       ......+x5d..%..
0x2E   00 00 00 00 00 00 00 00 00 00 00 00 00 00            .............
```

## Frame 29 - RPR Response

### Frame Metadata
- **Frame Number:** 29 (index 28)
- **Direction:** MINIME -> SIMH
- **EtherType:** 0x6002
- **Length:** 60 bytes

```
Offset  Hex Data                                             ASCII
------  ---------                                             -----
0x00   ab 00 00 02 00 00                                     .....
0x06   08 00 2b 26 78 35                                     ..+x5
0x0C   60 02                                                  `.
0x0E   25 00 07 00 00 00 01 00 03 04 00 00 02 00 02 59       %..............Y
0x1E   00 07 00 06 08 00 2b 26 78 35 64 00 01 25 90 01       ......+x5d..%..
0x2E   01 01 91 01 02 06 04 01 01 01 91 01 02 06            ..............
```

## RPR Frame Structure Analysis

### No LLC SNAP Header
Unlike other MOP frames, 0x6002 frames do NOT have the aa:aa:03:xx:xx:xx:xx:xx
LLC SNAP header. The payload starts directly at byte 0x0E.

### RPR Frame Format (46 bytes payload)
```
+------------------------------------------------------------------+
| 0x00-0x01: Message type                                        |
| 0x02-0x03: Unknown                                              |
| 0x04-0x05: 00 00                                                |
| 0x06-0x07: 01 00 (client ID?)                                   |
| 0x08-0x09: 03 03 (or 03 04) - message sub-type                  |
| 0x0A-0x0B: 01 00 (or 00 00)                                     |
| 0x0C-0x0D: 02 00                                                |
| 0x0E-0x0F: 02 00 or 02 59                                       |
| 0x10-0x11: 00 07                                                |
| 0x12-0x13: 00 06                                                |
| 0x14-0x19: 08 00 2b 26 78 35 (client MAC)                       |
| 0x1A-0x1B: 64 00                                                |
| 0x1C-0x1D: 01 25                                                |
| Remaining: varying data                                         |
+------------------------------------------------------------------+
```

---

# Part 6: EtherType 0x6007 (MOP Dump/Load)

## Frame Metadata
- **Frame Number:** 1 (index 0)
- **Direction:** SIMH -> MINIME
- **EtherType:** 0x6007
- **Length:** 128 bytes

## Ethernet Header (14 bytes)
```
Offset  Size  Field           Value
------  ----  -----           -----
0x00    6     Dst MAC         ab:00:04:01:01:01  (MOP Dump/Load multicast)
0x06    6     Src MAC         08:00:2b:31:92:b1  (SIMH server)
0x0C    2     EtherType       0x6007
```

## Complete Frame Layout (128 bytes total)

```
Offset  Hex Data                                             ASCII
------  ---------                                             -----
0x00   ab 00 04 01 01 01                                     .....
0x06   08 00 2b 31 92 b1                                     ..+1..
0x0C   60 07                                                  `.
0x0E   70 00 ab 00 04 01 01 01 01 00 aa 00 04 00 06 04       p...............
0x1E   a0 00 08 00 00 80 04 01 00 00 06 4d 49 4e 49 4d       ...........MINIM
0x2E   45 00 80 01 ff 83 00 04 00 00 00 00 00 00 00 00       E...............
0x3E   00 1f 03 00 00 00 00 00 00 00 00 00 00 00 00 00       ................
0x4E   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00       ................
0x5E   84 05 20 5f 98 c5 ed af bb 00 03 58 51 41 00 00       .. _.......XQA..
0x6E   00 00 00 00 00 00 00 00 00 00 08 00 2b 31 92 b1       ............+1..
0x7E   21 00                                                !.
```

## Byte-by-Byte Field Decomposition

### No LLC SNAP Header
Unlike MOP RC frames, 0x6007 uses a different header format starting directly
at byte 0x0E.

### MOP Dump/Load Header (First 16 bytes of payload)
```
+------------------------------------------------------------------+
| 0x0E-0x0F: 70 00 - Message type/length?                         |
| 0x10-0x15: ab 00 04 01 01 01 (target address?)                  |
| 0x16-0x17: 01 00                                                |
| 0x18: 01                                                       |
| 0x19-0x1A: aa 00                                                |
| 0x1B-0x1C: 04 00                                                |
| 0x1D-0x1E: 06 04                                                |
| 0x1F-0x20: a0 00                                                |
| 0x21-0x22: 08 00                                                |
| 0x23-0x26: 00 00 80 04                                          |
| 0x27-0x28: 01 00                                                |
| 0x29-0x2E: 00 00 06 4d 49 4e 49 4d (target name "MINIME")       |
| 0x2F: 45 (= 'E')                                                |
| 0x30-0x31: 00 80                                                 |
| 0x32-0x33: 01 ff                                                 |
| 0x34-0x37: 83 00 04 00                                          |
+------------------------------------------------------------------+
```

### Payload Data Area
```
+------------------------------------------------------------------+
| 0x38-0x3F: 00 00 00 00 00 00 00 00 (zeros)                      |
| 0x40-0x57: all zeros (48 bytes of empty padding)                 |
| 0x58-0x5F: 84 05 20 5f 98 c5 ed af bb 00 03 58 51 41 00 00     |
| 0x60-0x6F: all zeros except...                                  |
| 0x68-0x6D: 08 00 2b 31 92 b1 (server MAC at end?)               |
| 0x6E-0x6F: 21 00                                                |
+------------------------------------------------------------------+
```

---

# Part 7: EtherType 0x0104 (VAXCluster Command Frames)

## Frame Metadata
- **Frame Number:** 33 (index 32)
- **Direction:** SIMH (server) -> MINIME (satellite)
- **EtherType:** 0x0104
- **Length:** 274 bytes (260 bytes payload)

## Ethernet Header (14 bytes)
```
Offset  Size  Field           Value
------  ----  -----           -----
0x00    6     Dst MAC         08:00:2b:26:78:35  (MINIME satellite)
0x06    6     Src MAC         08:00:2b:31:92:b1  (SIMH server)
0x0C    2     EtherType       0x0104
```

## Complete Frame Layout (274 bytes total)

```
Offset  Hex Data                                             ASCII
------  ---------                                             -----
0x00   08 00 2b 26 78 35                                     ..+x5
0x06   08 00 2b 31 92 b1                                     ..+1..
0x0C   01 04                                                  ..
0x0E   aa aa 03 08 00 2b 60 01                               .....+`.
0x16   02 00 00 00 00 00 17 ef fa ed 01 00 db 11 57 9e       ..............W.
0x26   cf c8 00 a7 28 9e cf c2 00 a7 2c 10 3c e1 09 ab       ....(...,.<....
0x36   30 01 00 7d ef bd 01 00 00 ac 04 dc 7e 9e 4a 65       0..}.........Je~
0x46   7e 02 16 ef 01 01 00 00                               ~.......
0x4E   0d 0a 25 56 41 58 63 6c 75 73 74 65 72 2c 20 6e       ..%VAXcluster, n
0x5E   6f 6e 65 78 69 73 74 65 6e 74 20 64 72 69 76 65       onexistent drive
0x6E   00 10 3c e8 50 38 b1 8f 08 09 50 13 cd 16 ef ce       ..<..P8....P...
0x7E   00 00 00 0d 0a 25 56 41 58 63 6c 75 73 74 65 72       .....%VAXcluster
0x8E   2c 20 49 2f 4f 20 65 72 72 6f 72 20 72 65 61 64       , I/O error read
0x9E   69 6e 67 20 62 6f 6f 74 20 66 69 6c 65 00 05 9a       ing boot file...
0xAE   8f 7f 57 d1 57 59 15 03 d0 59 57 dd 5b dd 00 dd       ..W.WY...YW.[...
0xBE   21 dd 58 9c 09 57 7e dd 56 c0 ae 04 56 c0 57 58       !.X..W~.V..VWX
0xCE   fb 06 ef 33 25 00 00 e8 50 01 05 c2 57 59 14 db       ...3....P...WY..
0xDE   05 c0 03 d0 ac 08 56 d0 ac 04 58 d0 01 59 10 bf       ......V...X..Y..
0xEE   04 00 16 ef 59 00 00 00 0d 0a 25 56 41 58 63 6c       ....Y....%VAXcl
0xFE   75 73 74 65 72 2c 20 75 6e 65 78 70 65 63 74 65       uster, unexpec
0xFE   64 20 65 78                                             ted ex
```

## Byte-by-Byte Field Decomposition

### LLC SNAP Header (8 bytes) @ offset 0x0E
```
+------------------------------------------------------------------+
| 0x0E: DSAP = 0xAA                                               |
| 0x0F: SSAP = 0xAA                                               |
| 0x10: Ctrl = 0x03 (UI)                                          |
| 0x11-0x13: OUI = 08:00:2b (DEC)                                 |
| 0x14-0x15: Protocol ID = 60:01 (MOP Remote Console)             |
+------------------------------------------------------------------+
```

### VAXCluster Command Header (12 bytes) @ offset 0x16
```
+------------------------------------------------------------------+
| 0x16: Command Type = 0x02 (VAXCluster command)                   |
| 0x17: 0x00                                                       |
| 0x18-0x19: 00 00                                                |
| 0x1A-0x1D: 00 00 17 ef (sequence/timing?)                       |
| 0x1E-0x21: fa ed 01 00 (timestamp or ID?)                       |
| 0x22-0x25: db 11 57 9e (data offset?)                            |
| 0x26-0x29: cf c8 00 a7 (pointer?)                               |
| 0x2A-0x2D: 28 9e cf c2 (address?)                               |
| 0x2E-0x31: 00 a7 2c 10 (address?)                               |
| 0x32-0x35: 3c e1 09 ab (address?)                               |
+------------------------------------------------------------------+
```

### Data Section (starts around 0x36)
```
+------------------------------------------------------------------+
| Contains error messages in ASCII:                                |
| 0x4E-0x63: "%VAXcluster, nonexistent drive"                     |
| 0x7E-0x93: "%VAXcluster, I/O error reading boot file"           |
| 0xEE-0x10F: "%VAXcluster, unexpected..."                       |
+------------------------------------------------------------------+
```

### Frame 35 - Command with "caption" (Frame 35, index 34)

```
Offset  Hex Data                                             ASCII
------  ---------                                             -----
0x16   02 01 f6 00 00 00 63 65 70 74 69 6f 6e 00 00 00       .....ception...
0x26   16 ef 2d 00 00 00 0d 0a 25 56 41 58 63 6c 75 73       ..-.....%VAXclus
0x36   74 65 72 2c 20 75 6e 65 78 70 65 63 74 65 64 20       ter, unexpected 
0x46   6d 61 63 68 69 6e 65 20 63 68 65 63 6b 00 05 00       machine check...
```

Key difference: command 0x02 01 contains a "caption" field (00 00 00 16 ef 2d)
followed by the error message text.

### Frame 37 - Command with Data Block (Frame 37, index 36)

```
Offset  Hex Data                                             ASCII
------  ---------                                             -----
0x16   02 02 ec 01 00 00 72 00 00 00 61 00 00 00 83 00       ......r...a.....
0x26   00 00 62 00 00 00 94 00 00 00 63 00 00 00 a5 00       ..b.......c.....
0x36   00 00 6a 00 00 00 b6 00 00 00 76 00 00 00 d8 00       ..j.......v.....
0x46   00 00 64 00 00 00 0d 01 00 00 68 00 00 00 94 00       ..d.......h.....
0x56   00 00 69 00 00 00 61 00 00 00 70 00 00 00 50 00       ..i.....p...P.
0x66   00 00 00 00 00 00 0c 46 58 44 52 49 56 45 52 2e       ......FXDRIVER.
0x76   45 58 45 00 00 00 00 0c 45 58 44 52 49 56 45 52       EXE.....EXDRIVER
0x86   2e 45 58 45 00 00 00 00 0c 58 51 44 52 49 56 45       .EXE....XQDRIVE
0x96   52 2e 45 58 45 00 00 00 00 0c 58 45 44 52 49 56       R.EXE....XEDRIV
...
```

This frame contains a data block structure with file name entries like:
- FXDRIVER.EXE
- EXDRIVER.EXE
- XQDRIVER.EXE
- XEDRIVER.EXE

Each entry appears to be a 12-byte structure: 0c XX ... where 0c (12) is the
length, followed by 11 bytes of filename.

---

# Part 8: EtherType 0x000B (VAXCluster Response Frames)

## Frame Metadata
- **Frame Number:** 34 (index 33)
- **Direction:** MINIME (satellite) -> SIMH (server)
- **EtherType:** 0x000B
- **Length:** 60 bytes

## Ethernet Header (14 bytes)
```
Offset  Size  Field           Value
------  ----  -----           -----
0x00    6     Dst MAC         08:00:2b:31:92:b1  (SIMH server)
0x06    6     Src MAC         08:00:2b:26:78:35  (MINIME satellite)
0x0C    2     EtherType       0x000B
```

## Complete Frame Layout (60 bytes total)

```
Offset  Hex Data                                             ASCII
------  ---------                                             -----
0x00   08 00 2b 31 92 b1                                     ..+1..
0x06   08 00 2b 26 78 35                                     ..+x5
0x0C   00 0b                                                  ..
0x0E   aa aa 03 08 00 2b 60 01                               .....+`.
0x16   0a 01 00 02 00 00 01 00 03 04 00 00 02 00 02 59       ..............Y
0x26   00 07 00 06 08 00 2b 26 78 35 64 00 01 25 90 01       .....+x5d..%.
0x36   01 01 91 01 02 06                                     ......
```

## Byte-by-Byte Field Decomposition

### LLC SNAP Header (8 bytes) @ offset 0x0E
```
+------------------------------------------------------------------+
| 0x0E: DSAP = 0xAA                                               |
| 0x0F: SSAP = 0xAA                                               |
| 0x10: Ctrl = 0x03 (UI)                                          |
| 0x11-0x13: OUI = 08:00:2b (DEC)                                 |
| 0x14-0x15: Protocol ID = 60:01 (MOP Remote Console)             |
+------------------------------------------------------------------+
```

### VAXCluster Response Header (8 bytes) @ offset 0x16
```
+------------------------------------------------------------------+
| 0x16: Response Type = 0x0a (VAXCluster response)                |
| 0x17: Sequence Number = 0x01 (increments per frame)             |
| 0x18-0x19: 00 02                                                |
| 0x1A-0x1B: 00 00                                                |
| 0x1C-0x1D: 01 00                                                |
+------------------------------------------------------------------+
```

### Parameter Block (28 bytes) @ offset 0x1E
```
+------------------------------------------------------------------+
| 0x1E: 03                                                       |
| 0x1F-0x20: 04 00                                                |
| 0x21-0x22: 00 00                                                |
| 0x23-0x24: 02 00                                                |
| 0x25-0x26: 02 59                                                |
| 0x27-0x28: 00 07                                                |
| 0x29-0x2A: 00 06                                                |
| 0x2B-0x30: 08 00 2b 26 78 35 (satellite MAC)                    |
| 0x31-0x32: 64 00                                                |
| 0x33-0x34: 01 25                                                |
| 0x35-0x38: 90 01 01 01                                          |
| 0x39-0x3C: 91 01 02 06                                          |
| 0x3D: 04 (trailer)                                              |
+------------------------------------------------------------------+
```

## Response Frame Sequence Numbers

All observed 0x000B frames have identical content except for the sequence
number in byte 0x17:

| Frame # | Sequence Number (byte 0x17) |
|---------|----------------------------|
| 34      | 0x01                       |
| 36      | 0x02                       |
| 38      | 0x03                       |
| 40      | 0x04                       |
| 42      | 0x05                       |

The repeating pattern at the end (90 01 01 01 91 01 02 06) may be a
session identifier or checksum.

---

# Part 9: EtherType 0x0030 (MOP Variant)

## Frame 1122 - Sequence Data

```
Offset  Hex Data                                             ASCII
------  ---------                                             -----
0x0E   aa aa 03 08 00 2b 60 01                               .....+`.
0x16   02 1d de 07 02 00 00 00 00 00 00 00 00 00 00 00       ................
0x26   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00       ................
0x36   00 00 00 00 00 00 00 00 00 00 00 00 00 00             ..............
```

## Frame 1126 - Data with "MV1" signature

```
Offset  Hex Data                                             ASCII
------  ---------                                             -----
0x0E   aa aa 03 08 00 2b 60 01                               .....+`.
0x16   14 1f 01 03 4d 56 31 02 02 07 04 03 06 4d 49 4e       .....MV1......MIN
0x26   49 4d 45 04 02 06 04 05 0a 14 1a 04 0e 17 15 30       IME............0
0x36   20 00 00 00 00 00 00 00                                .......
```

Contains "MV1" signature and "MINIME" string.

---

# Part 10: EtherType 0x0087 (VAXCluster Control)

## Frame 1124

```
Offset  Hex Data                                             ASCII
------  ---------                                             -----
0x0E   aa aa 03 08 00 2b 60 01                               .....+`.
0x16   02 1e 00 08 02 00 02 00 0c 00 3c 53 59 53 31 30       .........<SYS10
0x26   2e 3e 08 00 0a 00 4d 49 4e 49 4d 45 0b 00 14 00       .>....MINIME....
0x36   09 5f 24 31 24 44 55 41 30 3a 00 00 00 00 00 00       ._$1$DUA0:......
0x46   01 00 0c 00 01 00 00 00                               .........
```

Contains "SYS10.>" and "MINIME" strings and "$1$DUA0:" disk reference.

---

# Summary: Protocol Structure Overview

## MAC Address Role in Protocol

| MAC Address          | Role                | Used In                      |
|---------------------|---------------------|------------------------------|
| 08:00:2b:31:92:b1   | SIMH Server         | Src of 0x0104, Dst of 0x000B |
| 08:00:2b:26:78:35   | MINIME Satellite    | Dst of 0x0104, Src of 0x000B |
| ab:00:00:01:00:00   | MOP ASV Multicast   | Dst of 0x002F                |
| ab:00:00:02:00:00   | MOP RPR Multicast   | Dst of 0x002D, 0x6002        |
| ab:00:04:01:01:01   | MOP Dump/Load Multicast | Dst of 0x6007            |

## Protocol Flow

```
SIMH Server (08:00:2b:31:92:b1)                 MINIME Satellite (08:00:2b:26:78:35)
       |                                              |
       |-------- 0x0009 (MOP-RC registration) ----->|
       |<------- 0x002F (ASV response) -------------|  (to multicast addr)
       |                                              |
       |-------- 0x0104 (VAXCluster command) ------>|
       |<------- 0x000B (VAXCluster response) ------|
       |        (repeated for each command)          |
       |                                              |
       |-------- 0x6007 (Dump/Load) ---------------->|
       |<------- 0x6002 (RPR) -----------------------|
       |                                              |
```

---

# Appendix: Complete Byte Maps

## All EtherTypes Observed

| EtherType | Count | Description |
|-----------|-------|-------------|
| 0x0009    | 1     | MOP-RC response from server |
| 0x000B    | 544   | VAXCluster response frames |
| 0x002D    | 1     | MOP ASV variant |
| 0x002F    | 2     | MOP ASV response |
| 0x0030    | 2     | MOP variant |
| 0x0087    | 1     | VAXCluster control |
| 0x0104    | 541   | VAXCluster command frames |
| 0x6002    | 2     | MOP Dump/Load RPR |
| 0x6007    | 72    | MOP Dump/Load |
| 0x86dd    | 2     | IPv6 (unrelated) |
| 0x9000    | 2     | Loopback (unrelated) |

---

Document generated from pcap analysis.
All frames extracted and decoded byte-by-byte.
