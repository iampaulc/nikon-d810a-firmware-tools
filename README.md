# Nikon D810A — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, 3-table XOR decryption, CRC-16 (`0x1021`) re-signing, and **Ghidra 12.2 C decompilation (13182 functions)** for the **Nikon D810A** (`D810A_0103.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL (100% Bit-for-Bit Roundtrip Verified)**
- **Firmware Tested**: `D810A_0103.bin` (18.52 MB)
- **SHA-256**: `1041dc38d597816a06c6c9b47c4101aa517d47139873855ecc371b6853e7a2fd`
- **Modules**: `a1410_010300.bin`, `b1410_102b.bin`
- **Ghidra 12.2 Decompilation**: **13182 functions** exported.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 `.c.gz` file(s)) |
| `README.md` | Firmware summary, module map, and quick usage |

---

## Quick Usage

```bash
node open-camera-firmware.mjs info D810A_0103.bin
node open-camera-firmware.mjs unpack D810A_0103.bin unpacked/
node open-camera-firmware.mjs repack unpacked/ D810A_0103_mod.bin --brand nikon
```
