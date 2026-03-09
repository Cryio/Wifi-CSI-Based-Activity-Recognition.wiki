# Flashing Firmware

This page walks through the complete process of flashing CSI-capable firmware onto the ESP32 using the **ESP32 CSI Toolkit** by Steven M. Hernandez.

**Prerequisites:** ESP-IDF v4.3 must be installed and sourced before proceeding.
→ See [Hardware Setup](Hardware-Setup) for ESP-IDF installation instructions.

---

## 1. Clone the ESP32 CSI Toolkit

```bash
git clone https://github.com/StevenMHernandez/esp32-csi-tool
cd esp32-csi-tool
```

The toolkit provides three sub-projects:

| Sub-project | Mode | Use case |
|-------------|------|----------|
| `active_sta` | Station (STA) | ESP32 connects to a router and sends packets |
| `active_ap` | Access Point (AP) | ESP32 creates a hotspot and sends packets |
| `passive` | Passive | ESP32 sniffs packets without generating any |

For this project, **`active_sta`** is used (ESP32 connects to the same network as the host PC).

---

## 2. Navigate to the Sub-project

```bash
cd active_sta
```

---

## 3. Configure via menuconfig

Run the configuration menu:

```bash
idf.py menuconfig
```

### Critical Settings

Navigate to each setting using the arrow keys and Enter.

| Setting Path | Value | Notes |
|-------------|-------|-------|
| `Component config → Wi-Fi → WiFi CSI` | **Enabled** | Core CSI feature |
| `Component config → ESP32-specific → Length of CPU frequency change debounce time` | **0** ms | Reduces timestamp jitter |
| `CSI Configuration → WiFi Channel` | `6` (or your router's channel) | Must match the router |
| `CSI Configuration → Output CSI Format` | `CSV` | Required for parsing |
| `Example Configuration → WiFi SSID` | _your router SSID_ | Station mode only |
| `Example Configuration → WiFi Password` | _your router password_ | Station mode only |

Press `S` to save, then `Q` to quit.

---

## 4. Build and Flash

Connect the ESP32 board via USB, then:

```bash
idf.py flash monitor
```

This command:
1. **Builds** the firmware
2. **Flashes** it to the ESP32 over USB (`/dev/ttyUSB0` on Linux, `COMx` on Windows)
3. Opens a **serial monitor** to see output in real time

Expected output in the monitor:
```
I (1234) wifi: connected with <SSID>
CSI_DATA,<timestamp>,<data...>
CSI_DATA,<timestamp>,<data...>
```

---

## 5. Collect CSI Data

### Option A — Capture to File (Recommended)

Filter only CSI lines and write to CSV:

```bash
idf.py monitor | grep "CSI_DATA" > my-experiment-file.csv
```

### Option B — Capture with Timestamps

If the toolkit's built-in timestamps are insufficient, add host-side timestamps using the bundled Python utility:

```bash
idf.py monitor | python ../python_utils/serial_append_time.py > my-experiment-file.csv
```

This appends the host system time to each line, improving synchronization with audio.

### Option C — Using Python `serial` (for real-time capture)

The project includes `data_capture/record_both.py` which reads from the serial port directly — see [Data Collection](Data-Collection) for details.

```python
import serial
ser = serial.Serial('/dev/ttyUSB0', baudrate=1000000, timeout=1)
with open('my-experiment-file.csv', 'w') as f:
    while True:
        line = ser.readline().decode('utf-8', errors='replace')
        if 'CSI_DATA' in line:
            f.write(line)
```

---

## 6. Verify the Output

The CSV file should contain lines like:
```
CSI_DATA,1632575235123,-55,6,20,2,0.17,0.18,0.19,...
```

Columns: `Type, Timestamp, RSSI, Channel, Bandwidth, MCS, [Amplitude/Phase per subcarrier...]`

→ See [Data Format](Data-Format) for the full column description.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `Failed to connect to ESP32` | Hold BOOT button during flash start |
| Permission denied (`/dev/ttyUSB0`) | `sudo usermod -aG dialout $USER` then re-login |
| No `CSI_DATA` lines | Verify `WiFi CSI` is enabled in menuconfig |
| Partial data / garbled output | Ensure baud rate is set to `1000000` (1 Mbaud) |
| ESP32 not connecting to WiFi | Double-check SSID/password and channel in menuconfig |

→ See [Troubleshooting](Troubleshooting) for more common issues.
