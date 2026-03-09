# Hardware Setup

This page covers the physical hardware setup required to capture WiFi CSI data with an ESP32.

---

## Components

| Component | Purpose | Notes |
|-----------|---------|-------|
| ESP32 dev board | Captures WiFi CSI via serial | Any board with CP210x / CH340 / FTDI USB-serial chip |
| USB to Micro-USB cable | Connect ESP32 to host | Must be **data-capable** (not charge-only) |
| Host computer | Runs capture scripts | Linux preferred; Raspberry Pi 4 works well |
| Microphone (optional) | Synchronized audio capture | Any PyAudio-compatible device |
| WiFi access point | Acts as the CSI transmitter | Your regular router works |

---

## ESP32 Board Variants

The USB-to-serial chip on your ESP32 determines which driver you need:

| Board Type | Chip | Typical Markings |
|-----------|------|-----------------|
| Most common ESP32 boards | CP210x (Silicon Labs) | "CP2102", "CP2104" printed on chip |
| Cheap/clone boards | CH340/CH341 (QinHeng) | "CH340G" or "CH341" on chip |
| Some Espressif DevKitC | FTDI FT232 | "FT232RL" on chip |

If you're unsure which chip your board has, run `lsusb` after plugging it in — see [Detecting ESP32 on Linux](Detecting-ESP32-on-Linux).

---

## Physical Setup

1. **Connect the ESP32** to your host computer via USB.
2. **Confirm detection** — the serial port should appear at `/dev/ttyUSB0` or `/dev/ttyACM0` (see [Detecting ESP32 on Linux](Detecting-ESP32-on-Linux)).
3. **Flash the CSI firmware** to the ESP32 (see below).
4. **Connect a microphone** if you want synchronized audio capture.
5. **Place the ESP32** in your target environment. The ESP32 should have line-of-sight (or near line-of-sight) to where you'll perform activities.

---

## ESP-IDF (v4.3)

**ESP-IDF** (Espressif IoT Development Framework) is the official development framework for the ESP32. This project uses **v4.3**.

### Key Components Used

| Component | What it provides |
|-----------|-----------------|
| Wi-Fi & Networking | CSI extraction over 802.11 (Station/AP/STA+AP modes) |
| FreeRTOS | Multi-task: separate tasks for CSI capture, serial output, WiFi management |
| ESP-DSP | On-device FFT, FIR/IIR filters, signal processing |
| ESP-NETIF | Network interface management; handles DHCP, DNS, static IP |

### Install ESP-IDF v4.3

An installer is included in the repo root:

```
esp-idf-tools-setup-online-2.24.exe   ← Windows installer
```

For Linux/macOS:

```bash
git clone --recursive https://github.com/espressif/esp-idf.git ~/esp/esp-idf
cd ~/esp/esp-idf
git checkout release/v4.3
./install.sh esp32
. ./export.sh
```

Verify installation:

```bash
idf.py --version
# Should output: ESP-IDF v4.3.x
```

The VS Code extension (`SVM and CNN models/esp-idf-extension-1.7.0.vsix`) integrates flashing, monitoring, and menuconfig into VS Code.

---

## ESP32 CSI Toolkit

The project uses [Steven Hernandez's ESP32 CSI Toolkit](https://stevenmhernandez.github.io/ESP32-CSI-Tool/) to configure the CSI capture firmware.

### Features

- **Customizable sampling** — configure frequency and type of CSI data (amplitude, phase)
- **Time synchronization** — timestamps CSI output with a Python utility
- **Real-time streaming** — streams CSI over serial for live analysis
- **SD card support** — auto-writes CSV to SD card if one is present (e.g., TTGO T8 V1.7)

### Clone the Toolkit

```bash
git clone https://github.com/StevenMHernandez/esp32-csi-tool
cd esp32-csi-tool
```

The toolkit has three sub-projects:

| Sub-project | Mode | Role |
|------------|------|------|
| `active_sta/` | Active Station | CSI transmitter (connects to router) |
| `active_ap/` | Active Access Point | CSI receiver acting as AP |
| `passive/` | Passive | Passive CSI collection (listen-only) |

---

## Flashing the ESP32 for CSI Output

### Step 1 — Configure the Project

Navigate into the desired sub-project and run menuconfig:

```bash
cd esp32-csi-tool/active_sta   # or active_ap, passive
idf.py menuconfig
```

**Critical menuconfig settings:**

| Path | Setting | Value |
|------|---------|-------|
| `Serial flasher config → 'idf.py monitor' baud rate` | Custom | 921600 or higher |
| `Serial flasher config → Custom baud rate value` | | 921600 |
| `Component config → Common ESP32 → Channel for console output` | | Custom UART |
| `Component config → Common ESP32 → UART console baud rate` | | 921600 |
| `Component config → Wi-Fi → WiFi CSI` | | ✓ (space to enable) |
| `Component config → FreeRTOS → Tick rate (Hz)` | | 1000 |
| `ESP32 CSI Tool Config → *` | | Configure per experiment |

> **Note:** Each sub-project has independent configuration — settings must be updated separately in each one.

> **Baud rate tip:** Higher is better for achieving high sampling rates without lag. Good values: `921600`, `1000000`, `1152000`, `1500000`, `1552000`. This project uses `1,000,000` in `record_both.py`.

### Step 2 — Flash and Monitor

```bash
idf.py flash monitor
```

This flashes the firmware and opens the serial monitor. Press `Ctrl+]` to exit.

### Step 3 — Collect CSI Data

**Option A — SD card (if available):**
The ESP32 automatically writes CSI to `my-experiment-file.csv` on the SD card.

**Option B — Serial output to PC (this project's method):**

```bash
# macOS / Linux
idf.py monitor | grep "CSI_DATA" > my-experiment-file.csv

# Windows
idf.py monitor | findstr "CSI_DATA" > my-experiment-file.csv
```

**Option C — With host-side timestamps appended:**

```bash
idf.py monitor | python ./python_utils/serial_append_time.py > my-experiment-file.csv
```

> Note: The `record_both.py` script in this project handles Option B/C automatically — it handles serial reading, filtering for `CSI_DATA`, and timestamp appending in Python.

→ See [Flashing Firmware](Flashing-Firmware) for the complete step-by-step guide.

### Expected Serial Output Format

Each line from the ESP32 looks like:

```
CSI_DATA,<PA>,<MAC>,<RSSI>,<rate>,<sig_mode>,<mcs>,<bandwidth>,<smoothing>,<not_sounding>,<aggregation>,<stbc>,<fec_coding>,<sgi>,<noise_floor>,<ampdu_cnt>,<channel>,<secondary_channel>,<local_timestamp>,<ant>,<sig_len>,<rx_state>,<real_time_set>,<real_timestamp>,<len>,[<CSI values>]
```

The 26 CSV columns captured by `record_both.py` are:

| Column | Field | Description |
|--------|-------|-------------|
| 0 | PA | Packet type |
| 1 | MAC | Source MAC address |
| 2 | RSSI | Received signal strength |
| 3 | Rate | Data rate |
| 4–12 | Sig_Mode … SGI | Modulation and encoding parameters |
| 13 | Noise_Floor | Noise floor |
| 14–23 | AMPDU_CNT … Real_Timestamp | Aggregation and timing fields |
| 24 | Len | Number of CSI data values |
| 25 | CSI_Data | Raw CSI complex values `[real1 imag1 real2 imag2 ...]` |
| 26 | Timestamp | Host-side timestamp |

---

## Raspberry Pi 4 as Host

The project was also developed with a **Raspberry Pi 4** as the host for running capture scripts headlessly.

### Headless RPi Setup

1. Flash Raspberry Pi OS (Legacy, 32-bit) to an SD card.
2. Enable SSH and configure Wi-Fi via `raspi-config` or the imager.
3. Connect the ESP32 via USB.
4. Verify serial port: `ls /dev/ttyUSB*`

### Using nexmon_csi (Alternative — RPi as CSI Receiver)

The `Data log/` folder documents an alternative approach where the **Raspberry Pi itself acts as the CSI receiver** using the [nexmon_csi](https://github.com/seemoo-lab/nexmon_csi) patch for the RPi's onboard WiFi chip (Broadcom BCM43455).

This requires **downgrading the kernel** to version `1.20210108-1` (kernel 5.4.83):

```bash
wget http://archive.raspberrypi.org/debian/pool/main/r/raspberrypi-firmware/raspberrypi-kernel-headers_1.20210108-1_armhf.deb
wget http://archive.raspberrypi.org/debian/pool/main/r/raspberrypi-firmware/raspberrypi-kernel_1.20210108-1_armhf.deb
sudo dpkg -i raspberrypi-kernel-headers_1.20210108-1_armhf.deb raspberrypi-kernel_1.20210108-1_armhf.deb
sudo apt-mark hold raspberrypi-kernel-headers raspberrypi-kernel
```

> **Note:** The nexmon approach was explored early in the project but is **not used in the current pipeline**. The current pipeline uses the ESP32 over serial.

---

## Placement Tips

- Place the ESP32 between the WiFi router and the activity area.
- Avoid metal surfaces or obstacles near the antenna.
- Keep USB cable length under 3m for reliable serial communication at 1 Mbaud.
- For best results, maintain a consistent environment during captures (no other people moving, no fans/AC units nearby).
