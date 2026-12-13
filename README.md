# Helicopter — ESP32-C3 & Shrike-fi S3 Firmware Releases

<p>
  <img alt="Airborne MCU" src="https://img.shields.io/badge/Airborne-ESP32--C3%20Mini-0369a1?style=flat-square">
  <img alt="TX MCU" src="https://img.shields.io/badge/RC%20TX-Shrike--fi%20ESP32--S3-0284c7?style=flat-square">
  <img alt="PWM Pin" src="https://img.shields.io/badge/Motor%20Driver-GPIO%205%20MOSFET-16a34a?style=flat-square">
  <img alt="Format" src="https://img.shields.io/badge/Release-Prebuilt%20.bin%20%2B%20ESP%20Web%20Tools-0f172a?style=flat-square">
</p>

Pre-built **`.bin` firmwares** and clean hardware schematics for a **1-brushed-motor toy helicopter** running on an **ESP32-C3 Mini** (`GPIO 5` DIY MOSFET driver), supporting both **Mobile Wi-Fi Joystick Control** and **FlySky FS-i6 + Vicharak Shrike-fi ESP-NOW Control**.

---

## Repository Layout

```text
Helicopter/
├── web-dashboard/          # 1. Primary: Wi-Fi AP + Mobile Dual-Joystick DronePad (.bin + manifest)
├── espnow-receiver/        # 2. Separate: ESP-NOW C3 Airborne Receiver (.bin + manifest)
├── espnow-tx/              # 3. Separate: Vicharak Shrike-fi S3 FlySky FS-i6 PPM TX (.bin + manifest)
├── images/                 # Clean MOSFET, ESP32-C3 pinout & Shrike-fi/FS-i6 schematics
├── index.html              # GitHub Pages ESP Web Tools one-click flasher
└── README.md
```

---

## 1. Web Dashboard C3 Firmware (`web-dashboard/`) — *Primary*

Turns the ESP32-C3 Mini into a standalone Wi-Fi Access Point with an embedded **Dual-Joystick DronePad** (`16 kHz`, 10-bit PWM on `GPIO 5`).

- **Wi-Fi SSID:** `Heli-DronePad`
- **Password:** `12345678`
- **Control URL:** `http://192.168.4.1/`
- **Safety Built-In:**
  - Zero-throttle arm interlock (`<= 3%` required to arm)
  - Circular left/right RC gimbals + optional `Auto-zero on release` + `Max Throttle Cap` (`20%–100%`)
  - Instant `STOP` (`Space`/`Esc`) + `450 ms` WebSocket heartbeat failsafe
  - Asymmetric slew-up limiter (prevents 1S LiPo voltage sag / brownout resets)

| Binary File | Flash Offset | Notes |
|---|---:|---|
| [`heli-c3-web-dronepad-merged.bin`](./web-dashboard/heli-c3-web-dronepad-merged.bin) | **`0x0`** | **Single merged binary (recommended)** |
| `heli-c3-web-dronepad.ino.bootloader.bin` | `0x0` | Bootloader |
| `heli-c3-web-dronepad.ino.partitions.bin` | `0x8000` | Partition table |
| `boot_app0.bin` | `0xe000` | OTA boot data |
| `heli-c3-web-dronepad.ino.bin` | `0x10000` | Application image |

---

## 2. ESP-NOW Receiver C3 Firmware (`espnow-receiver/`) — *Separate*

Standalone **ESP32-C3 Mini** airborne receiver firmware listening on **ESP-NOW Channel `1`** with CRC-8 packet validation, zero-throttle arm lock, brownout-safe slew limiting, and a `500 ms` link-loss failsafe.

| Binary File | Flash Offset | Notes |
|---|---:|---|
| [`c3-espnow-rx-merged.bin`](./espnow-receiver/c3-espnow-rx-merged.bin) | **`0x0`** | **Single merged binary (recommended)** |
| `c3_espnow_rx.ino.bootloader.bin` | `0x0` | Bootloader |
| `c3_espnow_rx.ino.partitions.bin` | `0x8000` | Partition table |
| `boot_app0.bin` | `0xe000` | OTA boot data |
| `c3_espnow_rx.ino.bin` | `0x10000` | Application image |

---

## 3. ESP-NOW Transmitter Firmware (`espnow-tx/`) — *Shrike-fi ESP32-S3 + FlySky FS-i6*

Pre-built **Vicharak Shrike-fi (`ESP32-S3FN8`, `8 MB`)** ground transmitter firmware. Reads 6-channel negative-pulse PPM from the **FlySky FS-i6 back Trainer port (`GPIO 18`)** and transmits `50 Hz` CRC-8 packets to `espnow-receiver/`.

- **CH5 Switch Arm:** Assign `Ch5: SwA` in FS-i6 `FUNC. SETUP -> Aux. channels`. Keep throttle down, flip `SwA` ON to **ARM**, flip OFF anytime to **DISARM**.
- **Stick Arm (Out-of-the-box):** Hold **Throttle DOWN + Yaw FULL RIGHT** (`600 ms`) to **ARM**; **Throttle DOWN + Yaw FULL LEFT** (`600 ms`) to **DISARM**.

| Binary File | Flash Offset | Notes |
|---|---:|---|
| [`shrikefi-s3-ppm-tx-merged.bin`](./espnow-tx/shrikefi-s3-ppm-tx-merged.bin) | **`0x0`** | **Single merged binary (recommended)** |
| `shrikefi_s3_ppm_tx.ino.bootloader.bin` | `0x0` | ESP32-S3 bootloader |
| `shrikefi_s3_ppm_tx.ino.partitions.bin` | `0x8000` | 8 MB partition table |
| `boot_app0.bin` | `0xe000` | OTA boot data |
| `shrikefi_s3_ppm_tx.ino.bin` | `0x10000` | Application image |

---

## 4. Flashing with ESP Web Tools (No IDE Needed)

### Option A — Hosted Web Flasher (GitHub Pages)
Once **Settings -> Pages -> Deploy from branch (`main` / root)** is enabled on GitHub, open:
- **`https://roobeshwar2007-art.github.io/Helicopter/`** (uses [`index.html`](./index.html) + `esp-web-tools` for all 3 firmwares)

### Option B — Direct Browser Flash Tools (Works Immediately)
Download any `*-merged.bin` file above and flash at offset **`0x0`** using Chrome or Microsoft Edge:
- **[ESP Tool Web (esp.huhn.me)](https://esp.huhn.me/)** — Connect USB-C -> Add `*-merged.bin` at address **`0x0`** -> **Program**
- **[Espressif ESPTool JS](https://espressif.github.io/esptool-js/)** — Connect at `115200` / `921600` -> Flash Address **`0x0`**
- **[ESPHome Web](https://web.esphome.io/)**

### Option C — `esptool` Command Line
```bash
# 1. Web Dashboard (ESP32-C3)
esptool --chip esp32c3 --baud 921600 write_flash 0x0 web-dashboard/heli-c3-web-dronepad-merged.bin

# 2. ESP-NOW Receiver (ESP32-C3)
esptool --chip esp32c3 --baud 921600 write_flash 0x0 espnow-receiver/c3-espnow-rx-merged.bin

# 3. ESP-NOW Transmitter (Vicharak Shrike-fi ESP32-S3)
esptool --chip esp32s3 --baud 921600 write_flash 0x0 espnow-tx/shrikefi-s3-ppm-tx-merged.bin
```

> **Boot Mode Tip (ESP32-C3 SuperMini):** If USB-C doesn't show a COM port when flashing, hold **BOOT (`GPIO 9`)**, tap **RST**, release **BOOT**, then click **Connect**.

---

## 5. DIY MOSFET Motor Driver Schematic (ESP32-C3 `GPIO 5`)

![ESP32-C3 MOSFET Motor Driver Circuit](./images/mosfet-motor-driver-circuit.png)

| Component | Recommended Value / Part | Role |
|---|---|---|
| **N-Channel MOSFET (`Q1`)** | Logic-level (`AO3400`, `SI2302`, `IRLZ44N`, `FQP30N06L`) | Switches brushed motor low-side from `3.3V` GPIO 5 PWM |
| **Pull-Down Resistor (`R1`)** | **`10 kΩ`** (Gate -> GND) | Holds MOSFET OFF during ESP32-C3 boot/reset so motor won't spin unexpectedly |
| **Schottky Diode (`D1`)** | **`1N5819`** / **`SS34`** (Stripe/Cathode -> `VBAT+`, Anode -> `Drain`) | Absorbs inductive voltage spikes from the brushed motor |
| **Battery** | 1S LiPo (`3.7V–4.2V`, 25C+) | Powers motor (common `GND` shared with ESP32-C3) |

---

## 6. ESP32-C3 SuperMini & FlySky FS-i6 / Shrike-fi Wiring

![ESP32-C3 SuperMini Pinout and Wiring Map](./images/esp32-c3-pinout-wiring.png)

![FlySky FS-i6 to Vicharak Shrike-fi ESP-NOW TX Wiring](./images/shrikefi-fsi6-ppm-wiring.png)
