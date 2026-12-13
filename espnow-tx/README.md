# ESP-NOW Transmitter Firmware — Vicharak Shrike-fi (`ESP32-S3`) + FlySky FS-i6

Pre-built **`ESP32-S3FN8` (`8 MB` flash)** firmware for **Vicharak Shrike-fi**. Reads 6-channel PPM from the **FlySky FS-i6 back Trainer port (`GPIO 18`)** and transmits CRC-8 protected control frames at `50 Hz` over **ESP-NOW Channel `1`** to the helicopter's ESP32-C3 Mini receiver (`espnow-receiver/`).

## Included Firmware Binaries

| File | Flash Offset | Purpose |
|---|---:|---|
| **`shrikefi-s3-ppm-tx-merged.bin`** | **`0x0`** | **Single-file merged image (Recommended for ESP Web Tools)** |
| `shrikefi_s3_ppm_tx.ino.bin` | `0x10000` | Application firmware |
| `shrikefi_s3_ppm_tx.ino.bootloader.bin` | `0x0` | ESP32-S3 bootloader |
| `shrikefi_s3_ppm_tx.ino.partitions.bin` | `0x8000` | 8 MB partition table |
| `boot_app0.bin` | `0xe000` | OTA boot selector |
| `manifest.json` | — | ESP Web Tools manifest (`ESP32-S3`) |

## Wiring (FlySky FS-i6 -> Shrike-fi)

Looking straight at the 4-pin Mini-DIN socket on the back of FlySky FS-i6 (notch at bottom):
- **Pin 1 (`PPM OUT`)** -> Shrike-fi **`GPIO 18`** (`UART1 RX` header)
- **Pin 4 or Metal Ring (`GND`)** -> Shrike-fi **`GND`**
- **Pin 3 (`VCC`)** -> *Do not connect*
- **Status LED:** Shrike-fi Blue LED (`GPIO 21`)

> Avoid Shrike-fi `GPIO 8–13` (used by the onboard ForgeFPGA).

## Arming & Quick Flash

- **CH5 Switch (`SwA`):** Set `Ch5: SwA` in FS-i6 `FUNC. SETUP -> Aux. channels`. Lower throttle stick (`<1080 µs`), flip `SwA` ON to **ARM**, flip OFF anytime for instant **DISARM**.
- **Stick Arm (Out-of-the-box):** Hold **Throttle DOWN + Yaw FULL RIGHT** (`600 ms`) to **ARM**; **Throttle DOWN + Yaw FULL LEFT** (`600 ms`) to **DISARM**.

```bash
esptool --chip esp32s3 --baud 921600 write_flash 0x0 shrikefi-s3-ppm-tx-merged.bin
```
