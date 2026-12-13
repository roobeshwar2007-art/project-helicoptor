# Web Dashboard C3 Firmware (`Heli-DronePad`)

Pre-built **ESP32-C3 Mini** firmware that turns the helicopter into a standalone Wi-Fi Access Point (`Heli-DronePad`) with a built-in dual-stick mobile **DronePad** WebSocket interface.

## Included Firmware Binaries

| File | Flash Offset | Purpose |
|---|---:|---|
| **`heli-c3-web-dronepad-merged.bin`** | **`0x0`** | **Single-file merged image (Recommended for ESP Web Tools)** |
| `heli-c3-web-dronepad.ino.bootloader.bin` | `0x0` | ESP32-C3 bootloader |
| `heli-c3-web-dronepad.ino.partitions.bin` | `0x8000` | 4 MB partition table |
| `boot_app0.bin` | `0xe000` | OTA data boot selector |
| `heli-c3-web-dronepad.ino.bin` | `0x10000` | Web DronePad application firmware |
| `manifest.json` | — | ESP Web Tools manifest |

## Quick Flash (ESP Web Tool)

1. Connect **ESP32-C3 Mini** over USB-C (if not detected, hold **BOOT**, tap **RST**, release **BOOT**).
2. Open **[ESP Tool Web](https://esp.huhn.me/)** or **[Espressif ESPTool JS](https://espressif.github.io/esptool-js/)** in Chrome / Edge.
3. Click **Connect**, select `heli-c3-web-dronepad-merged.bin`, set offset **`0x0`**, and click **Program / Flash**.

### Or Flash via `esptool` CLI
```bash
esptool --chip esp32c3 --baud 921600 write_flash 0x0 heli-c3-web-dronepad-merged.bin
```

## Flying with Mobile DronePad

1. Power on the ESP32-C3.
2. Connect your phone to Wi-Fi **`Heli-DronePad`** (Password: **`12345678`**).
3. Open **`http://192.168.4.1/`** in Chrome or Safari.
4. Keep Throttle at `0%`, tap **ARM MOTOR**, and control your `GPIO 5` MOSFET motor driver.
