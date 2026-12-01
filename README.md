# fujifilm-x-t30-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-T30** (`FWUP0020.DAT`, v2.01).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-T30** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0020.DAT` (v2.01, 50.12 MB) |
| **Container Type** | Type 6 |
| **Support Status** | **READ-ONLY (XP5 Signed Setup Envelope)** |
| **SHA-256** | `68388ed62e4900955d0b617b90396262f01c32e3ea08ff1412025ae285435914` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0xf21000` | `0x11347a4` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x520274.bin` | `0x520274` | 32-bit | `0x1af1000` | `0x1b00588` | 1 | `decompiled/stream_01_0x520274.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0020.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0020.DAT
node open-camera-firmware.mjs unpack FWUP0020.DAT unpacked/
```
