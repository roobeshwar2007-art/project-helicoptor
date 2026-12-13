# ESP-NOW Receiver C3 Firmware (`GPIO 5` MOSFET)

Standalone **ESP32-C3 Mini** airborne receiver firmware (`16 kHz`, 10-bit PWM on **`GPIO 5`**) listening on **ESP-NOW Channel `1`** with CRC-8 verification, zero-throttle arm interlock, asymmetric brownout-safe slew limiting, and `500 ms` link-loss failsafe.

> Kept separate from the Web Dashboard firmware; pair with an ESP-NOW transmitter whenever ready.

## Included Firmware Binaries

| File | Flash Offset | Purpose |
|---|---:|---|
| **`c3-espnow-rx-merged.bin`** | **`0x0`** | **Single-file merged image (Recommended for ESP Web Tools)** |
| `c3_espnow_rx.ino.bootloader.bin` | `0x0` | ESP32-C3 bootloader |
| `c3_espnow_rx.ino.partitions.bin` | `0x8000` | 4 MB partition table |
| `boot_app0.bin` | `0xe000` | OTA data boot selector |
| `c3_espnow_rx.ino.bin` | `0x10000` | ESP-NOW receiver application firmware |
| `manifest.json` | — | ESP Web Tools manifest |

## Quick Flash (ESP Web Tool)

1. Connect **ESP32-C3 Mini** via USB-C in Chrome / Edge.
2. Open **[ESP Tool Web](https://esp.huhn.me/)** or **[Espressif ESPTool JS](https://espressif.github.io/esptool-js/)**.
3. Flash **`c3-espnow-rx-merged.bin`** at offset **`0x0`**.

### Or Flash via `esptool` CLI
```bash
esptool --chip esp32c3 --baud 921600 write_flash 0x0 c3-espnow-rx-merged.bin
```
