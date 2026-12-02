# Fujifilm X-T30 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-T30** (Unknown, Type 6) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **READ-ONLY (XP5 Signed Setup Envelope)**
- **Firmware Tested**: `FWUP0020.DAT` (v2.01, 50.12 MB)
- **SHA-256**: `68388ed62e4900955d0b617b90396262f01c32e3ea08ff1412025ae285435914`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0xf21000` | `0x11347a4` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x520274.bin` | `0x520274` | 32-bit | `0x1af1000` | `0x1b00588` | 1 | `decompiled/stream_01_0x520274.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0020.DAT
node open-camera-firmware.mjs unpack FWUP0020.DAT unpacked/
```
